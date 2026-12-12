---
name: Z80 - Circular Buffers - 2026-12-12
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Halqali buferlar

Sana: 2026-12-12. Har test mustaqil. Tayyor natijani bevosita yuklama. RAM bloklari ustma-ust tushmaydi (alohida ko‘rsatilmasa).

## 1. Indeksni aylantirish

Daraja: 1/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** B=7; sig‘im 8.

**Vazifa:** B ni birga oshir, sig‘imga yetganda nolga qaytar. B=3 bilan ham tekshir.

**Kutiladigan natija:** B=0; ikkinchi test B=4.

### Yechim

```asm

```

## 2. Halqali adres

Daraja: 2/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** HL=0x4800, B=6, C=4; sig‘im 8.

**Vazifa:** B indeksidan C qadam oldinga yurib, aylanishni hisobga olgan adresni HL ga yoz.

**Kutiladigan natija:** HL=0x4802.

### Yechim

```asm

```

## 3. Bo‘sh va to‘la bufer

Daraja: 2/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** B=6 (read), C=2 (write); sig‘im 8, bitta katak doim bo‘sh.

**Vazifa:** Band kataklar sonini A ga, yozish mumkin bo‘lgan kataklar sonini D ga yoz. B va C saqlansin.

**Kutiladigan natija:** A=4, D=3. B=C=2 testida A=0, D=7.

### Yechim

```asm

```

## 4. Enqueue

Daraja: 3/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4800 dan [0,0,0,0,0,0,0,0]; B=3 (read), C=7 (write), A=0x41.

**Vazifa:** Bitta byte yoz; write indeksini aylantir. To‘la bo‘lsa yozma va Carry=1, aks holda Carry=0. Sig‘im 8, bitta katak bo‘sh.

**Kutiladigan natija:** (0x4807)=0x41, C=0, Carry=0. B=0,C=7 testida RAM va C o‘zgarmaydi, Carry=1.

### Yechim

```asm

```

## 5. Dequeue subroutine

Daraja: 4/5

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4800 dan [0x43,0,0,0,0,0,0x41,0x42]; B=6 (read), C=1 (write), SP=0x8000.

**Vazifa:** CALL orqali bitta byte o‘qiydigan subroutine yoz. A da byte qaytar, B ni aylantir, C va RAM saqlansin. Bo‘sh bo‘lsa Carry=1 va B o‘zgarmasin, aks holda Carry=0. Ketma-ket to‘rt marta chaqir.

**Kutiladigan natija:** Birinchi uch natija A=0x41,0x42,0x43 va Carry=0; B mos ravishda 7,0,1. To‘rtinchi chaqiruv Carry=1, B=1; SP har qaytishda 0x8000.

### Yechim

```asm

```
