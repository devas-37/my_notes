---
tags:
  - electronics
  - rezistor
  - smd
---

# SMD rezistorlar va interaktiv kod dekoderi

**103 = 10 × 10³ Ω = 10 000 Ω = 10 kΩ.**

SMD (Surface-Mount Device) rezistor plata yuzasidagi kontaktlarga lehimlanadi. Oddiy ikki kontaktli rezistor qutblanmagan. Vazifasi oyoqchali rezistorniki bilan bir xil: tokni cheklash, kuchlanishni bo‘lish, pull-up/pull-down va tokni o‘lchash.

Asosiy nazariya va hisoblar: [[Electronics/Basic/Rezistorlar|Rezistorlar: nazariya, tanlash va amaliy hisoblar]].

## Interaktiv dekoder

Avval **Tozalash**ni bosing, so‘ng kodni tugmalar orqali kiriting yoki tayyor misolni tanlang. Natijada qarshilik va hisoblash usuli ko‘rinadi.

<interactive src="smd-rezistor-dekoder" />

Dekoder 3/4 raqamli kodlar, `R` yozuvi, nol omli jumperlar va EIA-96 ning `01–96` + `A–F/X/Y/Z` ko‘rinishini taniydi. Ishlab chiqaruvchiga xos boshqa yozuvlarni avtomatik talqin qilmaydi. Qayta ochilganda boshlang‘ich misolga qaytadi. Interaktiv ijro hozir Git Notes’ning macOS ilovasida mavjud; boshqa platformalarda quyidagi jadvallardan foydalaning.

## 1. Uch raqamli kod: AB × 10ᶜ

Birinchi ikki raqam — asosiy son, uchinchisi — o‘nning darajasi.

| Kod | Hisob, Ω | Qiymat |
| --- | --- | --- |
| 100 | 10 × 10⁰ | **10 Ω** |
| 101 | 10 × 10¹ | 100 Ω |
| 102 | 10 × 10² | 1 kΩ |
| 103 | 10 × 10³ | **10 kΩ** |
| 104 | 10 × 10⁴ | 100 kΩ |
| 105 | 10 × 10⁵ | 1 MΩ |
| 221 | 22 × 10¹ | 220 Ω |
| 472 | 47 × 10² | 4.7 kΩ |

Oxirgi raqamni qiymatga oddiy qo‘shib o‘qimang: `103` — 103 Ω emas. [Bourns, kodlash misollari, 2–3-betlar](https://www.bourns.com/docs/product-datasheets/crs-a.pdf).

## 2. To‘rt raqamli kod: ABC × 10ᴰ

Birinchi uch raqam — asos, to‘rtinchisi — daraja.

- `1000` = 100 × 1 = **100 Ω**.
- `1001` = 100 × 10 = **1 kΩ**.
- `1002` = 100 × 100 = **10 kΩ**.
- `4992` = 499 × 100 = **49.9 kΩ**.

## 3. R belgisi va nol om

`R` o‘nlik nuqta o‘rnini egallaydi: `4R7` = **4.7 Ω**, `49R9` = **49.9 Ω**, `R010` = **0.010 Ω**.

`0`, `000` yoki `0000` odatda **0 Ω jumper**. U ideal sim emas: qarshiligi kichik, lekin nolga aynan teng emas va ruxsat etilgan toki cheklangan. [Vishay, jumper xususiyatlari](https://www.vishay.com/docs/20035/dcrcwe3.pdf).

## 4. EIA-96: ikki raqam va harf

Raqamlar `01–96` jadvalidagi indeks; ular bevosita qarshilik emas. Harf — ko‘paytiruvchi.

| Harf | Z | Y | X | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ko‘paytiruvchi | 0.001 | 0.01 | 0.1 | 1 | 10 | 100 | 1 000 | 10 000 | 100 000 |

Masalan, `01` → 100; `01C` = 100 × 100 = **10 kΩ**. Dekoder to‘liq 96 qiymatli jadvaldan foydalanadi. [Bourns, E96 jadvali, 3-bet](https://www.bourns.com/docs/product-datasheets/crs-a.pdf).

> [!IMPORTANT]
> Koddan toleransni kafolatlab bo‘lmaydi. Uch raqam ko‘pincha ±5%, to‘rt raqam yoki EIA-96 ko‘pincha ±1% qismlarda uchraydi, ammo aniq seriya hujjatini tekshiring. Nominal kod quvvatni ham bildirmaydi.

## 5. Korpus o‘lchami qarshilik kodi emas

`0603`, `0805`, `1206` odatda **korpus o‘lchami**. Quyida imperial kod va uning metrik ekvivalenti keltirilgan.

| Imperial | Metrik kod | Nominal uzunlik × kenglik |
| --- | --- | --- |
| 0402 | 1005 | 1.0 × 0.5 mm |
| 0603 | 1608 | 1.6 × 0.8 mm |
| 0805 | 2012 | 2.0 × 1.25 mm |
| 1206 | 3216 | taxminan 3.2 × 1.6 mm |

Aniq o‘lcham va tolerans seriyaga bog‘liq. Imperial **0603** bilan metrik **0603** bir xil emas. Quvvatni faqat korpusga qarab belgilamang: issiqlik tarqalishi, plata va harorat ham ta’sir qiladi. [Vishay, korpuslar va issiqlik shartlari](https://www.vishay.com/docs/20035/dcrcwe3.pdf).

## 6. Amaliy tanlash va o‘lchash

- Qarshilikdan tashqari tolerans, nominal quvvat, maksimal kuchlanish va TCR — harorat ta’siridagi o‘zgarishni hisobga oling.
- Quvvat: $P = I^2R = V^2/R$. Masalan, 10 kΩ rezistor uchlariga 5 V berilsa, $P = 25/10000 = 0.0025$ W = **2.5 mW**.
- Yozuvsiz komponentning qiymatini tashqi ko‘rinishidan aniqlab bo‘lmaydi. Ayrim juda kichik rezistorlarda kod bo‘lmaydi.
- Multimetr bilan qarshilikni **quvvati uzilgan, kondensatorlari zaryadsizlangan** zanjirda o‘lchang. Parallel yo‘llar natijani o‘zgartirishi mumkin; zarur bo‘lsa bir uchini platadan ajrating.
- Qo‘lda lehimlashni boshlash uchun 0805 yoki 1206 bilan ishlash odatda qulayroq. Pinset va flyusdan foydalaning; kontakt maydonchasini uzoq qizdirmang.
