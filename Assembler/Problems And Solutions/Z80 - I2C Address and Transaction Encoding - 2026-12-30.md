---
name: Z80 - I2C Address and Transaction Encoding - 2026-12-30
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# I2C Address and Transaction Encoding

Sana: 2026-12-30

Har masala mustaqil. Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. RAM diapazonlari yetarli va stack bilan kesishmaydi. I2C mashqlarida haqiqiy portga yozish talab qilinmaydi.

## 1. Adres byte yaratish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x50, B = 1 (read).

### Vazifa

7-bit adres va R/W bitidan 8-bit adres byte yarat. A ga natijani yoz. B saqlansin. A 127 dan katta yoki B 1 dan katta bo‘lsa Carry = 1 va A saqlansin.

### Kutiladigan natija

A = 0xA1, Carry = 0. A = 0x50, B = 0 bo‘lsa A = 0xA0.

- [ ] Yechildi

### Yechim

```asm

```

## 2. ACK bitmap tahlili

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0xF4, B = 4.

### Vazifa

Pastki B bitni bit 0 dan boshlab tekshir. 0 — ACK, 1 — NACK. C ga birinchi NACK indeksini yoz; topilmasa 0xFF. B 0–8 oralig‘ida; boshqa qiymatda Carry = 1. A va B saqlansin.

### Kutiladigan natija

C = 0x02, Carry = 0. B = 2 bo‘lsa C = 0xFF; B = 0 bo‘lsa ham C = 0xFF.

- [ ] Yechildi

### Yechim

```asm

```

## 3. EEPROM word address

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x1234, A = 0x50, DE = 0x5000.

### Vazifa

7-bit qurilma adresidan write adres byte yarat, keyin 16-bit word adresni high-byte first tartibida yoz. A 127 dan katta bo‘lsa hech narsa yozma, Carry = 1. HL va A saqlansin.

### Kutiladigan natija

0x5000 dan: 0xA0, 0x12, 0x34. DE = 0x5003, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Repeated START descriptor

Daraja: 4/5

### Boshlang‘ich qiymatlar

A = 0x50, HL = 0x1234, B = 3, DE = 0x5000.

### Vazifa

Shartli descriptor formatida START = 0x01, WRITE = 0x02 (keyingi byte data), READ ACK = 0x03, READ NACK = 0x04, STOP = 0x05. EEPROM random read uchun START, write adres, word adres high/low, repeated START, read adres, B ta read (oxirgisi NACK), STOP yoz. B = 0 yoki A > 127 bo‘lsa yozma va Carry = 1. A, HL, B saqlansin. Destinationda 270 byte joy bor.

### Kutiladigan natija

0x01, 0x02, 0xA0, 0x02, 0x12, 0x02, 0x34, 0x01, 0x02, 0xA1, 0x03, 0x03, 0x04, 0x05. DE = 0x500E, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Open-drain bus trace tekshiruvi

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 10. RAM: 0x03, 0x02, 0x00, 0x01, 0x03, 0x01, 0x00, 0x02, 0x03, 0x03.

### Vazifa

Har sample bit 1 = SCL, bit 0 = SDA. Qo‘shni samplelarda SCL ikkala holatda ham 1 bo‘lsa SDA 1→0 START, 0→1 STOP. D = START soni, E = STOP soni. Yuqori bitlar nol bo‘lmasa Carry = 1, D = E = 0. B = 0 yoki 1 bo‘lsa hodisa yo‘q (mavjud sample validatsiya qilinsin). HL va B saqlansin.

### Kutiladigan natija

D = 0x01, E = 0x01, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```
