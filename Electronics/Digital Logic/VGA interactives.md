---
name: VGA interactives
status: active
pinned: false
deleted: false
tags:
  - vga
  - z80
  - interactive
---

# VGA interactives

Nazariya: [[VGA — signal va video controller]].

## 1. Raster scanning

Pixel clock H counterni oshiradi. H 800 ga yetganda V oshadi. V 525 ga yetganda yangi frame boshlanadi. Play vaqtni sekinlashtirib ko'rsatadi.

<interactive src="vga/scan" />

## 2. HSYNC va VSYNC

H va V counterlarni o'zgartirib, active LOW sync signallarini kuzating. H=656–751 va V=490–491 oralig'ini sinang.

<interactive src="vga/timing" />

## 3. RGB DAC

Bitlar va rezistorni o'zgartiring. Ideal 75 Ω termination modeli; real GPIO drive resistance hisobga olinmagan.

<interactive src="vga/dac" />

## 4. Framebuffer

16×8 demo. Bir byte ikkita 4-bit pixelni saqlaydi. $A3 yozib, yuqori va pastki nibble ranglarini kuzating. Palette: R2G1B1.

<interactive src="vga/framebuffer" />

## 5. Font ROM

ASCII kod va glyph row orqali ROM adresi hosil bo'ladi. 8×8 demo font cheklangan characterlardan iborat. Tanlangan byte shift registerga yuklanishi mumkin.

<interactive src="vga/font" />

## 6. Text mode

16×4 demo VRAM. Har cell uchun ASCII va color attribute. Background yuqori nibble, foreground pastki nibble; har rang uchun 3 bit ishlatiladi. Cell tanlang va Write cell bosing.

<interactive src="vga/text" />

## Eslatma

Simulyatsiyalar o'rganish uchun soddalashtirilgan. Play real VGA chastotasida ishlamaydi. Framebuffer va text mode demo o'lchamlari haqiqiy 640×480 mode'dan kichik.
