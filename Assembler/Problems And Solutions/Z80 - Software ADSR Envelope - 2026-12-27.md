---
name: Z80 - Software ADSR Envelope - 2026-12-27
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Software ADSR Envelope

Sana: 2026-12-27

Har bir masala mustaqil. Volume 0–15, tick diskret vaqt birligi. Bu dasturiy model, YM2149 hardware envelope emas. Manba RAM saqlansin; ko‘rsatilmagan register va flaglar erkin. Natijalarni hardcode qilma.

## 1. Attack qadami

Daraja: 1/5

### Boshlang‘ich qiymatlar

A=0x0D, B=0x04.

### Vazifa

A ni B ga oshir, 15 dan oshsa 15 da to‘xtat. B saqlansin.

### Kutiladigan natija

A=0x0F. Qo‘shimcha: A=0x02, B=0x03 → A=0x05; A=0x0F, B=0xFF → A=0x0F.

- [ ] Yechildi

### Yechim

```asm

```

## 2. Decay qadami

Daraja: 2/5

### Boshlang‘ich qiymatlar

A=0x0E, B=0x05 (qadam), C=0x0B (sustain).

### Vazifa

A ni B ga kamaytir, C dan pastga tushirma. A dastlab C dan past bo‘lsa ham C ga tenglashtir. BC saqlansin.

### Kutiladigan natija

A=0x0B. Qo‘shimcha: A=0x0F, B=0x02, C=0x08 → A=0x0D.

- [ ] Yechildi

### Yechim

```asm

```

## 3. Attack jadvali

Daraja: 3/5

### Boshlang‘ich qiymatlar

A=0x00, B=0x04, C=6, HL=0x5000; buffer 6 byte.

### Vazifa

Har tickda volume B ga oshsin, maksimal 15. Har tickdan keyingi qiymatni bufferga yoz. C=0 bo‘lsa yozma. B saqlansin; HL keyingi bo‘sh adres bo‘lsin.

### Kutiladigan natija

Buffer: 0x04, 0x08, 0x0C, 0x0F, 0x0F, 0x0F. A=0x0F, HL=0x5006.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Gate asosida envelope

Daraja: 4/5

### Boshlang‘ich qiymatlar

A=0x00, HL=0x4000, DE=0x5000, B=8. Manba: 0x01, 0x01, 0x01, 0x00, 0x00, 0x01, 0x00, 0x00.

### Vazifa

Har gate=1 tickda volume 6 ga oshsin (maksimal 15), gate=0 tickda 4 ga kamaysin (minimal 0). Har tick natijasini yoz. B=0 bo‘lsa o‘qima va yozma. HL va DE keyingi adreslarga o‘tsin, B=0.

### Kutiladigan natija

Buffer: 0x06, 0x0C, 0x0F, 0x0B, 0x07, 0x0D, 0x09, 0x05. A=0x05, HL=0x4008, DE=0x5008, B=0.

- [ ] Yechildi

### Yechim

```asm

```

## 5. To‘liq ADSR state machine

Daraja: 5/5

### Boshlang‘ich qiymatlar

HL=0x4000, DE=0x5000, B=12. Volume=0, holat idle, oldingi gate=0. Gate oqimi: 1,1,1,1,1,1,0,0,1,1,0,0.

### Vazifa

Gate 0→1 bo‘lsa joriy volume dan attack boshlansin; gate 1→0 bo‘lsa release boshlansin. Attack har tick +5 (15 ga yetganda keyingi tick decay); decay har tick −3 (9 ga yetganda keyingi tick sustain); sustain 9; release har tick −4 (0 da idle). Har tick faqat bitta faza amali bajarilsin, o‘tishdan keyin yangi faza shu tickda ikkinchi amal bajarmasin. Idle 0. Har tickdan keyin volume yoz. B=0 bo‘lsa RAMga tegma. A oxirgi volume, HL va DE keyingi adreslar, B=0.

### Kutiladigan natija

Buffer: 0x05, 0x0A, 0x0F, 0x0C, 0x09, 0x09, 0x05, 0x01, 0x06, 0x0B, 0x07, 0x03. A=0x03, HL=0x400C, DE=0x500C, B=0; oxirgi holat release.

- [ ] Yechildi

### Yechim

```asm

```
