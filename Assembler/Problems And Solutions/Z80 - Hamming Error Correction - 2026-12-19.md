---
name: Z80 - Hamming Error Correction - 2026-12-19
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Hamming Error Correction

Sana: 2026-12-19

Hamming(7,4): pozitsiyalar 1–7, pozitsiya 1 byte bit 0 ga mos. Parity pozitsiyalari 1, 2, 4; data bitlari quyi bitdan boshlab 3, 5, 6, 7. Juft parity ishlatiladi. Bit 7 ishlatilmaydi. Ko‘pi bilan bitta bit xatosi mavjud.

Har masala mustaqil. Standart Z80 instructionlari ishlatilsin. Natijalarni hardcode qilma. Stack kerak bo‘lsa SP = 0x9000; dastur, stack va ma’lumotlar ustma-ust tushmasin. Ko‘rsatilmagan flaglar tekshirilmaydi.

## 1. Data bitlarini joylashtirish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x0B.

### Vazifa

Quyi 4 bitni tegishli data pozitsiyalariga joylashtir, parity bitlarini nol qil. B ga yoz, A saqlansin.

### Kutiladigan natija

B = 0x54. A = 0x00 testida B = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Parity bitlarini hisoblash

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0x54 (parity bitlari nol).

### Vazifa

Uchta parity bitini hisoblab, to‘liq kodni B ga yoz. A saqlansin.

### Kutiladigan natija

B = 0x55.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Syndrome hisoblash

Daraja: 3/5

### Boshlang‘ich qiymatlar

A = 0x45.

### Vazifa

Uch parity guruhini tekshir; xato pozitsiyasini B ga yoz (0 — xato yo‘q). A saqlansin.

### Kutiladigan natija

B = 0x05. A = 0x55 testida B = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Xatoni tuzatish va dekodlash

Daraja: 4/5

### Boshlang‘ich qiymatlar

A = 0x45.

### Vazifa

Syndrome orqali bitta xato bitni tuzat. B ga tuzatilgan kodni, C ga data nibble qiymatini yoz. Carry = 1 agar tuzatish bajarilgan bo‘lsa, aks holda 0. A saqlansin.

### Kutiladigan natija

B = 0x55, C = 0x0B, Carry = 1. A = 0x55 testida shu B va C, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Kodlangan blokni tiklash

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, DE = 0x5000, B = 4. RAM: 0x55, 0x45, 0x01, 0x7F.

### Vazifa

Har kodni tuzat va dekodla. Har ikki nibble uchun bitta byte yoz: birinchi nibble quyi, ikkinchisi yuqori. A ga tuzatilgan kodlar sonini yoz. B juft bo‘lishi shart; toq bo‘lsa Carry = 1, RAM va pointerlar saqlansin. Muvaffaqiyatda Carry = 0. B = 0 da o‘qima.

### Kutiladigan natija

0x5000 dan: 0xBB, 0xF0. A = 0x02, HL = 0x4004, DE = 0x5002, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```
