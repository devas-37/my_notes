# FIFO — apparat navbati

FIFO (First In, First Out) — birinchi yozilgan ma’lumot birinchi o‘qiladigan apparat navbati. Dasturlashdagi ring buffer prinsipiga o‘xshaydi.

## Ichki arxitektura

- RAM — ma’lumotlarni saqlaydi.
- Write pointer — keyingi yozish manzili.
- Read pointer — keyingi o‘qish manzili.
- Comparator va flag logic — FULL va EMPTY holatlari.
- Control logic — yozish va o‘qishni boshqaradi.

```mermaid
flowchart TD
  W[Write counter] --> RAM[Dual-port RAM]
  R[Read counter] --> RAM
  IN[Data IN] --> RAM
  RAM --> OUT[Data OUT]
  W --> F[Flag logic]
  R --> F
  F --> E[EMPTY]
  F --> U[FULL]
```

## Ishlash prinsipi

Yozishda RAM[write_pointer] ga ma’lumot yoziladi va pointer oshiriladi. O‘qishda RAM[read_pointer] olinadi va read pointer oshiriladi. Ma’lumotlar fizik siljimaydi va o‘qilgan qiymatni o‘chirish shart emas. Pointer oxirgi manzildan keyin boshiga qaytadi.

256 baytli FIFO uchun 8 bit manzil va 1 bit wrap holati ishlatilishi mumkin. Pointerlar to‘liq teng bo‘lsa EMPTY; manzil bitlari teng, wrap bitlari farqli bo‘lsa FULL. FULL holatida yozish, EMPTY holatida o‘qish bloklanadi.

## Asynchronous FIFO

Read va write mustaqil vaqt domenlarida ishlashi mumkin. Dual-port RAM parallel kirishni ta’minlaydi. Mustaqil clock domenlarida pointerlarni xavfsiz uzatish uchun odatda Gray code va synchronizer ishlatiladi; oddiy binary comparator metastability va glitch muammolarini keltirib chiqarishi mumkin.

## FIFO mikrosxemalari

| Model | Sig‘im |
| --- | --- |
| IDT7200 | 256 × 9 bit |
| IDT7201 | 512 × 9 bit |
| IDT7202 | 1024 × 9 bit |
| IDT7203 | 2048 × 9 bit |
| IDT7204 | 4096 × 9 bit |
| IDT7205 | 8192 × 9 bit |
| IDT7206 | 16384 × 9 bit |
| IDT7207 | 32768 × 9 bit |
| IDT7208 | 65536 × 9 bit |
| CY7C425 | 1024 × 9 bit |

Kolleksiya uchun IDT7202LA oilasining 5 V, DIP variantlarini qidirish mumkin. Aniq suffix, pinout va timing datasheet orqali tekshiriladi. 9-bitli FIFO da qo‘shimcha bit command/data belgisi sifatida ishlatilishi mumkin.

## Z80 bilan ishlatish

Z80 → TX FIFO → MCU; MCU → RX FIFO → Z80. Ikki yo‘nalish uchun ikkita FIFO kerak. Address decoder /IORQ va /WR yoki /RD signallari asosida FIFO strobe signallarini hosil qiladi. FULL va EMPTY status port orqali o‘qiladi. Natija tayyor bo‘lganda /INT ishlatilishi mumkin.

FIFO to‘lmaguncha Z80 buyruqlarni navbatga yozib, boshqa ishlarini davom ettiradi. /WAIT faqat zarur bus sikllari uchun ishlatilishi mumkin; butun hisoblash davomida CPU ni kutdirish shart emas.

## Qo‘llanishi

- Matematik soprotsessor: STM32F407, operand va buyruqlar navbati.
- VGA: pixel ma’lumotlarini buferlash.
- UART: RX/TX buffer.
- Audio: sample va PSG buyruqlari.
- PS/2: klaviatura hodisalari.
- DMA va MCU bilan parallel aloqa.

## Custom FIFO

Single-port SRAM, ikkita counter (74HC4040 yoki synchronous counter), address multiplexer (74HC157), comparator (74HC688), flag/control logic va output register (74HC574) yordamida soddalashtirilgan FIFO qurish mumkin. Single-port SRAM uchun read/write arbitration zarur. 74HC4040 ripple counter bo‘lgani uchun chiqishlar barqarorlashishini hisobga olish kerak. CPLD (XC9536/XC9572) control logic uchun ishlatilishi mumkin. Bu konseptual arxitektura, tayyor tekshirilgan sxema emas.

3.3 V MCU va 5 V Z80/FIFO orasida signal darajalari, bus contention va timing tekshirilishi kerak.
