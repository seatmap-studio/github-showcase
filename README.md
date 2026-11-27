# Seatmap Studio — self-hosted venue builder and seat selection SDK

Seatmap Studio is a self-hosted venue editor and seat-selection SDK for ticketing platforms, venue websites, and box offices. Integrate the widgets with your existing APIs for venue storage, prices, reservations, and checkout.

[Live demo](https://seatmap-studio.pages.dev/) · [Product documentation](https://seatmap-studio.pages.dev/#/docs) · [Developer examples](https://seatmap-studio.pages.dev/#/dev)

## A self-hosted Seats.io alternative for your own backend

Use the WebGL seat map on your ticketing site or in your box office. The venue builder saves layout JSON through your API. Seat selection, box selection and the best-seat picker return schema seat IDs to your application, which can match them to a session and confirm reservations with your own backend.

## What this repository contains

- [Venue editor](examples/editor.ts) connects `@seatmap/editor` to your venue storage API and validates a schema before publishing.
- [Box office](examples/box-office.ts) connects `@seatmap/viewer` to your cart API. Clicking, box selection, and the built-in best-seat picker send schema seat IDs to your application. Your server confirms availability and the cart.
- [Sample venue](samples/standup-club.json) is a synthetic venue from the public demo. It includes tables, boxes and a general-admission area.

## How to integrate

1. Start with the live demo to inspect the editor and seat selection. Use the sample venue to check how a hall, seats, tables and boxes are represented in JSON.
2. Install the Seatmap packages supplied under your commercial license. The examples below run inside your application after installation.
3. **Editor.** Create a DOM container and call `mountVenueEditor(container, hallId, storage)` from the [editor example](examples/editor.ts). The example `createVenueStorage(apiBase)` shows the expected `load(id)` and `save(hall)` calls. Adapt the routes and response types to your backend. Call `editor.destroy()` when the page is removed.
4. **Box office.** Call `mountBoxOffice(container, schema, priceList, initialStates, cart)` from the [box-office example](examples/box-office.ts). The application translates schema seat IDs to booking IDs for the active session. It supplies confirmed states after cart operations or live updates and continues through its own checkout. Call `updateStates(states)` for live updates and `destroy()` when leaving or switching sessions.

The repository ships TypeScript integration examples and synthetic venue data. The public demo is ready to try in the browser. Licensed SDK packages are supplied separately.

## Technical details

- WebGL2 rendering with Canvas 2D fallback. In a documented internal Chromium run with GPU acceleration and a 250,000-seat schema, opening took **816 ms** for the viewer and **651 ms** for the editor. Seat selection took **36 ms**. These timings exclude network transfer. Firefox and WebKit were tested separately at 40,000 seats.
- Standalone JavaScript, measured gzip: **131 kB** viewer and **427 kB** editor. The core entry is **87 kB**, and the React wrapper entry is **1 kB**, measured separately from their dependencies. Building the SDK repository requires Node.js 20+.
- ASCII DXF and CSV import, pasting tabular data from Excel or Google Sheets, seat recognition from SVG and supported images, and optional DWG conversion. The optional browser DWG module has its own GPL license terms.
- Tiers, sectors, general admission, whole-table or whole-box selection, pricing categories and fares.
- Russian, English and Arabic with RTL, ISO 4217 currency formatting, keyboard navigation, and wheelchair and companion seating features.

## Commercial licensing

**Pricing on request.** A one-time, non-exclusive commercial license for one product is available as private packages or with source code. The source license allows internal adaptation for the agreed product. Standalone SDK resale and redistribution require separate permission.

**IP buyout terms on request.** Assignment of seller-owned IP is available under a separate agreement. Third-party software retains its own license terms.

[Licensing & contact](https://seatmap-studio.pages.dev/#/license)

Written enquiries: **[Telegram @leofit_support](https://t.me/leofit_support) / [tsarskiypodgonbratik@gmail.com](mailto:tsarskiypodgonbratik@gmail.com)**

## Кратко о продукте

Seatmap Studio — конструктор схем залов и схема выбора мест для билетных систем, касс и сайтов площадок. Редактор загружает и сохраняет схему через API заказчика. Виджет передаёт выбранные ID мест в его корзину. Бронь, цены и оплата остаются в билетной системе. В репозитории есть два примера подключения и синтетическая схема. Коммерческие пакеты поставляются отдельно. [Демо](https://seatmap-studio.pages.dev/) · [Документация](https://seatmap-studio.pages.dev/#/docs)

## نبذة عن المنتج

Seatmap Studio حزمة برمجية لمحرّر مخططات القاعات واختيار المقاعد في مواقع بيع التذاكر وشبابيك التذاكر. يمكن استضافتها ضمن البنية التقنية للعميل، مع استخدام واجهاته الحالية لإدارة المخططات والأسعار والحجوزات والدفع. يدعم المنتج واجهة عربية من اليمين إلى اليسار. يتضمن هذا المستودع مثالين للتكامل ومخططًا تجريبيًا. تُسلّم الحزم التجارية بصورة منفصلة. [العرض التجريبي](https://seatmap-studio.pages.dev/)
