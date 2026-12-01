---
name: Z80 - Stack and Subroutines - 2026-12-01
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Stack va subroutine

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla, asosiy dasturni HALT bilan yakunla. Boshlang‘ich qiymatlarni o‘zing yukla. Natijalarni debugger orqali tekshir; tayyor yechim berilmagan.

## 1. Registerlarni saqlash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

SP = 0x9000, BC = 0x1234, DE = 0x5678. BC va DE ni stackka saqla, ikkalasini nolga aylantir, so‘ng asl qiymatlarini tikla.

### Kutiladigan natija

BC = 0x1234, DE = 0x5678, SP = 0x9000.

### Yechim

```asm

```

## 2. Stack orqali almashtirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

SP = 0x9000, BC = 0x1122, DE = 0x3344. Faqat PUSH va POP yordamida BC va DE qiymatlarini almashtir (boshlang‘ich yuklash bundan mustasno).

### Kutiladigan natija

BC = 0x3344, DE = 0x1122, SP = 0x9000.

### Yechim

```asm

```

## 3. Birinchi subroutine

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

SP = 0x9000, A = 7. A ni ikki baravar qiladigan subroutine yoz va CALL orqali ikki marta chaqir. Har chaqiruv RET bilan tugasin.

### Kutiladigan natija

A = 28, SP = 0x9000.

### Yechim

```asm

```

## 4. Registerlarni himoyalash

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

SP = 0x9000, BC = 0x1234, A = 9. A ga 5 qo‘shadigan subroutine yoz. Subroutine ichida B ni vaqtinchalik register sifatida ishlat, lekin qaytganda BC asl holatida bo‘lsin.

### Kutiladigan natija

A = 14, BC = 0x1234, SP = 0x9000.

### Yechim

```asm

```

## 5. Loop ichida CALL

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

SP = 0x9000. 0x4000 dan boshlab DB 2, 5, 9, 12. Har elementni ikki baravar qiladigan subroutine yoz. Loop ichida har element uchun uni CALL orqali chaqir va natijani o‘sha adresga yoz. Subroutine loop counterini saqlasin.

### Kutiladigan natija

0x4000 dan boshlab: 4, 10, 18, 24. SP = 0x9000.

### Yechim

```asm

```
