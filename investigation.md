# Free 2 (KOPC) Bluetooth HID Investigation

## Overview

Investigation into compatibility between the KOPC Free 2 Bluetooth
page-turner and Kindle Paperwhite 5 (11th generation), using Kindle HID
Passthrough.

The Free 2 works as a Bluetooth HID keyboard on macOS, but its input
reports have been intermittent when connected to the Kindle using
Bluetooth Classic.

This document records confirmed observations, diagnostic findings and
unresolved questions. It does not claim to identify the root cause.

## Hardware and environment

  Component                    Details
  ---------------------------- --------------------------------
  Kindle                       Paperwhite 5 / 11th generation
  Kindle firmware              5.19.2
  Bluetooth device             KOPC Free 2
  Bluetooth name               Free 2
  Classic Bluetooth address    `8F:58:2E:A8:A3:D6`
  BLE address                  `AA:58:2E:8B:F8:E0`
  Free 2 firmware              0.1.11
  USB VID                      `0x04E8`
  USB PID                      `0x7021`
  Bluetooth protocol           Classic HID
  Bumble version               0.0.226
  Kindle Bluetooth transport   MediaTek `/dev/stpbt`

The Free 2 is configured as a Classic HID device in `devices.conf`.

A known-working E3-P BLE page-turner is also configured and can be used
as a control device.

## Confirmed findings

### 1. Free 2 can successfully deliver HID reports

During a successful connection on 30 November 2026, the following was
observed:

-   Classic Bluetooth connection established.
-   HID control channel registered on CID `0x0041`.
-   HID interrupt channel registered on CID `0x0042`.
-   Incoming ACL packets were received on the interrupt channel.
-   Raw HID reports were decoded.
-   Reports were successfully forwarded to UHID.

Example diagnostic output:

``` text
ACL RAW handle=0x032 bytes=0232200e000a004200a1010000000000000000
ACL RX handle=0x032 cid=0x0042 ... route=yes
RAW interrupt (10 bytes): a1010000000000000000
DEBUG [ble_hid] Report: 010000000000000000
DEBUG uhid_handler: Sent input: 010000000000000000
```

A subsequent button press produced:

``` text
RAW interrupt (10 bytes): a1010000520000000000
Report: 010000520000000000
Sent input: 010000520000000000
```

This establishes that the Free 2 is capable of delivering usable input
reports through the existing Classic HID implementation.

### 2. Later connections frequently received no interrupt reports

Several later sessions successfully established the Classic HID
connection and registered the interrupt route.

Typical connection details:

``` text
Incoming L2CAP handle=0x032 psm=0x0011 local_cid=0x0041 remote_cid=65
Incoming L2CAP handle=0x032 psm=0x0013 local_cid=0x0042 remote_cid=66
Registered interrupt route handle=0x032 cid=0x0042
Peer opened the HID channels
receiving HID reports
```

However, subsequent logs frequently showed ACL traffic on:

-   Signalling CID `0x0001`
-   HID control CID `0x0041`

There were no corresponding ACL packets on the HID interrupt CID
`0x0042` during those sessions.

This indicates that successful channel registration does not guarantee
that HID input reports are arriving.

### 3. Raw STPBT logging occurs before Bumble parsing

The diagnostic instrumentation in `transport.py` logs incoming bytes
immediately before forwarding them to Bumble:

``` python
log.warning(f"STPBT RX: {len(data)} bytes: {data.hex()}")
self._protocol.data_received(data)
```

This is important because it distinguishes problems occurring before
Bumble receives data from problems occurring inside Bumble's HCI packet
parser.

During one capture, the raw receive log contained HCI event packets,
including LE advertising reports, but no apparent ACL traffic.

The capture did not establish whether the Free 2 was still connected at
that exact time, so it cannot independently prove that the device failed
to transmit.

### 4. Kindle uses the MediaTek file transport

The Kindle identifies as:

``` text
MtkChip
uart_hci=False
```

The Bluetooth transport uses `/dev/stpbt`, rather than the UART
transport used by some other Kindle hardware.

Consequently, the existing UART-specific resynchronisation parser is not
installed on this device.

## Bumble parser investigation

The project uses Bumble 0.0.226.

Inspection of `StreamPacketSource.data_received()` showed:

``` python
def data_received(self, data: bytes) -> None:
    try:
        self.parser.feed_data(data)
    except core.InvalidPacketError:
        logger.warning("invalid packet, ignoring data")
```

The underlying packet parser can lose synchronisation if it encounters
an invalid packet type or an incorrect packet length.

In particular, an invalid packet can cause the remaining data in that
read to be discarded.

This is a potential robustness issue worth investigating separately.

**However, there is currently no evidence that this behaviour caused the
Free 2 problem.** The raw STPBT diagnostics showed no ACL packets
reaching Bumble during the particular capture in question.

No parser fix should be presented as the solution without further
evidence.

## Current conclusions

The following points are established:

-   The Free 2 is capable of connecting to the Kindle using Bluetooth
    Classic HID.
-   Its HID interrupt reports have successfully reached UHID.
-   The interrupt channel is CID `0x0042` in successful sessions.
-   Later sessions have frequently registered the channel without
    receiving interrupt reports.
-   The raw transport diagnostics operate before Bumble's packet parser.
-   The Kindle uses the MediaTek STPBT transport, not the UART HCI
    transport.

The root cause remains unknown.

## Development status

The diagnostic work is retained on the `free2-raw-diagnostics` branch.

The original Kindle executable has been restored after testing. No
unverified parser, Bluetooth or UHID changes are being treated as a
confirmed fix.
