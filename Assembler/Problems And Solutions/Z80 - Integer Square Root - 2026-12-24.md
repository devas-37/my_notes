---
name: Z80 - Integer Square Root - 2026-12-24
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Integer Square Root

Sana: 2026-12-24

Unsigned butun kvadrat ildiz: natija r shundayki r*r <= n < (r+1)*(r+1). Kasrli arifmetika ishlatilmaydi. Har bir masala mustaqil.

Har bir test mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. RAM uchun ajratilgan hududdan foydalan.

## 1. Toq sonlar yig‘indisi

Daraja: 1/5

### Boshlang‘ich qiymatlar

B=7.

### Vazifa

B ta ketma-ket musbat toq sonni (1 dan boshlab) qo‘shib HL ga yoz. B saqlansin; B=0 da natija nol.

### Kutiladigan natija

HL=0x0031. B=255 da HL=0xFE01.

- [ ] Yechildi

### Yechim

```asm

```

## 2. 8-bit butun ildiz

Daraja: 2/5

### Boshlang‘ich qiymatlar

A=0xC8.

### Vazifa

A dagi sonning butun kvadrat ildizini B ga, qoldiq n-r*r ni C ga yoz. A saqlansin.

### Kutiladigan natija

B=0x0E, C=0x04. A=0xFF da B=0x0F,C=0x1E; A=0 da ikkalasi nol.

- [ ] Yechildi

### Yechim

```asm

```

## 3. 16-bit butun ildiz

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL=0xABCD.

### Vazifa

16-bit sonning butun ildizini A ga, qoldiqni DE ga yoz. HL saqlansin.

### Kutiladigan natija

A=0xD1, DE=0x012C. HL=0xFFFF da A=0xFF, DE=0x01FE.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Mukammal kvadratlarni filtrlash

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL=0x4000, DE=0x5000, B=6. Manba little-endian wordlar: 0x0000, 0x000F, 0x0010, 0x0100, 0x0101, 0xFE01. Destination 6 bayt, dastlab 0xEE.

### Vazifa

Faqat mukammal kvadratlarning ildizlarini bir baytdan destinationga yoz. A=yozilgan son, HL va DE keyingi adres, B=0. B=0 da RAMga tegma. Manba saqlansin.

### Kutiladigan natija

Destination: 0x00,0x04,0x10,0xFF,0xEE,0xEE. A=4, HL=0x400C, DE=0x5004, B=0.

- [ ] Yechildi

### Yechim

```asm

```

## 5. 32-bit ildiz va qoldiq

Daraja: 5/5

### Boshlang‘ich qiymatlar

0x4000 dan little-endian 32-bit son: 0xFF,0xFF,0xFF,0xFF.

### Vazifa

Butun ildizni HL ga, 32-bit qoldiqni 0x5000 dan little-endian yoz. Manba saqlansin. Oraliq hisoblarda overflowga yo‘l qo‘yma; barcha unsigned 32-bit kirishlar uchun ishlasin.

### Kutiladigan natija

HL=0xFFFF; qoldiq: 0xFE,0xFF,0x01,0x00. Qo‘shimcha: n=0x00010000 → HL=0x0100, qoldiq=0x00000000; n=0 → HL=0, qoldiq=0.

- [ ] Yechildi

### Yechim

```asm

```
