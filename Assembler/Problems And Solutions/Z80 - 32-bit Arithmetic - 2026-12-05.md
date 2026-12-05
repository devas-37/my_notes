---
name: Z80 - 32-bit Arithmetic - 2026-12-05
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# 32-bit unsigned arifmetika

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla va HALT bilan yakunla. Boshlang‘ich qiymatlarni yukla; tayyor natijani bevosita yuklama. Qo‘shimcha testlarni alohida bajar. DE:HL formatida DE yuqori, HL pastki 16 bit.

## 1. 16-bit sonni 32-bitga kengaytirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

HL = 0xFEDC, DE = 0xABCD. HL dagi unsigned sonni DE:HL formatiga kengaytir (DE yuqori word).

### Kutiladigan natija

DE = 0x0000, HL = 0xFEDC.

### Yechim

```asm

```

## 2. 32-bit qo‘shishda overflow

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 0xFE, 0xFF, 0xFF, 0xFF; 0x4004 dan DB 0x05, 0x00, 0x00, 0x00. Ikki little-endian unsigned sonni qo‘sh; natijani 0x5000 dan yoz va yakuniy Carry ni B ga 0 yoki 1 sifatida saqla.

### Kutiladigan natija

0x5000 dan: 0x03, 0x00, 0x00, 0x00; B = 1.

### Yechim

```asm

```

## 3. 32-bit ayirishda borrow

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0x00, 0x00, 0x00, 0x00; 0x4004 dan DB 0x02, 0x00, 0x00, 0x00. Birinchidan ikkinchisini ayir, boshlang‘ich Carry ta’sir qilmasin. Natijani 0x5000 dan little-endian yoz, yakuniy borrow ni B ga yoz.

### Kutiladigan natija

0x5000 dan: 0xFE, 0xFF, 0xFF, 0xFF; B = 1.

### Yechim

```asm

```

## 4. 32-bit mantiqiy o‘ngga siljitish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

DE = 0x8001, HL = 0x0003. DE:HL unsigned sonini bir bit o‘ngga siljit, yuqori bitga nol kiritsin. Chiqib ketgan bitni Carry da qoldir.

### Kutiladigan natija

DE = 0x4000, HL = 0x8001, Carry = 1.

### Yechim

```asm

```

## 5. 32-bit unsigned taqqoslash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0xFF, 0xFF, 0x01, 0x00; 0x4004 dan DB 0x00, 0x00, 0x02, 0x00. Ikki little-endian sonni taqqosla. Birinchi kichik bo‘lsa A = 0, teng bo‘lsa A = 1, katta bo‘lsa A = 2. RAM o‘zgarmasin.

### Kutiladigan natija

A = 0. Qo‘shimcha: operandlar almashsa A = 2; ikkalasi teng bo‘lsa A = 1.

### Yechim

```asm

```
