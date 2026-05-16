The platform uses and encourages Distributed Display Protocol (DDP) via UDP for
streaming. Once a streaming tunnel is established, DDP ought to be used to
transmit stuff--while not strictly enforced for the tunnels themselves,
the persistent media _only_ uses DDP.

The implementation is inspired strongly by the
[DDP reference published by 3waylabs](http://www.3waylabs.com/ddp/). However,
much of the protocol is not implemented by the display manager (though that
may change in the future as more features are requested).

DDP was chosen for its efficiency, simplicity, and extensibility. Here is an
overview of the parts of the specification that the platform currently supports.

| Byte Range | Description                                                                                                                      |
|-----------:|:---------------------------------------------------------------------------------------------------------------------------------|
|          0 | This is mostly metadata. We use the Push flag (0x01) on the last packet in a payload, yielding 0x41 but without Push we use 0x40 |
|          1 | Part of this is the sequence number, which is ignored here unless we have a fragmented payload. In general, use `0x00`.          |
|          2 | Data type. We use this, see "data type" below.                                                                                   |
|          3 | This is ignored and references the output device. Use `0x01` (default).                                                          |
|        4-7 | Data offset in bytes, MSB first--this is used, and is helpful for issuing PATCH directives.                                      |
|        8-9 | Data length in bytes, MSB first--this is used for sure, but anything that extends past the display is truncated.                 |

Byte 2 (0-indexed) is particularly important here. The DDP documentation notes
that it ought to be set to `0` if not used or undefined, in which case this
emulator assumes grayscale, 8 bits per pixel. The flags for this byte are
`C R TTT SSS`:

| Flag | Description                                                                                                                                                     |
|:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| C    | 0 for standard types, and 1 otherwise (ignored, but in general use `0b0`).                                                                                      |
| R    | This is reserved by the protocol, so it's always `0b0`.                                                                                                         |
| TTT  | This is the data type: `0b000` (undefined), `0b001` (RGB), `0b010` (HSL), `0b011` (RGBW), or `0b100` (grayscale).                                               |
| SSS  | Size in bits per channel: `0b000` (undefined), `0b001` (1 bit), `0b010` (4 bits), `0b011` (8 bits), `0b100` (16 bits), `0b101` (24 bits), or `0b110` (32 bits). |

Important: If the `SSS` flag is set to `0b001` or `0b010` (1 or 4 bits, respectively), then that
entire byte will be padded for the whole channel! This seems to be standard operating procedure
for similar displays in the field to save on microcontroller cycles, at the cost of cheap bandwidth.

After the header, an arbitrary amount of data is specified as the image data itself, which optimally
would come in the form of that which was promised in the header.

**Editor's Note**

For the most part, this page is included as a courtesy, but the user will rarely use it unless
developing a microcontroller driver. It's best to reference the actual [DDP documentation](http://www.3waylabs.com/ddp/),
or (for testing) the documentation included in the
[README of our Esoteric Display Emulator](https://raw.githubusercontent.com/Cambridge-Hackspace/esoteric-display-emu/refs/heads/main/README.md).