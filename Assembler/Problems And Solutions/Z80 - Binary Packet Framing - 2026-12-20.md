---
name: Z80 - Binary Packet Framing - 2026-12-20
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Binary Packet Framing

Sana: 2026-12-20

Har bir test mustaqil. Standart Z80 instructionlaridan foydalan. Natijalarni hardcode qilma. Manba, destination, dastur va stack hududlari kesishmaydi. Ko‘rsatilmagan register va flaglar erkin. Adreslar chegaradan oshmaydi.

## 1. Maxsus byte uzunligi

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x7E.

### Vazifa

0x7E va 0x7D maxsus byte hisoblanadi. Maxsus byte uchun B = 2, boshqasi uchun B = 1. A saqlansin.

### Kutiladigan natija

B = 0x02. Qo‘shimcha: A = 0x7D → B = 0x02; A = 0x00 → B = 0x01.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Bitta byte escaping

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0x7D, DE = 0x5000.

### Vazifa

Maxsus byte oldidan 0x7D yoz va asl qiymatni 0x20 bilan XOR qilib yoz. Oddiy byte o‘zgarishsiz yozilsin. A saqlansin; DE keyingi bo‘sh adresni ko‘rsatsin.

### Kutiladigan natija

Destination: 0x7D, 0x5D; DE = 0x5002. Qo‘shimcha: A = 0x7E → 0x7D, 0x5E.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Frame hajmini hisoblash

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000, B = 5. Manba: 0x11, 0x7E, 0x00, 0x7D, 0x22.

### Vazifa

Escapingdan keyingi uzunlikni, boshlanish va tugash uchun bittadan 0x7E delimiter bilan birga, DE ga hisobla. HL va B saqlansin. B = 0 bo‘lsa manbadan o‘qima.

### Kutiladigan natija

DE = 0x0009. B = 0 testida DE = 0x0002.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Sig‘imi cheklangan frame encoder

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000, DE = 0x5000, B = 5, C = 9 (sig‘im). Manba: 0x11, 0x7E, 0x00, 0x7D, 0x22.

### Vazifa

Boshlanish va tugash delimiterlari 0x7E bo‘lgan frame yarat. Avval sig‘imni tekshir; yetmasa hech narsa yozma, HL va DE saqlansin, Carry = 1. Muvaffaqiyatda HL va DE keyingi adresga o‘tsin, Carry = 0. Manba saqlansin.

### Kutiladigan natija

Destination: 0x7E, 0x11, 0x7D, 0x5E, 0x00, 0x7D, 0x5D, 0x22, 0x7E. HL = 0x4005; DE = 0x5009; Carry = 0. C = 8 testida Carry = 1 va destination o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Frame decoder va validatsiya

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4300, DE = 0x5300, B = 9 (manba uzunligi), C = 5 (sig‘im). Manba: 0x7E, 0x11, 0x7D, 0x5E, 0x00, 0x7D, 0x5D, 0x22, 0x7E.

### Vazifa

Butun blok aynan bitta frame bo‘lishi kerak. Faqat boshida va oxirida delimiterga ruxsat ber; ichki 0x7D dan keyin faqat 0x5D yoki 0x5E kelishi mumkin. Sig‘im va formatni yozishdan oldin tekshir. Muvaffaqiyatda A = payload uzunligi, HL va DE keyingi adresga o‘tsin, Carry = 0. Xatoda A = 0, Carry = 1, HL, DE va destination saqlansin. B dan ortiq o‘qima.

### Kutiladigan natija

Destination: 0x11, 0x7E, 0x00, 0x7D, 0x22. A = 0x05; HL = 0x4309; DE = 0x5305; Carry = 0. C = 4 yoki 0x5E o‘rniga 0x01 bo‘lsa xato. Bo‘sh frame 0x7E, 0x7E (B = 2, C = 0) muvaffaqiyatli: A = 0, HL = 0x4302, DE = 0x5300.

- [ ] Yechildi

### Yechim

```asm

```
