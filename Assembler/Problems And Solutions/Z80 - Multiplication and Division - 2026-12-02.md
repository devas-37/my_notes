---
name: Z80 - Multiplication and Division - 2026-12-02
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Ko‘paytirish va bo‘lish algoritmlari

Har bir masala mustaqil dastur. ORG 0x0000 dan boshla va asosiy dasturni HALT bilan yakunla. Boshlang‘ich qiymatlarni o‘zing yukla. Natijani debugger orqali tekshir. Tayyor natijani bevosita yuklash yechim hisoblanmaydi.

## 1. Takroriy qo‘shish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 6, C = 7. Loop yordamida unsigned B × C ni hisobla. Natijani A ga yoz. B nol bo‘lgan holatda ham to‘g‘ri ishlasin.

### Kutiladigan natija

A = 42. B boshlang‘ich 0 bo‘lsa A = 0.

### Yechim

```asm

```

## 2. 16-bit ko‘paytma

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

B = 20, C = 17. Takroriy qo‘shish orqali to‘liq unsigned ko‘paytmani HL ga yoz. 8-bit overflow sababli natija yo‘qolmasin.

### Kutiladigan natija

HL = 0x0154 (340).

### Yechim

```asm

```

## 3. Ikkilik ko‘paytirish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 13. Shift va qo‘shish yordamida A ni 10 ga ko‘paytir. Loop orqali 10 marta qo‘shish va tayyor natijani yuklash mumkin emas.

### Kutiladigan natija

A = 130 (0x82).

### Yechim

```asm

```

## 4. Qoldiqli bo‘lish

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

A = 29, C = 6. Takroriy ayirish yordamida unsigned bo‘lishni bajar. B ga butun bo‘linmani, A ga qoldiqni yoz. C musbat.

### Kutiladigan natija

B = 4, A = 5.

### Yechim

```asm

```

## 5. Bo‘lish subroutine

- [ ] Yechildi

### Boshlang‘ich qiymatlar va vazifa

SP = 0x9000. A — unsigned bo‘linuvchi, C — bo‘luvchi. CALL orqali chaqiriladigan subroutine yoz: B — bo‘linma, A — qoldiq, Carry = 0. C = 0 bo‘lsa B = 0, A o‘zgarmasin va Carry = 1. C saqlansin; RET bilan qayt.

### Kutiladigan natija

A=37, C=8: B=4, A=5, Carry=0. A=3, C=8: B=0, A=3, Carry=0. A=37, C=0: B=0, A=37, Carry=1. Har testda SP=0x9000.

### Yechim

```asm

```
