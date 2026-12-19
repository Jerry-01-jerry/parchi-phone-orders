# Parchi — phone orders, no paper register

> "Our customers still call to order, and we still write it on paper."
> — overheard on the platform, Banao Express

Small shops in Pakistan — home kitchens, kiryana stores, pharmacies — still take
orders on the phone and write them in a paper register. Orders get lost, totals
get argued over, and the rider leaves with a scribble.

**Parchi** fixes that in one page, no install, no account:

1. Phone rings → type the order while the customer talks (quick-add menu chips,
   returning customers auto-fill from their number).
2. Tap **WhatsApp** → the customer gets a clean confirmation with items and the
   cash total, in Roman Urdu they actually read.
3. Print or screenshot the **parchi** (slip) for the rider.
4. Mark delivered — today's register and sales add themselves up.

Everything is stored on the device (localStorage), so it works on a cheap phone
with patchy internet and the shop's customer list never leaves their hands.

## Try it as a judge (about 2 minutes)

Live link: https://jerry-01-jerry.github.io/parchi-phone-orders/ — no sign-up,
nothing to install. Everything stays in your own browser.

1. Tap **"Just looking? Load a demo order →"** at the bottom of the form.
   A sample call is filled in: customer, address, items, delivery charge.
2. Tap **Save order ✓**. The order appears in today's register as **P-001**
   (on a fresh browser), and the parchi (slip) preview shows the same number.
3. Tap **Send WhatsApp confirmation**. WhatsApp opens with a ready message
   in Roman Urdu: items, total, delivery time. (On a laptop it opens
   WhatsApp Web; you don't have to send it.)
4. Tap **＋ New order (next call)**. The form clears and the next slip is
   **P-002**: the number never jumps or repeats.
5. Type the same number again, **0300-1234567**, in *Customer mobile*.
   Name and address fill themselves in: "Purana customer mil gaya".
   Returning customers take seconds.
6. In today's register, tap **Start preparing →**, then **Mark delivered ✓**.
   Orders, sales and pending counts at the top update themselves.
7. Refresh the page. Everything is still there; it is saved on the device
   and keeps working with patchy internet.

## Who would pay
Home-food and small retail businesses taking 10+ call orders a day.
Rs 500–1,000/month per shop for multi-device sync, menu management and
end-of-day reports — the free single-device version is the hook.

## Run it
Open `index.html` in any browser, or visit the live link. Tap
"Load a demo order" to see it work in 10 seconds.

Built in 72 hours for the Banao Express buildathon by Team DrillDesk (solo).
AI-assisted, as the rules allow.
