---
name: Z80 - 8253 Timer Configuration - 2026-12-24
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# 8253 Timer Configuration

Sana: 2026-12-24

8253 uchun shartli portlar: counter 0–2 = 0x20–0x22, control = 0x23. Faqat binary, mode 0–5, low/high yozish tartibi (RW=3). Portlarning quyi 8 biti dekodlanadi. Real plata emas, emulator port logida tekshir.

Har bir test mustaqil. Natijani hardcode qilma. Ko‘rsatilmagan register va flaglar erkin. RAM uchun ajratilgan hududdan foydalan.

## 1. Control word

Daraja: 1/5

### Boshlang‘ich qiymatlar

B=1 (counter), C=2 (mode).

### Vazifa

Counter va mode asosida control word yarat, A ga qaytar. B va C saqlansin. Counter 0–2, mode 0–5.

### Kutiladigan natija

A=0x74. B=2,C=3 bo‘lsa A=0xB6.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Divisor uzatish

Daraja: 2/5

### Boshlang‘ich qiymatlar

B=2, HL=0x1234.

### Vazifa

Control word (mode 3) va divisorning ikki baytini tegishli portlarga chiqar. HL saqlansin.

### Kutiladigan natija

OUT ketma-ketligi (port:qiymat): 0x23:0xB6, 0x22:0x34, 0x22:0x12.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Chastotadan divisor

Daraja: 3/5

### Boshlang‘ich qiymatlar

HL=1000 (Hz), clock=60000 Hz.

### Vazifa

Butun bo‘lish orqali divisorni DE ga hisobla. Nol chastotada Carry=1 va DE saqlansin; aks holda Carry=0. Kirish 1–60000 Hz yoki nol.

### Kutiladigan natija

DE=0x003C, Carry=0. HL=700 bo‘lsa DE=0x0055; HL=0 bo‘lsa Carry=1.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Counter latch o‘qish

Daraja: 4/5

### Boshlang‘ich qiymatlar

B=1; emulator 0x21 portidan navbat bilan 0xFE, 0x12 qaytaradi.

### Vazifa

Counter latch command (RW=0, qolgan quyi bitlar nol) yubor, so‘ng low va high baytlarni o‘qib HL ga yig‘. B saqlansin.

### Kutiladigan natija

OUT 0x23:0x40; ikki IN 0x21; HL=0x12FE.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Konfiguratsiya jadvali

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL=0x4000, B=3. RAM recordlari (counter, mode, divisor low, divisor high): [0x00,0x02,0xE8,0x03], [0x02,0x03,0x34,0x12], [0x01,0x00,0x00,0x00].

### Vazifa

Avval barcha recordlarni tekshir: counter 0–2, mode 0–5, counter takrorlanmasin. Nol divisor 65536 degani. Xatoda OUT yo‘q, HL va B saqlansin, Carry=1. Muvaffaqiyatda har record uchun control, low, high yoz; HL oxiriga o‘tsin, B=0, Carry=0. B=0 bo‘lsa o‘qish ham yozish ham yo‘q.

### Kutiladigan natija

OUT: 0x23:0x34, 0x20:0xE8, 0x20:0x03; 0x23:0xB6, 0x22:0x34, 0x22:0x12; 0x23:0x70, 0x21:0x00, 0x21:0x00. HL=0x400C, B=0, Carry=0. Oxirgi counter 2 bo‘lsa xato.

- [ ] Yechildi

### Yechim

```asm

```
