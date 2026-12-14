---
name: Z80 - YM2149 Audio Programming - 2026-12-14
status: active
pinned: false
deleted: false
tags:
  - z80
  - assembly
  - exercises
---

# YM2149 Audio Programming

Sana: 2026-12-14

Umumiy shartlar:

- Register select port: 0x40.
- Register data port: 0x41.
- Portlarning quyi 8 biti dekodlanadi.
- Hardware bus timingni ta’minlaydi. Bular mashq uchun shartli portlar; real platadagi portlarni alohida tasdiqla.
- Kanal A = 0.
- Kanal B = 1.
- Kanal C = 2.

Tone period registerlari:

- A: 0x00, 0x01
- B: 0x02, 0x03
- C: 0x04, 0x05

Mixer register: 0x07.
Volume registerlari: 0x08–0x0A.
Envelope period: 0x0B, 0x0C.
Envelope shape: 0x0D.

Har bir masala mustaqil bajariladi.

## 1. Register yozish subroutine

Daraja: 1/5

### Boshlang‘ich qiymatlar

- B = 0x09 (register raqami)
- C = 0x0C (register qiymati)
- SP = 0x8000

### Vazifa

PSG_WRITE nomli subroutine yoz.

Avval B qiymatini register select
portiga chiqar.

Keyin C qiymatini data portiga chiqar.

AF, BC, DE va HL saqlansin.
CALL va RET yakunida SP tiklansin.

### Kutiladigan natija

Port yozuvlari:

- 0x40 ← 0x09
- 0x41 ← 0x0C

YM2149 kanal B volume qiymati = 12.

- B = 0x09
- C = 0x0C
- SP = 0x8000

- [ ] Yechildi

### Yechim

```asm

```

## 2. Tone periodini sozlash

Daraja: 2/5

### Boshlang‘ich qiymatlar

- B = 0x02 (kanal raqami)
- HL = 0x0ABC (12-bit tone period)

### Vazifa

Kanal raqamidan ikkita tone register
adresini avtomatik hisobla.

Periodning quyi 8 bitini birinchi
registerga yoz.

Yuqori 4 bitini ikkinchi
registerga yoz.

Kanal raqami 0–2 oralig‘ida bo‘lsin.
Period 0x0001–0x0FFF oralig‘ida bo‘lsin.

Noto‘g‘ri parametrda portga yozma
va Carry = 1 qaytar.

Muvaffaqiyatda Carry = 0.

### Kutiladigan natija

Port yozuvlari:

- 0x40 ← 0x04
- 0x41 ← 0xBC
- 0x40 ← 0x05
- 0x41 ← 0x0A

Carry = 0.

Qo‘shimcha test:

- B = 0x03 → Carry = 1
- HL = 0x1000 → Carry = 1

- [ ] Yechildi

### Yechim

```asm

```

## 3. Mixer registerini boshqarish

Daraja: 3/5

### Boshlang‘ich qiymatlar

- (0x6100) = 0xFF (mixer shadow)
- B = 0x05 (tone enable mask)
- C = 0x02 (noise enable mask)

Maskalarning quyi 3 biti
A, B va C kanallariga tegishli.

Maskada 1 — kanal yoqilgan.

Bu R7 shadow qiymati faqat mashq uchun. Real platada R7 ning 6–7-bitlari I/O port yo‘nalishini belgilaydi; ularni plataga mos holatda saqla.

YM2149 mixer registerida esa
tone va noise disable bitlari
active-low enable sifatida ishlaydi.

### Vazifa

B va C maskalaridan mixer
registerining yangi qiymatini hosil qil.

Mixerning 6 va 7-bitlarini saqla.
Boshqa bitlar maskalarga mos bo‘lsin.

Natijani shadow registerga yoz.
Keyin YM2149 ga uzat.

### Kutiladigan natija

Tone:

- A = yoqilgan
- B = o‘chirilgan
- C = yoqilgan

Noise:

- A = o‘chirilgan
- B = yoqilgan
- C = o‘chirilgan

Natija:

- (0x6100) = 0xEA
- 0x40 ← 0x07
- 0x41 ← 0xEA

- [ ] Yechildi

### Yechim

```asm

```

## 4. Hardware envelope konfiguratsiyasi

Daraja: 3/5

### Boshlang‘ich qiymatlar

- HL = 0x1234 (envelope period)
- B = 0x05 (kanal maskasi)
- C = 0x0E (envelope shape)

Kanal maskasida 1 bo‘lsa,
shu kanal hardware envelopedan
foydalanishi kerak.

### Vazifa

Envelope periodini tegishli
ikkita registerga yoz.

Tanlangan kanallarning volume
registeriga 0x10 yoz.

Tanlanmagan kanal volume
registerlariga tegma.

Eng oxirida envelope shape
registerini yozib generatorni
ishga tushir.

### Kutiladigan natija

Register va qiymat juftliklari:

- 0x0B → 0x34
- 0x0C → 0x12
- 0x08 → 0x10
- 0x0A → 0x10
- 0x0D → 0x0E

Register 0x09 o‘zgarmaydi.

Jami 10 ta OUT bajariladi.

- [ ] Yechildi

### Yechim

```asm

```

## 5. Dirty-register audio frame

Daraja: 4/5

### Boshlang‘ich qiymatlar

- HL = 0x6200 (yangi frame)
- DE = 0x6300 (oldingi frame)
- B = 13 (registerlar soni)

Yangi frame:

```asm
DB 0x34, 0x01, 0x80, 0x00
DB 0x40, 0x02, 0x05, 0x38
DB 0x0F, 0x0A, 0x08, 0x20
DB 0x00
```

Oldingi frame:

```asm
DB 0x34, 0x01, 0x70, 0x00
DB 0x40, 0x02, 0x05, 0x3F
DB 0x0F, 0x09, 0x08, 0x20
DB 0x00
```

Har bir byte indeksi YM2149
register raqamini ifodalaydi.
Oldingi frame test boshlanishida chipga avval yozilgan qiymatlarga mos deb olinadi.
Real platada R7 ning I/O yo‘nalish bitlari uchun qurilmaga mos qiymatni saqla.

### Vazifa

Yangi va oldingi frameni
registerma-register taqqosla.

Faqat o‘zgargan registerlarni
YM2149 ga yoz.

Har bir yozuvdan keyin oldingi
frame nusxasini yangila.

O‘zgargan registerlar sonini
A registerida qaytar.

B = 0 bo‘lsa hech qanday
RAM o‘qish yoki OUT bajarilmasin.

Register 0x0D bu frame tarkibiga
kirmaydi, chunki uni qayta yozish
envelope generatorini restart qiladi.

### Kutiladigan natija

Register va qiymat juftliklari:

- 0x02 → 0x80
- 0x07 → 0x38
- 0x09 → 0x0A

Yakuniy:

- A = 0x03
- HL = 0x620D
- DE = 0x630D
- Jami 6 ta OUT.

Oldingi frame yangi frame bilan
bir xil bo‘lib qoladi.

Takroriy test:

Ikkala frame bir xil bo‘lsa:

- A = 0x00
- OUT bajarilmaydi.

- [ ] Yechildi

### Yechim

```asm

```
