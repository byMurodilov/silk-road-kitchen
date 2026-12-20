# Roadmap

Phases are small, independently buildable and checkable slices. The sequence
follows the guest flow in `docs/wireframes/user-flow.png` and
`docs/uml/sequence-diagram.png`. Each phase must have its own feature folder
with `plan.md`, `requirements.md`, and `validation.md`; do not start coding a
phase until those files exist and have been approved.

## Phase 1 — Home screen
- [ ] Remove the example code of the Expo template (`npm run reset-project`)
- [ ] Add a tab bar with Home, Menu, and My Bookings
- [ ] Build the Home screen from `docs/wireframes/home.png`: restaurant name,
      photo, opening hours, and “Book a table” and “View menu” buttons

## Phase 2 — Menu list + Dish details
- [ ] Add fixed mock menu items in TypeScript using the `MenuItem` model
- [ ] Show menu items grouped by category with photo, name, and UZS price,
      following `docs/wireframes/menu.png`
- [ ] Show a selected dish's photo, name, description, category, UZS price,
      and preparation time, following `docs/wireframes/dish-details.png`
- [ ] Provide a clear way back to the menu

## Phase 3 — Booking form, mock availability, no-table result and suggested times
- [ ] Add fixed mock tables with table number and seat count
- [ ] Add a few existing mock bookings for the mock tables so the “no table
      available” case can be demonstrated
- [ ] Build the booking form for date, time, and guest count from
      `docs/wireframes/book-table.png`
- [ ] Check mock tables for a table with enough seats that is free at the
      selected date and time, following the sequence diagram
- [ ] When no table is free, show a clear no-table message
- [ ] Suggest other available times and let the guest choose one to return to
      the booking form

## Phase 4 — Optional pre-order + guest details
- [ ] Show menu items with quantity controls and a running UZS total,
      following `docs/wireframes/pre-order.png`
- [ ] Allow the guest to skip the pre-order; a booking can have zero or one
      pre-order
- [ ] Allow pre-orders only when they are placed at least 2 hours before the
      booking time; otherwise show a clear explanation and continue without a
      pre-order
- [ ] Before confirmation, collect the guest's name and phone
- [ ] Keep the entered details for the booking confirmation flow
- [ ] This step is required by the stakeholder decision but is not shown in the
      current wireframes

## Phase 5 — Confirm booking, save and list bookings
- [ ] On confirmation, create the booking with its customer, table, date, time,
      guest count, and optional pre-order
- [ ] Set the booking status to `confirmed` and assign a confirmation number
- [ ] If a pre-order exists, perform the mock send-to-kitchen step with each
      dish and quantity; do not build a kitchen screen
- [ ] Show the confirmation details, following `docs/wireframes/confirmed.png`
- [ ] Save bookings on the guest's phone with AsyncStorage and load them after
      the app is reopened
- [ ] Show date, time, guest count, pre-order summary, and status in My Bookings,
      following `docs/wireframes/my-bookings.png`
- [ ] Document in the UI/spec that bookings and availability are local to the
      device and are not shared with other devices

## Phase 6 — Cancel a booking
- [ ] Show a Cancel button only for `requested` and `confirmed` bookings
- [ ] Change a cancelled booking's status to `cancelled` and save the change
- [ ] Keep cancelled bookings visible as read-only, without a Cancel button

Later (not planned yet): online payment, reviews, loyalty points, accounts,
live restaurant updates, an admin or kitchen app, and push notifications.
