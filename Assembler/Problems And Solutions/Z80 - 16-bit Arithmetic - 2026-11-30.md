---
name: Z80 - 16-bit Arithmetic - 2026-11-30
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# 16-bit Arithmetic

Har bir masalani mustaqil dastur sifatida yoz. Dastur ORG 0x0000 dan boshlansin va HALT bilan yakunlansin. Natijani debugger orqali tekshir. Sonlar unsigned, agar boshqacha ko‘rsatilmagan bo‘lsa.

## 1. Masala

- [ ] Yechildi

HL=0x12FF, DE=0x0001. Ikkisini qo‘sh. Natija: HL=0x1300.

### Yechim

```asm

```

## 2. Masala

- [ ] Yechildi

HL=0x0100, DE=0x0001. Unsigned ayirishni bajar, boshlang‘ich Carry qiymatiga bog‘liq bo‘lmasin. Natija: HL=0x00FF.

### Yechim

```asm

```

## 3. Masala

- [ ] Yechildi

0x4000 dan boshlab DB 200,100,50,10. Barcha unsigned byte qiymatlarni 16-bit yig‘indiga aylantir. Natija: HL=0x0168.

### Yechim

```asm

```

## 4. Masala

- [ ] Yechildi

HL=0xFFFF, DE=0x0001. Qo‘shish natijasini HL ga, overflow (Carry) qiymatini B ga 0 yoki 1 shaklida yoz. Natija: HL=0x0000, B=1.

### Yechim

```asm

```

## 5. Masala

- [ ] Yechildi

0x4000 va 0x4002 adreslarida little-endian 16-bit sonlar 0x1234 va 0x4321 joylashgan. Ularni qo‘shib 0x5000 ga little-endian shaklda yoz. Natija: 0x5000=0x55, 0x5001=0x55.

### Yechim

```asm

```
