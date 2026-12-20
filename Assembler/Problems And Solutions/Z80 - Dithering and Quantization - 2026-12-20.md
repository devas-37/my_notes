---
name: Z80 - Dithering and Quantization - 2026-12-20
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Dithering and Quantization

Sana: 2026-12-20

Har bir test mustaqil. Standart Z80 instructionlaridan foydalan. Natijalarni hardcode qilma. Manba, destination, dastur va stack hududlari kesishmaydi. Ko‘rsatilmagan register va flaglar erkin. Adreslar chegaradan oshmaydi.

## 1. 4-bit rangga kvantlash

Daraja: 1/5

### Boshlang‘ich qiymatlar

A = 0xAB.

### Vazifa

8-bit unsigned yorqinlikni quyi 4 bitni tashlab 4-bit rangga aylantir. B ga yoz; A saqlansin.

### Kutiladigan natija

B = 0x0A. A = 0xAB. Qo‘shimcha: A = 0xFF → B = 0x0F.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Yaxlitlangan kvantlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

A = 0x9D.

### Vazifa

Yorqinlikni 16 ga bo‘lib eng yaqin butun songa yaxlitla (teng masofada yuqoriga). Natijani 15 bilan chekla va B ga yoz. A saqlansin.

### Kutiladigan natija

B = 0x0A. Qo‘shimcha: 0x07 → 0x00; 0x08 → 0x01; 0xFF → 0x0F.

- [ ] Yechildi

### Yechim

```asm

```

## 3. 2×2 ordered dithering

Daraja: 3/5

### Boshlang‘ich qiymatlar

B = 3 (X), C = 2 (Y), A = 0x70. 0x4000 dagi threshold jadvali qator bo‘yicha: 0x20, 0xA0, 0xE0, 0x60.

### Vazifa

X va Y ning juft/toqligiga mos thresholdni tanla. A thresholdga teng yoki katta bo‘lsa D = 1, aks holda D = 0. ABC saqlansin.

### Kutiladigan natija

D = 0x00. Qo‘shimcha: B = 2, C = 2 → D = 0x01.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Monoxrom scanline

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4100, DE = 0x5000. Manba: 0x10, 0x80, 0xFF, 0x7F, 0x81, 0x00, 0x90, 0x40.

### Vazifa

8 pikselni threshold 0x80 bilan binarizatsiya qil. Birinchi piksel bit 7 ga mos. Natijani destinationga yoz; manba saqlansin. HL va DE keyingi adresga o‘tsin.

### Kutiladigan natija

(0x5000) = 0x6A; HL = 0x4108; DE = 0x5001.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Ditherlangan 4×4 tasvir

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4200, DE = 0x5100. 16 pikselning hammasi 0x80. 2×2 threshold jadvali 0x4000 da: 0x20, 0xA0, 0xE0, 0x60.

### Vazifa

4×4 tasvirni qator bo‘yicha ordered dithering bilan monoxromga aylantir. Har qator bitta byte, chap piksel bit 7, quyi 4 bit nol. Thresholdga teng qiymat oq. Manba va jadval saqlansin.

### Kutiladigan natija

Destination: 0xA0, 0x50, 0xA0, 0x50. HL = 0x4210; DE = 0x5104.

- [ ] Yechildi

### Yechim

```asm

```
