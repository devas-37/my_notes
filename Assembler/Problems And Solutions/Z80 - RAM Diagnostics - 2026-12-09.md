---
name: Z80 - RAM Diagnostics - 2026-12-09
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# RAM diagnostikasi

Sana: 2026-12-09

Test qilinadigan RAM hududida dastur kodi
va stack joylashmagan bo‘lishi kerak. Yozuvchi testlar eski ma’lumotni o‘zgartiradi; faqat test uchun ajratilgan, saqlash shart bo‘lmagan RAMda ishlat.

## 1. Xotiradagi xato bitlarni aniqlash

Daraja: 1/5

### Boshlang‘ich qiymatlar

- A = 0xAA (kutilgan qiymat)
- B = 0xA2 (RAMdan o‘qilgan qiymat)

### Vazifa

Ikki qiymatni taqqoslab, faqat farq qiladigan
bitlari 1 bo‘lgan maskani C registeriga yoz.

### Kutiladigan natija

- C = 0x08
- Xato bit: 3

- [ ] Yechildi

### Yechim

```asm

```

## 2. Checkerboard pattern

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x4000
- B = 8

### Vazifa

RAMga navbat bilan 0xAA va 0x55 yoz.
Jami B ta byte yozilsin.
B = 0 bo‘lsa RAMga yozilmasin.

### Kutiladigan natija

0x4000 dan boshlab:

0xAA, 0x55, 0xAA, 0x55,
0xAA, 0x55, 0xAA, 0x55

- HL = 0x4008

- [ ] Yechildi

### Yechim

```asm

```

## 3. Birinchi xato adresini aniqlash

Daraja: 3/5

### Boshlang‘ich qiymatlar

0x4000 dan boshlab RAM qiymatlari:

0xAA, 0x55, 0xAA, 0x51,
0xAA, 0x55, 0xAA, 0x55

- HL = 0x4000
- B = 8

### Vazifa

RAMdagi qiymatlarni checkerboard pattern
bilan taqqosla.

Birinchi xato topilganda tekshirishni to‘xtat.
HL xato adresini, A xato bitlar maskasini
ko‘rsatsin. Carry = 1 bo‘lsin.

Xato bo‘lmasa Carry = 0 bo‘lsin.
B = 0 holatini ham hisobga ol.

### Kutiladigan natija

- HL = 0x4003
- A = 0x04
- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 4. Walking-one data bus testi

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0x5000
- A = 0x01
- C = 0x00

### Vazifa

Bitta RAM katagiga ketma-ket quyidagi
qiymatlarni yoz va qayta o‘qi:

0x01, 0x02, 0x04, 0x08,
0x10, 0x20, 0x40, 0x80

Har bir testdagi farqli bitlarni C
registeridagi umumiy xato maskasiga qo‘sh.

Barcha 8 ta test bajarilishi kerak.

### Kutiladigan natija

Sog‘lom RAM:
- C = 0x00

Agar D3 doim 0 bo‘lsa:
- C = 0x08

Agar D3 va D5 doim 0 bo‘lsa:
- C = 0x28

- [ ] Yechildi

### Yechim

```asm

```

## 5. Address aliasing testi

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4000
- DE = 0x4008
- Ikkala adres RAM hududida.
- Dastlabki RAM qiymatlari noma’lum.

### Vazifa

Ikki adres bir xil fizik RAM katagiga
murojaat qilayotganini tekshir.

Avval 0x4000 adresiga 0xAA yoz.
Keyin 0x4008 adresiga 0x55 yoz.
Ikkala adresni qayta o‘qi.

A registerida test statusini qaytar:

- 0x00: ikkala qiymat to‘g‘ri.
- 0x01: ikkala adresdan 0x55 o‘qildi.
- 0x02: boshqa nomuvofiqlik.

### Kutiladigan natija

Sog‘lom address bus:

- (0x4000) = 0xAA
- (0x4008) = 0x55
- A = 0x00

Agar A3 liniyasi doim 0 bo‘lsa:

- (0x4000) = 0x55
- (0x4008) = 0x55
- A = 0x01

0x01 natijasi address aliasingga ishora
qiladi, lekin nosozlik sababini yakka
o‘zi to‘liq isbotlamaydi.

- [ ] Yechildi

### Yechim

```asm

```
