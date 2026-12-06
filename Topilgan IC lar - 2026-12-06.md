# Topilgan IC lar — 2026-12-06

Eski platalardan topilgan detallar. Ishlash holati tekshirilmagan. Datasheet parametrlari montajdan oldin tasdiqlansin.

## Doimiy xotira

| Model | Turi | Hajmi | Ta'minot |
|---|---|---|---|
| MX25L3233F M2I-08G | SPI NOR Flash | 4 MiB | 3.3 V |
| F25L004A (ESMT) | SPI NOR Flash | 512 KiB | 3.3 V |
| W25Q64BVAIG | SPI NOR Flash | 8 MiB | 3.3 V |
| W25Q80BVAIG | SPI NOR Flash | 1 MiB | 3.3 V |
| MX25L4006AP-12G | SPI NOR Flash | 512 KiB | 3.3 V |
| W25X16AVSIG | SPI NOR Flash | 2 MiB | 3.3 V |
| W25X40CL (suffix NIG ehtimoliy) | SPI NOR Flash | 512 KiB | 3.3 V |
| ST M24512-R (24512RP) | I2C EEPROM | 64 KiB | 1.8–5.5 V |

Jami har modeldan bittadan: 16.5625 MiB. SPI Flash 16.5 MiB, EEPROM 64 KiB.
SPI Flash uchun 5 V signallarni moslashtirish kerak. JEDEC ID (0x9F) bilan tekshirish. Z80 startup loader, storage controller, font va dasturlar uchun.

## RAM va protsessor

| Model | Tavsif |
|---|---|
| MIRA P3V28S40ETP | SDR SDRAM, ehtimol 128 Mbit (16 MiB), 16-bit bus, 3.3 V; refresh/controller kerak |
| Philips P80C32IBAA | 8052 oilasi, 8-bit MCU, 256 B ichki RAM, tashqi dastur xotirasi, UART, 3 timer, PLCC-44 |

## Logic

| Model | Tavsif | Miqdor |
|---|---|---|
| Philips 74HC373D | 8-bit transparent latch, tri-state, SOIC-20 | kamida 2 |

## Analog, quvvat va interfeys

| Model | Tavsif |
|---|---|
| 9926A | Ehtimol AO9926A, dual N-channel MOSFET; ishlab chiqaruvchi tasdiqlanmagan |
| SGM 2521 | Ehtimol SGM2521 power switch; markirovka va vazifa tasdiqlansin |
| W83323G | Winbond, ehtimol quvvat boshqaruvi; aniq vazifasi tasdiqlanmagan |
| BL3085 | RS-485 transceiver; aniq ta'minot va pinout tekshirilsin |
| F4558 | Dual op-amp, audio filtr va preamplifier |
| MP2374DS | Buck DC-DC converter; yonida SS24 Schottky diod va induktor |

## Tekshirish

- Ortiqcha qalay va pinlar orasidagi shortlarni tozalash.
- Pin 1 belgisini datasheet bilan solishtirish.
- Xira markirovkali IC larni qayta identifikatsiya qilish.
- Miqdorlar va ishlash holatini testdan keyin yangilash.

Rasmlar ushbu qaydga biriktirilmagan.
