# Blitz Serial Communication Fix - Detailed Report

## Executive Summary

The Blitz communication bridge between ROS2 and the ESP32 MCU was failing on Raspberry Pi with the error:
```
SerialException: device reports readiness to read but returned no data 
(device disconnected or multiple access on port?)
```

**Root Causes Identified:**
1. Dual process serial port conflict
2. RPi5 `in_waiting` race condition
3. Stream desynchronization causing random garbage IDs
4. Missing automatic reconnection logic
5. ESP32 DTR auto-reset on serial open

**Solution:** Created a unified `blitz_node.py` with buffered state-machine parser that handles all edge cases.

---

## Original Architecture (Broken)

```
┌─────────────────────────────────────────────────────────────┐
│                    ORIGINAL DESIGN                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   packer.py ──────┐                                          │
│   (ROS→MCU)       ├────► /dev/ttyUSB0 ◄──── ESP32           │
│   parser.py ──────┘                                          │
│   (MCU→ROS)                                                  │
│                                                              │
│   PROBLEM: Both processes open the SAME serial port!         │
└─────────────────────────────────────────────────────────────┘
```

### Files Involved (Original)
- [packer.py](file:///home/rishu/Rpifix/Caterpillar-Rover-iitm-main/blitz/blitz/packer.py) - Subscribed to ROS topics, packed to serial
- [parser.py](file:///home/rishu/Rpifix/Caterpillar-Rover-iitm-main/blitz/blitz/parser.py) - Read from serial, published to ROS

---

## Issue #1: Dual Process Port Conflict

### Symptom
```
[parser.py-2] SerialException: device reports readiness to read but 
returned no data (device disconnected or multiple access on port?)
```

### Root Cause
Both `packer.py` and `parser.py` call `serial.Serial("/dev/ttyUSB0", 115200)` independently.

```python
# packer.py line 16
self.ser = serial.Serial(port, baud, timeout=1)

# parser.py line 16  
self.ser = serial.Serial(port, baud, timeout=1)
```

On Linux (especially RPi), opening the same serial port from two processes causes:
- Kernel-level resource contention
- `select()` returning ready but `read()` returning empty
- Intermittent data corruption

### Why It Worked on Laptop But Not RPi
| Factor | Laptop | RPi |
|--------|--------|-----|
| CPU Speed | Fast - one opens before the other | Slow - race condition |
| USB Driver | Robust Intel USB | RPi USB stack quirks |
| Kernel | Ubuntu desktop | RPi OS different USB handling |

---

## Issue #2: RPi5 `in_waiting` Race Condition

### Symptom
Error appears ~300ms after opening port, even with single process.

### Root Cause
The parser used `in_waiting` check before reading:

```python
# Original parser.py
if self.ser.in_waiting >= 1:  
    header = self.ser.read(1)  # FAILS HERE!
```

On RPi5:
1. `in_waiting` returns > 0 (data appears ready)
2. USB controller resets between poll and read
3. `read()` returns 0 bytes
4. Kernel throws SerialException

### Technical Explanation
RPi5's USB controller (different from RPi4) has timing quirks where the `in_waiting` call triggers a USB poll that can race against device state changes.

---

## Issue #3: Stream Desynchronization

### Symptom
```
[ERROR] Received msg ID 85: no matching schema defined
[ERROR] Received msg ID 23: no matching schema defined
[ERROR] Received msg ID 0: no matching schema defined
```

Different random IDs appearing each run.

### Root Cause
After a serial error:
1. Parser returns without resync
2. Next timer tick reads payload bytes as new "header"
3. Random data interpreted as packet IDs

```
Corrupted stream example:
[0xAA][0x02][payload...][garbage][0xAA][0x05]...
              ▲
              Parser starts here after error
              Reads 0x02 payload as "header: 0x[some byte]"
```

### Evidence
ID 85 = 0x55 which is a common byte in floats and sync patterns.

---

## Issue #4: Missing Reconnection Logic

### Symptom
After one serial error, node never recovers.

### Root Cause
Original code caught exception but didn't attempt reconnect:

```python
# Original parser.py - no reconnect!
except KeyboardInterrupt or serial.SerialException as e:
    receiver.get_logger().error(f"Serial error: {e}")
    pass  # Just dies
```

Also note: `except A or B` is **invalid Python syntax** - only catches `A`.

---

## Issue #5: ESP32 DTR Auto-Reset

### Symptom
~500ms of garbage data on every connection.

### Root Cause
When Python opens a serial port, DTR line toggles by default. ESP32 boards use DTR for auto-programming, which also resets the chip.

---

## The Solution: Unified `blitz_node.py`

```
┌─────────────────────────────────────────────────────────────┐
│                    NEW DESIGN                                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   blitz_node.py ────────► /dev/ttyUSB0 ◄──── ESP32          │
│   (Handles BOTH directions)                                  │
│                                                              │
│   ✅ Single process = no port conflict                       │
│   ✅ Buffered parser = handles desync                        │
│   ✅ Auto-reconnect = recovers from errors                   │
│   ✅ DTR disabled = no ESP32 reset                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Code Fixes

### Fix 1: Single Serial Connection
```python
class BlitzNode(Node):
    def __init__(self):
        # ONE serial connection for both read and write
        self.ser = serial.Serial(...)
        self.ser_lock = threading.Lock()  # Thread-safe access
```

### Fix 2: Blocking Reads (No `in_waiting`)
```python
# OLD (broken on RPi5)
if self.ser.in_waiting >= 1:
    header = self.ser.read(1)

# NEW (works everywhere)
header = self.ser.read(1)  # Blocks with timeout
if not header:
    return  # Timeout, no data
```

### Fix 3: Buffered State Machine Parser
```python
self.rx_buffer = bytearray()

def _process_buffer(self):
    while len(self.rx_buffer) >= 2:
        if self.rx_buffer[0] != 0xAA:
            self.rx_buffer.pop(0)  # Resync: discard garbage
            continue
        
        id_byte = self.rx_buffer[1]
        payload_size = self._get_packet_payload_size(id_byte)
        
        if payload_size is None:  # Unknown ID
            self.rx_buffer.pop(0)  # Discard and rescan
            continue
        
        # ... process valid packet ...
```

### Fix 4: Automatic Reconnection
```python
def _try_reconnect(self):
    now = time.time()
    if now - self._last_reconnect_attempt < RECONNECT_COOLDOWN_S:
        return False  # Prevent rapid retries
    
    self._last_reconnect_attempt = now
    # Close and reopen serial...
```

### Fix 5: DTR Disabled
```python
self.ser = serial.Serial(
    port=self.port,
    baudrate=self.baud,
    dsrdtr=False,  # Disable DTR
    rtscts=False   # Disable RTS
)
self.ser.dtr = False  # Explicit disable
```

---

## Edge Cases Handled

| Edge Case | Protection |
|-----------|------------|
| Buffer overflow | Limited to 4096 bytes, cleared on overflow |
| Huge debug messages | Limited to 256 bytes max |
| Unknown packet IDs | Discard 1 byte, rescan for header |
| Serial disconnect | Auto-reconnect with 2s cooldown |
| Infinite parse loop | Limited to 100 iterations |
| ESP32 boot garbage | DTR disabled + buffer flush on connect |
| Partial packets | Buffer persists until complete |
| Unpack failures | Caught, logged, continues |

---

## Files Changed

| File | Change |
|------|--------|
| `blitz/blitz/blitz_node.py` | **NEW** - Unified handler |
| `blitz/blitz/mock_esp.py` | **NEW** - Virtual ESP simulator |
| `blitz/launch/blitz.launch.py` | **MODIFIED** - Uses blitz_node.py |
| `blitz/CMakeLists.txt` | **MODIFIED** - Installs blitz_node.py |

---

## Required OS-Level Fixes (RPi Only)

```bash
# Disable ModemManager (conflicts with serial ports)
sudo systemctl stop ModemManager
sudo systemctl disable ModemManager

# Verify user is in dialout group
sudo usermod -a -G dialout $USER
# Then logout/login
```

---

## Testing

### With Mock ESP (No Hardware)
```bash
# Terminal 1: Start mock ESP
python3 blitz/blitz/mock_esp.py

# Terminal 2: Launch blitz
ros2 launch blitz blitz.launch.py port:=/tmp/ttyVESP0

# Terminal 3: Verify topics
ros2 topic echo /encoder_raw
```

### With Real ESP
```bash
# Check port exists
ls /dev/ttyUSB*

# Launch
ros2 launch blitz blitz.launch.py port:=/dev/ttyUSB0
```

---

## Conclusion

The original dual-process architecture was fundamentally flawed for Linux serial communication. The unified `blitz_node.py` with buffered parsing solves all identified issues and is robust against hardware-level problems common on Raspberry Pi.

**Status: ✅ Fixed**
