---
name: Z80 - Polynomial Evaluation - 2027-01-02
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Polynomial Evaluation

Sana: 2027-01-02

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. RAM manba va destination kesishmaydi.

## 1. Chiziqli funksiya

Daraja: 1/5

### Boshlang‘ich qiymatlar

B=0x07, C=0x09, A=0x05.

### Vazifa

Unsigned y=B*x+C, x=A. Natija HL da, BC va A saqlansin.

### Kutiladigan natija

HL=0x002C.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Kvadrat polinom

Daraja: 2/5

### Boshlang‘ich qiymatlar

B=0x03, C=0x05, D=0x07, A=0x0C.

### Vazifa

Unsigned y=B*x*x+C*x+D. Horner shaklidan foydalan. Natija 24-bit E:HL da, E yuqori byte. A, B, C, D saqlansin.

### Kutiladigan natija

E=0x00, HL=0x01F3.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Modular polinom

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL=0x4000, B=4, A=0x13. Koeffitsiyentlar yuqori darajadan boshlab: 0x07, 0xA2, 0x05, 0xF1.

### Vazifa

Horner usulida polinomni modulo 256 hisobla. Natija C da. A, HL, B va manba saqlansin. B=0 bo‘lsa C=0.

### Kutiladigan natija

C=0x4F.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Polinom va hosila

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL=0x4000, B=4, A=0x03. Koeffitsiyentlar: 0x02, 0x04, 0x06, 0x08.

### Vazifa

Unsigned polinom va uning formal hosilasini bir yurishda Horner usuli bilan hisobla. Natija DE, hosila IX. Har ikkisi modulo 65536. B=0 bo‘lsa ikkalasi nol. Manba saqlansin.

### Kutiladigan natija

DE=0x0074, IX=0x0054.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Jadval yaratish

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL=0x4000, DE=0x5000, B=3, C=5. Koeffitsiyentlar: 0x03, 0x02, 0x01. Destination 10 byte.

### Vazifa

B ta unsigned koeffitsiyentdan polinomni x=0 dan C-1 gacha hisobla. Har natija modulo 65536, little-endian. B=0 bo‘lsa nol polinom, C=0 bo‘lsa hech narsa yozma. A=yozilgan qiymatlar soni, DE=keyingi adres. Manba saqlansin.

### Kutiladigan natija

16-bit natijalar: 0x0001, 0x0006, 0x0011, 0x0022, 0x0039; A=0x05, DE=0x500A.

- [ ] Yechildi

### Yechim

```asm

```
