<p align="center"><img src="assets/logo.png" width="140"></p>
<h1 align="center">Awaaz Lab</h1>
<p align="center"><b>बोलिए और समाधान पाइए</b><br>
Voice-first Assistant For Shops.</p>

[▶ Watch the 3-minute demo](https://youtu.be/wLAuLE6V5Zc?si=-q8rdkv9D63DvWII)

## Features
- 🎙 Voice or typed commands in Hindi, English and Bangla
- 📦 Stock: sales, new stock, new products, low-stock alerts
- 📒 Udhaar ledger: credit, payments, balances, history
- 🧾 Daily hisaab built only from recorded entries
- 🚚 Supplier orders and message drafts (sending is simulated)
- ↩ Undo for every entry, plus checks against overselling and overpayment
- 📱 Responsive layout for phone, tablet and desktop

## Run locally (no internet, no backend)
    python3 -m http.server 8000
Open http://localhost:8000 in Chrome or Edge.

## Example commands
| Say | Result |
|---|---|
| 5 packet Maggi bech diye | Sale recorded, stock updated |
| Ramesh ne 300 rupaye de diye | Payment recorded |
| Naya product Oreo add karo 20 packet | New product, after confirmation |

## How it works
Browser speech recognition → rule-based parser → validation → local transactions → spoken reply.
Data is stored in the browser's localStorage. Stock and balances are calculated from transactions.

## Limitations
- Voice recognition uses the browser's engine. Fully offline voice needs an on-device language pack; otherwise Chrome sends audio to Google.
- The parser understands known phrases, not free-form sentences.
- Order and message sending is simulated.

## Roadmap
GST invoices · WhatsApp integration · CSV export · installable PWA
