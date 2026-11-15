# The First Client System

Landing page for **The First Client System**, a Notion system by Red Dot (Jasim) that helps new agency owners get their first client in 30 days. One-time ₹499.

Live: https://clientness.vercel.app (deployed on Vercel from `main`)

## Structure

Single self-contained static page:

```
index.html     The full landing page (inline CSS + JS, Google Fonts only)
robots.txt
sitemap.xml
```

## Still to do before launch

- Wire the checkout button to a real payment provider (Razorpay, Cashfree or Topmate) in place of the demo alert.
- Add real Terms, Refund Policy and Privacy pages and link them in the footer (currently `#`).
- Fill the founder photo and the `[X]` stat numbers in the founder section.
- Connect the free-guide form to a real WhatsApp/email delivery.
- Point a proper custom domain at the Vercel project (the `clientness.vercel.app` URL is inherited from the previous project).
