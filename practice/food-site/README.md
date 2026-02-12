Lawrence Eats — Food pre-order site

Quick setup & deployment (Netlify)

1. In Netlify, create a new site from your Git repo.
2. Set the *base directory* to `food-site` so Netlify serves that folder.
3. Set the *Functions directory* to `netlify/functions` (root relative).
4. Add the following environment variables in Netlify dashboard:
   - `STRIPE_SECRET_KEY` (your Stripe secret key)
   - `STRIPE_PUBLISHABLE_KEY` (your Stripe publishable key)
5. Build command: (none / leave blank) — site is static; Netlify will install functions dependencies.
6. Add Formspree ID `f/movgwkgr` is already configured in the form action in `index.html`.

Notes
- This project adds a simple Netlify function `create-checkout-session` to create Stripe Checkout sessions.
- For testing, use Stripe test keys. After deploy, test the "Pay with Card" flow and the "Pay on Delivery" Formspree submission.

If you want, I can deploy this to your Netlify account (I’d need authorization) and set the environment variables.
