---
name: Z80 - GPIO Bitfields - 2026-12-10
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# GPIO portlarida bit maydonlari

Sana: 2026-12-10. Har test mustaqil; tayyor natijani bevosita yuklama. GPIO portlari shartli emulator qurilmasi, pastki 8 adres biti dekodlanadi; samplelar test qurilmasidan beriladi.

## 1. Chiqish bitini almashtirish

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** 0x4600 dagi shadow byte=0xA5; port=0x20.

**Vazifa:** Bit 3 ni toggle qil, shadowga yoz va portga chiqar; boshqa bitlar saqlansin.

**Kutiladigan natija:** Shadow va portga yozilgan byte=0xAD.

### Yechim

```asm

```

## 2. Ikki bitli maydon

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** Shadow (0x4600)=0xD3, B=2.

**Vazifa:** Bit 4–5 maydonini B qiymati bilan almashtir, boshqa bitlarni saqla; shadow va 0x20 portga yoz.

**Kutiladigan natija:** 0xE3.

### Yechim

```asm

```

## 3. Kirishdagi o‘zgarishlar

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** Oldingi sample (0x4601)=0x35; 0x21 portdan yangi sample=0x56.

**Vazifa:** Faqat 0 dan 1 ga o‘tgan bitlar maskasini B ga, 1 dan 0 ga o‘tganlarni C ga yoz; yangi sampleni 0x4601 ga saqla.

**Kutiladigan natija:** B=0x42, C=0x21, (0x4601)=0x56.

### Yechim

```asm

```

## 4. Active-low tugma hodisasi

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** Oldingi sample=0xFF (0x4601); ketma-ket port samplelari [0xFE, 0xFE, 0xFC, 0xFF].

**Vazifa:** Har sample uchun faqat yangi bosilgan tugmalar maskasini 0x4700 dan yoz; ushlab turilgan tugma qayta hodisa bermasin. Oxirgi sampleni saqla.

**Kutiladigan natija:** 0x4700 dan [0x01, 0x00, 0x02, 0x00]; (0x4601)=0xFF.

### Yechim

```asm

```

## 5. Masked GPIO update subroutine

- [ ] Yechildi

**Boshlang‘ich qiymatlar:** SP=0x8000; shadow (0x4600)=0xA5; B=0x3C (mask), C=0x16 (yangi bitlar).

**Vazifa:** CALL orqali subroutine yoz: faqat maskadagi bitlarni C dan ol, qolganlarini shadowdan saqla. Shadow va 0x20 portga yoz. BC va SP tiklansin. B=0 testida portga yozma.

**Kutiladigan natija:** Shadow va port=0x95, BC=0x3C16, SP=0x8000 (CALL dan keyin qaytganda). B=0: shadow o‘zgarmaydi, OUT bajarilmaydi.

### Yechim

```asm

```
