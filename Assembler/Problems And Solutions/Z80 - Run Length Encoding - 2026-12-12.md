---
name: Z80 - Run Length Encoding - 2026-12-12
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# RLE siqish va ochish

Sana: 2026-12-12. Har test mustaqil. Tayyor natijani bevosita yuklama. RAM bloklari ustma-ust tushmaydi (alohida ko‘rsatilmasa).

## 1. Boshlang‘ich takrorlar

Daraja: 1/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** HL=0x4000, B=6; RAM [0x41,0x41,0x41,0x42,0x41,0x41].

**Vazifa:** Birinchi byte bilan teng bo‘lgan ketma-ket boshlang‘ich elementlar sonini C ga yoz. B=0 bo‘lsa o‘qima.

**Kutiladigan natija:** C=3; B=0 testida C=0.

### Yechim

```asm

```

## 2. Bitta RLE juftligini ochish

Daraja: 2/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** B=4, A=0x58, HL=0x5000.

**Vazifa:** A ni B marta RAMga yoz; HL keyingi bo‘sh adresni ko‘rsatsin. B=0 bo‘lsa yozma.

**Kutiladigan natija:** 0x5000 dan [0x58,0x58,0x58,0x58], HL=0x5004; nol testida HL=0x5000.

### Yechim

```asm

```

## 3. Siqilgan blok uzunligi

Daraja: 2/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** HL=0x4000, B=6; RAM [0x41,0x41,0x42,0x42,0x42,0x43].

**Vazifa:** Har ketma-ket bir xil qiymatlar guruhi uchun ikki byte (son, qiymat) kerak. Siqilgan hajmni DE ga hisobla, RAMni saqla.

**Kutiladigan natija:** DE=0x0006. B=0 testida DE=0x0000.

### Yechim

```asm

```

## 4. RLE encoder

Daraja: 3/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** HL=0x4000, DE=0x5000, B=8; RAM [0x41,0x41,0x41,0x42,0x43,0x43,0x43,0x43].

**Vazifa:** Har guruhni (son, qiymat) juftligi sifatida manzilga yoz. B=0 bo‘lsa yozma. Manba saqlansin; DE keyingi bo‘sh adres.

**Kutiladigan natija:** 0x5000 dan [3,0x41,1,0x42,4,0x43]; DE=0x5006.

### Yechim

```asm

```

## 5. Sig‘imi cheklangan decoder

Daraja: 4/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** HL=0x4000, DE=0x5000, B=3 (juftliklar), C=6 (sig‘im); RAM [2,0x41,3,0x42,2,0x43].

**Vazifa:** Juftliklarni och. Har juftlikdan oldin son qolgan sig‘imga sig‘ishini tekshir; sig‘masa shu juftlikni umuman yozma va Carry=1 bilan tugat. Nol sonli juftlik ham xato. Hammasi sig‘sa Carry=0. DE keyingi bo‘sh adres, C qolgan sig‘im.

**Kutiladigan natija:** 0x5000 dan [0x41,0x41,0x42,0x42,0x42]; DE=0x5005, C=1, Carry=1. C=7 testida yana ikki 0x43 yoziladi, DE=0x5007, C=0, Carry=0.

### Yechim

```asm

```
