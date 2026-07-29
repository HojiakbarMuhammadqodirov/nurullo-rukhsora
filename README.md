# Nurullo & Rukhsora — Nikoh to'yi taklifnomasi

Interaktiv onlayn to'y taklifnomasi. Konvert animatsiya bilan ochiladi, ichidan
taklifnoma chiqib keladi.

**Sana:** 22 avgust 2026, shanba
**Manzil:** Nihol to'yxonasi — Xo'jaobod, Baliqchi tumani, Andijon viloyati
**Taklif etuvchilar:** Yaxshiboyev Dilshodbeklar oilasi

## Tarkibi

| Fayl | Tavsif |
|---|---|
| `index.html` | Butun taklifnoma — HTML, CSS, JS bitta faylda (~60 KB) |
| `music.m4a` | Fon musiqasi (faqat tugma bosilganda yuklanadi) |

Tashqi kutubxona ishlatilmagan. Yagona tashqi so'rov — Google Fonts.

## Imkoniyatlari

- Konvertning 3D ochilish animatsiyasi (muhr yorilishi, qopqoq aylanishi, xatning chiqishi)
- 3 til: o'zbek, rus, ingliz — tepadagi tugmadan almashtiriladi, tanlov saqlanadi
- Bismillah va Rum surasi 21-oyati arab yozuvida
- Jonli countdown, avgust 2026 kalendari, Google/Yandex xarita havolalari
- `prefers-reduced-motion` qo'llab-quvvatlanadi
- Telefon uchun moslashtirilgan

## O'zgartirish

Sana, vaqt va xarita havolalari — `index.html` ichidagi `CONFIG` blokida:

```js
var CONFIG = {
  date: '2026-08-22T11:00:00',
  calYear: 2026, calMonth: 7, calHighlight: 22,
  mapGoogle: '...', mapQuery: '...'
};
```

Uch tildagi barcha matnlar — shundan keyingi `T` obyektida (`T.uz`, `T.ru`, `T.en`).

## Deploy

Statik sayt. Vercel'da hech qanday sozlash kerak emas — repozitoriyni import
qilish kifoya (framework: *Other*, build command yo'q, output directory: root).
