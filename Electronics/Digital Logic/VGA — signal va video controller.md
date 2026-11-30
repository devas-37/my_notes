---
name: VGA — signal va video controller
status: active
pinned: false
deleted: false
tags:
  - vga
  - z80
  - electronics
  - video
  - rp2040
---

# VGA qanday ishlaydi?

VGA — monitor bilan analog RGB va raqamli synchronization signallari orqali aloqa qilish interfeysi. Monitor RAM adreslarini, ASCII kodlarini yoki CPU instructionlarini bilmaydi. U faqat vaqt bo'yicha kelayotgan rang va synchronization signallarini qabul qiladi.

## 1. VGA connector

Standart DE-15 connector:

| Pin | Signal | Vazifasi |
|---:|---|---|
| 1 | RED | Qizil rang, 0–0.7 V |
| 2 | GREEN | Yashil rang, 0–0.7 V |
| 3 | BLUE | Ko'k rang, 0–0.7 V |
| 4 | Reserved | Eski monitor ID |
| 5 | GND | Ground |
| 6 | RED GND | Qizil signal ground |
| 7 | GREEN GND | Yashil signal ground |
| 8 | BLUE GND | Ko'k signal ground |
| 9 | +5 V | DDC ta'minoti, mavjud bo'lsa |
| 10 | GND | Sync ground |
| 11 | Reserved | Eski monitor ID |
| 12 | SDA | DDC data |
| 13 | HSYNC | Horizontal synchronization |
| 14 | VSYNC | Vertical synchronization |
| 15 | SCL | DDC clock |

Oddiy tasvir uchun RGB, HSYNC, VSYNC va umumiy GND yetarli. DDC monitor imkoniyatlarini aniqlash uchun ishlatiladi. RGB pinlariga 3.3 V yoki 5 V ni bevosita bermaslik kerak.

## 2. Monitor pixelni qanday chizadi?

Tasavvur qil: ekranning chap yuqori burchagidan boshlab har bir pixel navbat bilan yuboriladi. Bir qator tugagach keyingi qator boshlanadi. Barcha qatorlar tugagach yangi frame boshlanadi.

CRT monitorlarda elektron nur haqiqatan skanerlashni bajaradi. LCD monitor VGA signalini ADC orqali raqamlashtiradi, lekin tashqi timing prinsipi bir xil.

```text
(0,0)  --------------------> (639,0)
(0,1)  --------------------> (639,1)
  ...
(0,479) -------------------> (639,479)
             |
             +-- yangi frame
```

RGB signalining har bir pixel davridagi kuchlanishi uning rangini bildiradi. VGA kabelida alohida pixel clock pini yo'q: monitor sync va tanlangan video mode asosida sampling vaqtini tiklaydi.

## 3. 640×480 @ 60 Hz timing

Standart nominal pixel clock: **25.175 MHz**.

| Horizontal interval | Pixel clock soni | Counter qiymati |
|---|---:|---|
| Active video | 640 | 0–639 |
| Front porch | 16 | 640–655 |
| HSYNC | 96 | 656–751 |
| Back porch | 48 | 752–799 |
| Jami | 800 | |

| Vertical interval | Qator soni | Counter qiymati |
|---|---:|---|
| Active video | 480 | 0–479 |
| Front porch | 10 | 480–489 |
| VSYNC | 2 | 490–491 |
| Back porch | 33 | 492–524 |
| Jami | 525 | |

Bu mode uchun HSYNC va VSYNC active LOW.

```text
RGB:   [ 640 visible pixels ][ blanking                 ]
HSYNC: ______________________ HIGH ... | LOW | HIGH ...
       0                    640       656   752       800
```

Blanking vaqtida RGB qora (0 V) bo'lishi kerak.

- Pixel davri: 1 / 25.175 MHz ≈ 39.72 ns.
- Qator davri: 800 / 25.175 MHz ≈ 31.78 µs.
- HSYNC frequency: 31.469 kHz.
- Frame frequency: 25,175,000 / (800 × 525) ≈ 59.94 Hz.
- 25.2 MHz ishlatilsa aniq 60 Hz chiqadi; 25 MHz ko'p monitorlarda ishlashi mumkin, lekin kafolatlanmaydi.

## 4. Timing generator algoritmi

Ikkita counter kerak: H va V. H har pixel clockda oshadi. V faqat H oxiriga yetganda oshadi.

```javascript
let h = 0;
let v = 0;

function pixelTick() {
  const visible = h < 640 && v < 480;
  const hsync = !(h >= 656 && h < 752);
  const vsync = !(v >= 490 && v < 492);

  // visible bo'lsa RGB pixel chiqariladi.
  // Aks holda RGB = 0.

  h++;
  if (h === 800) {
    h = 0;
    v++;
    if (v === 525) v = 0;
  }
}
```

Bu tushuntirish uchun pseudocode. Haqiqiy hardware yoki MCU ushbu amallarni har 39.72 ns da timingni buzmasdan bajarishi kerak.

## 5. Digital bit qanday analog rangga aylanadi?

Monitorning har bir RGB kirishi nominal 75 ohm terminationga ega. Digital output bilan monitor orasiga rezistor qo'yilsa voltage divider hosil bo'ladi.

```text
Digital output ---- R ----+---- VGA RED
                          |
                        75 ohm (monitor ichida)
                          |
                         GND
```

Vout = Vin × 75 / (R + 75)

5 V logic uchun ideal R ≈ 461 ohm. 470 ohm bilan ≈ 0.688 V.
3.3 V logic uchun ideal R ≈ 279 ohm. 270 ohm bilan ≈ 0.717 V.

Bu ideal hisob: real GPIO output resistance, drive current va monitor termination tolerancelari ham ta'sir qiladi. 0.7 V darajasini oscilloscope bilan tekshirish kerak. GPIO yetarli tok bera olmasa buffer ishlatiladi.

### 3-bit RGB: 8 rang

| R | G | B | Rang |
|---|---|---|---|
| 0 | 0 | 0 | Qora |
| 0 | 0 | 1 | Ko'k |
| 0 | 1 | 0 | Yashil |
| 0 | 1 | 1 | Cyan |
| 1 | 0 | 0 | Qizil |
| 1 | 0 | 1 | Magenta |
| 1 | 1 | 0 | Sariq |
| 1 | 1 | 1 | Oq |

Har kanal uchun bitta bit va bitta rezistor ishlatiladi.

### 4-bit color: 16 rang

4 bit degani 16 ta rang kodi. Lekin ranglarning aynan qaysi bo'lishi controller dizayniga bog'liq.

- RGBI: 3 ta rang biti + intensity.
- R2G1B1: qizil kanal 4 daraja, yashil va ko'k 2 darajadan.
- Indexed color: 4 bit palette ichidagi 16 rangdan birini tanlaydi.

Ko'p bitli analog kanal uchun weighted resistor DAC yoki maxsus video DAC ishlatiladi. Rezistorlar parallel ishlashi va LOW outputlar ham yuklama hosil qilishini hisobga olish kerak; bitta bitli formulani har bir bitga alohida qo'llash yetarli emas.

## 6. Framebuffer va SRAM

Framebuffer — ekrandagi pixel qiymatlari saqlanadigan memory.

| Resolution | Bits/pixel | Memory |
|---|---:|---:|
| 640×480 | 1 | 38,400 B |
| 640×480 | 4 | 153,600 B (150 KiB) |
| 640×480 | 8 | 307,200 B (300 KiB) |
| 320×240 | 4 | 38,400 B |
| 160×120 | 4 | 9,600 B |

640×480 4-bit mode uchun Z80 ning 64 KiB address space'i yetmaydi. Alohida VRAM yoki bank switching kerak.

320×240 tasvirni har pixelni ikki marta horizontal va har qatorni ikki marta vertical takrorlash orqali 640×480 VGA signaliga chiqarish mumkin.

### Packed pixel

4-bit rangda bir byte ichiga ikkita pixel joylashadi:

```text
D7 D6 D5 D4 | D3 D2 D1 D0
  Pixel 0   |   Pixel 1
```

Agar byte $A3 bo'lsa, birinchi pixel rang kodi $A, ikkinchisi $3 (ushbu dizaynda yuqori nibble birinchi).

640×480 uchun:

```text
address = y * 320 + floor(x / 2)
```

Active video vaqtida har ikki pixel uchun bir byte o'qiladi: taxminan 12.59 MB/s. Bu tezlikka SRAM access time, address logic, latch va mux timinglari ham sig'ishi kerak.

## 7. Text mode — kam memory bilan katta ekran

Text mode har bir pixelni emas, character kodini saqlaydi.

8×16 font ishlatilsa:

- 640 / 8 = 80 column.
- 480 / 16 = 30 row.
- 80 × 30 = 2400 character.
- Har character uchun 1 byte ASCII + 1 byte color attribute = 4800 byte VRAM.
- 256 glyph × 16 byte = 4096 byte font ROM.

```mermaid
flowchart LR
    CPU[Z80] --> VRAM[Character VRAM]
    XY[H va V counters] --> VRAM
    VRAM --> FONT[Font ROM]
    XY --> FONT
    FONT --> SHIFT[Pixel shift register]
    SHIFT --> COLOR[Foreground / background mux]
    VRAM --> COLOR
    COLOR --> DAC[RGB DAC]
    DAC --> VGA[Monitor]
    XY --> VGA
```

### Character qanday chiziladi?

Masalan ASCII $41 — A. 8×8 soddalashtirilgan glyph:

```text
00111100
01100110
01100110
01111110
01100110
01100110
01100110
00000000
```

1 bit foreground rang, 0 bit background rang.

8×16 font uchun hisob:

```text
column = floor(h / 8)
row = floor(v / 16)
cell = row * 80 + column
glyphRow = v % 16
fontAddress = characterCode * 16 + glyphRow
```

Font ROMdan olingan byte shift registerga parallel yuklanadi. Keyingi 8 pixel clock davomida bitlar ketma-ket chiqariladi. Shunday qilib CPU har bir pixelni o'zi chizishi shart emas.

## 8. Z80 va video controller nega alohida ishlaydi?

6 MHz Z80 bilan 25.175 MHz pixel clock bir xil bo'lishi shart emas. Video controller o'z clockida doimiy ishlaydi, Z80 esa faqat VRAM mazmunini yangilaydi.

```mermaid
flowchart LR
    Z[Z80 6 MHz] --> BUS[IO interface]
    BUS --> VRAM[Video memory]
    OSC[Pixel clock 25.175 MHz] --> VC[Video controller]
    VRAM --> VC
    VC --> VGA[VGA monitor]
```

CPU HALT holatida ham video controller tasvirni chiqarishda davom etadi.

Oddiy SRAM bir vaqtda ikkita mustaqil accessni bajarmaydi. CPU va video controller bitta SRAMdan foydalansa arbitration kerak:

- Dual-port RAM.
- Time multiplexing va CPU uchun WAIT.
- Video controller boshqaradigan alohida VRAM, CPU command yoki FIFO orqali yozadi.

Ikki bus outputini bir-biriga bevosita ulash mumkin emas.

## 9. RP2040 bilan VGA

RP2040 ichida 264 KiB SRAM, PIO va DMA mavjud. PIO timing va pixel outputni, DMA esa memorydan ma'lumot uzatishni CPUdan mustaqil bajarishga yordam beradi.

640×480 4-bit framebuffer 150 KiB bo'lib SRAMga sig'adi. Qolgan memory firmware, stack, DMA buffer va boshqa vazifalar uchun ishlatiladi. Ikki to'liq framebuffer esa ichki SRAMga sig'maydi.

Text mode uchun memory talabi ancha kichik. Font rendering scanline buffer orqali bajarilishi mumkin.

RP2040 GPIO 5 V tolerant emas. 5 V Z80 bus bilan ulashda yo'nalishi va voltage darajalari mos level translator/buffer kerak. Masalan, 5 V tolerant 3.3 V LVC buffer orqali Z80 → RP2040, 5 V HCT buffer orqali RP2040 → 5 V logic (aniq IC datasheetini tekshirish kerak).

### Taklif etiladigan IO interface

Bu portlar VGA standarti emas, custom video card uchun misol.

| Port | Vazifa |
|---|---|
| $20 | VRAM address low |
| $21 | VRAM address high |
| $22 | VRAM data, yozilganda address auto-increment |
| $23 | Status: ready/busy |
| $24 | Command |

Bu 16-bit address interface text mode uchun yetarli. 150 KiB framebuffer uchun qo'shimcha bank yoki yuqori address registeri kerak.

Z80 misoli (controller ready va auto-increment ishlaydi deb faraz qilinadi):

```asm
XOR A
OUT ($20), A
OUT ($21), A

LD A, 'A'
OUT ($22), A
LD A, $0F
OUT ($22), A
HALT
```

Birinchi cellga A character va color attribute yoziladi. Real interface busy/ready handshake yoki FIFO orqali tezlik farqini boshqarishi kerak.

Z80 ning OUT (n), A instructionida address busning yuqori byte'ida A qiymati chiqishini ham hisobga olish kerak.

## 10. MCU ishlatmasdan qurish

Discrete logic video controller quyidagi bloklardan iborat bo'lishi mumkin:

| Blok | Vazifa | IC misoli |
|---|---|---|
| Oscillator | Pixel clock | 25.175 MHz oscillator |
| H/V counter | Scan koordinatalari | 74HC163 yoki tezroq mos family |
| Decoder | Sync va blanking | Comparator va logic gates |
| VRAM | Character yoki pixel data | SRAM |
| Font ROM | Character bitmap | EEPROM/ROM |
| Shift register | Parallel byte → serial pixels | 74HC166 yoki mos tezlikdagi PISO |
| Mux | Rang tanlash | 74HC157 |
| Bus buffer | Bus isolation | 74HC245 |
| DAC | Digital → analog RGB | Resistor network |

Bu tayyor elektr sxema emas. Har bir ICning propagation delay, setup/hold time, clock frequency va SRAM/ROM access time qiymatlarini datasheetdan tekshirish kerak. 25 MHz da oddiy breadboard va sekin EEPROM bilan timing muammolari chiqishi mumkin. Text mode font byte har 8 pixelda kerak bo'lsa ham VRAM va font ROMning ketma-ket kechikishlari hisoblanadi.

## 11. Amaliy o'rganish rejasi

- [ ] Faqat HSYNC va VSYNC generatorini qurish.
- [ ] Oscilloscope bilan frequency va pulse width tekshirish.
- [ ] Active video vaqtida butun ekranni bitta rangga bo'yash.
- [ ] H counter yordamida vertical color bars chiqarish.
- [ ] V counter yordamida horizontal chiziqlar chiqarish.
- [ ] Font ROMdan bitta character chizish.
- [ ] 80×30 text mode yaratish.
- [ ] Z80 orqali character VRAMga yozish.
- [ ] Cursor va scrolling qo'shish.
- [ ] Keyin bitmap mode qo'shish.

## Xulosa

VGA ning asosi uchta tushuncha: timing, analog RGB va video memory. Z80 uchun video card CPUdan mustaqil ishlashi kerak. Birinchi loyiha sifatida text mode memory va bandwidth talablarini sezilarli kamaytiradi.

## Bog'liq notelar

- [[Z80]]
- [[Z80 IO uchun custom qurilma yaratish]]
- [[74HC245N]]
- [[74HC373N]]
