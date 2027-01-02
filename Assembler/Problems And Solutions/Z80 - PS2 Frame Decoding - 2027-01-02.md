---
name: Z80 - PS2 Frame Decoding - 2027-01-02
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# PS2 Frame Decoding

Sana: 2027-01-02

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. RAM manba va destination kesishmaydi.

## 1. PS/2 start va stop bitlari

Daraja: 1/5

### Boshlang‘ich qiymatlar

B=0x00, C=0x01; B start, C stop.

### Vazifa

Faqat start=0 va stop=1 bo‘lsa Carry=0, aks holda Carry=1. BC saqlansin.

### Kutiladigan natija

Carry=0. B=0x01 bo‘lgan qo‘shimcha testda Carry=1.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Odd parity

Daraja: 2/5

### Boshlang‘ich qiymatlar

A=0x1C.

### Vazifa

A dagi bitlar soniga mos odd parity bitini B ga yoz. A saqlansin.

### Kutiladigan natija

B=0x00; A=0x00 bo‘lsa B=0x01.

- [ ] Yechildi

### Yechim

```asm

```

## 3. 11-bit frame dekodlash

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL=0x0438; bit 0 start, bit 1–8 data, bit 9 parity, bit 10 stop.

### Vazifa

Start, stop, odd parity va yuqori besh bit nol ekanini tekshir. Data A ga; xatoda A=0x00, Carry=1; aks holda Carry=0. HL saqlansin.

### Kutiladigan natija

A=0x1C, Carry=0. HL=0x0638 bo‘lsa A=0x00, Carry=1.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Frame ro‘yxatini filtrlash

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL=0x4000, DE=0x5000, B=4. Manbada little-endian 16-bit frame qiymatlari: 0x0638, 0x0438, 0x0400, 0x0600. Destination 4 byte, dastlab 0xFF.

### Vazifa

Faqat to‘g‘ri frame datalarini ketma-ket yoz. A=yozilgan son, C=xato soni, DE=keyingi adres. B=0 bo‘lsa o‘qima. Manba saqlansin.

### Kutiladigan natija

Destination: 0x1C, 0x00, 0xFF, 0xFF; A=0x02, C=0x02, DE=0x5002.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Set 2 tugma hodisalari

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL=0x4000, DE=0x5000, B=8. Data: 0x1C, 0xF0, 0x1C, 0xE0, 0x75, 0xE0, 0xF0, 0x75. Destination 24 byte.

### Vazifa

Soddalashtirilgan Set 2 parser: oddiy kod 0x01–0x7F; 0xE0 extended, 0xF0 release, faqat shu tartibda. Har hodisa 3 byte: extended (0/1), pressed (0/1), kod. Noto‘g‘ri yoki tugallanmagan prefixda Carry=1, faqat to‘liq hodisalar saqlansin. A=hodisalar soni, DE=keyingi adres. B=0 muvaffaqiyatli bo‘sh natija.

### Kutiladigan natija

Destination: 0x00, 0x01, 0x1C, 0x00, 0x00, 0x1C, 0x01, 0x01, 0x75, 0x01, 0x00, 0x75; A=0x04, DE=0x500C, Carry=0.

- [ ] Yechildi

### Yechim

```asm

```
