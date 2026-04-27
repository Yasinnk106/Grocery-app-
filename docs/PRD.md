# GrocerIQ Product Requirements Document

## 1. Product Overview

GrocerIQ is a premium grocery commerce app for households, power shoppers, and grocery operators. The customer experience focuses on fast basket creation, fresh product confidence, delivery scheduling, recipe-based shopping, substitution control, and family collaboration. The operations layer supports inventory forecasting, supplier automation, cold-chain monitoring, wholesale ordering, dynamic pricing, subscription curation, expiry tracking, recommendations, and carbon awareness.

## 2. Target Users

- Primary shoppers: busy households that need reliable groceries, fresh produce, fast reorder, and clear delivery choices.
- Family shoppers: households where multiple people add items, preferences, and restrictions to one basket.
- Store operators: teams managing live inventory, supplier fill rates, cold-chain quality, pricing, and waste reduction.
- B2B buyers: small businesses that need wholesale packs, predictable fulfillment, and account-level purchasing.

## 3. Product Goals

- Reduce time from app open to ready basket in under 60 seconds for repeat shoppers.
- Increase customer trust with freshness, inventory, expiry, and substitution visibility.
- Improve order profitability with store selection, bulk purchase, dynamic pricing, and order splitting.
- Reduce waste through expiry tracking, supplier automation, and AI inventory forecasting.
- Make sustainability visible through route-aware delivery and basket-level carbon estimates.

## 4. Standard Feature Requirements

| Feature | Requirement | Current App Surface |
| --- | --- | --- |
| Smart shopping lists | Build editable lists with selected quantities, stock status, freshness, expiry, and carbon data. | Smart list and product cards. |
| Quick reorder | Re-select frequently bought or subscription-eligible products in one action. | Promo banner and basket CTA. |
| Freshness guarantee | Show basket freshness score and guarantee state before checkout. | Basket summary and freshness chips. |
| Substitution preferences | Let users choose best match, organic only, or no substitution. | Segmented preference control. |
| Multiple store selection | Compare stores by coverage, ETA, distance, rating, and cold-chain score. | Store selection carousel. |
| Real-time inventory check | Show live stock count and inventory risk by item. | Item chips and store coverage. |
| Bulk purchase options | Identify bulk-eligible products and support wholesale mode. | Bulk chips and B2B toggle. |
| Recipe-based shopping | Convert recipe ingredients into basket items. | Recipe tab with add-to-list action. |
| Delivery time slots | Choose delivery windows with capacity, fee, and route carbon label. | Delivery slots carousel. |
| Order splitting capability | Split cold-chain or out-of-store items across stores/routes. | Split order action and family panel state. |

## 5. Advanced Feature Requirements

| Feature | Requirement | Current App Surface |
| --- | --- | --- |
| AI-based inventory forecasting | Predict demand, risk, confidence, and reorder deltas. | Operations forecast panel. |
| Automated supplier management | Track supplier SLA, status, and next replenishment action. | Supplier automation panel. |
| Smart cold chain logistics | Monitor chilled routes, temperature, and route stage. | Cold-chain logistics panel. |
| B2B wholesale ordering | Enable bulk ordering and negotiated supplier packs. | B2B wholesale toggle and supplier signal. |
| Dynamic pricing engine | Apply waste-aware markdowns with margin guardrails. | Dynamic pricing toggle and forecast signals. |
| Personalized recommendations | Suggest swaps, subscriptions, and split decisions. | Personalized picks in recipe tab. |
| Family account sharing | Let household members share requests and preferences. | Family account and household queue. |
| Subscription box curation | Curate weekly staples from reorder and expiry patterns. | Subscription box toggle. |
| Expiry tracking system | Highlight items nearing expiry and urgency level. | Expiry tracking panel. |
| Carbon footprint calculator | Estimate basket and route carbon impact. | Basket carbon chips and cold-chain metrics. |

## 6. UX Direction

The UI follows the provided pages reference: light peach canvas, white rounded mobile pages, black high-contrast typography, small orange actions, blue delivery timing, compact product thumbnails, and clear order-management screens. The visual system is intentionally minimal: orange for actions, blue for delivery status, yellow for promotions, green for delivered states, red for cancellation/error, 8 px component radii, and soft page shadows.

Primary customer flow:

1. Open app to delivery-time home.
2. Search or browse kitchen supply categories.
3. Add products from promotion or category/product tiles.
4. Review cart shipments, delivery address, item quantities, and bill details.
5. Track order arrival and manage cancellations from the orders flow.

Account and order flow:

1. Open orders and returns.
2. Review order status, packed/delivered/cancelled states, and active delivery.
3. Inspect order detail and bill information.
4. Track delivery progress and access help.

## 7. Architecture Decisions

- Flutter is used for the mobile-first client.
- Riverpod is used for state management and dependency injection.
- The code is organized feature-first with `domain`, `data`, `application`, and `presentation` layers.
- Domain models remain UI-independent.
- A mock repository powers the current prototype and can be replaced by API-backed repositories without rewriting presentation logic.
- UI components are local and composable, with business state flowing through the controller.

## 8. Future Backend Architecture

Recommended production backend:

- API: NestJS or FastAPI with REST/GraphQL for mobile clients.
- Database: Postgres for orders, inventory, stores, suppliers, accounts, and recipes.
- Realtime: WebSockets or Supabase Realtime for inventory and delivery slot updates.
- Forecasting: Python service for demand prediction, expiry risk, pricing suggestions, and recommendations.
- Logistics: event stream for temperature telemetry, courier route states, and cold-chain incidents.
- Payments: Stripe or regional payment provider with B2B invoicing support.

Core entities:

- User, FamilyAccount, FamilyMember, Store, InventoryItem, Product, ShoppingList, Order, OrderSplit, DeliverySlot, Supplier, SupplierContract, ForecastSignal, PriceRule, SubscriptionBox, Recipe, CarbonEstimate.

## 9. Success Metrics

- Repeat basket creation time.
- Checkout conversion rate.
- Substitution acceptance rate.
- Freshness complaint rate.
- Inventory stockout rate.
- Expiry waste reduction.
- Supplier SLA adherence.
- Delivery route carbon reduction.
- Subscription attach rate.
- B2B wholesale reorder rate.

## 10. Implementation Status

Implemented in the current Flutter scaffold:

- Mobile-first pages UI inspired by the provided reference.
- Riverpod state controller and mock repository.
- Smart list, reorder, freshness, substitution, store selection, inventory, bulk, recipe shopping, delivery slots, split order, forecasting, supplier automation, cold-chain, B2B, pricing, recommendations, family sharing, subscription, expiry, and carbon surfaces.

Not implemented yet:

- Authentication, live backend APIs, payments, push notifications, telemetry ingestion, real ML models, and production checkout settlement.
