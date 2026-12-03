---
name: ATmega8-16PU
tags:
  - AVR
  - ATmega8
  - mikrokontroller
---

# ATmega8-16PU

**ATmega8-16PU** — dastur, xotira va periferiyalarni birlashtirgan 8-bitli AVR mikrokontroller. LED, sensor, displey, taymer va signal generatorlarini boshqarishda ishlatiladi.

## Asosiy xususiyatlar

| Parametr | Qiymat |
|---|---|
| Yadro | AVR RISC, 32 ta 8-bit registr |
| Flash — dastur | 8 KB |
| SRAM — vaqtinchalik ma’lumot | 1 KB |
| EEPROM — quvvat o‘chganda saqlanadi | 512 bayt |
| Maksimal takt | 16 MHz |
| Ishchi ta’minot | 4.5–5.5 V |
| Korpus | PDIP-28 |
| Harorat | −40…+85 °C |
| GPIO | 23 tagacha; clock va RESET sozlamalariga bog‘liq |
| ADC | 6 kanal, 10-bit |
| Taymerlar | Timer0/2: 8-bit; Timer1: 16-bit |
| PWM | 3 kanal: OC1A, OC1B, OC2 |
| Aloqa | USART, SPI, TWI (I²C) |

**16** — maksimal MHz; **P** — PDIP; **U** — qo‘rg‘oshinsiz korpus belgisi. ATmega8L uchun berilgan 2.7 V chegarani ushbu modelga qo‘llamang.

Manba: [Microchip qisqa datasheet, Features va Ordering Information](https://ww1.microchip.com/downloads/en/devicedoc/atmel-2486-8-bit-avr-microcontroller-atmega8_l_summary.pdf).

## Pinout

Yuqoridan ko‘rinish; o‘yiq tepada. Raqamlash chap yuqoridagi 1-pindan boshlanadi.

```ic{PDIP-28} ATmega8-16PU
1: PC6 / RESET
2: PD0 / RXD
3: PD1 / TXD
4: PD2 / INT0
5: PD3 / INT1
6: PD4 / XCK / T0
7: VCC
8: GND
9: PB6 / XTAL1 / TOSC1
10: PB7 / XTAL2 / TOSC2
11: PD5 / T1
12: PD6 / AIN0
13: PD7 / AIN1
14: PB0 / ICP1
15: PB1 / OC1A
16: PB2 / SS / OC1B
17: PB3 / MOSI / OC2
18: PB4 / MISO
19: PB5 / SCK
20: AVCC
21: AREF
22: GND
23: PC0 / ADC0
24: PC1 / ADC1
25: PC2 / ADC2
26: PC3 / ADC3
27: PC4 / ADC4 / SDA
28: PC5 / ADC5 / SCL
```

## Minimal ulash va dasturlash

- **7/VCC va 20/AVCC → +5 V; 8/22 → GND.** ADC ishlatilmasa ham AVCC ulanadi.
- Amaliy tavsiya: har bir ta’minot pini yoniga 100 nF kondensator; RESET uchun +5 V ga 10 kΩ pull-up.
- AREFni tanlangan ADC tayanch rejimiga muvofiq ulang; +5 V ga ko‘r-ko‘rona bog‘lamang.
- ISP: MOSI=17, MISO=18, SCK=19, RESET=1; dasturlagich bilan GND umumiy bo‘lsin.

Zavod sozlamasi **ichki 1 MHz RC**. 16 MHz avtomatik yoqilmaydi: tashqi rezonator/kvars va mos fuse sozlamalari kerak. `F_CPU` faqat dasturga chastotani bildiradi.

> [!WARNING]
> RESETni o‘chiruvchi fuse oddiy ISPni to‘sadi. 40 mA/pin va 200 mA VCC/GND — mutlaq chegaralar, ishchi maqsad emas. LEDga rezistor, motor/relega alohida drayver qo‘llang.

Pinlar, clock, AVCC va elektr chegaralari: [Microchip to‘liq datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-2486-8-bit-AVR-microcontroller-ATmega8_L_datasheet.pdf), 2, 6, 25–30, 230 va 241–242-betlar.

## Davomi

- [[Microcontroller/AVR — Timer va Prescaler|AVR — Timer va Prescaler]]
- [[Microcontroller/ATmega8-16PU orqali function generator|ATmega8-16PU orqali function generator]]
