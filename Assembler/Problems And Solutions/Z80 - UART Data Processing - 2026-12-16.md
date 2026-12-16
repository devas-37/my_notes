---
name: Z80 - UART Data Processing - 2026-12-16
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# UART Data Processing

Sana: 2026-12-16

Umumiy shartlar:

- Har bir masala mustaqil bajariladi.
- UART signallari RAM orqali simulyatsiya qilinadi.
- Real vaqt timingini yaratish talab qilinmaydi.
- Bitlar LSB first tartibida uzatiladi.
- Natijalarni hardcode qilish mumkin emas.
- RAM hududlari dastur va stack bilan
  ustma-ust tushmasin.

## 1. Even parity bitini hisoblash

Daraja: 1/5

### Boshlang‘ich qiymatlar

- A = 0xB3

### Vazifa

A registeridagi 8-bit qiymat uchun
even parity bitini hisobla.

Data va parity bitidagi jami 1 bitlar
soni juft bo‘lishi kerak.

Parity bitini B registeriga yoz.
A registeri o‘zgarmasin.

### Kutiladigan natija

- A = 0xB3
- B = 0x01

Qo‘shimcha testlar:

- A = 0x00 → B = 0x00
- A = 0xFF → B = 0x00
- A = 0x80 → B = 0x01
- A = 0xA5 → B = 0x00

- [ ] Yechildi

### Yechim

```asm

```

## 2. UART transmit frame yaratish

Daraja: 2/5

### Boshlang‘ich qiymatlar

- A = 0x96
- HL = 0x4000

UART formati: 8N1.

### Vazifa

A registeridagi qiymatdan UART
frame yarat.

Har bir bitni RAMda alohida
byte sifatida saqla.

Tartib:

- Start bit = 0.
- 8 ta data bit, LSB first.
- Stop bit = 1.

A registeri saqlansin.
HL yozilgan blokdan keyingi birinchi adresni ko‘rsatsin.

### Kutiladigan natija

0x4000 dan boshlab:

0x00, 0x00, 0x01, 0x01, 0x00,
0x01, 0x00, 0x00, 0x01, 0x01

Yakuniy:

- HL = 0x400A
- A = 0x96
- Jami 10 byte yozilgan.

- [ ] Yechildi

### Yechim

```asm

```

## 3. UART receive frame dekodlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x4100
- A = 0x00

RAMdagi 8N1 frame:

```asm
DB 0x00, 0x01, 0x00, 0x00, 0x01
DB 0x01, 0x00, 0x01, 0x00, 0x01
```

### Vazifa

RAMdagi 10 ta bitdan UART frame
dekodla.

Start va stop bitlarini tekshir.
Har bir sample faqat 0 yoki 1
bo‘lishi mumkin.

To‘g‘ri frame bo‘lsa:

- Data byte A registeriga yozilsin.
- Carry = 0.

Noto‘g‘ri frame bo‘lsa:

- A = 0x00.
- Carry = 1.

HL va RAM qiymatlari saqlansin.

### Kutiladigan natija

- A = 0x59
- Carry = 0
- HL = 0x4100

Qo‘shimcha testlar:

- Start bit = 0x01 → Carry = 1.
- Stop bit = 0x00 → Carry = 1.
- Istalgan sample = 0x02 → Carry = 1.

Barcha xato holatlarida A = 0x00.

- [ ] Yechildi

### Yechim

```asm

```

## 4. Majority voting orqali bit o‘qish

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0x4200
- B = 8 (data bitlar soni)

Har bir bit uchun uchta sample
olingan.

RAM:

```asm
DB 0x01, 0x00, 0x01
DB 0x00, 0x00, 0x01
DB 0x01, 0x01, 0x00
DB 0x00, 0x01, 0x00
DB 0x01, 0x01, 0x01
DB 0x00, 0x00, 0x00
DB 0x01, 0x00, 0x01
DB 0x00, 0x01, 0x01
```

### Vazifa

Har bir uchta sampledan haqiqiy
bit qiymatini aniqlash.

Kamida ikkita sample 1 bo‘lsa,
natijaviy bit 1 bo‘lsin.

Aks holda bit 0 bo‘lsin.

Birinchi uchlik bit 0 ga,
oxirgi uchlik bit 7 ga tegishli.

Tiklangan datani A registeriga yoz.

C registerida uchala sample bir xil
bo‘lmagan guruhlar sonini qaytar.

RAM qiymatlari o‘zgarmasin.

### Kutiladigan natija

- A = 0xD5
- C = 0x06
- HL = 0x4218

Jami 24 ta sample o‘qiladi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. UART status register orqali ma’lumotlarni filtrlash

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4300 (source)
- DE = 0x4400 (destination)
- B = 6 (recordlar soni)

Har bir record 2 byte:

- Status.
- Data.

Shartli UART status registeri:

- Bit 0: Data Ready.
- Bit 1: Parity Error.
- Bit 2: Framing Error.
- Bit 3: Overrun Error.

Qolgan bitlar e’tiborga olinmasin.

RAM:

```asm
DB 0x01, 0x41
DB 0x03, 0x42
DB 0x00, 0x43
DB 0x05, 0x44
DB 0x81, 0x45
DB 0x09, 0x46
```

### Vazifa

Barcha recordlarni tekshir.

Data Ready = 1 va uchala error
biti = 0 bo‘lgan recordlarning
data qiymatini destinationga yoz.

Data Ready = 0 bo‘lsa,
recordni e’tiborsiz qoldir.

Data Ready = 1 bo‘lib, kamida
bitta error biti mavjud bo‘lsa,
xatoli record sifatida sana.

Natijalar:

- A = muvaffaqiyatli data soni.
- C = xatoli recordlar soni.
- HL = source blokdan keyingi birinchi adres.
- DE = destination blokdan keyingi birinchi adres.

B = 0 bo‘lsa RAMdan o‘qilmasin
va A hamda C nol bo‘lsin.

### Kutiladigan natija

0x4400 dan boshlab:

0x41, 0x45

Yakuniy:

- A = 0x02
- C = 0x03
- HL = 0x430C
- DE = 0x4402

Bitta record e’tiborsiz qoldiriladi.

- [ ] Yechildi

### Yechim

```asm

```
