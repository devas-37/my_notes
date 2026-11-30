---
name: Z80 Assembly — Boshlang‘ich 5 ta amaliy masala
status: complete
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - programming
  - practice
---

# Z80 Assembly — Boshlang‘ich 5 ta amaliy masala

**Sana:** 25.11.2026

**Daraja:** Beginner — Level 1

**Natija:** 5/5

Z80 Assembly dasturlash tilini o‘rganish davomida mustaqil yechilgan dastlabki beshta amaliy masala.

Ushbu mashg‘ulotning asosiy maqsadi registerlar, arifmetik amallar, flaglar, shartli o'tishlar, loop, RAM va bitlar bilan ishlashni amaliyot orqali o‘rganishdan iborat.

## Mundarija

- [1. Ikki sonni qo‘shish](#1-ikki-sonni-qoshish)
- [2. Katta sonni aniqlash](#2-katta-sonni-aniqlash)
- [3. Sonlar yig‘indisini hisoblash](#3-sonlar-yigindisini-hisoblash)
- [4. RAM ichidagi ma’lumotlarni nusxalash](#4-ram-ichidagi-malumotlarni-nusxalash)
- [5. Array ichidagi juft sonlarni sanash](#5-array-ichidagi-juft-sonlarni-sanash)

## 1. Ikki sonni qo‘shish

### Vazifa

25 va 17 sonlarini qo‘shib, natijani `4000h` RAM manziliga yozish.

### Yechim

```asm
ORG $0000

  LD HL, $4000
  LD A, 25
  LD B, 17
  ADD B
  LD (HL), A
  HALT
```

### Ishlash prinsipi

1. `LD HL, $4000` — HL registeriga RAM manzili yuklanadi.
2. `LD A, 25` — A registeriga birinchi son yuklanadi.
3. `LD B, 17` — B registeriga ikkinchi son yuklanadi.
4. `ADD B` — A va B registerlaridagi qiymatlar qo‘shiladi. Natija A registerida saqlanadi.
5. `LD (HL), A` — A registeridagi natija HL ko‘rsatgan RAM manziliga yoziladi.
6. `HALT` — CPU HALT holatiga o‘tadi.

### Natija

| Register / RAM | Decimal | Hexadecimal |
|---|---:|---|
| A | 42 | 2Ah |
| B | 17 | 11h |
| HL | 16384 | 4000h |
| (4000h) | 42 | 2Ah |

### O‘rganilgan bilimlar

- Registerlarga qiymat yuklash.
- ADD instructionidan foydalanish.
- HL orqali RAM manzilini ko‘rsatish.
- Registerdagi qiymatni RAM ga yozish.

### Optimallashtirish imkoniyati

Agar RAM manzili oldindan ma’lum bo‘lsa, HL registeridan foydalanish shart emas.

```asm
LD ($4000), A
```

Bu usul direct addressing deb ataladi.

## 2. Katta sonni aniqlash

### Vazifa

B va C registerlaridagi ikkita unsigned sonni taqqoslash va katta sonni A registeriga yozish.

### Yechim

```asm
ORG $0000

  LD B, 50
  LD C, 60
  LD A, B
  CP C
  JR NC, end
  LD A, C

end:
  HALT
```

### Ishlash prinsipi

`CP C` instructioni A registeridagi qiymatdan C registeridagi qiymatni ayirishga asoslangan taqqoslashni bajaradi.

```text
A - C
```

Ayirish natijasi A registeriga yozilmaydi. Faqat tegishli flaglar yangilanadi.

Agar A qiymati C qiymatidan kichik bo‘lsa, ayirish uchun borrow kerak bo‘ladi va Carry flag 1 ga teng bo‘ladi.

| Shart | Carry flag | Zero flag |
|---|---:|---:|
| A < C | 1 | 0 |
| A > C | 0 | 0 |
| A = C | 0 | 1 |

`JR NC, end` instructioni Carry flag 0 bo‘lganda `end` labeliga sakraydi.

Agar Carry flag 1 bo‘lsa, keyingi `LD A, C` instructioni bajariladi.

### Algoritm

```mermaid
flowchart TD
    A[Load B and C] --> B[Copy B to A]
    B --> C[CP C]
    C --> D{Carry = 0?}
    D -->|Yes| F[HALT]
    D -->|No| E[LD A, C]
    E --> F
```

### Test qiymatlari

| B | C | Carry | Natija A |
|---:|---:|---:|---:|
| 50 | 60 | 1 | 60 |
| 60 | 50 | 0 | 60 |
| 50 | 50 | 0 | 50 |
| 0 | 255 | 1 | 255 |
| 255 | 0 | 0 | 255 |

### O‘rganilgan bilimlar

- CP instructioni.
- Carry flag orqali unsigned sonlarni taqqoslash.
- Zero flag.
- Shartli sakrash.
- Label bilan ishlash.
- Instructionlarni shart asosida o'tkazib yuborish.

## 3. Sonlar yig‘indisini hisoblash

### Vazifa

1 dan 10 gacha bo‘lgan barcha sonlarning yig‘indisini loop yordamida hisoblash.

$$
\sum_{n=1}^{10} n = 55
$$

### Yechim

```asm
ORG $0000

  LD B, 10
  LD A, 0

loop:
  ADD B
  DJNZ loop

HALT
```

### Ishlash prinsipi

B registeri loop counter sifatida, A registeri esa accumulator sifatida ishlatiladi.

Har bir iteratsiyada B registerining qiymati A registeriga qo‘shiladi.

`DJNZ` instructioni ikkita amalni bajaradi:

- B registerini 1 ga kamaytiradi.
- B registeri 0 bo‘lmasa, ko‘rsatilgan labelga sakraydi.

DJNZ instructioni F registeridagi flaglarni o‘zgartirmaydi.

### Iteratsiyalar

| Iteratsiya | B — ADD vaqtida | A — ADD dan keyin | B — DJNZ dan keyin |
|---:|---:|---:|---:|
| 1 | 10 | 10 | 9 |
| 2 | 9 | 19 | 8 |
| 3 | 8 | 27 | 7 |
| 4 | 7 | 34 | 6 |
| 5 | 6 | 40 | 5 |
| 6 | 5 | 45 | 4 |
| 7 | 4 | 49 | 3 |
| 8 | 3 | 52 | 2 |
| 9 | 2 | 54 | 1 |
| 10 | 1 | 55 | 0 |

### Natija

```text
A = 55
B = 0
```

### JavaScript ekvivalenti

```javascript
let a = 0;

for (let b = 10; b !== 0; b--) {
    a += b;
}
```

### Muhim eslatma

A registeri 8-bit bo‘lgani uchun maksimal unsigned qiymati 255 ga teng.

Agar yig‘indi 255 dan oshsa, overflow yuz beradi. Natijaning pastki 8 biti A registerida qoladi va ADD instructioni Carry flag orqali bu holatni bildiradi.

Shuningdek, DJNZ ishlatilganda B registerining boshlang‘ich qiymati 0 bo‘lsa, u birinchi kamaytirishda 255 ga aylanadi va loop 256 marta bajarilishi mumkin.

### O‘rganilgan bilimlar

- Loop yaratish.
- DJNZ instructioni.
- Registerdan counter sifatida foydalanish.
- Accumulator yordamida yig‘indi hisoblash.
- 8-bit arifmetikaning chegaralari.

## 4. RAM ichidagi ma’lumotlarni nusxalash

### Vazifa

`4000h` manzilidan boshlangan 5 ta byte ma’lumotni `5000h` manzilidan boshlab nusxalash.

### Yechim

```asm
ORG $0000

  LD HL, array
  LD DE, $5000
  LD B, 5

loop:
  LD A, (HL)
  LD (DE), A
  INC DE
  INC HL
  DJNZ loop

HALT

ORG $4000
array:
  DB 12, 45, 78, 23, 91
```

### Registerlarning vazifalari

| Register | Vazifasi |
|---|---|
| HL | Source pointer |
| DE | Destination pointer |
| B | Loop counter |
| A | Temporary data |

### Ishlash prinsipi

1. HL registeriga array boshlanish manzili yuklanadi.
2. DE registeriga destination manzili yuklanadi.
3. B registeriga nusxalanadigan byte soni yuklanadi.
4. HL ko‘rsatgan RAM manzilidan ma’lumot A registeriga o‘qiladi.
5. A registeridagi ma’lumot DE ko‘rsatgan RAM manziliga yoziladi.
6. HL va DE registerlari keyingi manzilga o'tkaziladi.
7. B registeri kamaytiriladi va loop takrorlanadi.

### RAM holati

| Source address | Qiymat | Destination address |
|---|---:|---|
| 4000h | 12 | 5000h |
| 4001h | 45 | 5001h |
| 4002h | 78 | 5002h |
| 4003h | 23 | 5003h |
| 4004h | 91 | 5004h |

```mermaid
flowchart LR
    S["Source RAM (HL)"] --> A[A register]
    A --> D["Destination RAM (DE)"]
```

### Yakuniy registerlar holati

| Register | Boshlang‘ich | Yakuniy |
|---|---|---|
| HL | 4000h | 4005h |
| DE | 5000h | 5005h |
| B | 5 | 0 |
| A | Noma’lum | 91 |

### JavaScript ekvivalenti

```javascript
const source = [12, 45, 78, 23, 91];
const destination = [];

for (let i = 0; i < 5; i++) {
    destination[i] = source[i];
}
```

### Muhim eslatma

Z80 da RAM ichidagi ikkita ixtiyoriy manzil o‘rtasida oddiy LD instructioni bilan bevosita ma’lumot ko‘chirib bo‘lmaydi.

```asm
; Noto‘g‘ri instruction
LD (DE), (HL)
```

Shuning uchun ushbu yechimda A registeri vositachi sifatida ishlatilgan.

Z80 da blok ma’lumotlarni nusxalash uchun maxsus `LDI`, `LDIR`, `LDD` va `LDDR` instructionlari ham mavjud.

Ushbu masalada ular ataylab ishlatilmadi. Maqsad nusxalash algoritmining ichki ishlash prinsipini tushunish edi.

### O‘rganilgan bilimlar

- 16-bit register juftliklari.
- Register indirect addressing.
- Pointer tushunchasi.
- RAM dan ma’lumot o‘qish.
- RAM ga ma’lumot yozish.
- Array bo‘ylab harakatlanish.
- Ma’lumotlarni nusxalash.

## 5. Array ichidagi juft sonlarni sanash

### Vazifa

RAM ichida joylashgan 8 ta son orasida nechta juft son borligini aniqlash va natijani C registeriga yozish.

```text
12, 7, 24, 13, 8, 9, 16, 3
```

Kutilgan natija:

```text
C = 4
```

### Juft va toq sonlarni aniqlash

Binary sanoq sistemasida sonning juft yoki toqligini aniqlash uchun faqat eng kichik bitni — LSB ni tekshirish yetarli.

| Decimal | Binary | Bit 0 | Turi |
|---:|---|---:|---|
| 12 | 00001100 | 0 | Juft |
| 7 | 00000111 | 1 | Toq |
| 24 | 00011000 | 0 | Juft |
| 13 | 00001101 | 1 | Toq |
| 8 | 00001000 | 0 | Juft |
| 9 | 00001001 | 1 | Toq |
| 16 | 00010000 | 0 | Juft |
| 3 | 00000011 | 1 | Toq |

`BIT` instructioni ko‘rsatilgan bitni tekshiradi va Zero flagni yangilaydi.

```asm
BIT 0, A
```

| Bit 0 | Zero flag | Son turi |
|---:|---:|---|
| 0 | 1 | Juft |
| 1 | 0 | Toq |

BIT instructioni tekshirilayotgan qiymatni o‘zgartirmaydi.

### Dastlabki mustaqil yechim

```asm
ORG $0000

  LD HL, array
  LD B, 8
  LD C, 0

loop:
  LD A, (HL)
  INC HL
  BIT 0, A
  JR Z, increment
  DJNZ loop
  JR end

increment:
  INC C
  DJNZ loop

end:
  HALT

ORG $4000
array:
  DB 12, 7, 24, 13, 8, 9, 16, 3
```

### Dastlabki yechimning ishlash prinsipi

Har bir iteratsiyada RAM dan son o‘qiladi va A registeriga yuklanadi.

`BIT 0, A` instructioni orqali sonning 0-biti tekshiriladi.

Agar son juft bo‘lsa, Zero flag 1 ga teng bo‘ladi va `JR Z, increment` instructioni orqali C registerini oshirish bo‘limiga sakraladi.

Agar son toq bo‘lsa, C registeri o‘zgarmaydi.

Ushbu yechim to‘g‘ri ishlaydi, lekin ikkita DJNZ instructioni va qo‘shimcha JR instructionidan foydalanadi.

### Optimallashtirilgan mustaqil yechim

```asm
ORG $0000

  LD HL, array
  LD B, 8
  LD C, 0

loop:
  BIT 0, (HL)
  JR NZ, next
  INC C

next:
  INC HL
  DJNZ loop

HALT

ORG $4000
array:
  DB 12, 7, 24, 13, 8, 9, 16, 3
```

### Optimallashtirish g‘oyasi

Dastlabki yechimda fikrlash quyidagicha edi:

> Agar son juft bo‘lsa, C registerini oshirish bo‘limiga sakrash.

Optimallashtirilgan yechimda esa shart teskarisiga o‘zgartirildi:

> Agar son toq bo‘lsa, C registerini oshiradigan instructionni o'tkazib yuborish.

Bu orqali ikkala holat uchun bitta umumiy loop yakuni yaratildi.

### Algoritm

```mermaid
flowchart TD
    A["HL = array, B = 8, C = 0"] --> B["BIT 0, (HL)"]
    B --> C{Z = 0?}
    C -->|Yes - Odd| E[INC HL]
    C -->|No - Even| D[INC C]
    D --> E
    E --> F[Decrement B]
    F --> G{B = 0?}
    G -->|No| B
    G -->|Yes| H[HALT]
```

### Registerlarning vazifalari

| Register | Vazifasi |
|---|---|
| HL | Array pointer |
| B | Loop counter |
| C | Juft sonlar counteri |
| A | Ishlatilmaydi |

### Iteratsiyalar

Jadvaldagi Z flag qiymati BIT instructionidan keyingi holatni, C va B esa iteratsiya yakunidagi holatni bildiradi.

| Iteratsiya | HL | Qiymat | Bit 0 | Z flag | C | B |
|---:|---|---:|---:|---:|---:|---:|
| 1 | 4000h | 12 | 0 | 1 | 1 | 7 |
| 2 | 4001h | 7 | 1 | 0 | 1 | 6 |
| 3 | 4002h | 24 | 0 | 1 | 2 | 5 |
| 4 | 4003h | 13 | 1 | 0 | 2 | 4 |
| 5 | 4004h | 8 | 0 | 1 | 3 | 3 |
| 6 | 4005h | 9 | 1 | 0 | 3 | 2 |
| 7 | 4006h | 16 | 0 | 1 | 4 | 1 |
| 8 | 4007h | 3 | 1 | 0 | 4 | 0 |

### Yakuniy natija

```text
HL = 4008h
B  = 0
C  = 4
```

### JavaScript ekvivalenti

```javascript
const array = [12, 7, 24, 13, 8, 9, 16, 3];

let count = 0;

for (const value of array) {
    if ((value & 1) === 0) {
        count++;
    }
}
```

### Optimallashtirish natijasi

| Ko‘rsatkich | Dastlabki | Optimallashtirilgan |
|---|---:|---:|
| Instructionlar soni | 12 | 9 |
| Machine code hajmi | 21 byte | 15 byte |
| DJNZ instructionlari | 2 | 1 |
| JR instructionlari | 2 | 1 |
| A registeri | Ishlatiladi | Ishlatilmaydi |
| Ishlatilgan 8-bit registerlar | 5 | 4 |

Machine code hajmiga array ma’lumotlari va ORG orqali ajratilgan manzillar oralig‘i kiritilmagan.

### O‘rganilgan bilimlar

- BIT instructioni.
- LSB orqali juft va toq sonlarni aniqlash.
- Zero flag orqali shartli o'tish.
- RAM ichidagi bitni bevosita tekshirish.
- Shartni teskarisiga o‘zgartirish.
- Instructionlarni o'tkazib yuborish.
- Takrorlanuvchi kodlarni birlashtirish.
- Registerlardan samarali foydalanish.
- Assembly kodini optimallashtirish.

## Instructionlar bo‘yicha umumiy ma’lumot

| Instruction | Vazifasi | Flaglarga ta’siri |
|---|---|---|
| LD | Ma’lumot yuklash yoki nusxalash | Ushbu misollarda o‘zgarmaydi |
| ADD | Arifmetik qo‘shish | S, Z, H, P/V, N, C |
| CP | Qiymatlarni taqqoslash | S, Z, H, P/V, N, C |
| INC r | 8-bit register qiymatini oshirish | S, Z, H, P/V, N |
| INC rr | 16-bit register qiymatini oshirish | O‘zgarmaydi |
| BIT | Bit qiymatini tekshirish | S, Z, H, P/V, N |
| JR | Relative jump | O‘zgarmaydi |
| DJNZ | B ni kamaytirish va shartli sakrash | O‘zgarmaydi |
| HALT | CPU ni HALT holatiga o'tkazish | O‘zgarmaydi |

## Assembler directive'lari

Quyidagilar CPU instructionlari emas. Ular assembler tomonidan qayta ishlanadi.

| Directive | Vazifasi |
|---|---|
| ORG | Kod yoki ma’lumotning boshlanish manzilini belgilash |
| DB | Bir yoki bir nechta byte ma’lumot yaratish |
| Label | Kod yoki ma’lumot manziliga nom berish |

Masalan:

```asm
ORG $4000
array:
  DB 12, 7, 24
```

Bu yerda `array` labeli `4000h` manzilini ifodalaydi.

```asm
LD HL, array
```

Ushbu instruction HL registeriga array ichidagi birinchi qiymatni emas, array boshlanish manzilini yuklaydi.

```asm
LD A, (HL)
```

Bu instruction esa HL ko‘rsatgan manzildagi qiymatni o‘qiydi.

## Mashg‘ulot natijalari

- [x] Ikki sonni qo‘shish.
- [x] Katta sonni aniqlash.
- [x] Sonlar yig‘indisini hisoblash.
- [x] RAM ichidagi ma’lumotlarni nusxalash.
- [x] Array ichidagi juft sonlarni sanash.
- [x] Beshinchi masalani optimallashtirish.

## Keyingi o‘rganiladigan mavzular

- [ ] Array ichidan maksimum qiymatni topish.
- [ ] Array ichidan minimum qiymatni topish.
- [ ] Array elementlari yig‘indisini hisoblash.
- [ ] 16-bit arifmetik amallar.
- [ ] Ko‘paytirish algoritmi.
- [ ] Bo‘lish algoritmi.
- [ ] Stack va SP registeri.
- [ ] PUSH va POP instructionlari.
- [ ] CALL va RET instructionlari.
- [ ] Subroutine yaratish.
- [ ] Sorting algoritmlari.
- [ ] IX va IY registerlari.

## Xulosa

Ushbu mashg‘ulot davomida barcha beshta masala mustaqil yechildi. Beshinchi masalaning dastlabki yechimi to‘g‘ri ishlagan bo‘lsa-da, qo‘shimcha maslahat asosida yanada ixcham variant yaratildi.

Eng muhim o‘rganilgan tushuncha — Assembly dasturlashda shart bajarilganda ma’lum kodga sakrash bilan bir qatorda, shart bajarilmaganda kerak bo‘lmagan instructionlarni o'tkazib yuborish ham mumkin.

Assembly dasturlash faqat instructionlarni yodlash emas. Bu CPU, registerlar, flaglar va xotira imkoniyatlaridan foydalanib algoritmni qurish san’atidir.

**Level 1 — Completed.**