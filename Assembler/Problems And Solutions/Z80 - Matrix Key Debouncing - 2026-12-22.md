---
name: Z80 - Matrix Key Debouncing - 2026-12-22
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Matrix Key Debouncing

Sana: 2026-12-22

RAMdagi har bir sample tugmalar holatini bildiradi: 1 = bosilgan. Real vaqt va portlar talab qilinmaydi. Mashqlar mustaqil.

Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Manba RAM saqlansin (yozish aniq talab qilingan joydan tashqari).

## 1. Bosilish va qo‘yib yuborilish

Daraja: 1/5

### Boshlang‘ich qiymatlar

B = 0x35 (oldingi), C = 0x56 (yangi).

### Vazifa

D ga yangi bosilgan, E ga qo‘yib yuborilgan tugmalar maskasini yoz. BC saqlansin.

### Kutiladigan natija

D = 0x42, E = 0x21.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Uch sample bo‘yicha barqaror holat

Daraja: 2/5

### Boshlang‘ich qiymatlar

B = 0x15, C = 0x17, D = 0x35; E = 0x80 (oldingi barqaror holat).

### Vazifa

Uch sample bir xil bo‘lgan bitlarda yangi holatni qabul qil, farqli bitlarda eski holatni saqla. A ga natijani yoz; BC, DE saqlansin.

### Kutiladigan natija

A = 0x15.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Bitta tugma debounce counter

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 1, 0, 1, 1, 1, 0, 0, 1, 0, 0, 0; B = 11; C = 0 (barqaror holat).

### Vazifa

Qarama-qarshi holat ketma-ket 3 marta kelgandagina barqaror holatni o‘zgartir. Mos sample counterini nolga qaytar. D = bosilish hodisalari, E = qo‘yib yuborilish hodisalari; C = yakuniy holat. B = 0 da o‘qima.

### Kutiladigan natija

D = 0x01, E = 0x01, C = 0x00, HL = 0x400B.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Sakkiz tugma uchun parallel debounce

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x03, 0x01, 0x03, 0x03, 0x03, 0x02, 0x02, 0x02; B = 8; C = 0x00; DE = 0x5000.

### Vazifa

Har bir bit uchun ketma-ket 3 qarama-qarshi sample talab qil. Har sampledan keyin barqaror maskani destinationga yoz. C = yakuniy maska. B = 0 da o‘qima va yozma.

### Kutiladigan natija

0x5000: 0x00, 0x00, 0x01, 0x01, 0x03, 0x03, 0x03, 0x02; C = 0x02; DE = 0x5008; HL = 0x4008.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Debounce hodisalari navbati

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x03, 0x03, 0x03, 0x02, 0x02, 0x02, 0x00, 0x00, 0x00; B = 9; C = 0x00; DE = 0x5000; destination sig‘imi 8 byte.

### Vazifa

Har bit uchun 3 ketma-ket qarama-qarshi sample asosida debounce qil. Har o‘zgarishda ikki byte yoz: sample indeksi (0 dan), hodisa kodi (bit 0–2 tugma indeksi, bit 7 bosilishda 1, qo‘yib yuborishda 0). Bir sampleda bir nechta hodisa bo‘lsa indeks o‘sish tartibida yoz. A = hodisa soni; C = yakuniy holat; DE = keyingi bo‘sh adres. Sig‘im yetmasa butun joriy sample hodisalarini yozmay to‘xta, Carry = 1; aks holda 0.

### Kutiladigan natija

0x5000: 0x02, 0x80, 0x02, 0x81, 0x05, 0x00, 0x08, 0x01; A = 0x04, C = 0x00, DE = 0x5008, Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```
