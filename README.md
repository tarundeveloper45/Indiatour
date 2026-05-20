# Numerology Tour Booking System

A complete, production-ready booking flow for Rishabh A. Grover's Numerology Tour:

**Tour landing page → Click city → Booking page → Checkout → Razorpay → Confirmation + Email**

## What's inside

```
booking-system/
├── public/                    ← Frontend pages (static HTML)
│   ├── index.html             ← Your tour landing page (copy your numerology-tour.html here, rename)
│   ├── booking.html           ← Seat selection + attendee details
│   ├── checkout.html          ← Billing + Razorpay payment
│   └── confirmation.html      ← Success page after payment
├── backend/
│   ├── server.js              ← Express server (Razorpay + email + storage)
│   ├── package.json
│   ├── .env.example           ← Copy this to .env and fill in keys
│   └── orders.json            ← Order storage (auto-created)
├── .gitignore
└── README.md
```

## How the booking flow works

1. **Customer clicks a city card** on the tour landing page (`index.html`)
   → Browser navigates to `booking.html?city=delhi`

2. **Booking page** loads the city details from a built-in map. Customer:
   - Picks the number of seats (1–10) using the stepper or quick chips
   - Fills in attendee details (name, email, phone, DOB) for each seat
   - Sees live price calculation: `seats × ₹9,999 + 18% GST`
   - Clicks **Proceed to Checkout**

3. **Checkout page** prefills billing info from the first attendee. Customer:
   - Reviews / edits billing details
   - Picks a payment method
   - Clicks **Pay Now**

4. **Frontend → Backend**: `POST /api/orders/create`
   - Backend stores a pending order in `orders.json` and creates a Razorpay Order
   - Returns `razorpay_order_id` to the browser

5. **Razorpay checkout** opens (cards, UPI, netbanking). Customer pays.

6. **Frontend → Backend**: `POST /api/orders/verify`
   - Backend verifies the HMAC signature
   - Marks the order as paid
   - Fires off two emails:
     - **Customer**: Branded confirmation with booking ID
     - **Team**: Plain notification with all attendee data

7. **Confirmation page** shows the booking ID, event details, attendees, and total paid. Confetti fires on load.

---

## Setup — 5 minutes

### 1. Install dependencies

```bash
cd backend
npm install
```

### 2. Create your `.env` file

```bash
cp .env.example .env
```

### 3. Fill in Razorpay keys

Sign up free at [https://dashboard.razorpay.com](https://dashboard.razorpay.com)

Go to **Settings → API Keys** and click **Generate Test Key**.

Paste into `.env`:
```
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxxxx
RAZORPAY_KEY_SECRET=your_secret_here
```

> Use **test keys** (`rzp_test_…`) for development. Switch to **live keys** (`rzp_live_…`) when you're ready to accept real payments — requires KYC verification with Razorpay (takes 1–3 days).

### 4. Fill in email credentials

**Easiest option — Gmail with App Password:**

1. Enable 2-Step Verification on your Google account
2. Go to [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Generate an App Password for "Mail" — you get a 16-character code
4. In `.env`:
   ```
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=your_gmail@gmail.com
   SMTP_PASS=the_16_char_app_password
   [email protected]
   [email protected]
   ```

**Or SendGrid** (better for production):
```
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=<your-sendgrid-api-key>
```

### 5. Copy your frontend pages

Put your existing tour landing page into `public/index.html`:
```bash
cp /path/to/your/numerology-tour.html public/index.html
```

The booking, checkout, and confirmation pages are already there.

### 6. Start the server

```bash
cd backend
npm start
```

Visit [http://localhost:3000](http://localhost:3000) and click any city card to test the full flow.

---

## Testing payments (test mode)

In Razorpay test mode, use these card details:

| Field | Value |
|-------|-------|
| Card number | `4111 1111 1111 1111` |
| Expiry | Any future date |
| CVV | Any 3 digits |
| Name | Anything |
| OTP | `1234` |

**UPI test:** Enter `success@razorpay` as the UPI ID.

After a successful test payment, check:
- Your inbox for the customer confirmation email
- Your team email for the booking notification
- `backend/orders.json` for the stored order record

---

## Going live (production)

### 1. Complete Razorpay KYC

Razorpay needs business verification before accepting real money. Submit:
- Business PAN
- Bank account
- GSTIN (if applicable)
- Business address proof

Once approved (1–3 days), you'll get live keys (`rzp_live_…`).

### 2. Replace test keys with live keys

In your production `.env`:
```
RAZORPAY_KEY_ID=rzp_live_xxxxxxxxxxxxxx
RAZORPAY_KEY_SECRET=your_live_secret
```

### 3. Deploy the backend

**Option A — Railway** (recommended, free tier):
1. Push code to GitHub
2. Sign up at [railway.app](https://railway.app)
3. New Project → Deploy from GitHub repo
4. Add env vars from your `.env`
5. Set start command: `node backend/server.js`

**Option B — Render**:
1. Sign up at [render.com](https://render.com)
2. New Web Service → Connect repo
3. Build command: `cd backend && npm install`
4. Start command: `cd backend && npm start`
5. Add env vars

**Option C — VPS (DigitalOcean, AWS EC2, Hetzner)**:
1. SSH in
2. Install Node 18+
3. `git clone` your repo
4. `cd backend && npm install`
5. Use `pm2` to keep it running: `npm install -g pm2 && pm2 start server.js`
6. Set up nginx as reverse proxy + Let's Encrypt SSL

### 4. Update frontend API URL

If your backend lives on a different domain from your frontend, edit the `API_BASE` constant in `public/checkout.html`:

```js
const API_BASE = 'https://api.yourdomain.com/api';
```

And whitelist your frontend domain in backend `.env`:
```
FRONTEND_ORIGIN=https://yourdomain.com
```

### 5. Swap JSON storage for a real database

For production, replace `orders.json` with PostgreSQL, MongoDB, or Supabase. The two functions to update in `server.js` are `readOrders()` and `writeOrders()` — everything else stays the same.

Quick swap recipes:

**Supabase** (easiest, free tier):
```js
import { createClient } from '@supabase/supabase-js';
const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_KEY);

async function saveOrder(order) {
  await supabase.from('orders').insert(order);
}
async function readOrders() {
  const { data } = await supabase.from('orders').select('*');
  return data || [];
}
```

**MongoDB Atlas** (free tier):
```js
import { MongoClient } from 'mongodb';
const client = new MongoClient(process.env.MONGO_URL);
const db = client.db('bookings');

async function saveOrder(order) {
  await db.collection('orders').insertOne(order);
}
```

---

## API endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET`  | `/api/health` | Check if Razorpay & email are configured |
| `POST` | `/api/orders/create` | Create pending order + Razorpay order |
| `POST` | `/api/orders/verify` | Verify payment signature, send emails |
| `GET`  | `/api/orders/:id` | Lookup an order by ID (protect this in prod) |
| `GET`  | `/api/orders` | List all orders (protect this in prod) |

---

## Common issues

**"Payment gateway not configured"**
→ You haven't filled in `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` in `.env`. Restart the server after editing.

**"Email not configured"**
→ Server still works for payments, but no emails are sent. Add SMTP credentials to `.env`.

**Gmail "Username and Password not accepted"**
→ Use an **App Password**, not your regular Gmail password. Regular passwords don't work over SMTP since 2022.

**CORS errors in production**
→ Set `FRONTEND_ORIGIN` in `.env` to your exact frontend URL (no trailing slash).

**Payment succeeds but no confirmation page**
→ Open browser DevTools → Console. The verify call may have failed. Check backend logs.

---

## Customizing

**Price per seat** — Change `PRICE_PER_SEAT` in `public/booking.html`.
**Max seats** — Change `MAX_SEATS` in `public/booking.html`.
**GST rate** — Change `GST_RATE` in both `public/booking.html` and any places it's hardcoded.
**City list** — Edit the `CITY_DATA` constant in `booking.html` (and also in your tour landing page).
**Email design** — Edit `customerEmailHtml()` and `teamEmailHtml()` in `backend/server.js`.

---

## License

Built for Rishabh A. Grover. Use freely for the Numerology Tour project.
