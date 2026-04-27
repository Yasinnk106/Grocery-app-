# GrocerIQ

GrocerIQ is a Flutter grocery commerce prototype with a consumer storefront and order-management surfaces. The UI is styled after the provided pages reference: light peach canvas, white rounded mobile pages, delivery timing hero, cart shipments, order history, tracking timeline, and account menu.

## Implemented

- Reference-style Home, Cart, Orders, Track Order, Order Detail, and Profile surfaces.
- Smart grocery data behind the UI: freshness, inventory, expiry, bulk, and carbon signals.
- Quick reorder, cart quantity controls, shipments, address block, and bill details.
- Order history, active order detail, tracking timeline, cancellation action, and account menu.
- Feature-first Flutter structure with Riverpod state management.

## Structure

```text
lib/
  app/
    grocery_app.dart
    theme/
  features/
    grocery/
      application/
      data/
      domain/
      presentation/
docs/
  PRD.md
```

## Run

```bash
flutter pub get
flutter run
```

## Verify

```bash
flutter analyze
flutter test
```
