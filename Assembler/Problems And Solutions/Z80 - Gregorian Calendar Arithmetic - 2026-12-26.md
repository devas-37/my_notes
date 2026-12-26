---
name: Z80 - Gregorian Calendar Arithmetic - 2026-12-26
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Gregorian Calendar Arithmetic

Sana: 2026-12-26

Har masala mustaqil. Natijani hardcode qilma. Dastur ORG 0x0000 dan boshlansin va HALT bilan yakunlansin. Ko‘rsatilmagan flaglar tekshirilmaydi. RAM manba ma’lumotlari saqlansin.

## 1. Kabisa yilini aniqlash

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 2000 (decimal).

### Vazifa

Gregorian qoidasiga ko‘ra yil 4 ga bo‘linsa kabisa, ammo 100 ga bo‘linadigan yil faqat 400 ga ham bo‘linsa kabisa. A = 1 yoki 0; HL saqlansin. Yil 1–9999.

### Kutiladigan natija

A = 0x01. Qo‘shimcha: 1900 → 0x00; 2024 → 0x01; 2026 → 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Oy uzunligini aniqlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 2024, B = 2.

### Vazifa

Oy kunlari sonini A ga yoz. B 1–12 bo‘lmasa A = 0, Carry = 1; aks holda Carry = 0. HL va B saqlansin. Yil 1–9999.

### Kutiladigan natija

A = 29, Carry = 0. Qo‘shimcha: 2026, 2 → 28; 2026, 4 → 30; 2026, 13 → 0, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Yil ichidagi kun tartibi

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 2024, B = 3, C = 1, DE = 0x7777.

### Vazifa

Sanani tekshir va yil boshidan boshlab 1 asosli kun tartibini DE ga yoz. Xatoda DE saqlansin, Carry = 1. Muvaffaqiyatda Carry = 0. HL va BC saqlansin. Yil 1–9999.

### Kutiladigan natija

DE = 0x003D, Carry = 0. Qo‘shimcha: 2026, 12, 31 → 0x016D; 2024, 12, 31 → 0x016E; 2026, 2, 29 → DE = 0x7777, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Keyingi sanaga o‘tish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 2024, B = 2, C = 29.

### Vazifa

HL yil, B oy, C kun. Sanani tekshir va bir kun oldinga o‘tkaz. Yil 1–9999. Xatoda yoki 9999-yil oxirida barcha uch qiymat saqlansin, Carry = 1. Aks holda Carry = 0.

### Kutiladigan natija

HL = 2024, B = 3, C = 1, Carry = 0. Qo‘shimcha: 2026, 12, 31 → 2027, 1, 1; 2026, 2, 29 → o‘zgarmaydi, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Sana oralig‘ini hisoblash

Daraja: 5/5

### Boshlang‘ich qiymatlar

0x4000 da DW 2024; DB 2, 28. 0x4004 da DW 2025; DB 3, 1. DE = 0x7777.

### Vazifa

Ikki Gregorian sana orasidagi kunlar farqini DE ga unsigned yoz (boshlanish kuni hisoblanmaydi). Yillar 2000–2099. Sanalarni tekshir; ikkinchi sana oldin bo‘lsa yoki sana noto‘g‘ri bo‘lsa DE saqlansin, Carry = 1. Aks holda Carry = 0. RAM saqlansin. Har kun uchun alohida sikl ishlatma.

### Kutiladigan natija

DE = 0x016F, Carry = 0. Qo‘shimcha: bir xil sana → 0x0000; 2024-02-28 dan 2024-03-01 gacha → 0x0002; teskari tartib → DE = 0x7777, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```
