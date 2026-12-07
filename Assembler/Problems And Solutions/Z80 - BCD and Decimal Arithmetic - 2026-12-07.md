---
name: Z80 - BCD and Decimal Arithmetic - 2026-12-07
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# BCD va o‘nlik arifmetika

**Sana:** 07.12.2026

Packed BCD formatida har bir nibble bitta o‘nlik raqamni bildiradi. Masalan, 0x42 — 42. Barcha kirish BCD qiymatlari valid, agar alohida aytilmagan bo‘lsa.

Har bir masalani ORG 0x0000 dan boshlanadigan mustaqil dastur sifatida yoz va HALT bilan yakunla. Har testni alohida boshlang‘ich holatdan bajar.

## 1. BCD ni tekshirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** A=0x79; ikkinchi test A=0x8A; uchinchi test A=0x00.

**Vazifa:** Ikkala nibble ham 0–9 oralig‘ida bo‘lsa B=1, aks holda B=0. A ni saqla.

**Kutiladigan natija:** Mos ravishda B=1, B=0, B=1; A o‘zgarmaydi.

### Yechim

```asm

```

## 2. BCD qo‘shish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** A=0x27, B=0x35.

**Vazifa:** Ikki packed BCD sonni qo‘sh, natijani A ga BCD formatida yoz. DAA instructionidan foydalan.

**Kutiladigan natija:** A=0x62, Carry=0.

### Yechim

```asm

```

## 3. BCD qo‘shishda yuzlik

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** A=0x78, B=0x46.

**Vazifa:** BCD yig‘indining oxirgi ikki raqamini A ga, yuzlikni C ga 0 yoki 1 sifatida yoz.

**Kutiladigan natija:** A=0x24, C=1.

### Yechim

```asm

```

## 4. BCD ayirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** A=0x52, B=0x19.

**Vazifa:** B ni A dan ayir, DAA yordamida natijani BCD formatida qaytar. Boshlang‘ich Carry ahamiyatsiz bo‘lsin.

**Kutiladigan natija:** A=0x33, Carry=0.

### Yechim

```asm

```

## 5. To‘rt raqamli BCD yig‘indi

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4000 dan boshlab DB 0x85, 0x19, 0x27, 0x08. Birinchi ikki byte 1985, keyingi ikki byte 827; pastki ikki raqam birinchi joylashgan.

**Vazifa:** Ikki sonni packed BCD formatida qo‘sh. 0x5000 va 0x5001 ga pastki va yuqori BCD byte yoz; C ga o‘n minglikni yoz. Qo‘shimcha test: 9999 + 1.

**Kutiladigan natija:** 0x5000=0x12, 0x5001=0x28, C=0 (2812). Qo‘shimcha testda ikkala byte 0x00, C=1.

### Yechim

```asm

```
