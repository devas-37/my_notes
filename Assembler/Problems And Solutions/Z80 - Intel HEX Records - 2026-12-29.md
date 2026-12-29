---
name: Z80 - Intel HEX Records - 2026-12-29
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Intel HEX Records

Sana: 2026-12-29

Har bir masala mustaqil. Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Testlar boshlang‘ich holatdan qayta bajariladi.

## 1. Hex belgini dekodlash

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x46.

### Vazifa

ASCII 0–9, A–F, a–f belgilarini nibblega aylantir. Xatoda A = 0xFF, Carry = 1; aks holda Carry = 0.

### Kutiladigan natija

A = 0x0F, Carry = 0. A = 0x67 bo‘lsa A = 0xFF, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Ikki belgidan byte

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: ASCII `a7`.

### Vazifa

Ikki hex belgidan byte hosil qil, A ga yoz. HL saqlansin. Noto‘g‘ri belgida A = 0xFF, Carry = 1.

### Kutiladigan natija

A = 0xA7, Carry = 0. `G1` uchun A = 0xFF, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Record checksum

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 7; RAM: 0x04, 0x12, 0x34, 0x00, 0x11, 0x22, 0x33. 

### Vazifa

B ta byte yig‘indisining 8-bit ikki to‘ldiruvchisini A ga yoz. B = 0 bo‘lsa o‘qima, A = 0x00. HL va B saqlansin.

### Kutiladigan natija

A = 0x50. B = 0 uchun A = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 4. ASCII record tekshirish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 19; RAM: ASCII `:04123400112233440C`.

### Vazifa

B uzunlikdagi recordni tekshir: boshlanish belgisi, hex juftliklar, byte count, 16-bit adres, type = 0x00, checksum (barcha dekodlangan bytelar yig‘indisi modulo 256 nol). Faqat 0x00 turini qabul qil. Muvaffaqiyatda DE = adres, A = data uzunligi, Carry = 0; xatoda A = 0x00, DE saqlansin, Carry = 1. RAM o‘zgarmasin.

### Kutiladigan natija

DE = 0x1234, A = 0x04, Carry = 0. Oxirgi belgi `D` bo‘lsa Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Xavfsiz record yuklash

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 19; RAM: ASCII `:045200001122334401`. Destination 0x5000–0x5FFF dastlab 0x00.

### Vazifa

Oldingi masala formatini tekshir, data adresi va oxirgi byte 0x5000–0x5FFF ichida bo‘lsin (16-bit wrap taqiqlanadi). Faqat to‘liq validatsiyadan keyin data bytelarini yoz. A = yozilgan byte soni, Carry = 0; xatoda A = 0x00, Carry = 1 va destination o‘zgarmasin. Nol uzunlikdagi record uchun adres ham diapazonda bo‘lsin.

### Kutiladigan natija

RAM[0x5200–0x5203] = 0x11, 0x22, 0x33, 0x44; A = 0x04, Carry = 0. Checksum oxiri `02` bo‘lsa hech narsa yozilmaydi.

- [ ] Yechildi

### Yechim

```asm

```
