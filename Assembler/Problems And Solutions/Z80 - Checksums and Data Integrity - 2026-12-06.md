---
name: Z80 - Checksums and Data Integrity - 2026-12-06
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Checksum va ma’lumot yaxlitligi

Har masala mustaqil dastur. ORG 0x0000 dan boshla, HALT bilan yakunla. Tayyor natijani bevosita yuklama. Qo‘shimcha testlarni alohida bajar.

Barcha byte qiymatlar unsigned. Har bir masalada berilgan uzunlikdan tashqariga o‘qima.

## 1. XOR checksum

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0x12, 0x34, 0x56, 0x78; B = 4. Barcha byte'larning XOR checksumini A ga yoz; B = 0 bo‘lsa A = 0. RAM saqlansin.

### Kutiladigan natija

A = 0x08.

### Yechim

```asm

```

## 2. 8-bit additive checksum

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0xF0, 0x25, 0x03; B = 3. Yig‘indining pastki 8 bitini A ga yoz. B = 0 bo‘lsa A = 0.

### Kutiladigan natija

A = 0x18.

### Yechim

```asm

```

## 3. Checksum byte yaratish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0x10, 0x20, 0x35, 0x00. Dastlabki uch byte va checksum byte yig‘indisining pastki 8 biti nol bo‘lishi uchun to‘rtinchi byte'ni hisoblab yoz. Birinchi uch byte saqlansin.

### Kutiladigan natija

(0x4003) = 0x9B.

### Yechim

```asm

```

## 4. Paketni tekshirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 3, 0x10, 0x20, 0x35, 0x9B. Birinchi byte payload uzunligi (0–8), keyin payload va checksum. Faqat payload va checksum yig‘indisining pastki 8 biti nol bo‘lsa A = 1, aks holda A = 0. RAM saqlansin.

### Kutiladigan natija

A = 1; oxirgi byte 0x9A bo‘lsa A = 0. DB 0, 0 bo‘lsa A = 1.

### Yechim

```asm

```

## 5. Ikki blok uchun checksum jadvali

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0x01, 0x02, 0x03, 0x04, 0xFF, 0x80, 0x01, 0x02. B = 2 (blok soni), har blok 4 byte. Har blok uchun XOR checksum va 8-bit additive checksumni shu tartibda 0x5000 dan yoz. Source saqlansin; B = 0 bo‘lsa yozma.

### Kutiladigan natija

0x5000 dan: 0x04, 0x0A, 0x7C, 0x82.

### Yechim

```asm

```
