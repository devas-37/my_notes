---
name: Z80 - Bresenham Line Rasterization - 2026-12-23
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Bresenham Line Rasterization

Sana: 2026-12-23

Koordinatalar unsigned, ekran 16 × 16, har piksel bir byte. Qatorlar ketma-ket, stride 16. Chiziq uchlari ham chiziladi. Diagonal tanlashda xato chegaraga aynan teng bo‘lsa Y tomonga qadam qo‘yiladi (birinchi oktant uchun).

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Stack va dastur sinov RAM hududidan tashqarida bo‘lsin.

## 1. Koordinatadan piksel adresi

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 0x5000, B = 7 (X), C = 9 (Y), DE = 0x7777.

### Vazifa

Piksel adresini DE ga yoz. X yoki Y 15 dan katta bo‘lsa DE saqlansin, Carry = 1; aks holda Carry = 0. BC va HL saqlansin.

### Kutiladigan natija

DE = 0x5097, Carry = 0. B = 16 testida DE = 0x7777, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Chiziq yo‘nalishi

Daraja: 2/5

### Boshlang‘ich qiymatlar

B = 12 (X0), C = 3 (Y0), D = 5 (X1), E = 9 (Y1).

### Vazifa

Absolyut koordinata farqlarini H va L ga yoz. A bit 0 X kamayishini, bit 1 Y kamayishini bildirsin; qolgan bitlar nol. BC va DE saqlansin.

### Kutiladigan natija

H = 0x07, L = 0x06, A = 0x01. Bir xil nuqtalar testida HL = 0x0000, A = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Gorizontal chiziq

Daraja: 3/5

### Boshlang‘ich qiymatlar

B = 3 (X0), C = 5 (Y), D = 7 (X1), A = 0xA5. Framebuffer 0x5000 dan 256 byte, dastlab nol.

### Vazifa

Ikki uchni ham qo‘shib gorizontal chiziq chiz. X0 va X1 istalgan tartibda bo‘lishi mumkin. Chegaradan tashqari koordinatada yozma, Carry = 1; aks holda 0.

### Kutiladigan natija

0x5053–0x5057 = 0xA5; boshqa piksellar nol; Carry = 0. X0 = 7, X1 = 3 testida natija bir xil.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Birinchi oktant Bresenham

Daraja: 4/5

### Boshlang‘ich qiymatlar

B = 1 (X0), C = 2 (Y0), D = 7 (X1), E = 5 (Y1). Framebuffer 0x5000 dan 256 byte, dastlab nol.

### Vazifa

Faqat 0 ≤ Y1−Y0 ≤ X1−X0 bo‘lgan chiziqni butun sonli Bresenham algoritmi bilan chiz. Har pikselga 0x01 yoz. Yarim pikselga teng holatda Y ni oshir. A = chizilgan piksel soni. Noto‘g‘ri oktant yoki koordinatada A = 0, Carry = 1, yozma; aks holda Carry = 0.

### Kutiladigan natija

Piksellar: (1,2), (2,3), (3,3), (4,4), (5,4), (6,5), (7,5). Adreslar: 0x5021, 0x5032, 0x5033, 0x5044, 0x5045, 0x5056, 0x5057. A = 0x07, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Tik va teskari chiziqlar

Daraja: 5/5

### Boshlang‘ich qiymatlar

B = 8 (X0), C = 10 (Y0), D = 5 (X1), E = 4 (Y1). Framebuffer 0x5000 dan 256 byte, dastlab nol.

### Vazifa

Barcha oktantlarda ishlaydigan Bresenham routine yarat. Katta absolyut farqli o‘q bo‘yicha har qadamda silji; yarim pikselga teng holatda ikkinchi o‘q bo‘yicha target tomonga qadam qo‘y. Har pikselga 0x01 yoz. A = piksel soni; chegaradan tashqarida A = 0, Carry = 1, yozma; aks holda Carry = 0.

### Kutiladigan natija

Piksellar: (8,10), (7,9), (7,8), (6,7), (6,6), (5,5), (5,4). Adreslar: 0x50A8, 0x5097, 0x5087, 0x5076, 0x5066, 0x5055, 0x5045. A = 0x07, Carry = 0. Bir nuqta (0,0) testida faqat 0x5000 = 0x01, A = 0x01.

- [ ] Yechildi

### Yechim

```asm

```
