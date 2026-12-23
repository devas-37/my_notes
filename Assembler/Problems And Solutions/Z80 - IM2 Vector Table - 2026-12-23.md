---
name: Z80 - IM2 Vector Table - 2026-12-23
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# IM2 Vector Table

Sana: 2026-12-23

Z80 IM2 rejimi uchun qurilma uzatgan vektor va I registeridan foydalaniladi. Mashqlar RAM simulyatsiyasi; haqiqiy interrupt chaqirish shart emas. Adreslar 16-bit bo‘yicha aylanadi.

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Stack va dastur sinov RAM hududidan tashqarida bo‘lsin.

## 1. Vektor adresi

Daraja: 1/5

### Boshlang‘ich qiymatlar

I = 0x80, A = 0xFE.

### Vazifa

IM2 jadvalidagi ikki byte pointer boshlanish adresini HL ga yoz. A va I saqlansin.

### Kutiladigan natija

HL = 0x80FE. I = 0xFF, A = 0xFF testida HL = 0xFFFF.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Sahifa chegarasidagi pointer

Daraja: 2/5

### Boshlang‘ich qiymatlar

I = 0x80, A = 0xFF; (0x80FF) = 0x34, (0x8100) = 0x12.

### Vazifa

Little-endian handler adresini DE ga o‘qi. A va I saqlansin.

### Kutiladigan natija

DE = 0x1234. RAM o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Standart handler jadvali

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x8000, DE = 0x9090; 257 byte yoziladigan RAM ajratilgan.

### Vazifa

Barcha 256 mumkin bo‘lgan vektor bir xil handlerga olib boradigan jadval yarat. DE saqlansin; HL keyingi bo‘sh adresga o‘tsin.

### Kutiladigan natija

0x8000–0x8100 oralig‘idagi 257 byte = 0x90; HL = 0x8101. Qo‘shni RAM saqlansin.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Juft vektorlarni ro‘yxatdan o‘tkazish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x8000; A = 0xFE; DE = 0x3456. Jadvalning 257 byte qiymati 0x90.

### Vazifa

Faqat juft vektorni qabul qiluvchi subroutine yoz. Handler pointerini jadvalga yoz; A, HL, DE saqlansin. Toq vektorda Carry = 1 va yozuv bo‘lmasin.

### Kutiladigan natija

(0x80FE) = 0x56, (0x80FF) = 0x34, (0x8100) = 0x90; Carry = 0. A = 0xFF testida jadval o‘zgarmaydi, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Vektor konfiguratsiyasini atomar tekshirish

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, IX = 0x8000, B = 3. Manba recordlari (vektor, handler low, handler high): 0x02, 0x34, 0x12, 0xFE, 0x78, 0x56, 0x04, 0xBC, 0x9A. Jadval 257 byte, hammasi 0x90.

### Vazifa

Barcha recordlarni oldindan tekshir: vektor juft va takrorlanmagan bo‘lsin. Faqat hammasi to‘g‘ri bo‘lsa jadvalni yangila. Carry = 0 muvaffaqiyatda, 1 xatoda. HL, IX, B saqlansin; B = 0 bo‘lsa manbadan o‘qima.

### Kutiladigan natija

0x8002–0x8005: 0x34, 0x12, 0xBC, 0x9A; 0x80FE–0x80FF: 0x78, 0x56; qolgan jadval 0x90; Carry = 0. Oxirgi vektor 0x02 yoki 0x05 bo‘lsa butun jadval o‘zgarmaydi, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```
