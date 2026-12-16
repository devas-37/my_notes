---
name: Z80 - Jump Tables and Opcode Dispatch - 2026-12-16
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Jump Tables and Opcode Dispatch

Sana: 2026-12-16

Umumiy shartlar:

- Adreslar 16-bit.
- Jadvaldagi adreslar little-endian.
- Har bir masala mustaqil bajariladi.
- Standart Z80 instructionlari ishlatilsin.
- CALL (HL) instructioni mavjud emas.
- Natijalarni hardcode qilish mumkin emas.
- Stack uchun yoziladigan RAM ajratilsin.

## 1. Jump table elementining adresi

Daraja: 1/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (jadval boshlanishi)
- A = 0x03 (opcode)

Har bir jadval elementi 2 byte.

### Vazifa

Opcode asosida jadvaldagi tegishli
elementning RAM adresini hisobla.

Natijani DE registeriga yoz.

A va HL o‘zgarmasin.

Opcode 0 dan 255 gacha bo‘lishi
mumkin. Offset hisoblashda
8-bit overflowga yo‘l qo‘yma.

### Kutiladigan natija

- DE = 0x4006
- HL = 0x4000
- A = 0x03

Qo‘shimcha testlar:

- A = 0x00 → DE = 0x4000
- A = 0x80 → DE = 0x4100
- A = 0xFF → DE = 0x41FE

- [ ] Yechildi

### Yechim

```asm

```

## 2. Handler adresini jadvaldan olish

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x4100
- A = 0x02
- B = 4 (handlerlar soni)
- DE = 0x7777

RAM:

```asm
DW 0x1234, 0x2080, 0x3456, 0x5000
```

### Vazifa

Opcode asosida jadvaldan tegishli
handler adresini DE ga yukla.

Opcode B dan kichik bo‘lishi kerak.

Muvaffaqiyatli natija:

- Carry = 0.

Noto‘g‘ri opcode:

- Carry = 1.
- DE o‘zgarmasin.
- Jadvaldan o‘qilmasin.

A, B va HL saqlansin.

### Kutiladigan natija

- DE = 0x3456
- Carry = 0

Qo‘shimcha testlar:

- A = 0x00 → DE = 0x1234
- A = 0x03 → DE = 0x5000
- A = 0x04 → Carry = 1
- B = 0 → Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 3. Indirect subroutine dispatch

Daraja: 3/5

### Boshlang‘ich qiymatlar

- SP = 0x9000
- HL = 0x4200
- A = 0x01
- B = 0x0A

Opcode jadvali:

```asm
DW 0x2000, 0x2100, 0x2200
```

Handlerlar:

- 0x2000: B ni 1 ga oshiradi.
- 0x2100: B ni ikki baravar qiladi.
- 0x2200: B ni 1 ga kamaytiradi.

Har bir handler RET bilan tugaydi.

### Vazifa

DISPATCH nomli subroutine yarat.

A dagi opcode orqali kerakli
handlerga boshqaruvni uzat.

Handler RET bajarganda DISPATCHni
CALL qilgan asosiy dasturga qaytsin.

Opcode 0–2 oralig‘ida bo‘lsa
tegishli handler bajarilsin.

Noto‘g‘ri opcode uchun B o‘zgarmasin
va hech qanday handler chaqirilmasin.

CALL va RET yakunida SP tiklansin.

### Kutiladigan natija

- B = 0x14
- SP = 0x9000

Qo‘shimcha testlar:

Har safar B = 0x0A dan boshla.

- A = 0x00 → B = 0x0B
- A = 0x02 → B = 0x09
- A = 0x03 → B = 0x0A

Barcha testlarda SP = 0x9000.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Virtual ALU opcode dispatcher

Daraja: 3/5

### Boshlang‘ich qiymatlar

- A = 0x02 (opcode)
- B = 0x35 (operand 1)
- C = 0x0F (operand 2)
- SP = 0x9000

Virtual instructionlar:

- 0x00: ADD
- 0x01: SUB
- 0x02: XOR
- 0x03: AND
- 0x04: OR

### Vazifa

Beshta handler va ularning
adreslaridan iborat jump table yarat.

Opcode asosida kerakli handlerni
bajar.

8-bit natijani D registeriga yoz.

Qo‘shish va ayirishning faqat quyi 8 biti olinsin. Carry arifmetik natijani emas, opcode holatini bildiradi.

Carry status:

- 0: opcode to‘g‘ri.
- 1: opcode noto‘g‘ri.

Noto‘g‘ri opcode bo‘lsa D saqlansin.

BC saqlansin.
SP yakunda tiklansin.

### Kutiladigan natija

- D = 0x3A
- Carry = 0
- BC = 0x350F
- SP = 0x9000

Qo‘shimcha testlar:

- Opcode 0x00 → D = 0x44
- Opcode 0x01 → D = 0x26
- Opcode 0x03 → D = 0x05
- Opcode 0x04 → D = 0x3F
- Opcode 0x05 → Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 5. Kichik bytecode interpreter

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x5000 (virtual PC)
- BC = 0x0009 (bytecode uzunligi)
- D = 0x00 (virtual accumulator)
- SP = 0x9000

Bytecode instructionlari:

- 0x10: LOAD immediate
- 0x20: ADD immediate
- 0x30: XOR immediate
- 0x40: STORE
- 0xFF: STOP

LOAD, ADD va XOR instructionlaridan
keyin bitta operand keladi.

STORE virtual accumulatorni
0x6000 adresiga yozadi.

STORE va STOP operand olmaydi.

RAM:

```asm
DB 0x10, 0x05
DB 0x20, 0x03
DB 0x30, 0x0F
DB 0x40
DB 0xFF
DB 0xAA
```

### Vazifa

Bytecode interpreter yarat.

Opcode uchun handlerlar jadvalidan
foydalan.

Opcode qiymatlari ketma-ket emas.
Opcode mappingni o‘zing tashkil qil.

HL virtual program counter bo‘lsin.
BC qolgan bytecode uzunligini saqlasin.

Har bir o‘qilgan byte uchun:

- HL keyingi adresga o‘tsin.
- BC 1 ga kamaysin.

Operand yetishmasa yoki noma’lum
opcode uchrasa interpreter to‘xtasin.

STOP dan keyingi byte o‘qilmasin.

Status A registerida qaytarilsin:

- 0x00: STOP muvaffaqiyatli bajarildi.
- 0x01: noma’lum opcode.
- 0x02: operand yetishmaydi.
- 0x03: STOP kelmasdan oqim tugadi.

SP yakunda tiklansin.

### Kutiladigan natija

- D = 0x07
- (0x6000) = 0x07
- A = 0x00
- HL = 0x5008
- BC = 0x0001
- SP = 0x9000

0xAA qiymati o‘qilmaydi.

Qo‘shimcha testlar:

Har bir testda HL = 0x5000,
D = 0x00 va BC = oqim uzunligi.

Test 1:

```asm
DB 0x10, 0x09, 0x20
```

Natija:

- A = 0x02
- D = 0x09
- HL = 0x5003
- BC = 0x0000

Test 2:

```asm
DB 0x77
```

Natija:

- A = 0x01
- HL = 0x5001
- BC = 0x0000

Test 3:

```asm
DB 0x10, 0x03
```

Natija:

- A = 0x03
- D = 0x03
- HL = 0x5002
- BC = 0x0000

- [ ] Yechildi

### Yechim

```asm

```
