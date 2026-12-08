---
name: Z80 - Timing and Delay - 2026-12-08
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# T-state va vaqt hisoblash

Standart Z80, wait-state va interrupt yo‘q. NOP=4, DJNZ=13/8, LD B,n=7, DEC C=4, JR NZ=12/7, CALL=17, PUSH BC=11, POP BC=10, RET=10 T-state.

## 1. NOP ketma-ketligi

- [ ] Yechildi

### Boshlang‘ich qiymatlar

PC=0x0000, clock=6 MHz.

### Vazifa

Faqat NOP yordamida 20 T-state sarfla, so‘ng HALT. HALT vaqtini hisobga olma.

### Kutiladigan natija

5 ta NOP, HALT adresi 0x0005, 20 T-state.

### Yechim

```asm

```

## 2. DJNZ sikli

- [ ] Yechildi

### Boshlang‘ich qiymatlar

B=4, clock=6 MHz.

### Vazifa

B nol bo‘lguncha faqat DJNZ instructionidan iborat sikl yarat. Boshlang‘ich B yuklanishi va HALT hisoblanmaydi.

### Kutiladigan natija

B=0, 47 T-state (3×13+8).

### Yechim

```asm

```

## 3. Aniq kechikish

- [ ] Yechildi

### Boshlang‘ich qiymatlar

B=3, clock=6 MHz.

### Vazifa

Har iteratsiyada bir xil miqdorda NOP bajariladigan DJNZ sikli bilan aniq 58 T-state sarfla. B yuklanishi va HALT hisoblanmaydi.

### Kutiladigan natija

B=0, 58 T-state (taxminan 9,667 mikrosekund).

### Yechim

```asm

```

## 4. Ichma-ich sikl

- [ ] Yechildi

### Boshlang‘ich qiymatlar

C=2, clock=6 MHz.

### Vazifa

Har tashqi iteratsiyada LD B,3 bajar; ichki siklda faqat DJNZ, tashqi siklda DEC C va JR NZ ishlat. NOP qo‘shma. C yuklanishi va HALT hisoblanmaydi.

### Kutiladigan natija

B=0, C=0, 109 T-state.

### Yechim

```asm

```

## 5. Registerlarni saqlaydigan delay subroutine

- [ ] Yechildi

### Boshlang‘ich qiymatlar

SP=0x8000, BC=0x1234, clock=6 MHz.

### Vazifa

CALL orqali chaqiriladigan delay yoz. BC ni PUSH/POP bilan saqla, B ni bir marta yukla, faqat DJNZ siklidan foydalan va RET bilan qayt. CALL dan RET oxirigacha aniq 180 T-state bo‘lsin.

### Kutiladigan natija

BC=0x1234, SP=0x8000, 180 T-state, 30 mikrosekund.

### Yechim

```asm

```
