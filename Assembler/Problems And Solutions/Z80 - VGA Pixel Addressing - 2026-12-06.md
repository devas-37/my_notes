---
name: Z80 - VGA Pixel Addressing - 2026-12-06
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# VGA framebuffer va piksel adreslari

Har masala mustaqil dastur. ORG 0x0000 dan boshla, HALT bilan yakunla. Tayyor natijani bevosita yuklama. Qo‘shimcha testlarni alohida bajar.

320×240, 4-bit rangli packed framebuffer modeli: har byte ikki piksel, juft x yuqori nibble, toq x pastki nibble. Bu RAMdagi kichik testlar, real VGA talab qilinmaydi. Framebuffer bazasi 0x2000, stride 160 byte.

## 1. Piksel rangini birlashtirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 0x03, C = 0x0C. B chap, C o‘ng piksel rangi. Ikkalasini bitta bytega birlashtirib A ga yoz; B va C saqlansin.

### Kutiladigan natija

A = 0x3C.

### Yechim

```asm

```

## 2. Pikselni o‘zgartirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x2000 da 0xA5 saqlangan. B = 0x07. Faqat o‘ng pikselni B rangiga almashtir, chap piksel saqlansin.

### Kutiladigan natija

(0x2000) = 0xA7.

### Yechim

```asm

```

## 3. Qator boshlanishini hisoblash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 3 (y koordinatasi). Framebuffer qatorining boshlanish adresini HL ga hisobla. B = 0 holatini ham tekshir.

### Kutiladigan natija

HL = 0x21E0; B = 0 bo‘lsa HL = 0x2000.

### Yechim

```asm

```

## 4. Piksel adresi va nibble

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

BC = 319 (x), D = 2 (y). HL ga piksel joylashgan byte adresini, A ga nibble indeksini yoz: 0 yuqori, 1 pastki. Koordinatalar valid.

### Kutiladigan natija

HL = 0x21DF, A = 1. BC = 0, D = 0 bo‘lsa HL = 0x2000, A = 0.

### Yechim

```asm

```

## 5. Gorizontal chiziq

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x2000 dan DB 0x12, 0x34, 0x56, 0x78. B = 1 (boshlang‘ich x), C = 5 (piksel soni), D = 0x0E (rang). y = 0. Ketma-ket C ta pikselni D rangiga bo‘ya; boshqa piksellarni saqla. B + C 8 dan oshmaydi; C = 0 bo‘lsa yozma.

### Kutiladigan natija

0x2000 dan: 0x1E, 0xEE, 0xEE, 0x78. C = 0 testida boshlang‘ich byte'lar saqlanadi.

### Yechim

```asm

```
