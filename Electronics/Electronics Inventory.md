---
name: Electronics Inventory
status: active
pinned: false
deleted: false
tags:
  - electronics
  - inventory
  - components
---

# Mavjud elektron komponentlar

2026-12-01. Miqdori ko‘rsatilmagan komponentlar sanalmagan. Ishlash holati alohida test qilinmagan bo‘lsa noma’lum.

## Yangi topilgan komponentlar

| Model | Miqdor (kamida) | Vazifasi | Izoh |
|---|---:|---|---|
| LM324 (ST 324) | 1 | 4 kanalli op-amp | Model taxminiy |
| LM358 (ST 358) | 1 | 2 kanalli op-amp | Model taxminiy |
| GD75232 | 1 | RS-232 transceiver | ±12 V va 5 V nominal |
| ST75185C | 1 | RS-232 transceiver | Datasheet tekshirilsin |
| GS75232TSSF | 1 | RS-232 transceiver | Identifikatsiya taxminiy |
| 74LVC14AD | 1 | 6 Schmitt trigger inverter | 3.3 V nominal, 5 V tolerant input |
| SST49LF004B-33-4C-NHE | 1 | 512 KB Flash | LPC/FWH turkumidagi interfeys; 3.3 V; PLCC-32 |
| ALC655 | 1 | AC’97 audio codec | 48 pin, AC-Link |
| RT9218 | 1 | Power regulator controller | Datasheet tekshirilsin |
| ICS954119DFLF | 1 | PLL clock generator | Chastota jadvali tekshirilsin |
| MC14094BCP | 2 | 8-bit shift register, latch | DIP-16; OE active HIGH |
| TD62083AP | 1 | Darlington array | Markirovka xira, taxminiy |
| S9012 | 1 | PNP transistor | Pinout tekshirilsin |
| SM5011BS | 1+ | 7-segment display | Common anode/cathode tekshirilsin |

## Avvaldan mavjud komponentlar

| Model | Vazifasi |
|---|---|
| Z80 | 8-bit CPU |
| 32 KB SRAM × 2 | Parallel RAM |
| 74HC245 | Bidirectional bus transceiver |
| 74HC244N | Buffer |
| 74HC139N | Decoder |
| 74HC00 | NAND |
| 74HC164N | Shift register |
| 74HC165 | Parallel-in serial-out register |
| 74HC299AP | Universal shift register |
| 74HC174N | D flip-flop register |
| 74HC595 | Shift register + latch |
| 74HC373 | Octal latch |
| HEF4051BP | Analog multiplexer |
| 74LS74AP | D flip-flop |
| КР531ИР24 | Register; aniq variant tekshirilsin |
| К155РЕ3 | PROM |
| ULN2803 / ULN2003 | Darlington driver |
| SN76489AN | Programmable sound generator |
| MOS 6522 | VIA |
| 24C256 | 32 KB I²C EEPROM |

## MCU

ATmega8-16PU, ATmega32A, LGT8F328, STM32F401CCU6, STM32F407VGT6, CH32X035F8U6, RP2040.

## Tranzistorlar

2N7000, 2N3904, 2N3906, S9012, S9013, S9014, S9015, S9018, S8050, S8550, C1815, A1015, 2N5401, 2N5551, A42, A92, IRFZ44N.

## Tayyor modullar

- 7-segment displey platasi: 2 × MC14094BCP, ehtimol TD62083AP, S9012, SM5011BS. J1 pinout va multiplexing tekshirilmagan.
- LCD1604.
- CH340 serial interfeys.

## Tekshirish

- [ ] Detallarni sanash va korpuslarini qayd etish
- [ ] Yangi topilgan IC larni datasheet bilan solishtirish
- [ ] Ishlash holatini tester yordamida tekshirish
- [ ] Displey platasi J1 pinoutini aniqlash

Yangi detal topilganda shu jadvalga qo‘shiladi. Taxminiy model yoki parametr tasdiqlanmaguncha sxemada ishlatishdan oldin tekshirilsin.
