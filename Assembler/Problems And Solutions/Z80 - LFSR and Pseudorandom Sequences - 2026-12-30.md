---
name: Z80 - LFSR and Pseudorandom Sequences - 2026-12-30
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# LFSR and Pseudorandom Sequences

Sana: 2026-12-30

Har masala mustaqil. Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. RAM diapazonlari yetarli va stack bilan kesishmaydi. I2C mashqlarida haqiqiy portga yozish talab qilinmaydi.

## 1. 8-bit LFSR qadami

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0xB3.

### Vazifa

Galois LFSR: o‘ngga bir bit siljit; eski bit 0 bir bo‘lsa 0xB8 bilan XOR qil. Natija A ga, eski bit 0 Carry ga. Nol holat ham shu qoida bilan ishlasin.

### Kutiladigan natija

A = 0xE1, Carry = 1. A = 0x02 bo‘lsa A = 0x01, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Ketma-ket holatlar

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0x01, B = 5, HL = 0x4000.

### Vazifa

B marta avvalgi masala qoidasida LFSR yangila, har yangi holatni RAMga yoz. B = 0 bo‘lsa yozma. B saqlansin, HL keyingi adresga o‘tsin.

### Kutiladigan natija

RAM: 0xB8, 0x5C, 0x2E, 0x17, 0xB3. A = 0xB3, HL = 0x4005.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Davr uzunligini topish

Daraja: 3/5

### Boshlang‘ich qiymatlar

A = 0x01, HL = 0x0000.

### Vazifa

8-bit LFSR qoidasida boshlang‘ich holatga birinchi qaytishgacha qadamlarni HL da sana. A = 0 bo‘lsa HL = 0, Carry = 1. A saqlansin; boshqa holatda Carry = 0.

### Kutiladigan natija

HL = 0x00FF, A = 0x01, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 4. 16-bit LFSR

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0xACE1, DE = 0x5000, B = 4.

### Vazifa

16-bit Galois LFSR: o‘ngga siljit, eski bit 0 bir bo‘lsa 0xB400 bilan XOR qil. Har yangi holatni little-endian tartibida yoz. B = 0 bo‘lsa yozma. B saqlansin.

### Kutiladigan natija

RAM: 0x70, 0xE2, 0x38, 0x71, 0x9C, 0x38, 0x4E, 0x1C. HL = 0x1C4E, DE = 0x5008.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Chegaralangan tasodifiy indeks

Daraja: 5/5

### Boshlang‘ich qiymatlar

A = 0x01, B = 10, HL = 0x6000, C = 5.

### Vazifa

8-bit LFSR bilan har urinishda yangi holat ol. Holatdan 1 ayirib 0–254 qiymat hosil qil. B ga qoldiqsiz bo‘linadigan eng katta 255 dan oshmaydigan chegarani hisobla; qiymat chegaradan kichik bo‘lsa B ga bo‘lish qoldig‘ini RAMga yoz, aks holda tashla. C ta indeks yoz. B = 0 yoki A = 0 bo‘lsa Carry = 1 va RAM o‘zgarmasin. B va C saqlansin. DE urinishlar soni (16-bit), HL keyingi adres, A oxirgi holat. C = 0 bo‘lsa urinish yo‘q.

### Kutiladigan natija

RAM: 0x03, 0x01, 0x05, 0x02, 0x08. A = 0xB3, DE = 0x0005, HL = 0x6005, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```
