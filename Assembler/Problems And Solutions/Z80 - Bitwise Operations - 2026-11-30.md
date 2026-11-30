---
name: Z80 - Bitwise Operations - 2026-11-30
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Bitwise Operations

Har bir masalani mustaqil dastur sifatida yoz. Dastur ORG 0x0000 dan boshlansin va HALT bilan yakunlansin. Natijani debugger orqali tekshir. Sonlar unsigned, agar boshqacha ko‘rsatilmagan bo‘lsa.

## 1. Masala

- [ ] Yechildi

A = 0xB4. A ning 0-bitini 1, 7-bitini 0 qil, boshqa bitlarni saqla. Natija: A=0x35.

### Yechim

```asm

```

## 2. Masala

- [ ] Yechildi

A=0xA6. Faqat yuqori nibble'ni ajratib, pastki nibble o‘rniga ko‘chir. Natija: A=0x0A.

### Yechim

```asm

```

## 3. Masala

- [ ] Yechildi

A=0x96. Barcha bitlarni teskari qiymatga almashtir. Natija: A=0x69.

### Yechim

```asm

```

## 4. Masala

- [ ] Yechildi

A=0xB5. A dagi 1 bitlar sonini B ga yoz. Natija: B=5.

### Yechim

```asm

```

## 5. Masala

- [ ] Yechildi

0x4000 dan boshlab DB 0x81,0x02,0xFF,0x40,0x00. 7-biti 1 bo‘lgan elementlar sonini C ga yoz. Natija: C=2.

### Yechim

```asm

```
