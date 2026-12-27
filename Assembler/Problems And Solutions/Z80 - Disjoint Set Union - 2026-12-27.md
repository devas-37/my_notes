---
name: Z80 - Disjoint Set Union - 2026-12-27
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Disjoint Set Union

Sana: 2026-12-27

Har bir masala mustaqil. Parent jadvali 0x4000 da, 8 ta element (indeks 0–7). Root o‘ziga ishora qiladi. Qiymatlar unsigned. Jadval to‘g‘ri deb olinadi, faqat 5-masalada buzilgan jadval ham tekshiriladi. Ko‘rsatilmagan register va flaglar erkin. Natijalarni hardcode qilma.

## 1. Root ekanini tekshirish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A=0x03, HL=0x4000. Jadval: 0x00,0x00,0x01,0x03,0x03,0x04,0x06,0x06.

### Vazifa

A indeksidagi element root bo‘lsa B=1, aks holda B=0. A va HL saqlansin; jadval o‘zgarmasin.

### Kutiladigan natija

B=1. Qo‘shimcha: A=0x02 → B=0.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Rootgacha yurish

Daraja: 2/5

### Boshlang‘ich qiymatlar

A=0x05, HL=0x4000. Jadval: 0x00,0x00,0x01,0x03,0x03,0x04,0x06,0x06.

### Vazifa

A elementining root indeksini B ga, rootgacha o‘tishlar sonini C ga yoz. A va HL saqlansin; jadval o‘zgarmasin.

### Kutiladigan natija

B=0x03, C=0x02. Qo‘shimcha: A=0x06 → B=0x06, C=0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Bir guruhga tegishlilik

Daraja: 3/5

### Boshlang‘ich qiymatlar

B=0x02, C=0x01, HL=0x4000. Jadval: 0x00,0x00,0x01,0x03,0x03,0x04,0x06,0x06.

### Vazifa

Ikkala indeksning rootini top. Bir xil bo‘lsa A=1, aks holda A=0. BC va HL saqlansin; jadval o‘zgarmasin.

### Kutiladigan natija

A=1. Qo‘shimcha: B=0x02, C=0x05 → A=0.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Union va path compression

Daraja: 4/5

### Boshlang‘ich qiymatlar

B=0x02, C=0x05, HL=0x4000. Jadval: 0x00,0x00,0x01,0x03,0x03,0x04,0x06,0x06.

### Vazifa

Avval B va C dan rootgacha bo‘lgan yo‘llarni siq: yo‘ldagi har bir element o‘zining joriy rootiga bevosita ishora qilsin. Keyin C rootini B rootiga bog‘la, agar ular farqli bo‘lsa A=1, aks holda A=0. Boshqa elementlarga tegma. BC va HL saqlansin.

### Kutiladigan natija

A=1; jadval: 0x00,0x00,0x00,0x00,0x03,0x03,0x06,0x06. Qo‘shimcha: dastlabki jadvalda B=0x02, C=0x01 → A=0, faqat indeks 2 qiymati 0x00 ga o‘zgaradi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Buzilgan parent zanjirini xavfsiz tekshirish

Daraja: 5/5

### Boshlang‘ich qiymatlar

A=0x02, HL=0x4000, B=0xFF. Jadval: 0x00,0x00,0x01,0x03,0x03,0x04,0x06,0x06.

### Vazifa

A dan rootgacha yur. Har bir indeks 0–7 bo‘lishini o‘qishdan oldin tekshir. Root bo‘lmagan siklni aniqlagin; cheksiz siklga tushma. Muvaffaqiyatda B=root, Carry=0; xatoda B=0xFF, Carry=1. A, HL va butun jadval saqlansin.

### Kutiladigan natija

B=0x00, Carry=0. Xato testlari: indeks 1 qiymatini 0x02 ga almashtir (1↔2 sikl); yoki indeks 1 qiymatini 0x08 ga almashtir; yoki A=0x08. Har birida B=0xFF, Carry=1, jadval o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```
