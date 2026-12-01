---
name: IC Purchase Catalog
status: active
pinned: false
deleted: false
tags:
- electronics
- z80
- hardware
---

# Kerakli mikrosxemalar

Manba: Price - 24112026.xlsx, Лист1, 24.11.2026. Narxlar so‘m deb qabul qilindi. Zaxira va originallik tasdiqlanmagan. Bu xarid ro‘yxati, mavjud detallar inventari emas.

## Logic IC

| Model | Narx | Excel qatori | Vazifasi |
|---|---:|---:|---|
| 74HC138N | 5000 | 575 | Address decoder |
| 74HCT138N | 3000 | 713 | TTL decoder |
| 74HC139N | 5000 | 577 | Dual decoder |
| 74HC161N/China/ | 3000 | 594 | Synchronous counter |
| 74HC163N | 5000 | 596 | Synchronous counter |
| 74HC191E | 3000 | 610 | Up/down counter |
| 74HC393N | 5000 | 658 | Dual counter |
| 74HC4040N/China/ | 4000 | 661 | Clock divider |
| 74HC283N | 3000 | 637 | 4-bit adder |
| 74HC157N/China/ | 4000 | 592 | Multiplexer |
| 74HC151N | 5000 | 588 | 8:1 multiplexer |
| 74HC259N | 5000 | 631 | Addressable latch |
| 74HC573AN/N | 4300 | 689 | 8-bit latch |
| 74HC574N | 5000 | 696 | 8-bit register |
| 74HC273P | 5000 | 635 | Register with reset |
| 74HC373AN | 5000 | 645 | Latch |
| 74HC245E/N | 6000 | 622 | Bus transceiver |
| 74HC244N | 8000 | 617 | Bus buffer |
| 74HCT244N | 3000 | 718 | TTL buffer |
| 74HCT245AN/N | 6000 | 721 | TTL transceiver |
| 74HC123E | 5000 | 564 | Monostable |
| 74HCT14N | 4000 | 715 | Schmitt trigger |
| 74HC148N/China/ | 3000 | 581 | Priority encoder |
| 74HC165AN | 4000 | 603 | Parallel to serial |
| 74HC595N | 4500 | 699 | Serial to parallel |

## VGA va tezkor logic

| Model | Narx | Excel qatori |
|---|---:|---:|
| 74AC139N | 6000 | 506 |
| 74AC14N(P) | 5000 | 507 |
| 74AC161M smd | 5000 | 508 |
| 74AC245N | 9000 | 511 |
| 74AC299M smd | 6000 | 512 |
| 74AC373N | 5000 | 514 |
| 74AC573E | 5000 | 515 |
| AD7524JNZ | 60000 | 950 |

## Parallel xotira

| Model | Hajm | Narx | Excel qatori |
|---|---|---:|---:|
| 62256BLP-10 | 32 KB SRAM | 20000 | 490 |
| 62256CPC-70LL | 32 KB SRAM | 30000 | 491 |
| 6264ALSP-12 | 8 KB SRAM | 20000 | 492 |
| 6264CPCL-70LL | 8 KB SRAM | 23000 | 493 |
| 29F040B-90PF dip | 512 KB Flash | 35000 | 174 |
| 29F040B-70N6 smd | 512 KB Flash | 29000 | 173 |
| 29F040B-70JF plcc | 512 KB Flash | 0 | 172 |
| 27C020-70/WIN/ | 256 KB EPROM | 25000 | 128 |
| 27C020-70PC б/у | 256 KB EPROM, ishlatilgan | 5200 | 129 |
| 27C256-120DC | 32 KB EPROM | 43000 | 134 |
| 27C256-12F1 | 32 KB EPROM | 20000 | 135 |
| 27C512-10F1 | 64 KB EPROM | 45000 | 136 |
| 27C512-45Z dip | 64 KB EPROM | 22000 | 137 |
| 27C512R-70PU | 64 KB EPROM | 39000 | 138 |

29F040B-90PF BIOS uchun asosiy nomzod: 5 V, 90 ns, 512 KB, 16 ta 32 KB bank. Flash yozish uchun command sequence va erase kerak. 0 narx mavjudlikni bildirmaydi.

## Serial xotira

| Model | Hajm | Narx | Excel qatori |
|---|---|---:|---:|
| 24C256 dip | 32 KB I2C | 13000 | 80 |
| 24C256 smd | 32 KB I2C | 8000 | 81 |
| 24C256/China/ dip | 32 KB I2C | 8500 | 82 |
| 24C256/China/ smd | 32 KB I2C | 5000 | 83 |
| 25Q32JV/China/ smd | 4 MB SPI | 5000 | 119 |
| 25Q32JV smd | 4 MB SPI | 13000 | 120 |
| 25Q64JV smd | 8 MB SPI | 8000 | 123 |
| 25Q128JVSQ smd | 16 MB SPI | 11000 | 114 |

24C256 parallel EEPROM emas. SPI Flash uchun voltage level tekshirilsin.

## Peripheral va MCU

| Model | Narx | Excel qatori | Vazifasi |
|---|---:|---:|---|
| ATmega8515-16PU | 40000 | 1191 | External memory interface |
| ATmega644-20PU | 55000 | 1183 | MCU |
| CH340C smd SO16 | 10000 | 1386 | USB UART |
| MAX232CPE | 10000 | 2453 | RS232 |
| MAX7219ENG/China/ | 10000 | 2478 | LED driver |
| PCF8574N | 14500 | 2710 | I2C GPIO |
| MCP23017 modul | 35000 | 13167 | 16-bit GPIO |
| DS3231 + AT24C32 batareyali modul | 23000 | 13108 | RTC |

## Xarid ustuvorligi

- [ ] 29F040B-90PF — BIOS
- [ ] 74HC161N — VGA timing
- [ ] 74HC283N — ALU
- [ ] 74HC138N — address decoding
- [ ] 74HC148N — interrupt controller
- [ ] 74HC273P — GPIO
- [ ] 74AC245N — tezkor bus
- [ ] 24C256 DIP — I2C storage

Katalogda yuqoridagi model qidiruvida 28C64, 28C256, 28C512, 74HC688 va SST39 seriyasi topilmadi. Ularni alohida qidirish kerak.
