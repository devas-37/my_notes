---
name: Z80 - Array Search and Filtering - 2026-12-01
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Array qidirish va filtrlash

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla, asosiy dasturni HALT bilan yakunla. Boshlang‘ich qiymatlarni o‘zing yukla. Natijalarni debugger orqali tekshir; tayyor yechim berilmagan.

## 1. Birinchi mos element

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 8, 21, 7, 30, 12. Birinchi 20 dan katta unsigned qiymatni top. HL uning adresini, A qiymatini saqlasin.

### Kutiladigan natija

HL = 0x4001, A = 21.

### Yechim

```asm

```

## 2. Minimum qiymat va adres

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 17, 9, 31, 4, 12, 4. Eng kichik unsigned qiymatni top, A ga yoz va DE ga uning birinchi uchragan adresini yoz.

### Kutiladigan natija

A = 4, DE = 0x4003.

### Yechim

```asm

```

## 3. Oraliqdagi elementlar

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 9, 10, 15, 20, 21, 0, 19. 10 dan 20 gacha (ikkala chegara ham kiradi) bo‘lgan unsigned elementlarni sana.

### Kutiladigan natija

C = 4.

### Yechim

```asm

```

## 4. Filtrlab nusxalash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 3, 18, 7, 25, 10, 2. Faqat 10 yoki undan katta unsigned elementlarni tartibini saqlagan holda 0x5000 dan boshlab yoz. C ga nusxalangan elementlar sonini yoz.

### Kutiladigan natija

0x5000 dan boshlab: 18, 25, 10. C = 3.

### Yechim

```asm

```

## 5. Ikki arrayni taqqoslash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 4, 8, 15, 16, 23; 0x4100 dan boshlab DB 4, 9, 15, 17, 23. Bir xil indeksdagi qiymatlarni solishtir. Farqli juftliklar sonini C ga, ularning noldan boshlanuvchi indekslarini 0x5000 dan boshlab yoz.

### Kutiladigan natija

C = 2. 0x5000 = 1, 0x5001 = 3.

### Yechim

```asm

```
