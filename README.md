# xmip-core-transport-serial

Serial transport: bytes on a serial port — a COM port, `/dev/ttyUSB0`, an RS-485 adapter — one frame one Stream. A Receive Location reads the next frame off the line, and a Send Location writes each Message as one frame. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

## Frames

A Location's address is the port, `serial://COM3` or `serial:///dev/ttyUSB0`, and an arrival's origin names it with its speed, `serial://COM3?baud=9600`. A frame ends at a delimiter, a carriage return and a line feed unless `delimiter` names another, or is of the fixed `length`; a Location naming both is refused. A protocol riding on the line frames it in its own terms (`Framing`): the length the frame says of itself (`Framing::Measured`), as M-Bus and HART (the Highway Addressable Remote Transducer protocol) frame theirs, or the ends and escapes of SLIP, the Serial Line Internet Protocol (`Framing::Slip`, RFC 1055), by which IMST's wireless M-Bus receiver sticks frame each message. `Framing::frame` is public, so a far end answering as a device frames what it writes with it too, and `SerialTransport::port` names the port for a protocol's own origin, as IO-Link's does.

A send gathers the Message and writes it as one frame in the line's framing. A body holding the delimiter goes as it is, so the device reads it as more than one frame (open problem 314); a line of fixed length refuses a body of another length.

## The port

The code opens the device, behind the default feature: on Windows through the system's own calls, for overlapped input and output (`src/system.rs`, the crate's one file of unsafe code), and on Unix through `serialport`. A system with neither builds the framing alone, which needs no device.

A line opens its port at its first use and keeps it open, shared by every clone of it, so a device's answer that comes between a write and the read after it waits in the port's buffer. A port that fails is closed, and the next use opens it again. Each read waits the wait it is handed — a protocol's own as a `Line`, a Receive Location's `timeout` — and each write the `timeout`. A read the wait runs out on with nothing is nothing arrived: `None` to a line, an empty receive to a Receive Location. A frame begun and cut off by the wait is an error.

What the port is opened through is handed in (ADR-0068): `Opens` opens a `Port`, which takes each wait and each speed set on it and gives the `Watch` a receive waits on. `SystemPorts`, the operating system's, is the default; the loopback line is a port of the same kind, and a test hands in a fake one (`SerialTransport::opened_by`): a device on a bench (`bench::Bench`), under the `test-support` feature for another crate's tests.

## One port per device on a node

The operating system opens a serial port for one handle at a time, so on a node a device has one port, shared by every Location naming its path: several M-Bus meters on one bus, or a Send and a Receive Location on one port (ADR-0064, amendment 2026-11-15). The runtime hands each transport it builds what the node's Locations share (`transport::Sharing`, through `Configured::shared_by`), and the line takes its device's port from it. A line built outside a node keeps one of its own.

Each exchange holds the port from its transmit through its receive (`SerialTransport::exchanging`, an `Exchange`), so one Location's answer never reaches another. A protocol on the line exchanges through `Line::exchange`, and one whose exchange is several frames each way, an IO-Link Indexed Service Data Unit, holds the port across them all. A port that fails is closed for every Location on the device, and the next exchange of any of them opens it again; Locations on two devices never wait on each other. Each exchange runs at its own Location's speed (`Port::speed`).

A receive holds the port only while a frame arrives (the owner, 2026-11-15). It waits on the port's `Watch` holding nothing, and takes the port once bytes are there until the frame is whole or cut, so a Send Location on the port waits at most for a frame in flight. The watch is the platform's own wait for a readable port, never a read and never a sleep: `poll` on Unix, on a copy of `serialport`'s descriptor; on Windows `WaitCommEvent` for `EV_RXCHAR`, overlapped, on a port the crate opens itself as `serialport` would, eight data bits, no parity, one stop bit and no flow control. Each read, write and wait there is waited for by the estate's one overlapped wait, `net::system::overlapped::waited`, which the port's close stops. One receive waits on a port's watch at a time, and a port closed while a receive waits on it ends that wait first.

## The far end

The bench drives all of the above with no device. On Unix a real descriptor drives it too: `terminal::Terminal`, under `test-support`, a pseudo-terminal whose line's end a line opens by its path, as it opens a device's port, and whose device's end is read and written as a device's (`src/shared_port/pseudo_terminal.rs`). It is the far end a node in a process of its own writes to (the owner, 2026-11-25: *just do your best for now*): the root's service test proves serial, M-Bus, HART and IO-Link Send Locations through a node so on Linux, and a wireless M-Bus one through a receiver stick its own crate stands on the pair, answering in SLIP frames. Windows has no pseudo-terminal, and the test says SKIPPED there.

## Acknowledgement

Acceptance is at-most-once here. A frame read off the line is gone from the
device's buffer, and a raw serial line has no reply to hold back until the
receive cycle ends, so nobody is told how it ended. Each frame arrives whole. A
protocol on the line that answers, such as M-Bus or HART, answers in its own
terms.

## Security

- **The wire.** The host's, both ways: a line wired to the port, protected by the device's permissions on the host and by who reaches the cable.
- **What it presents.** Nothing: the crate declares no frame (`Configured::FRAMES`), and a serial Location naming a `secret` is refused as its node starts.
- **Not spoken yet.** Nothing: no serial standard defines a protection of its own (open problem 278).

## The declaration

`src/declaration.rs` declares the settings below and the scheme `serial`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). The declaration is the same on every operating system, one with no serial port included, and `test-support`, being code, turns the default feature on. It also holds `TIMEOUT`, the wait `timeout` defaults to, which M-Bus's declaration reuses, and `MAX_FRAME`, the most a delimited or fixed-length frame may be, one mebibyte; the code reads both from there.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `baud` | both | required | the line's speed, in bits per second |
| `delimiter` | both | optional | the bytes each frame ends with |
| `length` | both | optional | one fixed length for every frame |
| `timeout` | both | 5 seconds | the wait on the port for a read or a write |

## Not built yet

- Parity, data bits and stop bits are no setting: every port opens at eight data bits, no parity and one stop bit, where a HART modem speaks odd parity and an M-Bus level converter even (open problem 197).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
