---
name: Z80 - Sprite Collision Detection - 2026-12-15
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Sprite Collision Detection

Sana: 2026-12-15

Umumiy shartlar:

- Koordinatalar unsigned.
- Obyektning eni va bo‘yi musbat.
- O‘ng va pastki chegaralar obyektga kirmaydi.
- Faqat chegaralar tegishi collision emas.
- Har bir masala mustaqil bajariladi.
- RAM manzillari misol uchun: real platada shu joylar yoziladigan va bo‘sh ekanini tekshir.
- Natijalarni hardcode qilish mumkin emas.

## 1. Nuqta interval ichidami?

Daraja: 1/5

### Boshlang‘ich qiymatlar

- A = 0x25 (nuqta koordinatasi)
- B = 0x20 (interval boshlanishi)
- C = 0x30 (interval oxiri)

### Vazifa

Nuqta B dan katta yoki teng va
C dan kichik ekanini tekshir.

Interval ichida bo‘lsa D = 0x01.
Aks holda D = 0x00.

A, B va C saqlansin.

### Kutiladigan natija

- D = 0x01

Qo‘shimcha testlar:

- A = 0x20 → D = 0x01
- A = 0x30 → D = 0x00
- A = 0x1F → D = 0x00

- [ ] Yechildi

### Yechim

```asm

```

## 2. Gorizontal collision

Daraja: 2/5

### Boshlang‘ich qiymatlar

Sprite A:

- B = 0x10 (X)
- C = 0x0C (width)

Sprite B:

- D = 0x18 (X)
- E = 0x08 (width)

### Vazifa

Ikkita obyektning X o‘qi bo‘yicha
kesishishini tekshir.

Chegaralarni hisoblashda 8-bit
overflowga yo‘l qo‘yma.

Kesishsa Carry = 1.
Kesishmasa Carry = 0.

BC va DE saqlansin.

### Kutiladigan natija

- Carry = 1

Qo‘shimcha testlar:

B = 0x10, C = 0x0C
D = 0x1C, E = 0x08:

- Carry = 0

B = 0xF8, C = 0x10
D = 0xFC, E = 0x04:

- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 3. Ikki o‘lchamli AABB collision

Daraja: 3/5

### Boshlang‘ich qiymatlar

- IX = 0x4000
- IY = 0x4010

Har bir sprite 4 byte:

- Offset 0: X
- Offset 1: Y
- Offset 2: Width
- Offset 3: Height

Sprite A:

```asm
DB 0x10, 0x20, 0x10, 0x0C
```

Sprite B:

```asm
DB 0x18, 0x28, 0x08, 0x08
```

### Vazifa

Ikkita sprite gorizontal va vertikal
o‘qlar bo‘yicha kesishishini tekshir.

Ikkala o‘qda ham kesishuv bo‘lsa:

- Carry = 1

Aks holda:

- Carry = 0

Chegaralarni 16-bit hisobla.
IX, IY va RAM qiymatlari saqlansin.

### Kutiladigan natija

- Carry = 1

Qo‘shimcha test:

Sprite B:

```asm
DB 0x18, 0x2C, 0x08, 0x08
```

- Carry = 0

- [ ] Yechildi

### Yechim

```asm

```

## 4. Kesishuv yuzasini hisoblash

Daraja: 3/5

### Boshlang‘ich qiymatlar

- IX = 0x4000
- IY = 0x4010

Sprite formati: X, Y, Width, Height.

Sprite A:

```asm
DB 0x10, 0x20, 0x10, 0x0C
```

Sprite B:

```asm
DB 0x18, 0x28, 0x0C, 0x08
```

### Vazifa

Ikkita sprite kesishgan hududning
eni va bo‘yini aniqlash.

Enini B, bo‘yini C ga yoz.
Kesishuv yuzasini HL ga yoz.

Kesishuv bo‘lmasa:

- B = 0x00
- C = 0x00
- HL = 0x0000

IX, IY va RAM saqlansin.
Chegaralar 16-bit hisoblanishi kerak.

### Kutiladigan natija

- B = 0x08
- C = 0x04
- HL = 0x0020 (32 piksel)

Qo‘shimcha test:

Sprite B:

```asm
DB 0x30, 0x28, 0x0C, 0x08
```

- B = 0x00
- C = 0x00
- HL = 0x0000

- [ ] Yechildi

### Yechim

```asm

```

## 5. Sprite collision ro‘yxati

Daraja: 4/5

### Boshlang‘ich qiymatlar

- IX = 0x4000 (player)
- IY = 0x4100 (obyektlar jadvali)
- B = 4 (obyektlar soni)

Player:

```asm
DB 0x20, 0x20, 0x10, 0x10
```

Obyektlar:

```asm
DB 0x28, 0x28, 0x08, 0x08
DB 0x30, 0x20, 0x08, 0x08
DB 0x18, 0x18, 0x10, 0x10
DB 0x20, 0x40, 0x08, 0x08
```

### Vazifa

Playerni barcha obyektlar bilan
ketma-ket collision testidan o‘tkaz.

A registerida collision bitmap qaytar.

Bit 0 birinchi obyektga,
bit 1 ikkinchi obyektga tegishli
va shu tartibda davom etadi.

C registerida to‘qnashgan obyektlar
sonini qaytar.

B 0 dan 8 gacha bo‘lishi mumkin.
B = 0 bo‘lsa jadvaldan o‘qilmasin.

IX va RAM qiymatlari saqlansin.
IY tekshirilgan jadval oxirini ko‘rsatsin.

### Kutiladigan natija

- A = 0x05
- C = 0x02
- IY = 0x4110

Birinchi va uchinchi obyektlar
player bilan to‘qnashgan.

Qo‘shimcha test:

- B = 0
- A = 0x00
- C = 0x00
- IY = 0x4100

- [ ] Yechildi

### Yechim

```asm

```
