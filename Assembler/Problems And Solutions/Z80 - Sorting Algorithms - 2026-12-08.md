---
name: Z80 - Sorting Algorithms - 2026-12-08
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Massivlarni tartiblash

Barcha massiv elementlari unsigned byte. Har test mustaqil.

## 1. Ikki qo‘shni elementni tartiblash

- [ ] Yechildi

### Boshlang‘ich qiymatlar

0x4000 dan boshlab [9, 3].

### Vazifa

Ikki unsigned byte o‘sish tartibida bo‘lsin; kerak bo‘lsa almashtir.

### Kutiladigan natija

[3, 9].

### Yechim

```asm

```

## 2. Bitta bubble pass

- [ ] Yechildi

### Boshlang‘ich qiymatlar

0x4000 dan [5, 1, 4, 2, 3], B=5.

### Vazifa

Chapdan o‘ngga har bir qo‘shni juftlikni bir martadan tekshir va noto‘g‘ri tartibda bo‘lsa almashtir.

### Kutiladigan natija

[1, 4, 2, 3, 5].

### Yechim

```asm

```

## 3. Bubble sort

- [ ] Yechildi

### Boshlang‘ich qiymatlar

0x4000 dan [7, 2, 7, 0, 4], B=5.

### Vazifa

Massivni joyida unsigned o‘sish tartibida to‘liq tartibla.

### Kutiladigan natija

[0, 2, 4, 7, 7].

### Yechim

```asm

```

## 4. Tartiblangan massivga element kiritish

- [ ] Yechildi

### Boshlang‘ich qiymatlar

0x4000 dan [2, 5, 8, 12, 0], A=6, B=4; sig‘im 5 byte.

### Vazifa

A ni tartibni buzmasdan kirit; yangi uzunlikni B ga yoz.

### Kutiladigan natija

[2, 5, 6, 8, 12], B=5.

### Yechim

```asm

```

## 5. Erta tugaydigan bubble sort

- [ ] Yechildi

### Boshlang‘ich qiymatlar

0x4000 dan [1, 3, 2, 4, 5], B=5, C=0.

### Vazifa

Har passda barcha to‘rtta qo‘shni juftlikni tekshir. C da passlar sonini hisobla; almashtirish bo‘lmagan passdan keyin tugat. B=0 yoki B=1 bo‘lsa pass bajarma.

### Kutiladigan natija

[1, 2, 3, 4, 5], C=2; B=0 yoki B=1 testida C=0 va RAM o‘zgarmaydi.

### Yechim

```asm

```
