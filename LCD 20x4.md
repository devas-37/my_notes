---
name: LCD 20x4
status: active
pinned: false
deleted: false
tags:
  - electronics
  - lcd
  - z80
---

# LCD 20×4 qanday ishlaydi?

LCD2004 — 20 ustun va 4 qatordan iborat, jami 80 ta belgini ko‘rsatuvchi character display. Odatda HD44780 yoki unga mos controller ishlatiladi. CPU har bir pikselni chizmaydi: controller belgi kodini qabul qilib, ichki font orqali tasvir hosil qiladi va LCD matritsasini muntazam yangilaydi.

## Ichki arxitektura

```mermaid
flowchart LR
 CPU --> IR[Instruction register]
 CPU <--> DR[Data register]
 IR --> AC[Address counter]
 DR <--> DDRAM
 DR <--> CGRAM
 AC --> DDRAM
 AC --> CGRAM
 DDRAM --> FONT[CGROM / CGRAM]
 CGRAM --> FONT
 FONT --> DRIVER[LCD driver]
 DRIVER --> LCD[20 x 4 display]
```

- IR — buyruqlar registri.
- DR — ma'lumot registri.
- DDRAM — ekrandagi belgilar kodlari.
- CGROM — zavodda yozilgan belgilar shakllari.
- CGRAM — foydalanuvchi yaratadigan belgilar.
- AC — joriy xotira manzili.
- Busy flag — controller bandligini bildiradi.

## Pinout

Standart 16 pinli parallel LCD2004 modul uchun:

| Pin | Nomi | Vazifasi |
|---|---|---|
| 1 | VSS | GND |
| 2 | VDD | Odatda +5 V |
| 3 | VO | Kontrast |
| 4 | RS | Register select |
| 5 | R/W | Read/write |
| 6 | E | Enable |
| 7 | D0 | Data bit 0 |
| 8 | D1 | Data bit 1 |
| 9 | D2 | Data bit 2 |
| 10 | D3 | Data bit 3 |
| 11 | D4 | Data bit 4 |
| 12 | D5 | Data bit 5 |
| 13 | D6 | Data bit 6 |
| 14 | D7 | Data bit 7 |
| 15 | A | Backlight anode |
| 16 | K | Backlight cathode |

VO uchun 10 kΩ potentiometer: ikki cheti VDD va GND, o‘rta chiqishi VO. Backlight uchun modulda rezistor mavjudligini tekshirish kerak. VDD va VSS yaqiniga 100 nF capacitor qo‘yish tavsiya etiladi.

## RS, R/W va E

| RS | R/W | Amal |
|---|---|---|
| 0 | 0 | Instruction yozish |
| 0 | 1 | Busy flag va address counter o‘qish |
| 1 | 0 | DDRAM yoki CGRAM data yozish |
| 1 | 1 | DDRAM yoki CGRAM data o‘qish |

Yozishda RS va R/W o‘rnatiladi, data busga qiymat chiqariladi, E HIGH qilinadi va keyin LOW qilinadi. Controller E ning falling edge vaqtida qiymatni qabul qiladi. Data va control signallari datasheetdagi setup/hold talablariga rioya qilishi kerak.

```text
RS    ──────── stable ─────────
R/W   ________________________
DATA  ======= valid ==========
E     ______┌──────┐__________
                   ↓ latch
```

O‘qishda CPU data busni input/Hi-Z holatiga o‘tkazadi, E HIGH paytida controller chiqargan qiymatni o‘qiydi. R/W doim GND bo‘lsa, faqat yozish mumkin.

## DDRAM: nega qatorlar ketma-ket emas?

Controller ichida 80 byte DDRAM ikki 40 belgili mantiqiy qator sifatida tashkil etilgan. LCD2004 ularni to‘rtta fizik qatorga ajratadi.

| Fizik qator | Birinchi manzil | Oxirgi manzil | Cursor buyrug‘i |
|---|---|---|---|
| 1 | 0x00 | 0x13 | 0x80 |
| 2 | 0x40 | 0x53 | 0xC0 |
| 3 | 0x14 | 0x27 | 0x94 |
| 4 | 0x54 | 0x67 | 0xD4 |

```text
┌──────────────────────┐
│ 0x00 .......... 0x13 │
│ 0x40 .......... 0x53 │
│ 0x14 .......... 0x27 │
│ 0x54 .......... 0x67 │
└──────────────────────┘
```

Cursor manzilini belgilash: command = 0x80 OR DDRAM address.

Masalan, 3-qatorning 5-ustuni (ustunlar 1 dan sanaladi): 0x14 + 4 = 0x18. Buyruq 0x98.

Entry mode increment bo‘lsa, 1-qator oxiridan keyin AC 0x14 ga o‘tadi, ya'ni 3-qatorga. Oddiy 1→2→3→4 tartib uchun har qator boshida cursor manzilini alohida belgilash kerak.

## CGROM va CGRAM

ASCII diapazonidagi odatiy lotin belgilarining kodlari font ROM bilan mos keladi. Masalan, A = 0x41. Boshqa belgilar controller ROM variantiga bog‘liq.

5×8 dot rejimida CGRAM 64 byte: 8 ta maxsus belgi, har biri 8 byte. Har byte ning pastki 5 biti bitta piksel qatorini ifodalaydi.

Yurak belgisi:

| Qator | Binary | Hex |
|---|---|---|
| 0 | 00000 | 0x00 |
| 1 | 01010 | 0x0A |
| 2 | 11111 | 0x1F |
| 3 | 11111 | 0x1F |
| 4 | 11111 | 0x1F |
| 5 | 01110 | 0x0E |
| 6 | 00100 | 0x04 |
| 7 | 00000 | 0x00 |

0-slotga yozish uchun RS=0 bilan 0x40 buyrug‘i, so‘ng RS=1 bilan 8 byte yuboriladi. Keyin DDRAM manzilini qayta tanlab, RS=1 bilan 0x00 yuborilsa yurak ko‘rinadi. Slot n uchun CGRAM command = 0x40 OR (n × 8). CGRAM o‘zgarsa shu slotni ishlatayotgan barcha ekrandagi belgilar o‘zgaradi.

## Instruction set

| Hex | Vazifasi |
|---|---|
| 0x01 | Clear display |
| 0x02 | Return home |
| 0x04 | Entry mode decrement |
| 0x06 | Entry mode increment |
| 0x08 | Display off |
| 0x0C | Display on, cursor off |
| 0x0E | Display on, cursor on |
| 0x0F | Display on, cursor blink |
| 0x10 | Cursor left |
| 0x14 | Cursor right |
| 0x18 | Display shift left |
| 0x1C | Display shift right |
| 0x28 | 4-bit, 2 logical lines, 5×8 |
| 0x38 | 8-bit, 2 logical lines, 5×8 |
| 0x40–0x7F | Set CGRAM address |
| 0x80–0xFF | Set DDRAM address |

Display off DDRAMni o‘chirmaydi. Display shift ham DDRAM tarkibini o‘zgartirmaydi.

## 4-bit va 8-bit mode

8-bit rejimda D0–D7 ishlatiladi va har byte uchun bitta E pulse kerak.

4-bit rejimda D4–D7 ishlatiladi. Avval yuqori nibble, keyin pastki nibble yuboriladi. Masalan 0x41 uchun 0100, keyin 0001. Har nibble uchun alohida E pulse.

## Initialization

5 V HD44780U uchun odatiy software initialization:

1. Quvvat barqarorlashgach kamida 15 ms kutish (amaliyotda 40 ms).
2. RS=0, R/W=0; 0x30 yuborish (4-bit ulanishda faqat 0011 nibble).
3. 4.1 ms dan ko‘proq kutish.
4. 0x30 yuborish, 100 µs dan ko‘proq kutish.
5. 0x30 yuborish va instruction bajarilishini kutish.
6. 4-bit uchun 0010 nibble yuborish, keyin to‘liq 0x28 command. 8-bit uchun 0x38 command.
7. 0x08 — display off.
8. 0x01 — clear display.
9. 0x06 — increment.
10. 0x0C — display on.

Har buyruqdan keyin bajarilish vaqtini hisobga olish kerak.

## Busy flag va timing

RS=0, R/W=1 bo‘lganda D7 busy flag, D0–D6 address counter. D7=1 bo‘lsa yangi instruction yubormaslik kerak. 4-bit rejimda status o‘qishning ikkala nibble pulse ham bajarilishi shart.

HD44780U nominal 270 kHz ichki oscillator uchun odatiy instruction vaqtlari: clear/home 1.52 ms, boshqa ko‘pchilik instruction va data write 37 µs. Clone controllerlarda vaqt farq qilishi mumkin. Busy flag o‘qilmasa, masalan 2 ms va 50 µs delay ishlatish mumkin, lekin modul datasheeti ustun.

## Z80 bilan ulash

Misol port mapping (LCD2004 emulatoridagi mapping):

| Port | Vazifasi |
|---|---|
| 0x10 | D0–D7 data |
| 0x11 | Control |
| 0x12 | Contrast (emulatorga xos) |

Control port: bit 0 RS, bit 1 R/W, bit 2 E, bit 3 backlight.

Masalan A belgisini yozish (LCD avval initialization qilingan, data/control latch mavjud deb olinadi):

```asm
LD A, 0x41
OUT (0x10), A
LD A, 0x09
OUT (0x11), A
LD A, 0x0D
OUT (0x11), A
LD A, 0x09
OUT (0x11), A
CALL lcd_delay
```

6 MHz Z80 uchun 50 µs = 300 T-state. Quyidagi delay BC ni saqlaydi va CALL bilan birga taxminan 55 µs kutadi:

```asm
lcd_delay:
    PUSH BC
    LD B, 22
lcd_wait:
    DJNZ lcd_wait
    POP BC
    RET
```

Clear/home uchun alohida uzun delay yoki busy flag kerak. CALL ishlatishdan avval SP ni RAM ichida sozlash kerak.

Haqiqiy qurilmada data va control uchun 74HC373/574 kabi latch, port decoder ishlatilishi mumkin. Read qo‘llansa, LCD data bus bilan CPU bus orasida yo‘nalish va enable boshqariladigan buffer kerak; write latch chiqishi read vaqtida Hi-Z bo‘lishi shart. E ni CPU clockga bevosita ulash kerak emas.

## Mashqlar

1. 2-qatorning 10-ustuniga cursor qo‘yish commandini hisoblang.
2. 0x48 byte ni 4-bit rejimda qanday nibblelarga ajratishni yozing.
3. Har qatorga alohida matn chiqaradigan Z80 subroutine yozing.
4. CGRAM orqali batareya belgisi yarating.
5. Busy flag yordamida delay ishlatmaydigan write routine tuzing.

## Manba

Hitachi HD44780U datasheet — instruction set, DDRAM/CGRAM, initialization va bus timing. LCD2004 modulining o‘z datasheetidan pinout, kuchlanish va backlight talablarini tekshiring.
