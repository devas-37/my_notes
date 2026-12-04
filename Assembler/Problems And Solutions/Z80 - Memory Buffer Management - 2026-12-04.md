---
name: Z80 - Memory Buffer Management - 2026-12-04
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# RAM buffer va navbat

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla, boshlang‘ich qiymatlarni yukla va HALT bilan yakunla. Natijalarni debuggerda tekshir. Tayyor natijani bevosita yuklama. Qo‘shimcha testlarni alohida ishga tushir.

## 1. Buffer indeksini aylantirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 7. 8 elementli bufferning joriy indeksi B da. Uni bir pozitsiya oldinga sur; oxiridan keyin 0 ga qaytsin. B boshlang‘ich 0–7 oralig‘ida.

### Kutiladigan natija

B = 0. Qo‘shimcha: B = 3 → B = 4.

### Yechim

```asm

```

## 2. Bufferga indeks orqali yozish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000–0x4007 buffer dastlab nol. B = 5, A = 0x41. B indeksidagi bytega A ni yoz; boshqa byte va B o‘zgarmasin.

### Kutiladigan natija

0x4005 = 0x41, qolgan 7 byte = 0, B = 5.

### Yechim

```asm

```

## 3. Bufferga xavfsiz qo‘shish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 0x41, 0x42, 0, 0. Sig‘im 4 byte, C = 2 (band elementlar soni), A = 0x43. Joy bo‘lsa oxiriga qo‘sh, C ni oshir, D = 1 qil. To‘la bo‘lsa hech narsa yozma, D = 0 qil.

### Kutiladigan natija

Buffer: 0x41, 0x42, 0x43, 0; C = 3, D = 1. C = 4 bo‘lgan testda buffer o‘zgarmaydi, C = 4, D = 0.

### Yechim

```asm

```

## 4. Buffer boshidan o‘qish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 0x41, 0x42, 0x43, 0. C = 3. Birinchi elementni A ga chiqar, qolgan band elementlarni bir pozitsiya chapga sur, bo‘shagan oxirgi band katakni nol qil, C ni kamaytir, D = 1 qil. C = 0 bo‘lsa A = 0, D = 0, buffer o‘zgarmasin.

### Kutiladigan natija

A = 0x41, C = 2, D = 1; buffer: 0x42, 0x43, 0, 0. Bo‘sh test: A = 0, C = 0, D = 0.

### Yechim

```asm

```

## 5. Circular bufferdan ketma-ket o‘qish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab 4 byte: 0x43, 0, 0x41, 0x42. B = 2 (read indeksi), C = 3 (band elementlar soni). FIFO tartibida barcha band elementlarni 0x5000 dan boshlab yoz. Har o‘qishda B ni 0–3 oralig‘ida aylantir va C ni kamaytir. Source o‘zgarmasin. C = 0 bo‘lsa hech narsa yozma.

### Kutiladigan natija

0x5000–0x5002: 0x41, 0x42, 0x43; B = 1, C = 0. Source o‘zgarmaydi.

### Yechim

```asm

```
