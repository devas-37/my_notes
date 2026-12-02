---
name: Z80 - Indexed Addressing - 2026-12-02
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# IX va IY bilan ishlash

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla va asosiy dasturni HALT bilan yakunla. Boshlang‘ich qiymatlarni o‘zing yukla. Natijani debugger orqali tekshir. Tayyor natijani bevosita yuklash yechim hisoblanmaydi.

## 1. Offset orqali o‘qish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

IX = 0x4000. Shu adresdan boshlab DB 11, 22, 33, 44. IX ni o‘zgartirmasdan uchinchi elementni A ga o‘qi.

### Kutiladigan natija

A = 33, IX = 0x4000.

### Yechim

```asm

```

## 2. Manfiy offset

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

IX = 0x4003. 0x4000 dan boshlab DB 10, 20, 30, 40. IX ga nisbatan -2 offsetdagi qiymatni C ga o‘qi.

### Kutiladigan natija

C = 20, IX = 0x4003.

### Yechim

```asm

```

## 3. Record maydonini yangilash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

IX = 0x4000. Record: DB 7, 25, 0x80 (ID, ball, status). Faqat ballni 5 ga oshir va statusning 0-bitini o‘rnat. ID o‘zgarmasin.

### Kutiladigan natija

0x4000 dan boshlab: 7, 30, 0x81.

### Yechim

```asm

```

## 4. Recordlar bo‘ylab yurish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

0x4000 dan boshlab DB 1, 10, 2, 20, 3, 30. Har record 2 byte: ID va ball. IX orqali har recordning ballini 1 ga oshir, ID larni saqla.

### Kutiladigan natija

0x4000 dan boshlab: 1, 11, 2, 21, 3, 31.

### Yechim

```asm

```

## 5. Ikki record maydonini almashtirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

IX = 0x4000, IY = 0x4100. Birinchi record DB 1, 45, 8; ikkinchisi DB 2, 90, 9. Faqat offset 1 dagi ball maydonlarini almashtir. IX va IY o‘zgarmasin.

### Kutiladigan natija

0x4000: 1, 90, 8; 0x4100: 2, 45, 9.

### Yechim

```asm

```
