---
name: Z80 - Software Timers - 2026-12-15
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Software Timers

Sana: 2026-12-15

Umumiy shartlar:

- Vaqt tick birliklarida o‘lchanadi.
- Busy-wait ishlatilmasin.
- Har bir masala mustaqil bajariladi.
- Test davomida interruptlar o‘chirilgan.
- Tick qiymatlari tashqaridan beriladi.
- RAM manzillari misol uchun: real platada shu joylar yoziladigan va bo‘sh ekanini tekshir.

## 1. Bir martalik countdown timer

Daraja: 1/5

### Boshlang‘ich qiymatlar

- (0x4000) = 0x03 (counter)
- (0x4001) = 0x00 (event flag)

### Vazifa

TIMER_TICK nomli subroutine yoz.

Har bir chaqiruvda counter noldan
katta bo‘lsa, uni 1 ga kamaytir.

Counter noldan katta qiymatdan
nolga o‘tganda event flagni 1 qil.

Counter nol bo‘lsa, uni kamaytirma
va yangi event yaratma.

### Kutiladigan natija

| Chaqiruv | Counter | Event |
| --- | --- | --- |
| 1 | `0x02` | `0x00` |
| 2 | `0x01` | `0x00` |
| 3 | `0x00` | `0x01` |

Event flag tashqaridan tozalansin.

To‘rtinchi chaqiruv:

- (0x4000) = 0x00
- (0x4001) = 0x00

- [ ] Yechildi

### Yechim

```asm

```

## 2. Davriy timer

Daraja: 2/5

### Boshlang‘ich qiymatlar

- (0x4100) = 0x03 (counter)
- (0x4101) = 0x03 (period)
- (0x4102) = 0x00 (event count)

### Vazifa

Har bir tickda counterni kamaytir.

Counter nolga yetganda:

- Event countni 1 ga oshir.
- Counterni period qiymatidan tikla.

Subroutine 8 marta chaqirilsin.

Period nol bo‘lsa timer o‘chirilgan
hisoblansin va RAM o‘zgarmasin.

### Kutiladigan natija

Counter ketma-ketligi:

0x02, 0x01, 0x03, 0x02,
0x01, 0x03, 0x02, 0x01

Eventlar 3 va 6-ticklarda yuz beradi.

Yakuniy:

- (0x4100) = 0x01
- (0x4101) = 0x03
- (0x4102) = 0x02

- [ ] Yechildi

### Yechim

```asm

```

## 3. Overflow bilan elapsed time

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0xFFFA (oldingi tick)
- DE = 0x0005 (joriy tick)
- BC = 0x000A (timeout)

### Vazifa

16-bit global tick counter
overflow bo‘lishi mumkin.

Oldingi va joriy tick orasidagi
o‘tgan vaqtni hisobla.

Natijani HL registeriga yoz.

O‘tgan vaqt timeoutdan katta
yoki teng bo‘lsa Carry = 1.

Aks holda Carry = 0.

Haqiqiy o‘tgan vaqt 65536 tickdan
kichik deb hisoblanadi.

BC va DE saqlansin.

### Kutiladigan natija

- HL = 0x000B (11 tick)
- Carry = 1

Qo‘shimcha testlar:

HL = 0xFFFE, DE = 0x0002,
BC = 0x0005:

- HL = 0x0004
- Carry = 0

HL = 0x1000, DE = 0x100A,
BC = 0x000A:

- HL = 0x000A
- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 4. Bir nechta mustaqil timer

Daraja: 3/5

### Boshlang‘ich qiymatlar

- IX = 0x4200
- B = 3 (timerlar soni)

Har bir timer 3 byte:

- Offset 0: counter
- Offset 1: period
- Offset 2: event count

RAM:

```asm
DB 0x02, 0x02, 0x00
DB 0x03, 0x03, 0x00
DB 0x05, 0x05, 0x00
```

### Vazifa

UPDATE_TIMERS subroutine yoz.

Har bir chaqiruvda barcha faol
timerlarni bittadan tick yangila.

Counter nolga yetganda event countni
oshir va periodni qayta yukla.

Period nol bo‘lsa tegishli timerga
hech qanday o‘zgartirish kiritma.

B = 0 bo‘lsa RAMdan o‘qilmasin.

BC va IX saqlansin.

### Kutiladigan natija

7 ta chaqiruvdan keyin RAM:

```asm
DB 0x01, 0x02, 0x03
DB 0x02, 0x03, 0x02
DB 0x03, 0x05, 0x01
```

Birinchi timer: 3 ta event.
Ikkinchi timer: 2 ta event.
Uchinchi timer: 1 ta event.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Kechikishni kompensatsiya qiluvchi timer

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0xFFFC (oxirgi rejalangan tick)
- DE = 0x0009 (joriy tick)
- BC = 0x0004 (period)

### Vazifa

Oxirgi rejalangan tickdan beri
nechta to‘liq period o‘tganini hisobla.

O‘tgan vaqt 65536 tickdan kichik.

Natijani A registerida qaytar.

HL ni oxirgi bajarilishi kerak
bo‘lgan rejalangan tickka yangila.

HL ga joriy tickni to‘g‘ridan-to‘g‘ri
yozish mumkin emas, chunki bu vaqt
siljishiga (drift) sabab bo‘ladi.

Period nol bo‘lsa yoki eventlar soni
255 dan oshsa:

- Carry = 1
- HL o‘zgarmasin.

Muvaffaqiyatda Carry = 0.
BC va DE saqlansin.

### Kutiladigan natija

O‘tgan vaqt: 13 tick.
To‘liq periodlar: 3.
Qolgan vaqt: 1 tick.

- A = 0x03
- HL = 0x0008
- Carry = 0

Qo‘shimcha test:

HL = 0x0008, DE = 0x000B,
BC = 0x0004:

- A = 0x00
- HL = 0x0008
- Carry = 0

Overflow testi:

HL = 0x0000, DE = 0x0100,
BC = 0x0001:

- Carry = 1
- HL = 0x0000

- [ ] Yechildi

### Yechim

```asm

```
