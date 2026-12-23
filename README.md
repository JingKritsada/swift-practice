# CEDT Marketplace

An iPhone app where engineering students sell, buy and give away used electronics and robotics parts. Buyer and seller meet on campus to hand over the item.

<img src="docs/screens/start.png" width="240" alt="Start screen of the app, with Login and Register buttons">

*Start screen, captured from the app in the iOS Simulator.*

## How a purchase works

1. The buyer pays by card in the app. Stripe reserves the money but does not take it yet.
2. Buyer and seller meet at the pickup point.
3. The buyer taps "Confirm Receipt". Only then is the money captured and sent to the seller through Stripe Connect.
4. If the seller does not show up, the payment is cancelled and the buyer is not charged.

The [payment guide](docs/PaymentDetail/PAYMENT_FLOW_GUIDE.md) explains the design decisions, such as repeated webhooks and two buyers who want the same item.

## Built with

| Part | Technology |
|---|---|
| iOS app | Swift, SwiftUI, MVVM, Stripe PaymentSheet, tokens in Keychain |
| API | Node.js, Express 5, TypeScript, Zod, Swagger |
| Data | PostgreSQL, Prisma |
| Sign-in | Student email, Google, Facebook or Apple |

## Run it

You need Xcode, Node.js, PostgreSQL and a Stripe test account.

```bash
cd backend
npm install
npm run prisma:generate
npx prisma db push
npx tsx prisma/seed.ts
npm run dev
```

The variables for `backend/.env` are listed in [docs/backend.md](docs/backend.md) and `backend/src/config`. Then open `frontend/CEDT Marketplace.xcodeproj` in Xcode and run it. The app expects the API at `http://localhost:3003`.
