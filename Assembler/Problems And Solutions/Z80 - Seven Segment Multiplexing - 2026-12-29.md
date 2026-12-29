---
name: Z80 - Seven Segment Multiplexing - 2026-12-29
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Seven Segment Multiplexing

Sana: 2026-12-29

Har bir masala mustaqil. Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Testlar boshlang‘ich holatdan qayta bajariladi.

## 1. Raqamni segment maskasiga aylantirish

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0x05.

### Vazifa

0–9 raqam uchun common cathode maskasini A ga qaytar. Bit 0–6 mos ravishda a–g, bit 7 DP. Xatoda A = 0x00, Carry = 1; aks holda Carry = 0.

### Kutiladigan natija

A = 0x6D, Carry = 0. A = 0x0A uchun A = 0x00, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Common anode va decimal point

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0x3F, B = 0x01.

### Vazifa

A dagi common cathode maskasining bit 7 ini B (0 yoki 1) bilan almashtir, so‘ng barcha 8 bitni common anode uchun invert qil. B saqlansin.

### Kutiladigan natija

A = 0x40. B = 0x00 bo‘lsa A = 0xC0.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Leading zero blanking

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x00, 0x00, 0x03, 0x07. DE = 0x5000.

### Vazifa

To‘rtta decimal raqamni common cathode maskalariga aylantir. Chapdagi nollarni o‘chir, ammo barcha raqam nol bo‘lsa oxirgi nol ko‘rinsin. Raqamlar 0–9 deb kafolatlangan. Source saqlansin.

### Kutiladigan natija

RAM[0x5000–0x5003] = 0x00, 0x00, 0x4F, 0x07. Barcha raqam nol bo‘lsa 0x00, 0x00, 0x00, 0x3F.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Multiplex tick

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x5000; RAM: 0x06, 0x5B, 0x4F, 0x66. RAM[0x5100] = 0x02.

### Vazifa

Har chaqiruvda 0x41 portiga 0x00 yozib barcha digitlarni o‘chir, 0x40 portiga joriy maskani yoz, 0x41 portiga one-hot digit maskasini yoz. Indeksni modulo 4 oshir. Portlar pastki 8 bit bo‘yicha dekodlanadi. Indeks 0–3 deb kafolatlangan.

### Kutiladigan natija

OUT tartibi (port, data): (0x41, 0x00), (0x40, 0x4F), (0x41, 0x04). RAM[0x5100] = 0x03. Keyingi tickda maska 0x66, digit 0x08, indeks 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 5. PWM yorqinlik boshqaruvi

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x5000; maskalar: 0x06, 0x5B, 0x4F, 0x66. RAM[0x5100] = 0x00 (digit), RAM[0x5101] = 0x00 (phase). RAM[0x5200–0x5203] = 0x00, 0x01, 0x02, 0x04.

### Vazifa

Har tickda avval 0x41 portiga 0x00 yoz. Joriy digit uchun phase qiymati brightnessdan kichik bo‘lsa 0x40 ga segment maskasini, 0x41 ga one-hot maskani yoz; aks holda boshqa OUT qilma. Digit har tickda modulo 4 oshsin, phase faqat digit 3 dan 0 ga o‘tganda modulo 4 oshsin. Brightness 0–4, indeks va phase 0–3 deb kafolatlangan. 16 tickni sinab ko‘r.

### Kutiladigan natija

16 tickda yoqilgan digitlar (nol asosli tick:digit): 1:1, 2:2, 3:3, 6:2, 7:3, 11:3, 15:3. Jami OUT soni 30. Yakunda digit = 0x00, phase = 0x00; maskalar va brightness saqlanadi.

- [ ] Yechildi

### Yechim

```asm

```
