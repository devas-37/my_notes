---
name: Z80 Flags
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembler
  - flags
---

# Z80 Flags

## Mundarija

- [F register](#f-register)
- [Zero Flag — Z](#zero-flag--z)
- [Carry Flag — C](#carry-flag--c)
- [Sign Flag — S](#sign-flag--s)
- [Half Carry Flag — H](#half-carry-flag--h)
- [Parity/Overflow Flag — PV](#parityoverflow-flag--pv)
- [Add/Subtract Flag — N](#addsubtract-flag--n)
- [CP va taqqoslash](#cp-va-taqqoslash)
- [Signed va unsigned](#signed-va-unsigned)
- [Flaglar va instructionlar](#flaglar-va-instructionlar)
- [Mashqlar](#mashqlar)

## F register

Flag — CPU bajargan amal haqida ma’lumot saqlovchi bitta bit. F register 8 bitdan iborat. A va F birgalikda AF register pair ni tashkil qiladi.

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Flag | S | Z | Y | H | X | P/V | N | C |

| Flag | Vazifasi |
|---|---|
| S | Natijaning eng yuqori biti |
| Z | Natija nol ekanligi |
| H | Bit 3 va bit 4 orasidagi carry yoki borrow (8-bit arifmetikada) |
| P/V | Parity yoki signed overflow |
| N | Ayirish amali indikatori |
| C | Carry yoki borrow |
| X, Y | Undocumented flaglar; qiymati instructionga bog‘liq |

Flaglar keyingi instruction ularni o‘zgartirmaguncha saqlanadi. `LD A,n`, `JR`, `JP`, `DJNZ` kabi instructionlar flaglarni o‘zgartirmaydi. Biroq barcha LD variantlari bunday emas: `LD A,I` va `LD A,R` ayrim flaglarni o‘zgartiradi.

## Zero Flag — Z

Natija nol bo‘lsa Z=1, aks holda Z=0 (Z ni yangilaydigan arifmetik yoki mantiqiy instructionlarda).

```asm
LD A, 5
CP 5       ; 5 - 5 = 0, Z=1
JR Z, equal
```

CP natijani A ga yozmaydi. A=5 bo‘lib qoladi.

| Amal | Natija | Z |
|---|---:|---:|
| 5 − 5 | 0 | 1 |
| 5 − 3 | 2 | 0 |
| 255 + 1 | 0 (8-bit) | 1 |

`JR Z` — Z=1 bo‘lsa sakraydi. `JR NZ` — Z=0 bo‘lsa sakraydi.

## Carry Flag — C

### Qo‘shishda carry

8-bit unsigned register 0–255 qiymatlarni saqlaydi. Qo‘shish natijasi 255 dan oshsa, to‘qqizinchi bit Carry flagga chiqadi.

```text
  11111111  (255)
+ 00000001  (1)
----------
1 00000000  (256)
↑
C=1
```

A=0, C=1, Z=1.

### Ayirishda borrow

Borrow — yuqori xonadan qarz olish. Masalan, 32−15 da birliklar xonasidagi 2 dan 5 ni ayirish uchun o‘nlikdan qarz olinadi. Binary tizimda ham shu mantiq ishlaydi.

```text
  00000011  (3)
- 00000101  (5)
----------
  11111110  (254 unsigned / -2 signed)
```

Butun 8-bit qiymat yetishmagani uchun C=1. Natija modulo 256 bo‘yicha 254 ga aylanadi. Ichki bitlar orasida borrow bo‘lishi C=1 degani emas: C faqat eng yuqori chegaradan borrow chiqishini bildiradi.

| Amal | 8-bit natija | C |
|---|---:|---:|
| 5 + 3 | 8 | 0 |
| 250 + 10 | 4 | 1 |
| 5 − 3 | 2 | 0 |
| 3 − 5 | 254 | 1 |

`ADC` qo‘shishda C ni ham qo‘shadi, `SBC` ayirishda C ni ham ayiradi. Bu ko‘p byte arifmetikasi uchun kerak.

```asm
LD HL, $FFFF
LD DE, 1
ADD HL, DE    ; HL=0000h, C=1
```

`ADD HL,DE` Z flagni yangilamaydi.

## Sign Flag — S

S — natijaning bit 7 qiymati (8-bit amallarda S yangilanganda). Signed two’s complement formatida bit 7=1 manfiy sonni bildiradi.

| Binary | Unsigned | Signed | S (natijadan) |
|---|---:|---:|---:|
| 00000101 | 5 | 5 | 0 |
| 01111111 | 127 | 127 | 0 |
| 10000000 | 128 | −128 | 1 |
| 11111011 | 251 | −5 | 1 |
| 11111111 | 255 | −1 | 1 |

`JP M,label` S=1 bo‘lsa, `JP P,label` S=0 bo‘lsa sakraydi. JR ning M va P variantlari mavjud emas.

S va C bir xil emas:

| Amal | 8-bit natija | S | C |
|---|---|---:|---:|
| 10 − 5 | 05h | 0 | 0 |
| 5 − 10 | FBh | 1 | 1 |
| 200 − 0 | C8h | 1 | 0 |
| 0 − 200 | 38h | 0 | 1 |

CPU signed va unsigned turini ajratmaydi. S faqat bitni bildiradi; signed taqqoslashda overflow ham hisobga olinadi.

## Half Carry Flag — H

H 8-bit qo‘shish yoki ayirishda pastki 4 bit chegarasidan carry yoki borrow o‘tganini bildiradi.

```text
  0000 1111  (15)
+ 0000 0001  (1)
-----------
  0001 0000  (16)
       ↑
   nibble chegarasi
```

H=1, C=0. Butun byte to‘lmadi, ammo pastki nibble to‘ldi.

| Amal | Natija | H | C |
|---|---|---:|---:|
| 0Fh + 01h | 10h | 1 | 0 |
| FFh + 01h | 00h | 1 | 1 |
| 10h − 01h | 0Fh | 1 | 0 |
| 05h − 03h | 02h | 0 | 0 |

H asosan packed BCD arifmetikasi va DAA uchun kerak. 16-bit ADD/ADC/SBC amallarida H bit 11 chegarasiga tegishli. H uchun bevosita conditional jump yo‘q.

## Parity/Overflow Flag — PV

P/V bitta bit, lekin instructionga qarab turli ma’noga ega.

### Parity

AND, OR, XOR va CB-prefixed rotate/shift amallarida natijadagi 1 bitlar soni juft bo‘lsa P/V=1, toq bo‘lsa P/V=0.

| Natija | 1 bitlar soni | P/V |
|---|---:|---:|
| 00000000 | 0 | 1 |
| 00000001 | 1 | 0 |
| 00000011 | 2 | 1 |
| 00000111 | 3 | 0 |

### Overflow

ADD A, ADC A, SUB, SBC A, CP, INC/DEC kabi arifmetik amallarda P/V signed natija −128…127 oralig‘iga sig‘maganini bildiradi (8-bit amallarda).

```asm
LD A, 127
ADD A, 1     ; A=80h, signed -128
```

Matematik signed natija 128, ammo 8-bit signed registerga sig‘maydi. P/V=1, S=1, C=0.

| Amal | 8-bit natija | P/V | C |
|---|---|---:|---:|
| 127 + 1 | 80h | 1 | 0 |
| FFh + 1 (signed −1 + 1) | 00h | 0 | 1 |
| 80h − 1 (signed −128 − 1) | 7Fh | 1 | 0 |

`JP PE` P/V=1, `JP PO` P/V=0 bo‘lsa sakraydi. Arifmetikadan keyin bu overflow/no overflow, mantiqiy amaldan keyin even/odd parity degani.

P/V boshqa vazifalarda ham ishlatiladi: `LD A,I` va `LD A,R` IFF2 qiymatini aks ettiradi; block transfer/search instructionlarida BC counter holatini bildiradi; BIT da Z bilan bir xil. Ayrim NMOS Z80 larda LD A,I/R va interrupt bir vaqtda yuz bersa P/V uchun istisno mavjud.

## Add/Subtract Flag — N

N ko‘pincha ayirishda 1, qo‘shishda 0 bo‘ladi. DAA oldingi arifmetik amal turini bilish uchun undan foydalanadi.

| Instruction | N |
|---|---:|
| ADD, ADC | 0 |
| SUB, SBC, CP | 1 |
| INC | 0 |
| DEC | 1 |
| AND, OR, XOR | 0 |

N har doim oxirgi arifmetik amalni saqlamaydi: BIT kabi instructionlar ham uni reset qiladi. N uchun bevosita conditional jump yo‘q.

## CP va taqqoslash

`CP B` ichkarida A−B ni hisoblaydi, flaglarni yangilaydi, lekin A va B ni o‘zgartirmaydi.

| Unsigned shart | Z | C |
|---|---:|---:|
| A < B | 0 | 1 |
| A = B | 1 | 0 |
| A > B | 0 | 0 |

| Jump | Shart | JavaScript ekvivalenti (unsigned CP dan keyin) |
|---|---|---|
| JR Z | Z=1 | `a === b` |
| JR NZ | Z=0 | `a !== b` |
| JR C | C=1 | `a < b` |
| JR NC | C=0 | `a >= b` |

### Instructionni o'tkazib yuborish

```asm
CP C
JR C, skip
LD C, A
skip:
    INC HL
```

```js
if (a >= c) {
    c = a;
}
hl++;
```

### Strict greater-than

A > B bo‘lishi uchun C=0 va Z=0 bo‘lishi kerak.

```asm
CP B
JR C, skip
JR Z, skip
; A > B
skip:
```

## Signed va unsigned

Unsigned taqqoslash uchun C, signed taqqoslash uchun S XOR P/V ishlatiladi (CP dan keyin).

| Shart | Unsigned | Signed |
|---|---|---|
| Kichik | C=1 | S XOR P/V = 1 |
| Katta yoki teng | C=0 | S XOR P/V = 0 |
| Teng | Z=1 | Z=1 |
| Katta | C=0 va Z=0 | S XOR P/V = 0 va Z=0 |

Misol: signed 127−(−1)=128. 8-bit natija 80h, S=1, P/V=1. S ning o‘zi noto‘g‘ri xulosa beradi; S XOR P/V=0, demak 127 kichik emas.

```asm
CP B
JP PO, no_overflow
JP P, signed_less
JR not_less
no_overflow:
JP M, signed_less
not_less:
; A >= B (signed)
HALT
signed_less:
; A < B (signed)
HALT
```

## Flaglar va instructionlar

`*` — instructionga muvofiq yangilanadi; `—` — o‘zgarmaydi; 0/1 — doimiy qiymat.

| Instruction | S | Z | H | P/V | N | C |
|---|---|---|---|---|---|---|
| ADD A, ADC A | * | * | * | overflow | 0 | * |
| SUB, SBC A, CP | * | * | * | overflow | 1 | * |
| INC r | * | * | * | overflow | 0 | — |
| DEC r | * | * | * | overflow | 1 | — |
| AND | * | * | 1 | parity | 0 | 0 |
| OR, XOR | * | * | 0 | parity | 0 | 0 |
| ADD HL,ss | — | — | * | — | 0 | * |
| INC ss, DEC ss | — | — | — | — | — | — |
| SCF | — | — | 0 | — | 0 | 1 |
| CCF | — | — | eski C | — | 0 | invert |
| CPL | — | — | 1 | — | 1 | — |
| BIT b,r | * | * | 1 | Z | 0 | — |
| LD r,n | — | — | — | — | — | — |
| JP, JR, DJNZ | — | — | — | — | — | — |

BIT da S faqat bit 7 tekshirilgan va u 1 bo‘lganda set bo‘ladi. Jadval documented flaglar uchun, barcha instructionlarni qamramaydi.

### Flagni tasodifan o‘zgartirish

```asm
CP B
INC D       ; Z va S kabi flaglarni o‘zgartiradi!
JR Z, equal ; Endi CP emas, INC natijasini tekshiradi
```

CP dan keyin conditional jumpni imkon qadar darhol ishlatish qulay. `DJNZ` B ni kamaytiradi, lekin Z flagni tekshirmaydi va o‘zgartirmaydi.

### Flaglarni saqlash

```asm
PUSH AF
; A va flaglarni o‘zgartiruvchi amallar
POP AF
```

Buning uchun SP yoziladigan RAM hududida to‘g‘ri initialization qilingan bo‘lishi kerak.

## Mashqlar

CPU yoki debugger ishlatmasdan avval natijani hisoblab ko‘r.

1. `LD A,20` va `CP 30`: A, Z, C, S nechaga teng?
2. `LD A,255` va `ADD A,1`: A, Z, C, H, P/V nechaga teng?
3. `LD A,127` va `INC A`: A, S, P/V nechaga teng? C o‘zgaradimi?
4. `LD A,3` va `XOR A`: A, Z, C, P/V nechaga teng?
5. `LD A,10`, `CP 10`, `JR NZ,skip`: jump bajariladimi?

<details>
<summary>Javoblar</summary>

1. A=20, Z=0, C=1, S=1.
2. A=0, Z=1, C=1, H=1, P/V=0.
3. A=80h, S=1, P/V=1, C o‘zgarmaydi.
4. A=0, Z=1, C=0, P/V=1 (nol bit ham juft).
5. Yo‘q, Z=1.

</details>

## Eslab qolish

| Flag | O‘zingga beradigan savol |
|---|---|
| Z | Natija nolmi? |
| C | Byte chegarasidan carry yoki borrow chiqdimi? |
| S | Natijaning eng yuqori biti 1 mi? |
| H | Nibble chegarasidan carry yoki borrow chiqdimi? |
| P/V | Instructionga qarab: parity juftmi yoki signed overflow bormi? |
| N | Ayirish indikatori set qilinganmi? |

Bog‘liq mavzu: [[Z80 Conditional Jump]] (wikilink manzilini note joylashuviga moslashtirish mumkin).

