---
name: Z80 - Tile Map Engine - 2026-12-18
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Tile Map Engine

Sana: 2026-12-18

Umumiy shartlar:

- Koordinatalar unsigned.
- Koordinatalar noldan boshlanadi.
- Har bir tile ID bir byte.
- Tile map qatorlar bo‘yicha saqlanadi.
- Har bir masala mustaqil bajariladi.
- RAM bloklari bir-birini qoplamaydi va 0xFFFF dan o‘tmaydi. Stack yoki scratch RAM kerak bo‘lsa, uni test bloklaridan tashqariga joylashtir.
- Tayyor natijani hardcode qilma.
- Ko‘rsatilmagan flaglar tekshirilmaydi.

## 1. Piksel koordinatasidan tile koordinatasi

Daraja: 1/5

### Boshlang‘ich qiymatlar

- B = 0x35 (pixel X)
- C = 0x1B (pixel Y)

Har bir tile 8 × 8 piksel.

### Vazifa

Piksel koordinatalaridan tile
koordinatalarini aniqlash.

- D = tile X.
- E = tile Y.
- H = tile ichidagi pixel X.
- L = tile ichidagi pixel Y.

BC saqlansin.

### Kutiladigan natija

- D = 0x06
- E = 0x03
- H = 0x05
- L = 0x03

Qo‘shimcha test:

B = 0xFF, C = 0x08:

- D = 0x1F
- E = 0x01
- H = 0x07
- L = 0x00

- [ ] Yechildi

### Yechim

```asm

```

## 2. Tile map adresini hisoblash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (map boshlanishi)
- B = 0x0B (tile X)
- C = 0x07 (tile Y)
- DE = 0x7777

Map o‘lchami: 32 × 24 tile.

### Vazifa

Berilgan koordinatadagi tile
indeksining RAM adresini hisobla.

Natijani DE registeriga yoz.

Koordinata map chegarasidan
tashqarida bo‘lsa:

- Carry = 1.
- DE o‘zgarmasin.

To‘g‘ri koordinatada Carry = 0.

HL va BC saqlansin.

### Kutiladigan natija

- DE = 0x40EB
- Carry = 0

Qo‘shimcha testlar:

B = 0x1F, C = 0x17:

- DE = 0x42FF
- Carry = 0

B = 0x20, C = 0x00:

- DE = 0x7777
- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 3. Tile grafikasi adresini topish

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x6000 (tileset)
- A = 0x35 (tile ID)
- B = 0x06 (tile ichidagi qator)
- DE = 0x7777

Har bir tile 8 × 8 piksel.
Grafika monoxrom.
Har bir tile 8 byte egallaydi.
Tilesetda 256 ta tile mavjud.

### Vazifa

Tile ID va qator indeksidan
tegishli grafik byte adresini
hisobla.

Natijani DE registeriga yoz.

Qator indeksi 0–7 oralig‘ida
bo‘lmasa Carry = 1 va DE saqlansin.

Muvaffaqiyatda Carry = 0.

A, B va HL saqlansin.

### Kutiladigan natija

- DE = 0x61AE
- Carry = 0

Qo‘shimcha testlar:

A = 0xFF, B = 0x07:

- DE = 0x67FF
- Carry = 0

B = 0x08:

- DE = 0x7777
- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 4. Tile map ichidan viewport nusxalash

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (map)
- DE = 0x5000 (destination)
- B = 0x02 (viewport X)
- C = 0x01 (viewport Y)

Map o‘lchami: 6 × 4 tile.
Viewport o‘lchami: 3 × 2 tile.

Map tarkibi:

```asm
DB 0x01, 0x02, 0x03, 0x04, 0x05, 0x06
DB 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C
DB 0x0D, 0x0E, 0x0F, 0x10, 0x11, 0x12
DB 0x13, 0x14, 0x15, 0x16, 0x17, 0x18
```

### Vazifa

Map ichidan viewportga tegishli
tile indekslarini destinationga
ketma-ket nusxala.

Viewport to‘liq map ichida
joylashishi kerak.

Chegaradan chiqsa hech qanday
RAM yozuvi bajarilmasin.

Muvaffaqiyatda Carry = 0.
Xatoda Carry = 1.

DE keyingi bo‘sh adresni ko‘rsatsin.
Manba RAM saqlansin.

### Kutiladigan natija

0x5000 dan boshlab:

0x09, 0x0A, 0x0B,
0x0F, 0x10, 0x11

- DE = 0x5006
- Carry = 0

Qo‘shimcha test:

B = 0x04, C = 0x01:

- Carry = 1
- DE = 0x5000
- Destination o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Tile mapdan grafik scanline yaratish

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (tile map qatori)
- IX = 0x6000 (tileset)
- DE = 0x5000 (scanline buffer)
- B = 4 (tile soni)
- C = 3 (tile ichidagi qator)

Tile map qatori:

```asm
DB 0x02, 0x00, 0x01, 0x02
```

Tileset:

Tile 0:

```asm
DB 0x00, 0x00, 0x00, 0x00
DB 0x00, 0x00, 0x00, 0x00
```

Tile 1:

```asm
DB 0x18, 0x24, 0x42, 0x7E
DB 0x42, 0x42, 0x42, 0x00
```

Tile 2:

```asm
DB 0x7E, 0x42, 0x42, 0x42
DB 0x42, 0x42, 0x7E, 0x00
```

### Vazifa

Har bir tile ID orqali tilesetdan
C indeksli grafik qatorni o‘qi.

Olingan grafik bytelarni
scanline bufferga yoz.

C 0–7 oralig‘ida bo‘lishi kerak.
Tile ID 0–2 oralig‘ida bo‘lsin.

Noto‘g‘ri qator yoki tile ID
bo‘lsa, bufferga umuman yozma
va Carry = 1 qaytar.

B = 0 bo‘lsa va C to‘g‘ri bo‘lsa,
hech narsa o‘qima yoki yozma.

Muvaffaqiyatda Carry = 0.
IX va C saqlansin.
Xatoda HL va DE ham saqlansin.

### Kutiladigan natija

0x5000 dan boshlab:

0x42, 0x00, 0x7E, 0x42

- HL = 0x4004
- DE = 0x5004
- IX = 0x6000
- C = 0x03
- Carry = 0

Qo‘shimcha test:

C = 0x00:

0x7E, 0x00, 0x18, 0x7E

C = 0x08:

- Carry = 1
- Buffer o‘zgarmaydi.

Tile IDlardan biri 0x03 bo‘lsa:

- Carry = 1
- Buffer o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```
