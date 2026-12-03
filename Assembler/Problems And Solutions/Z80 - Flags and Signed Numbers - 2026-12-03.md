---
name: Z80 - Flags and Signed Numbers - 2026-12-03
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Flaglar va signed sonlar

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla va HALT bilan yakunla. Boshlang‘ich qiymatlarni o‘zing yukla. Natijalarni debuggerda tekshir. Tayyor natijani bevosita yuklash yechim hisoblanmaydi.

## 1. Carry va Zero farqi

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0xFF, B = 1. 8-bit qo‘shishni bajar. Qo‘shishdan keyingi Carry va Zero holatini mos ravishda D va E ga 0 yoki 1 sifatida yoz.

### Kutiladigan natija

A = 0x00, D = 1, E = 1.

### Yechim

```asm

```

## 2. Signed overflow

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0x7F, B = 1. Qo‘shishdan keyingi P/V va Carry holatlarini mos ravishda D va E ga yoz. Flaglarni qo‘shish natijasidan ol.

### Kutiladigan natija

A = 0x80, D = 1, E = 0.

### Yechim

```asm

```

## 3. Signed sonning modulini olish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0xF4 (−12). A dagi signed 8-bit sonning modulini unsigned qiymat sifatida A ga qaytar. Musbat son va nolni o‘zgartirma.

### Kutiladigan natija

A = 12 (0x0C). Qo‘shimcha testlar: 7 → 7, 0 → 0, 0x80 → 128.

### Yechim

```asm

```

## 4. Signed sonni 16 bitga kengaytirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 0xE7. Two’s complement signed qiymatini HL ga sign extension orqali ko‘chir. A saqlansin.

### Kutiladigan natija

HL = 0xFFE7 (−25), A = 0xE7. Qo‘shimcha test: A = 0x25 → HL = 0x0025.

### Yechim

```asm

```

## 5. Signed qiymatlarni taqqoslash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B va C signed 8-bit sonlar. Kattasini A ga yoz. B va C saqlansin. Oddiy unsigned Carry taqqoslash bilan cheklanma.

### Kutiladigan natija

B = 0xF6, C = 5 → A = 5; B = 0x80, C = 0x7F → A = 0x7F; B = 0xFD, C = 0xF8 → A = 0xFD; B = C = 0xFF → A = 0xFF.

### Yechim

```asm

```
