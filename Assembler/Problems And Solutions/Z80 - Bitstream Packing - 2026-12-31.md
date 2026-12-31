---
name: Z80 - Bitstream Packing - 2026-12-31
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Bitstream Packing

Sana: 2026-12-31

Har masala mustaqil. Standart Z80 instructionlari ishlatilsin. Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Manba va destination ustma-ust tushmaydi. Adreslar RAM chegarasidan chiqmaydi.

## 1. Ikki 3-bit qiymatni joylash

Daraja: 1/5

### Boshlang‘ich qiymatlar

B = 5, C = 3.

### Vazifa

B ni bit 5–3, C ni bit 2–0 ga joyla; bit 7–6 nol. A natija; BC saqlansin.

### Kutiladigan natija

A = 0x2B.

- [ ] Yechildi

### Yechim

```asm

```

## 2. 3-bit maydonlarni ajratish

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0xD6.

### Vazifa

Bit 5–3 ni B ga, bit 2–0 ni C ga ajrat. A saqlansin.

### Kutiladigan natija

B = 2, C = 6.

- [ ] Yechildi

### Yechim

```asm

```

## 3. To‘rtta 3-bit qiymatni qadoqlash

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 5, 3, 7, 1.

### Vazifa

Qiymatlarni MSB-first tartibda 12-bit oqimga birlashtir; natija DE da, yuqori 4 bit nol. HL va manba saqlansin. Qiymatlar 0–7 oralig‘ida deb hisobla.

### Kutiladigan natija

DE = 0x0AF9.

- [ ] Yechildi

### Yechim

```asm

```

## 4. O‘zgaruvchan uzunlikdagi 3-bit oqim

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000, DE = 0x5000, B = 5; RAM: 5, 3, 7, 1, 6; destination kamida 96 byte.

### Vazifa

B ta 0–7 qiymatni MSB-first uzluksiz bit oqimiga qadoqla. Oxirgi byte pastki bo‘sh bitlarini nol qil. A yozilgan byte soni, DE keyingi bo‘sh adres. B = 0 bo‘lsa o‘qish va yozish yo‘q. Manba saqlansin.

### Kutiladigan natija

RAM: 0xAF, 0x9C; A = 2, DE = 0x5002. B = 1 testida RAM: 0xA0, A = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Chegaralangan bitstream dekoder

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, DE = 0x5000, B = 5 (qiymatlar soni), C = 2 (source byte soni); RAM: 0xAF, 0x9C; destination kamida 255 byte.

### Vazifa

MSB-first oqimdan B ta 3-bit qiymatni ajrat. C byte aynan kerakli uzunlikka teng bo‘lsin; oxirgi padding bitlari nol bo‘lsin. B = 0 uchun C = 0 talab qil. Xatoda oldindan rad et, Carry = 1, A = 0, DE va destination saqlansin. Muvaffaqiyatda Carry = 0, A qiymatlar soni, DE keyingi bo‘sh adres. Manba saqlansin.

### Kutiladigan natija

RAM: 5, 3, 7, 1, 6; A = 5, DE = 0x5005, Carry = 0. C = 1 yoki oxirgi byte 0x9D bo‘lsa xato.

- [ ] Yechildi

### Yechim

```asm

```
