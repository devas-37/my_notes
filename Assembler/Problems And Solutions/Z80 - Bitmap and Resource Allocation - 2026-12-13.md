---
name: Z80 - Bitmap and Resource Allocation - 2026-12-13
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Bitmap va xotira bloklarini boshqarish

Sana: 2026-12-13

Umumiy qoidalar:

Bitmapdagi har bir bit bitta blok holatini
ifodalaydi.

- Bit = 0: blok bo‘sh.
- Bit = 1: blok band.
- Bit 0 birinchi blokni ifodalaydi.

Har bir masala mustaqil bajariladi. RAMga yozadigan mashqlarni emulatorda yoki faqat sinov uchun ajratilgan RAM hududida bajar.

## 1. Birinchi bo‘sh blokni topish

Daraja: 1/5

### Boshlang‘ich qiymatlar

- A = 0xB5

### Vazifa

Bit 0 dan boshlab birinchi bo‘sh blokni
qidir.

Topilgan blok indeksini B ga yoz.
A registeri o‘zgarmasin.

Blok topilsa Carry = 0.
Topilmasa Carry = 1 va B = 0xFF.

### Kutiladigan natija

- B = 0x01
- A = 0xB5
- Carry = 0

Qo‘shimcha testlar:

- A = 0x00 → B = 0x00, Carry = 0
- A = 0x7F → B = 0x07, Carry = 0
- A = 0xFF → B = 0xFF, Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 2. Band bloklar sonini hisoblash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x4000
- B = 3

RAM qiymatlari:

0xB5, 0xFF, 0x03

### Vazifa

Bitmapdagi barcha 1 qiymatli bitlarni
sanab, umumiy band bloklar sonini
DE registeriga yoz.

RAM o‘zgarmasin.

B = 0 bo‘lsa DE = 0x0000 bo‘lsin
va RAMdan o‘qilmasin.

### Kutiladigan natija

- DE = 0x000F (15 ta band blok)
- HL = 0x4003

Jami 24 ta blokdan 9 tasi bo‘sh.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Blok indeksidan RAM adresini aniqlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x8000 (memory pool)
- A = 0x05 (blok indeksi)
- B = 16 (bloklar soni)

Har bir blok 64 byte.

### Vazifa

Blok indeksidan uning boshlanish
adresini hisobla.

Natijani DE registeriga yoz.

Bu vazifada B = 0 dan 16 gacha; A — unsigned indeks.
Indeks B dan kichik bo‘lsa Carry = 0.
Aks holda Carry = 1 va DE o‘zgarmasin.

### Kutiladigan natija

- DE = 0x8140
- Carry = 0

Qo‘shimcha testlar:

- A = 0x00 → DE = 0x8000
- A = 0x0F → DE = 0x83C0
- A = 0x10 → Carry = 1
- B = 0 → Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 4. Memory allocation subroutine

Daraja: 3/5

### Boshlang‘ich qiymatlar

- (0x4000) = 0xF5
- SP = 0x7000

Memory pool 0x8000 dan boshlanadi.
8 ta blok mavjud.
Har bir blok 256 byte.

### Vazifa

ALLOC nomli subroutine yarat.

Birinchi bo‘sh blokni top.
Bitmapdagi tegishli bitni 1 qil.

Blok indeksini A registerida,
boshlanish adresini HL registerida qaytar.

Muvaffaqiyatli allocation: Carry = 0.

Bo‘sh blok bo‘lmasa:

- Carry = 1
- A = 0xFF
- HL o‘zgarmasin.
- Bitmap o‘zgarmasin.

BC va DE saqlansin.
CALL va RET yakunida SP tiklansin.

### Kutiladigan natija

Birinchi chaqiruv:

- A = 0x01
- HL = 0x8100
- (0x4000) = 0xF7
- Carry = 0

Ikkinchi chaqiruv:

- A = 0x03
- HL = 0x8300
- (0x4000) = 0xFF
- Carry = 0

Uchinchi chaqiruv:

- A = 0xFF
- HL = 0x8300
- (0x4000) = 0xFF
- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 5. Ketma-ket bo‘sh bloklarni ajratish

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (bitmap)
- B = 3 (kerakli bloklar soni)

Bitmap:

0x3F, 0xFC

Jami 16 ta blok mavjud.
Bitlar quyi bitdan yuqori bitga qarab
tartiblangan.

Memory pool 0x8000 dan boshlanadi.
Har bir blok 64 byte.

### Vazifa

Ketma-ket B ta bo‘sh blokni qidir.

Qidiruv bitmap bytelari chegarasidan
o‘tishi mumkin.

Yetarli bloklar topilsa:

- Ularning barcha bitlarini 1 qil.
- Birinchi blok indeksini A ga yoz.
- Birinchi blok adresini DE ga yoz.
- Carry = 0.

Yetarli bloklar topilmasa yoki B = 0:

- A = 0xFF.
- Carry = 1.
- DE va bitmap o‘zgarmasin.

Qisman allocation qilish mumkin emas.

### Kutiladigan natija

Birinchi bo‘sh bloklar:

6, 7, 8, 9

B = 3 bo‘lganda:

- A = 0x06
- DE = 0x8180
- (0x4000) = 0xFF
- (0x4001) = 0xFD
- Carry = 0

Ajratilgan bloklar: 6, 7, 8.

Qo‘shimcha test:

Boshlang‘ich bitmap qayta tiklansin.
B = 5 bo‘lsin.

- A = 0xFF
- Carry = 1
- Bitmap = 0x3F, 0xFC

- [ ] Yechildi

### Yechim

```asm

```
