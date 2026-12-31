---
name: Z80 - SPI Flash Command Planning - 2026-12-31
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# SPI Flash Command Planning

Sana: 2026-12-31

Har masala mustaqil. Standart Z80 instructionlari ishlatilsin. Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Manba va destination ustma-ust tushmaydi. Adreslar RAM chegarasidan chiqmaydi.

## 1. 24-bit adresni uzatish

Daraja: 1/5

### Boshlang‘ich qiymatlar

C = 0x12, HL = 0x3456, DE = 0x5000.

### Vazifa

24-bit adresni katta byte birinchi tartibda DE ko‘rsatgan joyga yoz. C va HL saqlansin.

### Kutiladigan natija

RAM: 0x12, 0x34, 0x56; DE = 0x5003.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Status register tahlili

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0x03.

### Vazifa

SPI flash statusida bit 0 BUSY, bit 1 WEL. B ga BUSY, C ga WEL qiymatini 0 yoki 1 qilib yoz. A saqlansin.

### Kutiladigan natija

B = 1, C = 1. A = 0x02 testida B = 0, C = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Read command paketi

Daraja: 3/5

### Boshlang‘ich qiymatlar

C = 0x01, HL = 0xABCD, DE = 0x5000.

### Vazifa

Oddiy READ buyrug‘i 0x03 va 24-bit adresdan iborat. Paketni RAMga yoz; C va HL saqlansin.

### Kutiladigan natija

RAM: 0x03, 0x01, 0xAB, 0xCD; DE = 0x5004.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Sector erase tekshiruvi

Daraja: 4/5

### Boshlang‘ich qiymatlar

C = 0x02, HL = 0x3000, DE = 0x5000; destination dastlab 0xAA bilan to‘ldirilgan.

### Vazifa

4 KiB sector boshiga tekislangan adres uchun 0x20 opcode va 24-bit adresdan paket yarat. Tekislanmagan adresda Carry = 1, DE va RAM o‘zgarmasin. Muvaffaqiyatda Carry = 0, DE keyingi bo‘sh adres.

### Kutiladigan natija

RAM: 0x20, 0x02, 0x30, 0x00; DE = 0x5004, Carry = 0. HL = 0x3001 testida Carry = 1, yozuv yo‘q.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Erase diapazoni rejalashtirish

Daraja: 5/5

### Boshlang‘ich qiymatlar

C:HL = 0x00E123, BC ishlatilmasin (C adresning yuqori byte’i); IX = 0x3000 (uzunlik), DE = 0x5000; destination 32 byte.

### Vazifa

16 MiB flash ichidagi berilgan byte diapazonini qoplaydigan barcha 4 KiB sectorlar uchun ketma-ket 4 byte erase paketlarini yarat (0x20 va katta byte birinchi adres). Haqiqiy portga yozma. Uzunlik nol bo‘lsa A = 0, Carry = 0, yozuv yo‘q. Diapazon flashdan chiqsa oldindan rad et: A = 0, Carry = 1, DE va RAM saqlansin. A paketlar soni, DE keyingi bo‘sh adres.

### Kutiladigan natija

Paketlar: 0x20, 0x00, 0xE0, 0x00; 0x20, 0x00, 0xF0, 0x00; 0x20, 0x01, 0x00, 0x00; 0x20, 0x01, 0x10, 0x00. A = 4, DE = 0x5010, Carry = 0. C:HL = 0xFFFFF0, IX = 0x0020 testida xato.

- [ ] Yechildi

### Yechim

```asm

```
