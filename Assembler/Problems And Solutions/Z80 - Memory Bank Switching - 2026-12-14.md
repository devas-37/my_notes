---
name: Z80 - Memory Bank Switching - 2026-12-14
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# Memory Bank Switching

Sana: 2026-12-14

Umumiy shartlar:

- Fizik RAM: 128 KiB.
- Banklar soni: 8.
- Har bir bank: 16 KiB.
- Bank oynasi: 0xC000–0xFFFF.
- Bank tanlash porti: 0x70.
- Portning quyi 8 biti dekodlanadi.
- Bank registerining 0–2 bitlari bank raqami.
- Qolgan bitlar boshqa qurilmalarga tegishli.
- Shadow register: 0x6000.
- Dastur va stack bank oynasidan tashqarida.
- Interruptlar o‘chirilgan.
- Bu shartli mashq xaritasi. `0x6000` va ishlatiladigan stack hamda destination hududi bank oynasidan tashqarida yoziladigan RAM deb olinadi. Shadow register boshlanishda portdagi oxirgi yozuvga mos.

Har bir masala mustaqil bajariladi.
Natijalarni hardcode qilish mumkin emas.

## 1. Bank raqamini ajratib olish

Daraja: 1/5

### Boshlang‘ich qiymatlar

- A = 0xB5

### Vazifa

Bank registeridagi quyi 3 bitdan
joriy bank raqamini aniqlab,
B registeriga yoz.

A registeri o‘zgarmasin.

### Kutiladigan natija

- B = 0x05
- A = 0xB5

Qo‘shimcha testlar:

- A = 0xF8 → B = 0x00
- A = 0xFF → B = 0x07

- [ ] Yechildi

### Yechim

```asm

```

## 2. Fizik offsetdan CPU adresini hisoblash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- HL = 0x1234

HL tanlangan bank ichidagi offset.

### Vazifa

Offsetni Z80 bank oynasidagi
mantiqiy adresga aylantir.

Natijani DE registeriga yoz.

Offset 0x4000 dan kichik bo‘lsa
Carry = 0 bo‘lsin.

Aks holda Carry = 1 bo‘lsin
va DE o‘zgarmasin.

HL qiymati saqlansin.

### Kutiladigan natija

- DE = 0xD234
- HL = 0x1234
- Carry = 0

Qo‘shimcha testlar:

- HL = 0x0000 → DE = 0xC000
- HL = 0x3FFF → DE = 0xFFFF
- HL = 0x4000 → Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 3. 17-bit fizik adresni dekodlash

Daraja: 3/5

### Boshlang‘ich qiymatlar

- A = 0x01
- HL = 0x9234

A:HL birgalikda 17-bit fizik
RAM adresini ifodalaydi.

Fizik adres = 0x19234.

### Vazifa

Fizik adresdan quyidagilarni aniqlash:

- Bank raqami — B registerida.
- Bank ichidagi offset — DE registerida.
- CPU mantiqiy adresi — HL registerida.

A qiymati o‘zgarmasin.

### Kutiladigan natija

- B = 0x06
- DE = 0x1234
- HL = 0xD234
- A = 0x01

Qo‘shimcha testlar:

Fizik adres = 0x03FFF:

- B = 0x00
- DE = 0x3FFF
- HL = 0xFFFF

Fizik adres = 0x04000:

- B = 0x01
- DE = 0x0000
- HL = 0xC000

Fizik adres = 0x1FFFF:

- B = 0x07
- DE = 0x3FFF
- HL = 0xFFFF

- [ ] Yechildi

### Yechim

```asm

```

## 4. Boshqa bankdan byte o‘qish

Daraja: 3/5

### Boshlang‘ich qiymatlar

- (0x6000) = 0xA2
- B = 0x05
- HL = 0x0120
- SP = 0x8000

Bank 5 ichidagi 0x0120 offsetda
0x7E qiymati saqlangan.

### Vazifa

BANK_READ nomli subroutine yoz.

B registeridagi bankni vaqtincha tanla.
HL registeridagi offset bo‘yicha
bitta byte o‘qi.

Natijani A registerida qaytar.

O‘qishdan keyin oldingi bankni tikla.
Bank registerining yuqori 5 bitini
o‘zgartirma.

Shadow register ham port bilan
bir xil holatda bo‘lsin.

BC, DE va HL saqlansin.
CALL va RET yakunida SP tiklansin.

### Kutiladigan natija

Portga yozish ketma-ketligi:

- 0xA5
- 0xA2

Yakuniy holat:

- A = 0x7E
- B = 0x05
- HL = 0x0120
- (0x6000) = 0xA2
- SP = 0x8000

- [ ] Yechildi

### Yechim

```asm

```

## 5. Bank chegarasidan o‘tib o‘qish

Daraja: 4/5

### Boshlang‘ich qiymatlar

- B = 0x03 (boshlang‘ich bank)
- HL = 0x3FFE (bank ichidagi offset)
- DE = 0x5000 (destination)
- C = 5 (byte soni)
- (0x6000) = 0xA1

Bank 3:

- Offset 0x3FFE = 0x11
- Offset 0x3FFF = 0x22

Bank 4:

- Offset 0x0000 = 0x33
- Offset 0x0001 = 0x44
- Offset 0x0002 = 0x55

### Vazifa

Fizik RAMdan ketma-ket C ta byte
o‘qib, destinationga nusxala.

Bank chegarasiga yetganda keyingi
bankka avtomatik o‘t.

Bank 7 chegarasidan tashqariga
chiqadigan so‘rovni oldindan rad et.
Xato holatida RAM va port o‘zgarmasin.

C = 0 bo‘lsa hech narsa o‘qilmasin.

Yakunida boshlang‘ich bank
registeri tiklansin.

Muvaffaqiyatda Carry = 0.
Xatoda Carry = 1.

### Kutiladigan natija

0x5000 dan boshlab RAM:

0x11, 0x22, 0x33, 0x44, 0x55

- DE = 0x5005
- (0x6000) = 0xA1
- Carry = 0

Portga yozish ketma-ketligi:

0xA3, 0xA4, 0xA1

Qo‘shimcha test:

- B = 0x07
- HL = 0x3FFF
- C = 2

Natija:

- Carry = 1
- Destination o‘zgarmaydi.
- Port o‘zgarmaydi.

- [ ] Yechildi

### Yechim

```asm

```
