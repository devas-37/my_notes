---
name: Z80 - FAT12 Cluster Chains - 2026-12-22
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# FAT12 Cluster Chains

Sana: 2026-12-22

FAT12 jadvali RAMda simulyatsiya qilinadi. Har bir entry 12 bit; juft indeks quyi 12 bit, toq indeks yuqori 12 bit. 0xFF8–0xFFF zanjir oxiri; 0xFF7 yaroqsiz klaster. Mashqlar mustaqil.

Natijalarni hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. Manba RAM saqlansin (yozish aniq talab qilingan joydan tashqari).

## 1. Entry adresi

Daraja: 1/5

### Boshlang‘ich qiymatlar

HL = 0x4000, BC = 0x0123 (klaster).

### Vazifa

FAT12 entry boshlanadigan byte adresini DE ga, indeks toqligini A ga (0 yoki 1) yoz. HL va BC saqlansin.

### Kutiladigan natija

DE = 0x41B4, A = 0x01.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Juft entry dekodlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x34, 0xA2, 0x56.

### Vazifa

Juft entryni DE ga ajrat. RAM va HL saqlansin.

### Kutiladigan natija

DE = 0x0234.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Toq entryni yangilash

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x34, 0xA2, 0x56; DE = 0x0789.

### Vazifa

Toq entryni DE qiymatiga almashtir, juft entry o‘zgarmasin. DE 0x0FFF dan katta bo‘lsa Carry = 1 va yozma; aks holda Carry = 0.

### Kutiladigan natija

RAM: 0x34, 0x92, 0x78; Carry = 0. DE = 0x1000 testida RAM o‘zgarmaydi, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Klaster zanjirini kuzatish

Daraja: 4/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x00, 0x00, 0x00, 0x04, 0xF0, 0xFF, 0x03, 0x00, 0x00; BC = 0x0002; DE = 0x5000.

### Vazifa

Jadvalda 0–5 indekslar bor. 2–5 klasterlar yaroqli. Zanjirni kuzatib har bir klaster raqamini destinationga little-endian word qilib yoz. Maksimal 4 klaster; oxirgi marker yozilmasin. A = yozilgan klaster soni; Carry = 1 agar yaroqsiz indeks yoki limitdan keyin zanjir davom etsa, aks holda 0.

### Kutiladigan natija

0x5000: 0x02, 0x00, 0x04, 0x00, 0x03, 0x00; DE = 0x5006; A = 0x03; Carry = 0.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Siklik zanjirni aniqlash

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL = 0x4000; RAM: 0x00, 0x00, 0x00, 0x03, 0x20, 0x00, 0x00, 0x00, 0x00; BC = 0x0002; 0x5000 dagi visited bitmap = 0x00.

### Vazifa

2–5 klasterlar uchun bitmapning mos indeks bitidan foydalan. Har bir yangi klasterni belgilab, takroriy klasterga kelganda to‘xta. A = noyob klaster soni; DE = takrorlangan klaster; Carry = 1 siklda yoki yaroqsiz indeksda, 0 oxirgi markerda. Yaroqsiz indeksda DE = shu indeks; muvaffaqiyatda DE = oxirgi marker. FAT jadvali saqlansin.

### Kutiladigan natija

A = 0x02, DE = 0x0002, (0x5000) = 0x0C, Carry = 1.

- [ ] Yechildi

### Yechim

```asm

```
