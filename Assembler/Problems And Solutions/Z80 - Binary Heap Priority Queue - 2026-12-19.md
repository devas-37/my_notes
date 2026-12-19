---
name: Z80 - Binary Heap Priority Queue - 2026-12-19
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Binary Heap Priority Queue

Sana: 2026-12-19

Min-heap: unsigned byte qiymatlar, indekslar noldan boshlanadi. Ota indeksi floor((i−1)/2), farzandlar 2i+1 va 2i+2. Teng qiymatlarda chap farzand tanlanadi; teng qiymatlar almashtirilmaydi. Massiv sig‘imi 16 byte.

Har masala mustaqil. Standart Z80 instructionlari ishlatilsin. Natijalarni hardcode qilma. Stack kerak bo‘lsa SP = 0x9000; dastur, stack va ma’lumotlar ustma-ust tushmasin. Ko‘rsatilmagan flaglar tekshirilmaydi.

## 1. Ota indeksini topish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x0C.

### Vazifa

Ota indeksini B ga yoz. Ildiz uchun B = 0xFF, Carry = 1; aks holda Carry = 0. A saqlansin.

### Kutiladigan natija

B = 0x05, Carry = 0. A = 0x00 testida B = 0xFF, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Kichik farzandni tanlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 6, A = 1. RAM: 2, 5, 7, 12, 9, 10.

### Vazifa

A indeksli tugunning mavjud farzandlari orasidan kichigini tanla. C ga indeksni yoz. Farzand bo‘lmasa C = 0xFF, Carry = 1; aks holda Carry = 0. A, B, HL va RAM saqlansin. A >= B bo‘lsa ham xato.

### Kutiladigan natija

C = 0x04, Carry = 0. A = 2 testida C = 0x05; A = 3 testida C = 0xFF, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Heap invariantini tekshirish

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 6. RAM: 2, 5, 7, 12, 4, 10.

### Vazifa

Har farzand qiymati otasidan kichik emasligini tekshir. Birinchi buzilgan farzand indeksini A ga yoz, Carry = 1. Buzilish bo‘lmasa A = 0xFF, Carry = 0. B = 0 yoki 1 bo‘lsa o‘qima. RAM saqlansin.

### Kutiladigan natija

A = 0x04, Carry = 1. Indeks 4 qiymati 9 bo‘lsa A = 0xFF, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Heapga yangi qiymat qo‘shish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 6, A = 1. RAM: 2, 5, 7, 12, 9, 10; qolgan 10 byte = 0xEE.

### Vazifa

Qiymatni oxiriga qo‘sh va ota bilan almashtirib heap tartibini tikla. B yangi uzunlik bo‘lsin. B = 16 bo‘lsa Carry = 1 va RAM saqlansin. A, HL saqlansin. Muvaffaqiyatda Carry = 0.

### Kutiladigan natija

RAM: 1, 5, 2, 12, 9, 10, 7. B = 7, Carry = 0; qolgan byte o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Eng kichik elementni chiqarish

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 7. RAM: 1, 5, 2, 12, 9, 10, 7.

### Vazifa

Ildizni A ga qaytar, oxirgi elementni ildizga ko‘chir va kichik farzand bilan almashtirib tartibni tikla. B yangi uzunlik. Faol bo‘lmay qolgan oxirgi byte saqlansin. Bo‘sh heapda A = 0x00, Carry = 1 va RAM o‘zgarmasin. HL saqlansin. Muvaffaqiyatda Carry = 0.

### Kutiladigan natija

A = 0x01, B = 6, Carry = 0. Faol RAM: 2, 5, 7, 12, 9, 10. Indeks 6 = 7. Keyingi chaqiruvda A = 0x02, B = 5, faol RAM: 5, 9, 7, 12, 10.

- [ ] Yechildi

### Yechim

```asm

```
