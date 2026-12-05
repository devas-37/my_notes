---
name: Z80 - LCD Text Coordinates - 2026-12-05
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# LCD 20×4 koordinatalari

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla va HALT bilan yakunla. Boshlang‘ich qiymatlarni yukla; tayyor natijani bevosita yuklama. Qo‘shimcha testlarni alohida bajar. Bu mashqlar faqat register va RAM hisob-kitoblari; real LCD yoki OUT talab qilinmaydi.

## 1. Qator boshlanish adresi

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan DB 0x00, 0x40, 0x14, 0x54 — HD44780 DDRAM qator boshlanishlari. B = 2 (noldan boshlanuvchi qator). Jadvaldan DDRAM adresini A ga o‘qi.

### Kutiladigan natija

A = 0x14. B = 3 bo‘lsa A = 0x54.

### Yechim

```asm

```

## 2. Cursor command hisoblash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 da xuddi shu to‘rt byte jadval: 0x00, 0x40, 0x14, 0x54. B = 1 (qator), C = 7 (ustun). Ikkala indeks noldan boshlanadi. DDRAM adresini hisoblab, bit 7 ni o‘rnatgan cursor commandni A ga yoz.

### Kutiladigan natija

A = 0xC7. B = 3, C = 19 bo‘lsa A = 0xE7.

### Yechim

```asm

```

## 3. Koordinatani tekshirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 4, C = 3. 20×4 ekran uchun B qator, C ustun. Qator 0–3 va ustun 0–19 bo‘lsa A = 1, aks holda A = 0. B va C saqlansin.

### Kutiladigan natija

A = 0. Qo‘shimcha: B = 3, C = 19 → A = 1; B = 0, C = 20 → A = 0.

### Yechim

```asm

```

## 4. Cursorni keyingi katakka surish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 1, C = 19. B qator, C ustun (ikkalasi valid). Cursorni bir katak oldinga sur; qator oxirida keyingi qatorning 0-ustuniga o‘t. Oxirgi qatorning oxirgi katagida o‘zgartirma.

### Kutiladigan natija

B = 2, C = 0. Qo‘shimcha: B = 0, C = 5 → B = 0, C = 6; B = 3, C = 19 → B = 3, C = 19.

### Yechim

```asm

```

## 5. Matn ekranidagi cursorni orqaga surish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 2, C = 0. B qator, C ustun (valid). 0x4100 dan DB 8, 12, 5, 0 — har qatorga yozilgan belgilar soni (0–20). C musbat bo‘lsa birga kamaytir; C = 0 va B musbat bo‘lsa oldingi qatorga o‘t, C ni o‘sha qator uzunligiga teng qil, uzunlik 20 bo‘lsa C = 19. B = C = 0 bo‘lsa o‘zgartirma. RAM saqlansin.

### Kutiladigan natija

B = 1, C = 12. Qo‘shimcha: B = 2, C = 4 → B = 2, C = 3; B = 0, C = 0 → B = 0, C = 0.

### Yechim

```asm

```
