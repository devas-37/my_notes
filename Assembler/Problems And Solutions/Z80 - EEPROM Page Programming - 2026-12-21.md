---
name: Z80 - EEPROM Page Programming - 2026-12-21
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# EEPROM sahifalari bilan ishlash

Sana: 2026-12-21

Har bir masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar tekshirilmaydi. Kod, stack va sinov ma’lumotlari ustma-ust tushmasin. EEPROM yozuvi faqat RAMda rejalashtiriladi; real chipga yozish talab qilinmaydi.

## 1. Sahifa ichidagi offset

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 0x12FE. Sahifa hajmi 64 byte.

### Vazifa

Sahifa boshini DE ga, sahifa ichidagi offsetni A ga yoz. HL saqlansin.

### Kutiladigan natija

DE = 0x12C0, A = 0x3E. HL = 0x12FF bo‘lsa A = 0x3F.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Sahifada qolgan joy

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x123D, B = 10 (yoziladigan byte soni).

### Vazifa

Joriy 64 byte sahifadan chiqmasdan yozish mumkin bo‘lgan byte sonini C ga qaytar. HL va B saqlansin.

### Kutiladigan natija

C = 3. B = 2 bo‘lsa C = 2; B = 0 bo‘lsa C = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Sahifa bo‘yicha yozuv rejasi

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x003E, BC = 0x0085, DE = 0x5000. Destination sig‘imi 16 byte.

### Vazifa

Yozuvni 64 byte sahifa chegaralarida bo‘lakla. Har bo‘lak uchun destinationga 3 byte yoz: adres low, adres high, uzunlik. A ga bo‘laklar sonini qaytar; DE keyingi bo‘sh adresni ko‘rsatsin. BC = 0 bo‘lsa yozma. Kirish diapazoni 32 KiB ichida va jadvalga sig‘ishi kafolatlangan.

### Kutiladigan natija

0x5000 dan: 0x3E, 0x00, 0x02, 0x40, 0x00, 0x40, 0x80, 0x00, 0x40, 0xC0, 0x00, 0x03. A = 4, DE = 0x500C.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Chegarani oldindan tekshirish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x7FF0, BC = 0x0020, DE = 0x5000; destination 8 byte, hammasi 0xEE.

### Vazifa

32 KiB EEPROM uchun yozuv diapazonini tekshir. Boshlanish 0x0000–0x7FFF ichida bo‘lsin, uzunlik nol bo‘lishi mumkin. Adres + uzunlik 0x8000 dan oshmasin; 16-bit overflow ham xato. To‘g‘ri bo‘lsa Carry = 0, aks holda 1. HL, BC, DE va RAM saqlansin.

### Kutiladigan natija

Carry = 1. BC = 0x0010 bo‘lsa Carry = 0. HL = 0x7000, BC = 0xFFFF bo‘lsa Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 5. O‘zgargan sahifalarni rejalash

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000 (eski), DE = 0x4100 (yangi), IX = 0x5000 (jadval). Har massiv 16 byte; mashq modeli sahifasi 4 byte. Eski: 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F, 0x10. Yangi: 0x01, 0x02, 0x03, 0x04, 0x05, 0xFF, 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x00, 0x0E, 0x0F, 0x11. Jadvalning 4 byte qiymati 0xEE.

### Vazifa

Faqat farqli sahifalarning noldan boshlanuvchi indekslarini o‘sish tartibida jadvalga yoz. A = sahifalar soni, C = jami farqli byte soni, IX = keyingi bo‘sh adres. Manba massivlar saqlansin. Bir sahifa bir marta yozilsin.

### Kutiladigan natija

Jadval: 0x01, 0x03, 0xEE, 0xEE. A = 2, C = 3, IX = 0x5002. Massivlar teng bo‘lsa A = C = 0 va jadval o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```
