---
name: Z80 - Gray Code and Rotary Encoders - 2026-12-26
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Gray Code and Rotary Encoders

Sana: 2026-12-26

Har masala mustaqil. Natijani hardcode qilma. Dastur ORG 0x0000 dan boshlansin va HALT bilan yakunlansin. Ko‘rsatilmagan flaglar tekshirilmaydi. RAM manba ma’lumotlari saqlansin.

## 1. Binary qiymatni Gray kodga aylantirish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x0D.

### Vazifa

8-bit unsigned qiymatni reflected Gray formatiga aylantir (binary XOR binary bir bit o‘ngga siljitilgan). Natija B da, A saqlansin.

### Kutiladigan natija

B = 0x0B. Qo‘shimcha: A = 0xFF → B = 0x80; A = 0x00 → B = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Gray kodni dekodlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0xB7.

### Vazifa

8-bit reflected Gray kodni unsigned binary qiymatga aylantir. B ga yoz, A saqlansin.

### Kutiladigan natija

B = 0xDA. Qo‘shimcha: A = 0x80 → B = 0xFF.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Encoder o‘tishini aniqlash

Daraja: 3/5

### Boshlang‘ich qiymatlar

B = 0x01, C = 0x03.

### Vazifa

Ikki bitli encoder ketma-ketligi 0x00, 0x01, 0x03, 0x02, 0x00. B eski, C yangi holat. Oldinga o‘tishda A = 0x01, orqaga A = 0xFF, o‘zgarmasa A = 0x00, noqonuniy o‘tishda A = 0x80. B va C saqlansin. 3 dan katta holat ham noqonuniy.

### Kutiladigan natija

A = 0x01. Qo‘shimcha: B = 0x00, C = 0x02 → A = 0xFF; C = 0x03 → A = 0x80; C = 0x00 → A = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Encoder pozitsiyasini yig‘ish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 8, C = 0x00, DE = 0x0000. RAM: 0x01, 0x03, 0x02, 0x00, 0x02, 0x03, 0x00, 0x01.

### Vazifa

Har sample uchun oldingi masaladagi o‘tish qoidasini qo‘lla. DE signed 16-bit pozitsiya (modulo 65536), noqonuniy o‘tishlar soni A da. Noqonuniy o‘tishda pozitsiya o‘zgarmasin, lekin yangi holat keyingi sample uchun eski holat bo‘lsin. B nol bo‘lsa o‘qima. Barcha sample 0–3 oralig‘ida.

### Kutiladigan natija

DE = 0x0003, A = 0x01, C = 0x01, HL = 0x4008, B = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 5. To‘liq detent hodisalari

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, DE = 0x5000, B = 12. RAM: 0x01, 0x03, 0x02, 0x00, 0x01, 0x00, 0x02, 0x03, 0x01, 0x00, 0x01, 0x03. Eski holat va signed qadam yig‘indisi dastlab 0.

### Vazifa

Har qonuniy o‘tishda yig‘indini ±1 ga o‘zgartir. +4 bo‘lsa 0x01, −4 bo‘lsa 0xFF yoz va yig‘indini nol qil. Noqonuniy o‘tishda yig‘indini nol qil, yangi holatni qabul qil. Destination sig‘imi B byte. A hodisalar soni, C yakuniy signed qadam yig‘indisi. B nol bo‘lsa o‘qima va yozma.

### Kutiladigan natija

Destination: 0x01, 0xFF. A = 0x02, C = 0x02, HL = 0x400C, DE = 0x5002, B = 0x00.

- [ ] Yechildi

### Yechim

```asm

```
