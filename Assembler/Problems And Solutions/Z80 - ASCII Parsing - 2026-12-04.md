---
name: Z80 - ASCII Parsing - 2026-12-04
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# ASCII raqamlar va parsing

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla, boshlang‘ich qiymatlarni yukla va HALT bilan yakunla. Natijalarni debuggerda tekshir. Tayyor natijani bevosita yuklama. Qo‘shimcha testlarni alohida ishga tushir.

## 1. ASCII raqamni songa aylantirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0x37. Agar A ASCII raqam bo‘lsa, uning 0–9 oralig‘idagi son qiymatini A ga yoz va C = 1 qil. Aks holda A ni saqla, C = 0 qil.

### Kutiladigan natija

A = 7, C = 1. Qo‘shimcha: A = 0x41 → A = 0x41, C = 0; A = 0x30 → A = 0, C = 1.

### Yechim

```asm

```

## 2. Raqamni ASCII ga aylantirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 9. B 0–9 oralig‘ida bo‘lsa ASCII qiymatini A ga yoz; aks holda A = 0x3F. B saqlansin.

### Kutiladigan natija

A = 0x39, B = 9. Qo‘shimcha: B = 0 → A = 0x30; B = 10 → A = 0x3F.

### Yechim

```asm

```

## 3. Boshlang‘ich bo‘sh joylarni o‘tkazish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 0x20, 0x20, 0x20, 0x41, 0x42, 0x00. HL ni birinchi space bo‘lmagan bytega olib bor; terminatorda ham to‘xta. Xotirani o‘zgartirma.

### Kutiladigan natija

HL = 0x4003. Faqat ikki space va terminator bo‘lgan testda HL = 0x4002.

### Yechim

```asm

```

## 4. Stringdagi raqamlarni tekshirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB "2048", 0. String bo‘sh bo‘lmasa va barcha belgilar ASCII raqam bo‘lsa C = 1, aks holda C = 0. Uzunlikni oldindan belgilama.

### Kutiladigan natija

"2048" → C = 1; "20A8" → C = 0; bo‘sh string → C = 0; "0" → C = 1.

### Yechim

```asm

```

## 5. Ikki ASCII raqamdan son yasash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB "47", 0. Aynan ikki ASCII raqam va terminator mavjudligini tekshir. To‘g‘ri bo‘lsa A ga decimal sonni, C ga 1 yoz; noto‘g‘ri bo‘lsa A = 0, C = 0.

### Kutiladigan natija

"47" → A = 47 (0x2F), C = 1; "09" → A = 9, C = 1; "99" → A = 99, C = 1; "4X", "7", "123" → A = 0, C = 0.

### Yechim

```asm

```
