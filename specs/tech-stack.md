# Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript | Types catch mistakes early, and the agent writes better code with them |
| Framework | React Native with **Expo** | One codebase for Android and iPhone (Aziza's requirement) |
| Navigation | Expo Router (file-based, tabs) | Comes with the default Expo template |
| Data | Mock data in TypeScript files, no server yet | Menu items, restaurant tables, and their seats come from fixed local mock data; table availability is calculated from that data and saved bookings on this phone |
| Saving bookings | AsyncStorage on the phone | Keeps a guest's bookings between app launches without a server; bookings and availability are local to this device and do not reflect bookings made on other devices |
| Styling | React Native `StyleSheet` | Uses the restaurant's deep green `#1F5C3A`, gold `#C9A227`, and an off-white background; text is at least 18 pt and buttons are at least 56 px high for readability and easy tapping |

All displayed prices use UZS. The wireframes do not show the guest details step;
the booking flow adds name and phone entry before confirmation and saves both
with the booking.

## Data model
The model follows the class diagram in `docs/uml/class-diagram.png`. Every
entity class has an `id` in addition to the fields shown below; the
`BookingStatus` enumeration has the listed values.

- **Customer** — `id`, `name`, `phone`
- **Booking** — `id`, `date`, `time`, `guests`, `status`, `confirmationNumber`
- **Table** — `id`, `number`, `seats`
- **PreOrder** — `id`, `createdAt`
- **OrderItem** — `id`, `quantity`
- **MenuItem** — `id`, `name`, `category`, `priceUZS`, `prepMinutes`,
  `description`, `photo`
- **BookingStatus** — `requested`, `confirmed`, or `cancelled`

Relationships follow the class diagram: one customer can make many bookings;
each booking reserves one table and has zero or one pre-order; a pre-order has
one or more order items, and each order item refers to one menu item.

## Running the app
- `npx expo start`, then scan the QR code with the Expo Go app,
  or press `w` to open the app in a web browser.

## What we are not using
- No backend server or database in the first version
- No accounts, authentication, payment, notification service, or live
  restaurant integration
- No additional libraries beyond those listed in this file and the Expo
  template dependencies; ask before adding a library
