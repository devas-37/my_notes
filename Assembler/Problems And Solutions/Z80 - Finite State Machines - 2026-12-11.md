---
name: Z80 - Finite State Machines - 2026-12-11
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Finite State Machines

Sana: 2026-12-11

Har bir masala mustaqil bajariladi.

## 1. Uch holatli siklik controller

Daraja: 1/5

### Boshlang‘ich qiymatlar

- (0x4000) = 0x02

Holatlar:
- 0x00 — RED
- 0x01 — GREEN
- 0x02 — YELLOW

### Vazifa

Har safar subroutine chaqirilganda
keyingi holatga o‘t.

YELLOW holatidan keyin RED holatiga
qaytish kerak.

### Kutiladigan natija

Ketma-ket 4 ta chaqiruvdan keyingi
RAM qiymatlari:

0x00, 0x01, 0x02, 0x00

Yakuniy:
- (0x4000) = 0x00

- [ ] Yechildi

### Yechim

```asm

```

## 2. Audio player holatini boshqarish

Daraja: 2/5

### Boshlang‘ich qiymatlar

- (0x4000) = 0x00
- HL = 0x4100
- B = 5

Holatlar:
- 0x00 — STOPPED
- 0x01 — PLAYING
- 0x02 — PAUSED

Buyruqlar:
- 0x01 — PLAY
- 0x02 — PAUSE
- 0x03 — STOP

RAMdagi buyruqlar:

```asm
DB 0x01, 0x02, 0x01, 0x03, 0x02
```

### Vazifa

Buyruqlarni ketma-ket bajar.

PLAY har qanday holatdan PLAYINGga
o‘tkazadi.

PAUSE faqat PLAYING holatida ishlaydi.

STOP har qanday holatdan STOPPEDga
o‘tkazadi.

Noma'lum buyruqlar holatni o‘zgartirmasin.

### Kutiladigan natija

Har bir buyruqdan keyingi holat:

0x01, 0x02, 0x01, 0x00, 0x00

- (0x4000) = 0x00
- HL = 0x4105

- [ ] Yechildi

### Yechim

```asm

```

## 3. Jadval asosidagi state machine

Daraja: 3/5

### Boshlang‘ich qiymatlar

- A = 0x01 (joriy holat)
- B = 0x00 (event)
- HL = 0x4200

Transition table:

```asm
DB 0x01, 0x00
DB 0x02, 0x00
DB 0x02, 0x00
```

Har bir qator bitta holatga tegishli.
Har bir qatorda ikkita event mavjud.

### Vazifa

Joriy holat va event asosida jadvaldan
keyingi holatni aniqlab, A ga yoz.

Holat 0 dan 2 gacha,
event 0 dan 1 gacha bo‘lishi mumkin.

Noto‘g‘ri parametrda Carry = 1 bo‘lsin,
jadvaldan tashqarida o‘qilmasin.

Muvaffaqiyatli natijada Carry = 0.

### Kutiladigan natija

- A = 0x02
- Carry = 0

Qo‘shimcha testlar:

A = 0x02, B = 0x01:
- A = 0x00
- Carry = 0

A = 0x03, B = 0x00:
- Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 4. Tugma uchun software debounce

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0x4300
- B = 10
- (0x4400) = 0x01 (barqaror holat)
- (0x4401) = 0x00 (counter)
- (0x4402) = 0x00 (press count)

Tugma active-low.

Ketma-ket o‘qilgan qiymatlar:

```asm
DB 0x01, 0x00, 0x01, 0x00, 0x00
DB 0x00, 0x01, 0x00, 0x01, 0x01
```

### Vazifa

Yangi holatni faqat ketma-ket 3 ta
bir xil, barqaror holatdan farqli
sample kelganda qabul qil.

Sample barqaror holatga teng bo‘lsa,
counter nolga tushsin.

Yangi holat qabul qilinganda ham
counter nolga tushsin.

Faqat tasdiqlangan bosilish hodisasida
press count qiymatini oshir.

### Kutiladigan natija

6-sampledan keyin:
- (0x4400) = 0x00
- (0x4402) = 0x01

10-sampledan keyin:
- (0x4400) = 0x00
- (0x4401) = 0x02
- (0x4402) = 0x01
- HL = 0x430A

- [ ] Yechildi

### Yechim

```asm

```

## 5. Serial paket parseri

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4500
- B = 12
- (0x4600) = 0x00 (valid count)
- (0x4601) = 0x00 (error count)
- (0x4602) = 0x00 (last command)

Paket formati:

START, COMMAND, DATA, END

- START = 0xAA
- END = 0x55

Kirish oqimi:

```asm
DB 0x00, 0xAA, 0x10, 0x20, 0x55
DB 0xAA, 0x30, 0x40, 0x00
DB 0xAA, 0x11, 0x22
```

### Vazifa

Quyidagi to‘rtta parser holatini yarat:

- WAIT_START
- WAIT_COMMAND
- WAIT_DATA
- WAIT_END

START kelguncha boshqa bytelarni
e'tiborsiz qoldir.

COMMAND va DATA har qanday byte
qiymatini qabul qilishi mumkin.

END to‘g‘ri bo‘lsa valid countni oshir
va commandni last commandga yoz.

END noto‘g‘ri bo‘lsa error countni oshir.

Har bir tugallangan paketdan keyin
WAIT_START holatiga qayt.

Oqim oxiridagi tugallanmagan paket
xato hisoblanmasin.

### Kutiladigan natija

- (0x4600) = 0x01
- (0x4601) = 0x01
- (0x4602) = 0x10
- HL = 0x450C
- Yakuniy holat: WAIT_END
- Tugallanmagan command = 0x11
- Tugallanmagan data = 0x22

- [ ] Yechildi

### Yechim

```asm

```
