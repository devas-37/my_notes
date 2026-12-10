---
name: Z80 - Indexed Records - 2026-12-10
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# IX/IY orqali strukturalar

Sana: 2026-12-10. Har test mustaqil; tayyor natijani bevosita yuklama. GPIO portlari shartli emulator qurilmasi, pastki 8 adres biti dekodlanadi; samplelar test qurilmasidan beriladi.

## 1. Maydonni o‘qish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** IX=0x4100; 0x4100 dan [0x12, 0x34, 0x56].

**Vazifa:** IX ni o‘zgartirmay ikkinchi maydonni A ga o‘qi.

**Kutiladigan natija:** A=0x34, IX=0x4100.

### Yechim

```asm

```

## 2. Manfiy displacement

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** IY=0x4202; 0x4200 dan [0x10, 0x20, 0x30].

**Vazifa:** IY dan ikki byte oldingi maydonni 1 ga oshir; IY saqlansin.

**Kutiladigan natija:** 0x4200 dan [0x11, 0x20, 0x30], IY=0x4202.

### Yechim

```asm

```

## 3. 16-bit maydon

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** IX=0x4300; 0x4300 dan [0x07, 0xFF, 0x12, 0x99].

**Vazifa:** Offset 1 dagi little-endian wordni 1 ga oshir va joyiga yoz; boshqa maydonlar saqlansin.

**Kutiladigan natija:** [0x07, 0x00, 0x13, 0x99].

### Yechim

```asm

```

## 4. Recordlar bo‘yicha yig‘indi

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** IX=0x4400, B=3; RAM [1, 20, 0, 2, 30, 0, 3, 40, 0]. Har record 3 byte.

**Vazifa:** Har recordning offset 1 maydonini 16-bit HL ga yig‘. B=0 bo‘lsa o‘qima.

**Kutiladigan natija:** HL=90 (0x005A); B=0 testida HL=0x0000.

### Yechim

```asm

```

## 5. ID bo‘yicha record yangilash

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** IX=0x4500, B=3, A=2, C=0x77; RAM [1, 10, 0, 2, 20, 0, 3, 30, 0].

**Vazifa:** 3-byte recordlarda offset 0 ID ni qidir; birinchi mos recordning offset 1 maydoniga C ni yoz. Topilsa A=1, aks holda A=0. B=0 ni hisobga ol.

**Kutiladigan natija:** RAM [1, 10, 0, 2, 0x77, 0, 3, 30, 0], A=1. ID=9 yoki B=0: RAM o‘zgarmaydi, A=0.

### Yechim

```asm

```
