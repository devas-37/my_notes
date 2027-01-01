---
name: Z80 - PSG Pitch Tables - 2027-01-01
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# PSG Pitch Tables

Sana: 2027-01-01

Har masala mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Testlarni alohida bajar. YM2149 tone modeli: 2 MHz clock, chastota = 125000 / period.

## 1. Perioddan chastota

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 0x00FA, PSG clock = 2 MHz.

### Vazifa

125000 / period qiymatini butun Hz sifatida DE ga yoz; period nol bo‘lsa Carry = 1 va DE = 0. HL saqlansin.

### Kutiladigan natija

DE = 500, Carry = 0. HL = 0 testida DE = 0, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Chastotadan period

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 440 (Hz).

### Vazifa

125000 / HL ni eng yaqin butun songa yaxlitla (teng masofada yuqoriga). DE ga 1–4095 oralig‘idagi periodni qaytar; diapazondan tashqarida yoki nol chastotada DE = 0, Carry = 1.

### Kutiladigan natija

DE = 0x011C, Carry = 0. HL = 1000 bo‘lsa DE = 125.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Oktava bo‘yicha period

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x0773, B = 3.

### Vazifa

Periodni 2 ning B-darajasiga bo‘l, eng yaqin butunga bir marta yaxlitla (teng masofada yuqoriga). B 0–7 bo‘lsin; natija nol yoki parametr noto‘g‘ri bo‘lsa Carry = 1, DE = 0. HL va B saqlansin.

### Kutiladigan natija

DE = 0x00EE, Carry = 0. B = 0 bo‘lsa DE = 0x0773.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Nota jadvalidan period

Daraja: 4/5

### Boshlang‘ich qiymatlar

A = 26; 0x4000 da 12 ta 16-bit little-endian period: 1911, 1804, 1703, 1607, 1517, 1432, 1351, 1276, 1204, 1136, 1073, 1012.

### Vazifa

A ni 12 ga bo‘lib oktava va nota indeksini top. Jadvaldagi periodni oktavaga mos ravishda 2 darajasiga bo‘l, eng yaqin butunga yaxlitla. A 0–95 oralig‘ida bo‘lsin. HL natija, Carry xato belgisi; xatoda HL = 0. Jadval va A saqlansin.

### Kutiladigan natija

HL = 426 (0x01AA), Carry = 0. A = 96 bo‘lsa HL = 0, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Pitch bend interpolatsiyasi

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 284, DE = 268, B = 96.

### Vazifa

B 0–128 oralig‘ida ikki period orasidagi ulushni bildiradi. Natijani floor((HL*(128-B)+DE*B+64)/128) qoidasida IX ga yoz. Ikkala period 1–4095 bo‘lsin. Oraliq overflow bo‘lmasin. Xatoda IX = 0, Carry = 1; aks holda Carry = 0. HL, DE, B saqlansin.

### Kutiladigan natija

IX = 272 (0x0110), Carry = 0. B = 0 da IX = 284; B = 128 da IX = 268; B = 129 da xato.

- [ ] Yechildi

### Yechim

```asm

```
