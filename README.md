This is the Python-based CLI for PN532 and PN532Killer working on HSU (Hight Speed UART) mode. If you're using the PN532 development board, remember to switch the mode to HSU. 

![PN532Killer CLI](assets/pn532killer-cli.jpg) 
## Hardware
- PN532 with USB Serial Chip on HSU Mode
- [All-in-one PN532](https://shop.mtoolstec.com/product/mtools-all-in-one-pn532)  
- [PN532Killer](https://pn532killer.com) 

## Requirements
Install Python 3.9+ then run the following command:
```bash
cd script
pip install -r requirements.txt
```

## Usage
Run the main script with the following command:
```bash
cd script
python pn532_cli_main.py
```

Run with debug mode enabled, every raw data will be printed out:
```bash
# Python script in Terminal
python pn532_cli_main.py --debug
# Windows executable in Terminal
pn532_cli_main.exe --debug 
# Linux or MacOS executable in Terminal
./pn532_cli_main --debug
```

## Features
### PN532
- [x] Read and write Mifare Classic Mini, 1K, 4K
- [x] Read and write MiFare Ultralight
- [x] Magic commands for Gen1a, Gen3, Gen4 UMC
- [x] Send ISO14443A raw commands
- [x] NTAG Emulate

### PN532Killer
- [x] Tag Reader (MF1, Icode, EM4100)
- [x] Tag Emulator
- [x] MFkey32v2
- [x] MFkey64
- [x] Staticnested attack

## Protocols
### PN532
- [ISO14443A](https://www.nxp.com/docs/en/user-guide/141520.pdf)
- [ISO14443B](https://www.nxp.com/docs/en/user-guide/141520.pdf)
- [FeliCa](https://www.nxp.com/docs/en/user-guide/141520.pdf)
### PN532Killer
- [ISO14443A](https://pn532killer.com)
- [ISO14443B](https://pn532killer.com)
- [ISO15693](https://pn532killer.com)
- [EM4100](https://pn532killer.com)

## Local Modifications (this fork)

This fork adds tooling for cloning and emulating ISO 15693 tags — in particular LEGO
tags (LEGO Dimensions / SMART Brick), which the stock firmware does not emulate with the
correct block count out of the box.

### Background: block count comes from the UID

On firmware `V1.0-20260314` the ISO 15693 emulator derives the number of blocks it
reports (in the *Get System Information* response) from the **UID pattern**, not from any
stored configuration. Unrecognized UIDs fall back to a default of 28 blocks. The original
LEGO tag is an STMicroelectronics chip (UID byte `[6] = 0x16`) with 66 blocks, which is
not in the firmware's lookup table, so it is emulated as only 28 blocks.

The workaround is to clone the tag onto a UID the firmware recognizes as a larger chip,
e.g. an NXP ICODE SLIX2 pattern (`E004010904A05FB3`, byte `[6] = 0x04`) which is reported
as 79 blocks — enough to cover all 66 blocks of LEGO data (zero-padded to 80).

### New CLI command: `hf 15 eSetupLego`

Sets up a complete ISO 15693 emulation from a dump file, overriding the UID:

```bash
hw connect
hf 15 eSetupLego --json <dump>.json --uid E004010904A05FB3 --slot 1
```

It uploads the block data, sets the UID (which drives the firmware's block count), and
switches the device into emulator mode. It intentionally does **not** write the ISO 15693
system-info page (index `0xFF00`) or the RESV/EAS/AFI/DSFID metadata (index `0xFC00`): on
firmware `V1.0-20260314` writing index `0xFF00` lands in block 0 and corrupts the tag header,
causing readers to reject the tag. The dump JSON should be zero-padded to the block count
implied by the chosen UID (80 blocks for the SLIX2 pattern above).

Equivalent manual sequence using existing commands:

```bash
hf 15 eSetDump --json <dump>.json --slot 1
hf 15 eSetUid  -u E004010904A05FB3 --slot 1
hw mode e -t 3 -s 1
```

### Standalone helper scripts (in `script/`)

- `clone_tag.py` — reads a binary/hex dump file and writes it block-by-block to a blank
  ISO 15693 tag (device in reader mode).
- `generate_write_commands.py` — generates `hf 15 wrbl` commands from a binary dump for
  pasting into the CLI.

### Supporting emulator helpers (in `pn532_cmd.py`)

`hf_15_eset_dump_with_sysinfo`, `hf_15_eset_sysinfo_page`, `hf_15_read_system_pages` and
`hf_15_debug_readback` were added while investigating the block-count behaviour. They
write/read the `0xFF00`/`0xFC00`/etc. config pages and are kept for reference and for use
if a future firmware makes those pages authoritative for the Get-System-Information
response. See `/data/jauch/LEGO-SmartBrick/PN532_Emulation.md` for the full investigation.

## Credits
[libnfc](https://github.com/nfc-tools/libnfc)  
[Proxmark3](https://github.com/RfidResearchGroup/proxmark3)   
[Chameleon Ultra](https://github.com/RfidResearchGroup/ChameleonUltra)   

## License

The MIT License (MIT)
Copyright (c) 2016 Manuel Fernando Galindo

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
