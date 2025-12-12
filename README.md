# BT Full Duplex Communication 🔵📡

A simple Arduino project demonstrating **full-duplex Bluetooth communication** between two devices. Full-duplex means both devices can send and receive data at the same time!

## 📖 What is This?

This project shows how to make two Arduino boards communicate wirelessly using Bluetooth modules (like HC-05 or HC-06). It includes two practical examples:

1. **Duplex Chat Room** - Two Arduinos that can send and receive text messages to each other
2. **Joystick Activity** - A sender Arduino with a button that controls an LED on a receiver Arduino

## 📁 Project Structure

```
BT-Full-Duplex-Communication/
├── duplex_chat_room/
│   ├── duplex_chat_room.ino    # Master device (sends "hello slave" and receives replies)
│   └── receiver.ino             # Slave device (receives messages and sends acknowledgments)
└── Joystick_activity_master_slave/
    ├── Joystick_sender.ino      # Master with button (sends '1' when button pressed)
    └── Joystick_receiver.ino    # Slave with LED (lights up when receiving '1')
```

## 🔧 Hardware Requirements

For each Arduino setup, you'll need:
- 1x Arduino board (Uno, Nano, Mega, etc.)
- 1x Bluetooth module (HC-05 or HC-06)
- Jumper wires
- For Joystick example:
  - 1x Push button (for sender)
  - 1x LED (for receiver)
  - 1x 220Ω resistor (for LED)

## 🔌 Wiring

### Bluetooth Module Connection
Connect the Bluetooth module to both Arduinos:
- **VCC** → 5V
- **GND** → GND
- **RX** → Pin 11 (TX on Arduino)
- **TX** → Pin 10 (RX on Arduino)

### Joystick Activity (Additional)
- **Sender**: Button → Pin 9 (with INPUT_PULLUP)
- **Receiver**: LED (with resistor) → Pin 13

## 🚀 How to Use

### Example 1: Duplex Chat Room

1. Upload `duplex_chat_room.ino` to the **Master Arduino**
2. Upload `receiver.ino` to the **Slave Arduino**
3. Pair the Bluetooth modules (usually one needs to be set as master, one as slave)
4. Power both Arduinos
5. Open Serial Monitor on both (9600 baud rate)
6. Watch them exchange messages automatically!
7. You can also type messages in the Serial Monitor to send them via Bluetooth

**What happens:**
- Master sends "hello slave" on startup
- Slave receives it and replies with acknowledgment
- Both can send/receive messages through Serial Monitor

### Example 2: Joystick Activity

1. Upload `Joystick_sender.ino` to the **Master Arduino**
2. Upload `Joystick_receiver.ino` to the **Slave Arduino**
3. Pair the Bluetooth modules
4. Power both Arduinos
5. Press the button on the sender
6. Watch the LED light up on the receiver!

**What happens:**
- When you press the button on the sender, it sends '1' via Bluetooth
- The receiver gets '1' and lights up its LED for 0.5 seconds

## 💡 Key Concepts

### Full-Duplex Communication
Unlike simplex (one-way) communication, full-duplex allows:
- **Sending** data from Master to Slave
- **Receiving** data from Slave to Master
- **Simultaneous** operation - both can happen at the same time!

### SoftwareSerial
The project uses `SoftwareSerial` library to create a serial connection on pins 10 and 11, allowing:
- Standard Serial (pins 0, 1) for debugging via USB
- Software Serial (pins 10, 11) for Bluetooth communication

## ⚙️ Configuration

All sketches use:
- **Baud Rate**: 9600
- **RX Pin**: 10
- **TX Pin**: 11

Make sure your Bluetooth modules are paired and configured to the same baud rate!

## 🔍 Troubleshooting

**Problem**: No communication between devices
- Check Bluetooth pairing (modules should be paired before running)
- Verify wiring connections (RX-TX crossover)
- Ensure both modules use the same baud rate (9600)

**Problem**: Message not received
- Check Serial Monitor is set to 9600 baud
- Ensure both Arduinos are powered
- Verify Bluetooth modules are within range (~10 meters)

**Problem**: LED not lighting up (Joystick example)
- Check button wiring and pull-up configuration
- Verify LED polarity (long leg to resistor, short leg to GND)
- Test with Serial Monitor to see if data is being sent

## 📚 Learn More

This project demonstrates:
- Bluetooth serial communication
- Master-Slave architecture
- Bidirectional data exchange
- Digital input/output control

Perfect for beginners learning wireless communication with Arduino! 🎓

## 📝 License

Open source - feel free to use and modify for your projects!

---

**Happy Building! 🔧✨**
