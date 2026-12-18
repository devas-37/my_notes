---
name: Z80 - Variable Length Integer Encoding - 2026-12-18
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Variable-Length Integer Encoding

Sana: 2026-12-18

Umumiy shartlar:

Unsigned LEB128 formatidan foydalaniladi.

Har bir byte:

- Bit 0–6: qiymatning 7 biti.
- Bit 7: continuation bit.
- Continuation = 1: keyingi byte mavjud.
- Continuation = 0: son tugagan.

Quyi 7-bit guruh birinchi saqlanadi.
16-bit son maksimal 3 byte egallaydi.

Faqat eng qisqa (canonical) kodlash
to‘g‘ri deb hisoblanadi.

Har bir test mustaqil bajariladi.
RAM bloklari bir-birini qoplamaydi va 0xFFFF dan o‘tmaydi. Stack yoki scratch RAM kerak bo‘lsa, uni test bloklaridan tashqariga joylashtir. 2-masalada RAM umuman ishlatilmaydi.
Natijalarni hardcode qilma.

## 1. LEB128 byte tarkibini ajratish

Daraja: 1/5

### Boshlang‘ich qiymatlar

- A = 0xAC

### Vazifa

A registeridagi kodlangan bytedan
payload va continuation bitini
ajratib ol.

Payload B registeriga yozilsin.
Continuation C registeriga
0 yoki 1 sifatida yozilsin.

A saqlansin.

### Kutiladigan natija

- B = 0x2C
- C = 0x01
- A = 0xAC

Qo‘shimcha testlar:

A = 0x7F:

- B = 0x7F
- C = 0x00

A = 0x80:

- B = 0x00
- C = 0x01

- [ ] Yechildi

### Yechim

```asm

```

## 2. Kodlangan son uzunligini aniqlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x1234

### Vazifa

HL registeridagi unsigned 16-bit
sonni LEB128 formatida saqlash
uchun nechta byte kerakligini
hisobla.

Natijani A registeriga yoz.

HL o‘zgarmasin.
RAM ishlatilmasin.

### Kutiladigan natija

- A = 0x02
- HL = 0x1234

Qo‘shimcha testlar:

- HL = 0x0000 → A = 0x01
- HL = 0x007F → A = 0x01
- HL = 0x0080 → A = 0x02
- HL = 0x3FFF → A = 0x02
- HL = 0x4000 → A = 0x03
- HL = 0xFFFF → A = 0x03

- [ ] Yechildi

### Yechim

```asm

```

## 3. Unsigned 16-bit LEB128 encoder

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0xABCD
- DE = 0x5000

Destinationda kamida 3 byte
bo‘sh joy mavjud.

### Vazifa

HL registeridagi unsigned sonni
LEB128 formatiga aylantir.

Kodlangan bytelarni DE ko‘rsatgan
adresdan boshlab yoz.

Yozilgan byte sonini A ga qaytar.
DE keyingi bo‘sh adresni ko‘rsatsin.

HL saqlansin.
Eng qisqa kodlash ishlatilsin.

### Kutiladigan natija

0x5000 dan boshlab:

0xCD, 0xD7, 0x02

- A = 0x03
- DE = 0x5003
- HL = 0xABCD

Qo‘shimcha testlar:

HL = 0x012C:

0xAC, 0x02

- A = 0x02
- DE = 0x5002

HL = 0x0000:

0x00

- A = 0x01
- DE = 0x5001

HL = 0xFFFF:

0xFF, 0xFF, 0x03

- A = 0x03
- DE = 0x5003

- [ ] Yechildi

### Yechim

```asm

```

## 4. Chegarasi tekshiriladigan decoder

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (source)
- B = 3 (mavjud byte soni)
- DE = 0x7777

RAM:

```asm
DB 0xCD, 0xD7, 0x02
```

### Vazifa

RAMdagi bitta unsigned LEB128
sonni dekodla.

16-bit chegaradan oshish,
tugallanmagan oqim va ortiqcha
uzun kodlashni tekshir.

B qiymatidan ortiq byte o‘qima.

Muvaffaqiyatda:

- DE = dekodlangan son.
- HL = keyingi o‘qilmagan adres.
- B = qolgan byte soni.
- Carry = 0.

Xatoda:

- Carry = 1.
- DE, HL va B o‘zgarmasin.

RAM saqlansin.

### Kutiladigan natija

- DE = 0xABCD
- HL = 0x4003
- B = 0x00
- Carry = 0

Qo‘shimcha testlar:

RAM: 0xAC, 0x02, 0x55
B = 3:

- DE = 0x012C
- HL = 0x4002
- B = 0x01
- Carry = 0

Xato testlari:

0x80, B = 1:
Tugallanmagan oqim.

0xFF, 0xFF, 0x04, B = 3:
16-bit overflow.

0x80, 0x00, B = 2:
Ortiqcha uzun kodlash.

B = 0:
RAMdan o‘qilmasin.

Barcha xato testlarida:

- Carry = 1
- DE = 0x7777
- HL = 0x4000
- B boshlang‘ich qiymatda qoladi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Sig‘imi cheklangan integer stream

Daraja: 5/5

### Boshlang‘ich qiymatlar

- HL = 0x4000 (source)
- DE = 0x5000 (destination)
- B = 5 (sonlar miqdori)
- C = 7 (destination sig‘imi)

Source 16-bit little-endian sonlar:

```asm
DW 0x0001
DW 0x007F
DW 0x0080
DW 0x012C
DW 0xFFFF
```

Destinationning 7 byte qiymati
dastlab 0xEE.

### Vazifa

Source massivdagi sonlarni
ketma-ket LEB128 formatiga
aylantirib yoz.

Har bir sonni yozishdan oldin
u qolgan sig‘imga to‘liq
joylashishini tekshir.

Son to‘liq sig‘masa, uning
birorta byte qiymatini yozma
va dasturdan chiq.

Natijalar:

- A = kodlangan sonlar miqdori.
- HL = keyingi kodlanmagan son.
- DE = keyingi bo‘sh adres.
- C = qolgan sig‘im.
- B = kodlanmagan sonlar miqdori.

Hammasi kodlansa Carry = 0.
Sig‘im yetishmasa Carry = 1.

Source RAM saqlansin.
B = 0 bo‘lsa RAMdan o‘qilmasin.

### Kutiladigan natija

0x5000 dan boshlab:

0x01, 0x7F, 0x80, 0x01,
0xAC, 0x02, 0xEE

Yakuniy:

- A = 0x04
- HL = 0x4008
- DE = 0x5006
- B = 0x01
- C = 0x01
- Carry = 1

Qo‘shimcha test:

Destination sig‘imi C = 9
va 9 byte RAM ajratilgan.

Natija:

0x01, 0x7F, 0x80, 0x01,
0xAC, 0x02, 0xFF, 0xFF, 0x03

- A = 0x05
- HL = 0x400A
- DE = 0x5009
- B = 0x00
- C = 0x00
- Carry = 0

C = 0, B = 5 testida:

- A = 0x00
- HL = 0x4000
- DE = 0x5000
- B = 0x05
- C = 0x00
- Carry = 1
- Destination o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```
