---
name: Z80 - Dirty Rectangle Tracking - 2027-01-01
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Dirty Rectangle Tracking

Sana: 2027-01-01

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Testlarni alohida bajar. Rectangle koordinatalari unsigned byte, chegaralar inclusive; 32×16 ekran, x = 0–31, y = 0–15. 1–4-masalalarda kirish koordinatalari valid.

## 1. Nuqtadan rectangle yaratish

Daraja: 1/5

### Boshlang‘ich qiymatlar

B = 7, C = 4; HL = 0x4000.

### Vazifa

RAMga xMin, yMin, xMax, yMax tartibida bitta pikselni qamrab oluvchi rectangle yoz. Chegaralar inclusive.

### Kutiladigan natija

0x4000 dan: 7, 4, 7, 4.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Rectangle kengaytirish

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 3, 5, 8, 9; B = 2, C = 12.

### Vazifa

Rectangle yangi nuqtani ham qamrab oladigan eng kichik rectangle bo‘lsin. B, C, HL saqlansin.

### Kutiladigan natija

RAM: 2, 5, 8, 12. B = 6, C = 7 bo‘lgan mustaqil testda dastlabki rectangle o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Kesishma hisoblash

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 2, 3, 9, 8; DE = 0x4010; RAM: 6, 1, 12, 5; IX = 0x5000.

### Vazifa

Ikki valid rectanglening kesishmasini IX ga yoz. Kesishma bo‘lmasa Carry = 1 va destination o‘zgarmasin; aks holda Carry = 0. Manbalar saqlansin.

### Kutiladigan natija

0x5000 dan: 6, 3, 9, 5; Carry = 0. Ikkinchi rectangle 10, 1, 12, 5 bo‘lsa Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Dirty rectangle ro‘yxatini qisqartirish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000; B = 3; RAM: 1, 1, 4, 4, 3, 3, 6, 6, 10, 10, 12, 12.

### Vazifa

Kesishuvchi rectangle juftlarini ularni qamrab oluvchi eng kichik rectangle bilan almashtir. Birinchi juftni indeks tartibida tanla, ikkinchisini o‘chirib ro‘yxatni zichlashtir; boshqa kesishma qolmaguncha takrorla. A = yakuniy son. B = 0 bo‘lsa RAMga tegma.

### Kutiladigan natija

A = 2; RAMning dastlabki 8 byte qiymati: 1, 1, 6, 6, 10, 10, 12, 12. Qolgan byte tekshirilmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Qator bo‘yicha redraw descriptor

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 3, 2, 8, 4; DE = 0x5000; B = 3 (descriptor sig‘imi).

### Vazifa

32×16 ekran, har piksel bir byte, baza 0x8000, stride 32. Rectangle validligini va sig‘imni oldindan tekshir. Har qator uchun 3 byte: boshlang‘ich adres little-endian, piksel soni. A = descriptor soni, DE = keyingi bo‘sh adres. Xatoda Carry = 1, A = 0, DE va destination o‘zgarmasin; aks holda Carry = 0.

### Kutiladigan natija

0x5000 dan: 0x43, 0x80, 0x06, 0x63, 0x80, 0x06, 0x83, 0x80, 0x06. A = 3, DE = 0x5009, Carry = 0. B = 2 bo‘lsa xato.

- [ ] Yechildi

### Yechim

```asm

```
