---
name: Z80 ASM — String bilan ishlash mashqlari
status: active
pinned: false
deleted: false
tags:
  - z80
  - asm
  - exercises
  - string
---

# Z80 ASM — String bilan ishlash mashqlari

## Maqsad

Memoryda saqlangan stringlar, ASCII qiymatlar, pointerlar va dinamik sikllar bilan ishlashni o'rganish. Ushbu mashqlar kelajakda Lexer, Parser va Compiler yaratish uchun asos bo'lib xizmat qiladi.

## Umumiy qoidalar

- [ ] String uzunligini oldindan belgilamaslik.
- [ ] `DJNZ` instruction ishlatmaslik.
- [ ] String tugaganini `$00` orqali aniqlash.
- [ ] Pointer sifatida register pairlardan foydalanish.
- [ ] Dasturlarni `HALT` bilan yakunlash.

---

## 1. String uzunligini aniqlash

### Shart

Memoryda joylashgan string uzunligini aniqlash va natijani `B` registerga yozish. String oxiridagi `$00` hisoblanmasligi kerak.

### Data

```asm
ORG $4000
    DB "Salom", 0
```

### Kutilgan natija

| Register | Decimal | Hex |
|---|---:|---|
| B | 5 | $05 |

### Maslahat

Har bir character o'qilganda counterni oshirish. `$00` uchraganda siklni to'xtatish.

### Mening yechimim

```asm
; Yechim
```

- [ ] Bajarildi
- [ ] Tekshirildi

---

## 2. String ichidan character qidirish

### Shart

String ichidan `l` harfini qidirish. Character topilganda uning memory adresini `HL` registerda qoldirish.

Agar character mavjud bo'lmasa, string oxirida qidiruvni to'xtatish.

### Data

```asm
ORG $4000
    DB "Salom", 0
```

### Kutilgan natija

| Register | Qiymat |
|---|---|
| HL | $4002 |
| (HL) | $6C |

### Maslahat

`l` harfining ASCII qiymati `$6C`. Characterlarni `CP` orqali solishtirish mumkin.

### Mening yechimim

```asm
; Yechim
```

- [ ] Bajarildi
- [ ] Tekshirildi

---

## 3. Bir xil characterlarni sanash

### Shart

String ichida nechta `a` harfi mavjudligini hisoblash va natijani `B` registerga yozish.

### Data

```asm
ORG $4000
    DB "abrakadabra", 0
```

### Kutilgan natija

| Register | Decimal | Hex |
|---|---:|---|
| B | 5 | $05 |

### Maslahat

Har bir character'ni `$61` bilan solishtirish. Faqat mos kelganda counterni oshirish.

### Mening yechimim

```asm
; Yechim
```

- [ ] Bajarildi
- [ ] Tekshirildi

---

## 4. Stringni nusxalash

### Shart

`$4000` adresda joylashgan stringni `$5000` adresga to'liq nusxalash.

String oxiridagi `$00` ham nusxalanishi kerak.

### Data

```asm
ORG $4000
    DB "Hello World", 0
```

### Kutilgan natija

| Address | Data |
|---|---|
| $4000 | Hello World |
| $5000 | Hello World |

Destination memory:

```text
5000: 48 65 6C 6C 6F 20 57 6F
5008: 72 6C 64 00
```

### Maslahat

- `HL` — Source pointer.
- `DE` — Destination pointer.
- `A` — Joriy character.

### Mening yechimim

```asm
; Yechim
```

- [ ] Bajarildi
- [ ] Tekshirildi

---

## 5. Stringni katta harflarga aylantirish

### Shart

Memoryda joylashgan stringdagi kichik lotin harflarini katta harflarga aylantirish. Natijani o'sha memory adresiga qayta yozish.

### Data

```asm
ORG $4000
    DB "salom", 0
```

### Kutilgan natija

```text
Before: salom
After:  SALOM
```

```text
Before: 73 61 6C 6F 6D 00
After:  53 41 4C 4F 4D 00
```

### Maslahat

ASCII jadvalida kichik va katta lotin harflari orasidagi farq `$20`.

| Character | ASCII |
|---|---|
| A | $41 |
| Z | $5A |
| a | $61 |
| z | $7A |

Faqat `$61` dan `$7A` gacha bo'lgan qiymatlarni o'zgartirish kerak.

### Mening yechimim

```asm
; Yechim
```

- [ ] Bajarildi
- [ ] Tekshirildi

---

## 6. String ichidan birinchi so'zni ajratish

### Shart

String ichidagi birinchi so'zni ajratib, `$5000` adresga yozish.

Space (`$20`) yoki string terminator (`$00`) uchraganda nusxalashni to'xtatish. Destination string oxiriga `$00` yozish.

### Data

```asm
ORG $4000
    DB "PRINT Salom", 0
```

### Kutilgan natija

| Address | Data |
|---|---|
| $4000 | PRINT Salom |
| $5000 | PRINT |

Destination memory:

```text
5000: 50 52 49 4E 54 00
```

### Maslahat

Har bir character uchun ikkita shartni tekshirish kerak:

- Character `$20` ga tengmi?
- Character `$00` ga tengmi?

Ushbu mashq oddiy Tokenizer yaratishning boshlang'ich bosqichi hisoblanadi.

### Mening yechimim

```asm
; Yechim
```

- [ ] Bajarildi
- [ ] Tekshirildi

---

## ASCII ma'lumotnoma

| Character | Decimal | Hex |
|---|---:|---|
| NUL | 0 | $00 |
| Space | 32 | $20 |
| Double quote | 34 | $22 |
| 0 | 48 | $30 |
| 9 | 57 | $39 |
| A | 65 | $41 |
| Z | 90 | $5A |
| a | 97 | $61 |
| z | 122 | $7A |

## O'rganilgan instructionlar

| Instruction | Vazifasi |
|---|---|
| `LD A, (HL)` | Memorydan character o'qish |
| `LD (DE), A` | Memoryga character yozish |
| `INC HL` | Source pointerni siljitish |
| `INC DE` | Destination pointerni siljitish |
| `INC B` | Counterni oshirish |
| `CP` | Qiymatlarni solishtirish |
| `OR A` | A nolga tengligini tekshirish |
| `JR Z` | Z flag 1 bo'lganda jump |
| `JR NZ` | Z flag 0 bo'lganda jump |
| `JR` | Shartsiz jump |
| `HALT` | CPU bajarilishini to'xtatish |

## Progress

- [ ] 1. String length
- [ ] 1. Character search
- [ ] 1. Character count
- [ ] 1. String copy
- [ ] 1. Uppercase conversion
- [ ] 1. Word extraction

## Xulosa

Ushbu mashqlar yakunlangandan keyin string comparison, tokenization, keyword recognition va argument parsing mavzulariga o'tish mumkin.