---
name: Z80 - Interrupt Programming - 2026-12-09
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Interrupt dasturlash

Sana: 2026-12-09

Har bir masala mustaqil bajariladi. Stack uchun
RAM mavjud deb hisoblanadi. Emulator testida /INT har bir hodisa uchun alohida beriladi va ISR qaytishidan oldin olib tashlanadi. Real qurilmada /INT manbasini qurilma qoidasiga ko‘ra tasdiqlash yoki tozalash kerak.

## 1. IM 1 interrupt vektori

Daraja: 1/5

### Boshlang‘ich qiymatlar

- PC = 0x1234
- SP = 0x8000
- Interrupt mode = 1
- IFF1 = 1

### Vazifa

CPU maskable interruptni qabul qilganida,
ISR instructionlari bajarilishidan oldingi
PC, SP va stack qiymatlarini aniqlash.
0x1234 keyingi bajariladigan instruction adresi.

### Kutiladigan natija

- PC = 0x0038
- SP = 0x7FFE
- (0x7FFE) = 0x34
- (0x7FFF) = 0x12
- IFF1 = 0
- IFF2 = 0

- [ ] Yechildi

### Yechim

```asm

```

## 2. ISR ichida registerlarni saqlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- A = 0x35
- F = 0x41
- HL = 0x1234
- SP = 0x8000 (interruptdan oldin)
- (0x4000) = 0x09

### Vazifa

IM 1 interrupt handler yoz.
0x4000 adresidagi qiymatni 1 ga oshir.
ISR ichida A va HL registerlaridan foydalan.
AF va HL qiymatlarini to‘liq tikla.
Interruptdan to‘g‘ri qayt.

### Kutiladigan natija

- (0x4000) = 0x0A
- A = 0x35
- F = 0x41
- HL = 0x1234
- SP = 0x8000
- Maskable interruptlar qayta yoqilgan.

- [ ] Yechildi

### Yechim

```asm

```

## 3. NMI orqali emergency flag

Daraja: 2/5

### Boshlang‘ich qiymatlar

- A = 0x42
- SP = 0x9000
- (0x4100) = 0x00
- IFF1 = 1
- IFF2 = 1

### Vazifa

0x0066 adresida NMI handler yarat.
0x4100 adresiga 0x01 yoz.
AF registerini saqla.
NMI dan mos instruction orqali qayt.

### Kutiladigan natija

- (0x4100) = 0x01
- A = 0x42
- F o‘zgarmaydi.
- SP = 0x9000
- IFF1 = 1
- IFF2 = 1

- [ ] Yechildi

### Yechim

```asm

```

## 4. Interrupt orqali 16-bit tick counter

Daraja: 3/5

### Boshlang‘ich qiymatlar

- SP = 0x8000
- (0x4200) = 0xFE
- (0x4201) = 0x00
- Interrupt mode = 1

### Vazifa

Little-endian formatidagi 16-bit counterni
har bir interrupt kelganda 1 ga oshir.
Ketma-ket 5 ta interruptni qayta ishla.
ISR ishlatgan registerlar tiklansin.

### Kutiladigan natija

- Counter = 0x0103
- (0x4200) = 0x03
- (0x4201) = 0x01
- SP = 0x8000

- [ ] Yechildi

### Yechim

```asm

```

## 5. Interrupt counterini atomar o‘qish

Daraja: 4/5

### Boshlang‘ich qiymatlar

- (0x4200) = 0xFF
- (0x4201) = 0x00
- Maskable interruptlar yoqilgan.
- ISR 16-bit counterni increment qiladi.
- NMI mavjud emas.

### Vazifa

Counter qiymatini ikki alohida byte sifatida
o‘qib, HL registeriga yuklaydigan subroutine yoz.

Ikki byte o‘qilishi orasida maskable interrupt
bajarilib, noto‘g‘ri qiymat hosil bo‘lishiga
yo‘l qo‘yma.

Subroutine tugagach interruptlarni qayta yoq.

### Kutiladigan natija

Agar interrupt o‘qishdan oldin bajarilsa:

- HL = 0x0100

Agar interrupt o‘qishdan keyin bajarilsa:

- HL = 0x00FF

HL = 0x01FF yoki HL = 0x0000 kabi
aralash qiymatlar hosil bo‘lmasligi kerak.

- [ ] Yechildi

### Yechim

```asm

```
