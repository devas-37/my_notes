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

# LCD 20×4 — noldan o‘rganish

## 1. LCD aslida nima qiladi?

LCD2004 ekranda 20 ustun × 4 qator, jami 80 ta belgi ko‘rsatadi. HD44780-compatible controller ichida xotira va font mavjud. Z80 piksel chizmaydi. U faqat belgi kodini yuboradi.

Masalan, A harfi = 0x41 = 01000001. Shuning uchun D6 va D0 yonadi.

```text
Z80 → 0x41 → LCD controller → font → A
```

Lekin data busga 0x41 chiqarishning o‘zi yetarli emas. LCD bu qiymatni qachon va qanday qabul qilishini control pinlari belgilaydi.

## 2. Uchta muhim signal

| Signal | 0 | 1 |
|---|---|---|
| RS | Buyruq/status | Data |
| R/W | Yozish | O‘qish |
| E | Tinch holat | Pulse faol |

RS — qiymatning ma'nosi. R/W — yo‘nalish. E — qabul qilish sikli.

Bir xil 0x41 qiymati RS=1 bo‘lsa A harfi (DDRAM tanlanganida), RS=0 bo‘lsa CGRAM manzilini tanlash buyrug‘i.

### Z80 emulator portlari

| Port | Vazifasi |
|---|---|
| 0x10 | D0–D7 data latch |
| 0x11 | Control latch |
| 0x12 | Contrast (emulatorga xos) |

Control portning pastki 4 biti:

| Bit | Signal | Mask |
|---|---|---|
| 3 | Backlight | 0x08 |
| 2 | E | 0x04 |
| 1 | R/W | 0x02 |
| 0 | RS | 0x01 |

Backlight doim yoqilgan bo‘lsa, command yozishda 0x08, data yozishda 0x09 asosiy qiymat bo‘ladi.

## 3. Birinchi harfni yozamiz

LCD oldindan 8-bit rejimda initialization qilingan, DDRAM tanlangan deb olamiz.

| Qadam | Port | Qiymat | Nima bo‘ladi? |
|---|---|---|---|
| 1 | 0x11 | 0x09 | RS=1, R/W=0, E=0 |
| 2 | 0x10 | 0x41 | A kodi data busda |
| 3 | 0x11 | 0x0D | E HIGH |
| 4 | 0x11 | 0x09 | E LOW, byte qabul qilinadi |

```asm
LD A, 0x09
OUT (0x11), A
LD A, "A"
OUT (0x10), A
LD A, 0x0D
OUT (0x11), A
XOR 0x04
OUT (0x11), A
```

XOR 0x04 faqat E bitini toggle qiladi. RS va R/W o‘zgarmaydi.

```text
RS    ───────────────────── HIGH
R/W   _____________________ LOW
DATA  ======== 0x41 ============
E     ________┌──────┐__________
                     ↓ qabul
```

RS va R/W E HIGH bo‘lishidan oldin tayyor bo‘lishi kerak. HD44780U 5 V sharoitida address setup time kamida 40 ns. Emulatorda bir vaqtda o‘zgartirish ishlashi mumkin, lekin haqiqiy qurilmada kafolatlanmaydi.

<interactive src="lcd-write" />

Laboratoriyada 41 qiymatini kiriting, RS ni belgilang, E tugmasini ikki marta bosing. Birinchi bosishda hali yozilmaydi, ikkinchisida A chiqadi. Keyin 42 bilan takrorlang. Model oldindan initialized, increment rejimida; barcha instructionlar, busy timing va read simulyatsiya qilinmaydi. Pulse davomida inputlarni o‘zgartirmang.

## 4. Buyruq yuborish ham xuddi shunday

Farqi faqat RS=0. Masalan display ON, cursor ON, blink ON buyrug‘i 0x0F.

```asm
LD A, 0x08
OUT (0x11), A
LD A, 0x0F
OUT (0x10), A
LD A, 0x0C
OUT (0x11), A
XOR 0x04
OUT (0x11), A
```

E pulse: command uchun 0x08 → 0x0C → 0x08; data uchun 0x09 → 0x0D → 0x09.

Eslatma: control portga yuborilgan 0x0C E ni yoqadi. Data portga RS=0 bilan yuborilgan 0x0C esa display ON buyrug‘i. Portlar boshqa-boshqa!

## 5. Xotira va cursor

DDRAM — ekranda turgan belgilar kodlari. Address Counter (AC) keyingi byte qayerga yozilishini saqlaydi. Increment rejimida har bir data yozishdan keyin AC bittaga oshadi.

| Qator | DDRAM boshlanishi | Oxiri | Qatorga o‘tish buyrug‘i |
|---|---|---|---|
| 1 | 0x00 | 0x13 | 0x80 |
| 2 | 0x40 | 0x53 | 0xC0 |
| 3 | 0x14 | 0x27 | 0x94 |
| 4 | 0x54 | 0x67 | 0xD4 |

Nega? Controller ikkita 40 belgili mantiqiy qatorga ega. Modul ularni to‘rtga bo‘lib ko‘rsatadi. Shu sabab 1-qator oxiridan avtomatik 3-qatorga o‘tadi.

### Manzil va buyruq farqi

DDRAM manzili 0x40 — ikkinchi qator boshi. Lekin LCD ga 0x40 yuborilsa, CGRAM tanlanadi!

DDRAM tanlash uchun: command = 0x80 OR address.

Ikkinchi qator: 0x80 OR 0x40 = 0xC0.

<interactive src="lcd-address" />

Laboratoriyada qator va ustunni tanlang. Hosil bo‘lgan commandni oldingi yozish laboratoriyasiga RS=0 bilan yuboring, keyin RS=1 bilan harf yozing.

## 6. Qulay ASM funksiyalari

Quyidagi kod oldindan 8-bit initialization qilingan LCD uchun. Stack 0x4000 dan pastdagi RAMga yozadi; bu joy bo‘sh va yoziladigan bo‘lishi kerak. Port decoder pastki 8 bitni ishlatadi deb olinadi. Delay 6 MHz yoki undan sekin CPU uchun.

```asm
ORG 0
CTRL equ 0x11
DATA equ 0x10

    LD SP, 0x4000

    LD A, 0x0F
    CALL command

    LD A, 0x80
    CALL command
    LD A, "H"
    CALL print

    LD A, 0xC0
    CALL command
    LD A, "N"
    CALL print
    HALT

command:
    OUT (DATA), A
    LD A, 0x08
    JR pulse

print:
    OUT (DATA), A
    LD A, 0x09

pulse:
    OUT (CTRL), A
    OR 0x04
    OUT (CTRL), A
    XOR 0x04
    OUT (CTRL), A
    CALL wait
    RET

wait:
    PUSH BC
    LD B, 30
wait_loop:
    DJNZ wait_loop
    POP BC
    RET
```

command va print bir xil pulse funksiyasidan foydalanadi. A va flaglar saqlanmaydi. BC saqlanadi. Clear/home uchun bu delay yetarli emas.

## 7. Asosiy buyruqlar

Bular DATA port orqali RS=0 bilan yuboriladi.

| Command | Vazifasi |
|---|---|
| 0x01 | Ekranni tozalash |
| 0x02 | Return home |
| 0x04 | Yozishdan keyin AC kamayadi |
| 0x06 | Yozishdan keyin AC oshadi |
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
| 0x40–0x7F | CGRAM manzilini tanlash |
| 0x80–0xFF | DDRAM manzilini tanlash |

Display off va display shift DDRAM tarkibini o‘chirmaydi.

## 8. CGROM va CGRAM

CGROM — tayyor font. DDRAMga 0x41 yozilganda controller CGROMdan A shaklini oladi. Font variantiga qarab ayrim belgilar farq qiladi.

CGRAM — o‘zing yaratadigan font. 5×8 rejimida 8 ta maxsus belgi, har biri 8 byte. Har byte pastki 5 bit bilan bitta piksel qatorini belgilaydi.

<interactive src="lcd-cgram" />

Yaratgan belgini LCD ga chiqarish:

1. RS=0 bilan 0x40 yuborish — CGRAM slot 0 boshini tanlash.
2. RS=1 bilan 8 ta byte yozish (har biri uchun alohida E pulse).
3. RS=0 bilan 0x80 yuborish — DDRAMga qaytish.
4. RS=1 bilan 0x00 yuborish — maxsus belgini chiqarish.

Slot n uchun command = 0x40 OR (n × 8). CGRAMdagi slot o‘zgarsa, shu slotni ko‘rsatayotgan barcha belgilar o‘zgaradi.

## 9. Busy flag — nima uchun kutish kerak?

LCD Z80 dan sekinroq. E pulse tugagach ichki amal davom etadi. HD44780U nominal 270 kHz oscillator uchun odatiy vaqtlar: ko‘p buyruqlar 37 µs, clear/home 1.52 ms. Clone modellarda farq qiladi.

Yozishdan keyin delay berish yoki busy flagni tekshirish kerak.

Status o‘qish: RS=0, R/W=1, E=1. D7 busy flag, D0–D6 AC. Data bus CPU tomonidan Hi-Z bo‘lishi kerak. E ni LOW qilib read siklini tugatamiz. 4-bit rejimida ikkala nibble o‘qiladi.

## 10. 4-bit mode

8-bit mode: D0–D7, har byte uchun bitta pulse.
4-bit mode: D4–D7, har byte uchun ikkita pulse. Avval yuqori nibble, keyin pastki.

0x41 → 0100 → 0001.

## 11. Haqiqiy LCD initialization

5 V HD44780U uchun odatiy ketma-ketlik:

1. Quvvat barqarorlashgach 40 ms kutish.
2. 0x30 yuborish, 4.1 ms dan ko‘proq kutish.
3. 0x30 yuborish, 100 µs dan ko‘proq kutish.
4. 0x30 yuborish, instruction bajarilishini kutish.
5. 8-bit uchun 0x38 yuborish. 4-bit ulanishda oldingi 0x30 lar faqat 0011 nibble, keyin 0010 nibble va to‘liq 0x28.
6. 0x08, 0x01, 0x06, 0x0C yuborish.

Har buyruqdan keyin tegishli delay kerak. Clear/home uchun odatda kamida 2 ms, boshqalari uchun 50 µs kabi delay tanlanadi; aniq modul datasheeti ustun.

## 12. Pinout va hardware

| Pin | Nomi | Vazifasi |
|---|---|---|
| 1 | VSS | GND |
| 2 | VDD | Odatda 5 V |
| 3 | VO | Contrast |
| 4 | RS | Register select |
| 5 | R/W | Read/write |
| 6 | E | Enable |
| 7 | D0 | Data 0 |
| 8 | D1 | Data 1 |
| 9 | D2 | Data 2 |
| 10 | D3 | Data 3 |
| 11 | D4 | Data 4 |
| 12 | D5 | Data 5 |
| 13 | D6 | Data 6 |
| 14 | D7 | Data 7 |
| 15 | A | Backlight anode |
| 16 | K | Backlight cathode |

VO uchun 10 kΩ potentiometer, VDD yaqinida 100 nF capacitor. Backlight rezistori mavjudligini tekshirish kerak. Z80 port latch uchun 74HC373/574 ishlatish mumkin. Read vaqtida write latch Hi-Z, CPU bus buffer yo‘nalishi to‘g‘ri bo‘lishi kerak. E ni CPU clockga bevosita ulamang.

Ichki arxitektura:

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
 FONT --> LCD[LCD driver]
```

## 13. Mustaqil mashqlar

1. A harfini yozish uchun control port ketma-ketligini yozing.
2. 2-qator 10-ustun commandini hisoblang.
3. HL orqali null-terminated string chiqaruvchi print_string yozing.
4. Har qatorga alohida matn chiqaring.
5. CGRAMda batareya belgisi yarating.
6. Busy flag bilan delay ishlatmaydigan write routine yozing.

Manba: Hitachi HD44780U datasheet. Ushbu note avvalgi note va amaliy Z80 LCD misollari asosida qayta tuzildi. Aniq modulning elektr va timing talablarini o‘z datasheetidan tekshiring.
