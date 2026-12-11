---
name: Z80 - SN76489 Audio Programming - 2026-12-11
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# SN76489 Audio Programming

Sana: 2026-12-11

Umumiy shartlar:
- Audio port: 0x30 — mashq uchun shartli emulator porti; haqiqiy plata porti emas.
- PSG clock: 4 MHz — mashq qiymati, plata clocki tasdiqlanmagan.
- Port adresining quyi 8 biti dekodlanadi.
- Hardware yozish timingini ta'minlaydi.
- Attenuation 0 — maksimal ovoz.
- Attenuation 15 — ovoz o'chirilgan.

## 1. Kanal ovozini sozlash

Daraja: 1/5

### Boshlang‘ich qiymatlar

- B = 0x02 (kanal raqami)
- C = 0x05 (attenuation)

### Vazifa

Kanal raqami va attenuation qiymatidan
SN76489 volume latch byte hosil qil.

Kanal raqamini hardcode qilma.
Natijani A registeriga joyla va audio
portga chiqar.

### Kutiladigan natija

- A = 0xD5
- OUT 0x30: 0xD5

Qo‘shimcha test:
- B = 0x01, C = 0x03
- Natija: 0xB3

- [ ] Yechildi

### Yechim

```asm

```

## 2. Tone periodini ikkita bytega ajratish

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x0123
- B = 0x01 (tone kanali)

### Vazifa

10-bit tone period qiymatidan ikkita
SN76489 command byte hosil qil.

Birinchi byte latch va quyi 4 bitni,
ikkinchi byte yuqori 6 bitni saqlasin.

Birinchi byte D registeriga,
ikkinchi byte E registeriga yozilsin.

### Kutiladigan natija

- D = 0xA3
- E = 0x12

Qo‘shimcha test:
- HL = 0x03FF
- B = 0x02
- D = 0xCF
- E = 0x3F

- [ ] Yechildi

### Yechim

```asm

```

## 3. Nota periodini jadvaldan olish

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x4000
- A = 0x02 (nota indeksi)

0x4000 adresidan boshlab:

```asm
DW 0x01DE, 0x01AA, 0x017B, 0x0166
```

### Vazifa

Jadvaldagi har bir period 16-bit.
Indeks orqali kerakli periodni top.

Indeks 0 dan 3 gacha bo‘lishi mumkin.
Periodni DE registeriga yukla.

Indeks noto‘g‘ri bo‘lsa Carry = 1,
aks holda Carry = 0 bo‘lsin.

### Kutiladigan natija

- DE = 0x017B
- Carry = 0

Qo‘shimcha test:
- A = 0x04
- Carry = 1
- Jadvaldan tashqarida o‘qilmasin.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Software volume envelope

Daraja: 3/5

### Boshlang‘ich qiymatlar

- B = 0x00 (tone kanali)
- C = 0x0B (boshlang‘ich attenuation)

### Vazifa

Har bir iteratsiyada attenuation
qiymatini audio portga chiqar.

Attenuation 15 ga yetguncha uni
1 ga oshirib bor.

15 qiymati ham portga chiqarilsin.
16 qiymatiga o‘tmasin.

Delay yozish talab qilinmaydi.

### Kutiladigan natija

Audio portga yozish ketma-ketligi:

0x9B, 0x9C, 0x9D, 0x9E, 0x9F

- Jami 5 ta OUT.
- C = 0x0F

Qo‘shimcha test:
- C = 0x0F
- Faqat bitta OUT bajariladi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Uch kanalli audio frame

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4100

Har bir kanal uchun 3 byte:

- Period low byte
- Period high byte
- Attenuation

RAM qiymatlari:

```asm
DB 0x23, 0x01, 0x02
DB 0x80, 0x00, 0x05
DB 0xFF, 0x02, 0x08
```

### Vazifa

RAMdagi uchta recordni ketma-ket o‘qi.

Har bir kanal uchun:
- Tone latch byte chiqar.
- Tone data byte chiqar.
- Volume latch byte chiqar.

Kanallar 0, 1, 2 tartibida ishlansin.
RAM qiymatlari o‘zgarmasin.

### Kutiladigan natija

Audio portga yozish ketma-ketligi:

Kanal 0:
0x83, 0x12, 0x92

Kanal 1:
0xA0, 0x08, 0xB5

Kanal 2:
0xCF, 0x2F, 0xD8

- Jami 9 ta OUT.
- HL = 0x4109

- [ ] Yechildi

### Yechim

```asm

```
