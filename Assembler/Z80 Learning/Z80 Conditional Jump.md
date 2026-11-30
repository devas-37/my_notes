---
name: Z80 Conditional Jump
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembler
  - flags
  - jump
---

# Z80 Conditional Jump

Conditional Jump instructionlari F registeridagi flaglar asosida dastur bajarilish yo‘nalishini o‘zgartiradi. Jump instructionlari flaglarni o‘zgartirmaydi.

## Mundarija

- [Condition Code](#condition-code)
- [JP cc, nn](#jp-cc-nn)
- [JR cc, e](#jr-cc-e)
- [JP va JR farqi](#jp-va-jr-farqi)
- [CP va taqqoslash](#cp-va-taqqoslash)
- [Zero Flag](#zero-flag)
- [Carry Flag](#carry-flag)
- [Sign Flag](#sign-flag)
- [Parity/Overflow Flag](#parityoverflow-flag)
- [Signed taqqoslash](#signed-taqqoslash)
- [Shartli bloklar](#shartli-bloklar)

## Condition Code

`cc` — Condition Code, ya’ni instruction bajarilishi uchun tekshiriladigan shart.

| cc | Binary | Flag | Shart | Ma’nosi |
|---|---|---|---|---|
| NZ | 000 | Z | 0 | Not Zero |
| Z | 001 | Z | 1 | Zero |
| NC | 010 | C | 0 | No Carry |
| C | 011 | C | 1 | Carry |
| PO | 100 | P/V | 0 | Parity Odd / No Overflow |
| PE | 101 | P/V | 1 | Parity Even / Overflow |
| P | 110 | S | 0 | Plus yoki Zero |
| M | 111 | S | 1 | Minus |

## JP cc, nn

### Operation

Agar `cc` sharti bajarilsa, PC ← nn. Aks holda navbatdagi instruction bajariladi.

### Operands

| Byte | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Hex / Operand |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | c₂ | c₁ | c₀ | 0 | 1 | 0 | Opcode |
| 2 | n₇ | n₆ | n₅ | n₄ | n₃ | n₂ | n₁ | n₀ | Low byte |
| 3 | n₁₅ | n₁₄ | n₁₃ | n₁₂ | n₁₁ | n₁₀ | n₉ | n₈ | High byte |

| Instruction | Opcode | Shart |
|---|---|---|
| JP NZ, nn | C2h | Z = 0 |
| JP Z, nn | CAh | Z = 1 |
| JP NC, nn | D2h | C = 0 |
| JP C, nn | DAh | C = 1 |
| JP PO, nn | E2h | P/V = 0 |
| JP PE, nn | EAh | P/V = 1 |
| JP P, nn | F2h | S = 0 |
| JP M, nn | FAh | S = 1 |

### Timing

| Holat | M cycles | T states | T states taqsimoti |
|---|---:|---:|---|
| Shart bajarildi | 3 | 10 | 4, 3, 3 |
| Shart bajarilmadi | 3 | 10 | 4, 3, 3 |

### Condition Bits Affected

Barcha flaglar o‘zgarishsiz qoladi.

### Misol

```asm
JP M, $4000
```

Machine code: `FA 00 40`. S = 1 bo‘lsa PC = 4000h.

## JR cc, e

### Operation

Shart bajarilsa, PC ← PC + d (PC bu yerda instructiondan keyingi manzil, d esa signed displacement).

### Operands

| Byte | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Hex / Operand |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 1 | c₁ | c₀ | 0 | 0 | 0 | Opcode |
| 2 | d₇ | d₆ | d₅ | d₄ | d₃ | d₂ | d₁ | d₀ | Displacement |

| Instruction | Opcode | Shart |
|---|---|---|
| JR NZ, e | 20h | Z = 0 |
| JR Z, e | 28h | Z = 1 |
| JR NC, e | 30h | C = 0 |
| JR C, e | 38h | C = 1 |

Displacement −128 dan +127 gacha. Zilog manualidagi `e` instruction boshlanishiga nisbatan masofa bo‘lsa, encoded displacement `d = e − 2` bo‘ladi. Label ishlatilganda assembler buni avtomatik hisoblaydi.

### Timing

| Holat | M cycles | T states | T states taqsimoti |
|---|---:|---:|---|
| Shart bajarildi | 3 | 12 | 4, 3, 5 |
| Shart bajarilmadi | 2 | 7 | 4, 3 |

### Condition Bits Affected

Barcha flaglar o‘zgarishsiz qoladi.

## JP va JR farqi

| Xususiyat | JP cc, nn | JR cc, e |
|---|---|---|
| Instruction uzunligi | 3 byte | 2 byte |
| Addressing | Absolute | Relative |
| Manzil | 0000h–FFFFh | Keyingi PC dan −128…+127 |
| Shartlar | 8 ta | 4 ta |
| Shart bajarilganda | 10 T | 12 T |
| Shart bajarilmaganda | 10 T | 7 T |

JR P, JR M, JR PO va JR PE mavjud emas. Shartsiz JP nn (C3h, 10 T) va JR e (18h, 12 T) ham mavjud.

## CP va taqqoslash

`CP B` ichki A − B amalini bajaradi. Natija A registeriga yozilmaydi, faqat flaglar yangilanadi.

| Unsigned taqqoslash | C | Z | Jump |
|---|---:|---:|---|
| A < B | 1 | 0 | JR C |
| A = B | 0 | 1 | JR Z |
| A > B | 0 | 0 | C va Z ikkalasi 0 |
| A ≥ B | 0 | 0 yoki 1 | JR NC |
| A ≠ B | 0 yoki 1 | 0 | JR NZ |

## Zero Flag

Z = 1 bo‘lsa, CP natijasi nol, ya’ni operandlar teng.

```asm
LD A, 5
CP 5
JR Z, equal
```

JavaScript ekvivalenti: `if (a === 5)`.

## Carry Flag

Qo‘shishda C register chegarasidan carry chiqishini, ayirishda esa eng yuqori bitdan borrow chiqishini bildiradi.

```asm
LD A, 3
CP 5
JR C, smaller
```

3 − 5 = −2. Ichki 8-bit natija FEh (254 unsigned yoki −2 signed). C = 1, Z = 0, S = 1. A esa 3 bo‘lib qoladi.

JavaScript ekvivalenti (unsigned): `if (a < 5)`.

## Sign Flag

S — natijaning bit 7 qiymati. Signed 8-bit sonlar −128…+127 oralig‘ida bo‘ladi.

| Amal | Binary natija | S | C |
|---|---|---:|---:|
| 10 − 5 | 00000101 | 0 | 0 |
| 5 − 10 | 11111011 | 1 | 1 |
| 10 − 10 | 00000000 | 0 | 0 |
| 200 − 0 | 11001000 | 1 | 0 |
| 0 − 200 | 00111000 | 0 | 1 |

```asm
LD A, 5
CP 10
JP M, negative
```

JP M — S = 1; JP P — S = 0 (nol ham kiradi). S flag unsigned taqqoslash uchun C o‘rnini bosa olmaydi.

## Parity/Overflow Flag

P/V flagning ma’nosi avvalgi instructionga bog‘liq. ADD, SUB va CP kabi 8-bit arithmetic instructionlarida signed overflow; AND, OR, XOR kabi logical instructionlarda parity bildiriladi.

| Instruction | Natija | P/V | Sabab |
|---|---|---:|---|
| 127 + 1 | 80h | 1 | Signed overflow |
| 5 − 3 | 02h | 0 | Signed overflow yo‘q |
| XOR A | 00h | 1 | Juft parity (0 ta set bit) |

JP PE — P/V = 1; JP PO — P/V = 0.

## Signed taqqoslash

CP dan keyin signed taqqoslashda S va P/V birgalikda tekshiriladi.

| Shart | Flag ifodasi |
|---|---|
| A < B | S XOR P/V = 1 |
| A ≥ B | S XOR P/V = 0 |
| A = B | Z = 1 |
| A > B | Z = 0 va S XOR P/V = 0 |

Masalan, signed 127 − (−1) = 128. Bu signed 8-bit diapazonga sig‘maydi. Ichki natija 80h, S = 1, P/V = 1. S XOR P/V = 0, demak 127 kichik emas.

Z80 da S XOR P/V uchun alohida jump instruction yo‘q. Bir nechta conditional jump kerak.

## Shartli bloklar

### Instructionni o‘tkazib yuborish

```asm
CP C
JR C, skip
LD C, A
skip:
    INC HL
```

Unsigned A ≥ C bo‘lsa C yangilanadi. INC HL ikkala holatda ham bajariladi.

```js
if (a >= c) {
    c = a;
}
hl++;
```

### If / Else

```asm
CP B
JR NZ, not_equal
LD E, 1
JR done
not_equal:
    LD E, 0
done:
    HALT
```

```js
if (a === b) {
    e = 1;
} else {
    e = 0;
}
```

Label instruction emas, manzil nomidir. Shartsiz JR done bo‘lmasa, tenglik bloki tugagach CPU not_equal blokini ham bajaradi.

### Flaglarni saqlash

Jump instructionlari flaglarni o‘zgartirmaydi. LD, INC HL va DJNZ ham flaglarni o‘zgartirmaydi, lekin INC A, ADD A va boshqa arithmetic instructionlar ayrim yoki barcha flaglarni yangilaydi. Shuning uchun CP va conditional jump orasiga instruction qo‘shganda uning flaglarga ta’sirini tekshirish kerak.
