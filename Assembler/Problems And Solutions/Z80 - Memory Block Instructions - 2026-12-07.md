---
name: Z80 - Memory Block Instructions - 2026-12-07
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Xotira bloklari va maxsus instructionlar

**Sana:** 07.12.2026

Har bir masala mustaqil. RAM adreslari yozish mumkin bo‘lgan xotira deb olinadi. Ko‘rsatilmagan flaglar tekshirilmaydi.

Har bir masalani ORG 0x0000 dan boshlanadigan mustaqil dastur sifatida yoz va HALT bilan yakunla. Har testni alohida boshlang‘ich holatdan bajar.

## 1. RAM blokini bir xil qiymat bilan to‘ldirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4000–0x4005 kataklari 0x00; HL=0x4000, BC=6.

**Vazifa:** Oltita katakni 0xA5 bilan to‘ldir. LDIR instructionidan foydalan; blok tashqarisiga yozma.

**Kutiladigan natija:** 0x4000–0x4005: 0xA5, 0xA5, 0xA5, 0xA5, 0xA5, 0xA5.

### Yechim

```asm

```

## 2. Ustma-ust blokni o‘ngga ko‘chirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4000 dan DB 1, 2, 3, 4, 5, 6.

**Vazifa:** Birinchi beshta byte ni 0x4001 dan boshlab nusxala. LDDR ishlat; manba va manzil ustma-ust tushishini hisobga ol.

**Kutiladigan natija:** 0x4000–0x4005: 1, 1, 2, 3, 4, 5.

### Yechim

```asm

```

## 3. Oxirgi mos byte ni topish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4000 dan DB 0x11, 0x42, 0x33, 0x42, 0x55; A=0x42.

**Vazifa:** CPDR yordamida oxiridan boshiga qidir. Topilsa HL ga mos byte ning haqiqiy adresini, B ga 1 yoz. Topilmasa HL=0x0000, B=0. Ikkinchi test A=0x99.

**Kutiladigan natija:** Birinchi test HL=0x4003, B=1; ikkinchi test HL=0x0000, B=0.

### Yechim

```asm

```

## 4. Blokni chapga siljitib elementni o‘chirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4000 dan DB 10, 20, 30, 40, 50, 60; C=2 (noldan boshlanuvchi indeks).

**Vazifa:** C indeksidagi elementni o‘chir: undan keyingi elementlarni bir katak chapga LDIR bilan ko‘chir, oxirgi katakni 0 qil. C=5 bo‘lgan testda hech qanday blok ko‘chirma.

**Kutiladigan natija:** C=2 testida 10, 20, 40, 50, 60, 0; C=5 testida 10, 20, 30, 40, 50, 0.

### Yechim

```asm

```

## 5. Uzunligi o‘zgaruvchan blokni xavfsiz ko‘chirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** HL=0x4000, DE=0x4002, BC=4; 0x4000 dan DB 1, 2, 3, 4, 5, 6.

**Vazifa:** Memmove kabi subroutine yoz: BC byte ni manbadan manzilga ustma-ust tushsa ham to‘g‘ri ko‘chir. BC=0 bo‘lsa RAM o‘zgarmasin. Manba va manzil bloklari 16-bit adres chegarasidan o‘tmaydi. Stack uchun SP=0x8000. Qo‘shimcha test HL=0x4002, DE=0x4000, BC=4; har testda RAMni qayta boshlang‘ich holatga keltir.

**Kutiladigan natija:** Birinchi test: 1, 2, 1, 2, 3, 4. Ikkinchi test: 3, 4, 5, 6, 5, 6. BC=0 testida: 1, 2, 3, 4, 5, 6; SP qaytishda 0x8000 (CALL dan oldingi qiymat).

### Yechim

```asm

```
