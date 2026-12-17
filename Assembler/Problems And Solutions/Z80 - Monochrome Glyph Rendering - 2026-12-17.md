---
name: Z80 - Monochrome Glyph Rendering - 2026-12-17
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Monoxrom shrift va glyph chizish

Sana: 2026-12-17

Har bir glyph qatori 8 piksel, bit 7 chapdagi piksel. 1 — yonadi, 0 — o‘chiq. RAM modeli, real video qurilma talab qilinmaydi.

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan flaglar tekshirilmaydi. Testlarni boshlang‘ich holatdan bajar.

## 1. Glyph qatorini akslantirish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x96.

### Vazifa

Bitlar tartibini chapdan o‘ngga teskari qil. Natija B ga, A saqlansin.

### Kutiladigan natija

B = 0x69. Qo‘shimcha: A = 0x80 → B = 0x01; A = 0x00 → B = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Shaffof glyph qatori

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0xA0 (fon), B = 0x36 (glyph), C = 0x0F (ruxsat maskasi).

### Vazifa

Faqat maska ruxsat bergan yonuvchi glyph piksellarini fonga qo‘sh. Fonning boshqa bitlarini saqla. Natija D ga; A, B, C saqlansin.

### Kutiladigan natija

D = 0xA6. C = 0x00 bo‘lsa D = 0xA0.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Glyphni vertikal akslantirish

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x4000, DE = 0x4100, B = 4. Manba: 0x18, 0x24, 0x42, 0x7E.

### Vazifa

B qatorni teskari qator tartibida manzilga yoz, qator ichidagi bitlar o‘zgarmasin. Manba saqlansin. B = 0 bo‘lsa o‘qish va yozish bo‘lmasin.

### Kutiladigan natija

0x4100 dan: 0x7E, 0x42, 0x24, 0x18. DE = 0x4104.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Bayt chegarasidan o‘tuvchi glyph

Daraja: 3/5

### Boshlang‘ich qiymatlar

A = 0xB3, B = 3 (o‘ngga siljish, 0–7), HL = 0x4200. RAM: 0x80, 0x01.

### Vazifa

Glyphni ikki qo‘shni ekran baytiga joylashtir: chapdagi bit 7 dan B piksel o‘ngga siljit, fon bilan OR qil. A va B saqlansin, boshqa RAMga yozma.

### Kutiladigan natija

0x4200 dan: 0x96, 0x61. B = 0 testida boshlang‘ich fon bilan natija 0xB3, 0x01.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Stride bilan shaffof glyph chizish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4300 (glyph: 0x81, 0x42, 0x24), DE = 0x5000, B = 3 (qatorlar), C = 2 (siljish). Ekran stride 4 byte; 12 byte fonning hammasi 0x00.

### Vazifa

Har qatorni C piksel o‘ngga siljitib, ikki qo‘shni ekran baytiga OR bilan yoz. Keyingi qator 4 byte keyin boshlanadi. C 0–7; B = 0 bo‘lsa hech narsa o‘qima yoki yozma. Manba saqlansin.

### Kutiladigan natija

0x5000 dan: 0x20, 0x40, 0x00, 0x00, 0x10, 0x80, 0x00, 0x00, 0x09, 0x00, 0x00, 0x00. HL = 0x4303, DE = 0x500C.

- [ ] Yechildi

### Yechim

```asm

```
