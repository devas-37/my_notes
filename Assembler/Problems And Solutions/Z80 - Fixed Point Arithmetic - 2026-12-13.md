---
name: Z80 - Fixed Point Arithmetic - 2026-12-13
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Fixed-point arifmetika

Sana: 2026-12-13

Umumiy qoidalar:

Unsigned Q8.8 formatida 16-bit sonning
yuqori 8 biti butun qismni, quyi 8 biti
kasr qismini ifodalaydi.

Haqiqiy qiymat = register qiymati / 256.

Har bir masala mustaqil bajariladi. RAMga yozadigan mashqlarni emulatorda yoki faqat sinov uchun ajratilgan RAM hududida bajar.
Natijalarni hardcode qilish mumkin emas.

## 1. Butun va kasr qismlarini birlashtirish

Daraja: 1/5

### Boshlang‘ich qiymatlar

- B = 0x07 (butun qism)
- C = 0xC0 (kasr qismi)

### Vazifa

B va C registerlaridagi qiymatlardan
Q8.8 formatidagi son hosil qil.

Natijani HL registeriga yoz.
BC qiymati o‘zgarmasin.

### Kutiladigan natija

- HL = 0x07C0
- Haqiqiy qiymat = 7.75
- BC = 0x07C0

Qo‘shimcha test:

- B = 0x00
- C = 0x80
- HL = 0x0080
- Haqiqiy qiymat = 0.5

- [ ] Yechildi

### Yechim

```asm

```

## 2. Kasr sonni yaxlitlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x0380

### Vazifa

Q8.8 sonni eng yaqin butun songa yaxlitla.

Kasr qismi 0.5 yoki undan katta bo‘lsa,
yuqoriga yaxlitlansin.

Natijani DE registeriga yoz.
HL o‘zgarmasin.

### Kutiladigan natija

- DE = 0x0004

Qo‘shimcha testlar:

- HL = 0x037F → DE = 0x0003
- HL = 0x0381 → DE = 0x0004
- HL = 0xFF80 → DE = 0x0100
- HL = 0x0000 → DE = 0x0000

- [ ] Yechildi

### Yechim

```asm

```

## 3. Kasrli tezlik bilan koordinatani yangilash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x0240 (position = 2.25)
- DE = 0x00C0 (velocity = 0.75)
- B = 5 (frame soni)

### Vazifa

Har bir frame davomida positionga
velocity qiymatini qo‘sh.

Har bir yangilanishdan keyin
positionning butun qismini 0x5000
adresidan boshlab ketma-ket yoz.

B = 0 bo‘lsa hech qanday amal bajarilmasin.

### Kutiladigan natija

Har bir framedan keyingi position:

1. 0x0300
2. 0x03C0
3. 0x0480
4. 0x0540
5. 0x0600

Yakuniy:

- HL = 0x0600
- DE = 0x00C0

0x5000 dan boshlab RAM:

0x03, 0x03, 0x04, 0x05, 0x06

- [ ] Yechildi

### Yechim

```asm

```

## 4. Saturating fixed-point qo‘shish

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0xFE80
- DE = 0x0280

### Vazifa

Ikkita unsigned Q8.8 sonni qo‘sh.

Natija 16-bit chegarasidan oshsa,
HL maksimal qiymatda qolsin.

Overflow bo‘lsa Carry = 1.
Aks holda Carry = 0.

### Kutiladigan natija

- HL = 0xFFFF
- Carry = 1

Qo‘shimcha testlar:

- 0x0180 + 0x0240:
  HL = 0x03C0, Carry = 0

- 0xFFFE + 0x0001:
  HL = 0xFFFF, Carry = 0

- 0xFFFF + 0x0001:
  HL = 0xFFFF, Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 5. Fixed-point interpolation

Daraja: 4/5

### Boshlang‘ich qiymatlar

- B = 20 (start)
- C = 60 (end)
- A = 0x40 (t = 0.25)

### Vazifa

Ikki unsigned 8-bit qiymat orasidagi
chiziqli interpolatsiyani hisobla.

Formula:

result = start + floor((end - start) * t / 256)

A registerida t ning 1/256 birlikdagi
butun qiymati berilgan.

C har doim B dan katta yoki teng.
Oraliq ko‘paytma 16-bit bo‘lishi kerak.

Natijani A registeriga yoz.
B va C o‘zgarmasin.

### Kutiladigan natija

- A = 0x1E (30)

Qo‘shimcha testlar:

B = 20, C = 60:

- A = 0x00 → natija 20
- A = 0x80 → natija 40
- A = 0xC0 → natija 50
- A = 0xFF → natija 59

B = 0, C = 255:

- A = 0xFF → natija 254

- [ ] Yechildi

### Yechim

```asm

```
