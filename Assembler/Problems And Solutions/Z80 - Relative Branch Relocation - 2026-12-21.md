---
name: Z80 - Relative Branch Relocation - 2026-12-21
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Nisbiy sakrash va kod relokatsiyasi

Sana: 2026-12-21

Har bir masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar tekshirilmaydi. Kod, stack va sinov ma’lumotlari ustma-ust tushmasin. Patch qilinadigan kod faqat sinov RAMida joylashadi.

## 1. JR target adresini hisoblash

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 0x2000 (JR opcode adresi), A = 0xF6 (signed displacement).

### Vazifa

Ikki byte uzunlikdagi JR instructionining target adresini DE ga hisobla. HL va A saqlansin. Adres 16-bit bo‘yicha aylanadi.

### Kutiladigan natija

DE = 0x1FF8. A = 0x7F bo‘lsa DE = 0x2081; HL = 0xFFFF, A = 0xFE bo‘lsa DE = 0xFFFF.

- [ ] Yechildi

### Yechim

```asm

```

## 2. JR displacement yaratish

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x2100 (opcode adresi), DE = 0x2082 (target), A = 0x55.

### Vazifa

Targetga JR orqali yetish mumkinligini tekshir. Keyingi instructionga nisbatan signed 8-bit offsetni A ga yoz. Carry = 0; sig‘masa Carry = 1 va A saqlansin. HL va DE saqlansin. Adreslar 16-bit bo‘yicha aylanadi.

### Kutiladigan natija

A = 0x80, Carry = 0. DE = 0x2081 bo‘lsa A = 0x55, Carry = 1. DE = 0x2181 bo‘lsa A = 0x7F, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Absolyut adresni relokatsiya qilish

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x2400 (eski baza), DE = 0x5000 (yangi baza), BC = 0x247A (eski target).

### Vazifa

256 byte kod blokidagi targetni yangi bazaga ko‘chir. Natijani BC ga yoz. Target eski blok ichida bo‘lmasa BC saqlansin va Carry = 1; aks holda Carry = 0. HL va DE saqlansin. Bloklar adres chegarasidan o‘tmaydi.

### Kutiladigan natija

BC = 0x507A, Carry = 0. BC = 0x2500 bo‘lsa BC saqlanadi, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Relokatsiya jadvali bilan patch

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000 (kod), DE = 0x1000 (relokatsiya delta), IX = 0x5000 (offsetlar), B = 2. Kod: 0x21, 0x34, 0x20, 0xCD, 0x78, 0x20, 0xC9. Jadval: 0x01, 0x04.

### Vazifa

Jadvaldagi har offset kod ichidagi little-endian 16-bit operand boshini bildiradi. Har operandga delta qo‘sh (16-bit modulo). Opcode va boshqa bytelarni o‘zgartirma. Jadval valid, operandlar ustma-ust tushmaydi. B = 0 bo‘lsa yozma. HL, DE va IX saqlansin.

### Kutiladigan natija

Kod: 0x21, 0x34, 0x30, 0xCD, 0x78, 0x30, 0xC9. Jadval o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. JR patch jadvalini atomar tekshirish

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000 (8 byte kod), IX = 0x5000 (jadval), B = 2. Kod: 0x18, 0x00, 0x00, 0x00, 0x20, 0x00, 0x00, 0xC9. Jadval recordi: opcode offset, target low, target high. Jadval: 0x00, 0x07, 0x40, 0x04, 0x00, 0x40.

### Vazifa

Har record uchun opcode offset 0–6 ichida, opcode 0x18 yoki 0x20 ekanini va target signed 8-bit displacementga sig‘ishini tekshir. Barcha recordlar valid bo‘lgandagina displacement bytelarini patch qil. Recordlar opcode va operand joylari bo‘yicha ustma-ust tushmaydi. B = 0 bo‘lsa muvaffaqiyat, o‘qish va yozish yo‘q. Carry = 0 muvaffaqiyat, 1 xato. HL, IX, B saqlansin.

### Kutiladigan natija

Kod: 0x18, 0x05, 0x00, 0x00, 0x20, 0xFA, 0x00, 0xC9. Carry = 0. Ikkinchi target 0x4200 bo‘lsa Carry = 1 va dastlabki kodning barcha bytelari saqlanadi.

- [ ] Yechildi

### Yechim

```asm

```
