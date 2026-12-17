---
name: Z80 - Linked Lists - 2026-12-17
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Xotirada bog‘langan ro‘yxatlar

Sana: 2026-12-17

Har tugun 3 byte: qiymat, keyingi tugun adresining quyi va yuqori bayti. 0x0000 — ro‘yxat oxiri. Tugunlar ajratilgan RAMda, bir-birini qoplamaydi. Stack kerak bo‘lsa SP = 0x9000.

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan flaglar tekshirilmaydi. Testlarni boshlang‘ich holatdan bajar.

## 1. Keyingi tugunni olish

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 0x4000. RAM: 0x2A, 0x34, 0x42.

### Vazifa

Tugun qiymatini A ga, keyingi tugun adresini DE ga yukla. HL saqlansin.

### Kutiladigan natija

A = 0x2A, DE = 0x4234, HL = 0x4000.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Ro‘yxat uzunligini hisoblash

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x4000. Tugunlar: 0x4000: 0x11, 0x20, 0x40; 0x4020: 0x22, 0x10, 0x40; 0x4010: 0x33, 0x00, 0x00.

### Vazifa

Siklsiz ro‘yxatdagi tugunlarni sana, natijani BC ga yoz. HL yakunda 0x0000 bo‘lsin. RAM saqlansin; bo‘sh ro‘yxatda o‘qima.

### Kutiladigan natija

BC = 0x0003, HL = 0x0000. Bo‘sh ro‘yxat: BC = 0x0000.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Boshiga tugun qo‘shish

Daraja: 2/5

### Boshlang‘ich qiymatlar

0x6000 dagi 16-bit head = 0x4000; DE = 0x4100 (yangi tugun: 0x55, 0x00, 0x00).

### Vazifa

Yangi tugunning next maydonini eski headga bog‘la va headni yangila. Qiymat bayti va eski tugunlar saqlansin. DE saqlansin.

### Kutiladigan natija

0x6000 dan: 0x00, 0x41; 0x4100 dan: 0x55, 0x00, 0x40. Head dastlab 0x0000 bo‘lsa next = 0x0000.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Birinchi mos tugunni uzish

Daraja: 3/5

### Boshlang‘ich qiymatlar

Head (0x6000) = 0x4000, A = 0x22. Tugunlar: 0x4000: 0x11, 0x20, 0x40; 0x4020: 0x22, 0x10, 0x40; 0x4010: 0x33, 0x00, 0x00.

### Vazifa

Siklsiz ro‘yxatdan A qiymatli birinchi tugunni uz. Oldingi next yoki headni yangila; uzilgan tugunning next maydonini nol qil. HL ga uzilgan adres, Carry = 0; topilmasa HL = 0x0000, Carry = 1 va RAM o‘zgarmasin.

### Kutiladigan natija

HL = 0x4020, Carry = 0; 0x4000 dan: 0x11, 0x10, 0x40; 0x4020 dan: 0x22, 0x00, 0x00; head = 0x4000. A = 0x99 testida xato va RAM saqlanadi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Ro‘yxat yo‘nalishini teskari qilish

Daraja: 4/5

### Boshlang‘ich qiymatlar

Head (0x6000) = 0x4000. Tugunlar: 0x4000: 0x11, 0x20, 0x40; 0x4020: 0x22, 0x10, 0x40; 0x4010: 0x33, 0x00, 0x00.

### Vazifa

Siklsiz ro‘yxatni joyida teskari bog‘la. Faqat next maydonlari va head o‘zgarsin. Qo‘shimcha massiv yoki rekursiya ishlatma. HL yangi head bo‘lsin. Bo‘sh ro‘yxatda tugun o‘qilmasin.

### Kutiladigan natija

Head = HL = 0x4010; 0x4010 dan: 0x33, 0x20, 0x40; 0x4020 dan: 0x22, 0x00, 0x40; 0x4000 dan: 0x11, 0x00, 0x00. Bo‘sh ro‘yxatda HL = 0x0000.

- [ ] Yechildi

### Yechim

```asm

```
