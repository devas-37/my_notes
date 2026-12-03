---
name: Z80 - Keyboard and Port IO - 2026-12-03
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Keyboard va I/O portlar

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla va HALT bilan yakunla. Boshlang‘ich qiymatlarni o‘zing yukla. Natijalarni debuggerda tekshir. Tayyor natijani bevosita yuklash yechim hisoblanmaydi.

## 1. Active-low tugmalar

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0xED — keyboard rowdan o‘qilgan simulyatsiya qiymati. Faqat pastki 5 bit tugmalarga tegishli. Bosilgan tugmalarni 1 bilan ifodalovchi maskani A ga yoz, yuqori 3 bitni nol qil.

### Kutiladigan natija

A = 0x12. Qo‘shimcha test: 0xFF → 0x00.

### Yechim

```asm

```

## 2. Tugma indeksi

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0xF7 — active-low row. Pastki 5 bit ichida birinchi bosilgan tugmaning indeksini (0 dan 4 gacha, LSB dan boshlab) C ga yoz. Hech biri bosilmagan bo‘lsa C = 0xFF.

### Kutiladigan natija

C = 3. Qo‘shimcha test: A = 0xED → C = 1; A = 0xFF → C = 0xFF.

### Yechim

```asm

```

## 3. Keymap orqali ASCII olish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB "QWERT". C — tugma indeksi. Indeks 0–4 bo‘lsa tegishli ASCII qiymatini A ga yukla, aks holda A = 0. Jadval chegarasidan tashqariga o‘qima.

### Kutiladigan natija

C = 3 → A = 0x52 (R); C = 0 → A = 0x51 (Q); C = 0xFF → A = 0.

### Yechim

```asm

```

## 4. Row select signallari

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

BC = 0xFEFE. 8 ta rowni tanlash uchun yuqori byte B dagi yagona 0 bitni har iteratsiyada keyingi bitga o‘tkaz. Har bir iteratsiyada A = 0x00 qiymatini OUT (C), A orqali yubor. C o‘zgarmasin. Aynan 8 ta I/O write bajarilsin. Buni faqat emulator bus monitorida yoki xavfsiz test portida sinab ko‘r.

### Kutiladigan natija

I/O write adreslari ketma-ket: 0xFEFE, 0xFDFE, 0xFBFE, 0xF7FE, 0xEFFE, 0xDFFE, 0xBFFE, 0x7FFE. Har safar data = 0x00.

### Yechim

```asm

```

## 5. Yangi bosilgan tugmani aniqlash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 da oldingi active-low row qiymati, 0x4001 da yangi qiymat saqlangan. Pastki 5 bit orasida faqat oldin qo‘yib yuborilgan, hozir bosilgan tugmalarni 1 bilan belgilovchi maskani A ga yoz. Keyin yangi row qiymatini 0x4000 ga saqla.

### Kutiladigan natija

Oldingi = 0xFD, yangi = 0xF5 → A = 0x08, (0x4000) = 0xF5. Qo‘shimcha testlar: 0xF5 → 0xF5: A = 0; 0xF5 → 0xFF: A = 0; 0xFF → 0xED: A = 0x12.

### Yechim

```asm

```
