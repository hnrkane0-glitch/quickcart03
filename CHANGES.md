# QuickCart — what changed in this build

**Brand & look**: new open-C / open-Q logo (nav, footer, admin, backend, favicons, app icons, OG image); black/white loading screen; orange/navy brand layer removed; every public page, dashboard, POS and storefront uses the same white/black Geist style with checked text contrast.

**Backend console** (`/backend`): Inbox (account requests, package requests, contact messages, support tickets) · Owners & features (one switch per feature, saved instantly) · Subscriptions · Support (change the support phone/email/WhatsApp once — it updates the site and every dashboard).

**Features** (`assets/qc-industry.js`): Hotel, Hospital (+ pharmacy selling), Lounge & Bar, Services, Security & Fraud cases, Outlets & Sync — each self-contained with its own staff, roles, attendance and payroll, payments (cash/card/transfer/split) and printable receipts. Receipt store name is editable; "Powered by QuickCart" always prints.

**Other**: POS advanced filter fixed · export format picker (Excel, CSV, PDF, JSON, Sheets text) · invoice forms change per document type · feature switches also control Outlets & Sync · staff and owner permission storage separated (`qc_ent` vs `qc_modules`).

**Single backend**: the old "🛠 Backend" tab inside the dashboard (assets/admin-tools.js) was removed. The sidebar item now opens `/backend` (backend.html + api/console.js) — the only backend. `api/platform.js` + `assets/platform.js` stay: they are the runtime config every dashboard reads, not a second UI. Service-worker cache bumped to v14 so browsers drop the old copy.

**Paystack removed everywhere**: no Paystack keys, buttons, wording, scripts or server code remain. Customers pay by bank transfer, Moniepoint/Monnify, OPay, Flutterwave or POS terminals (Moniepoint/OPay). Removed: `api/paystack.js` (the plans list now comes from `/api/plans`), the Paystack provider in `api/gateway.js`, `api/terminal.js` and `api/webhook.js`, the Paystack public-key box and "Pay Now (card)" checkbox in the dashboard, the Paystack card checkout in the store (`assets/shop.js`), and all public-page text (landing, FAQ, features, how-it-works, privacy, terms). Bank-account details stay, still locked with the owner's password. A store that had saved Paystack as its gateway is shown as "not set up" until it picks another.

**Modules no longer mix between owners**: the browser keeps a copy of the signed-in account's modules (`qc_ent`). That copy is now stamped with whose it is (`qc_ent_for`) and ignored if it belongs to anyone else; every login/refresh overwrites it; if another tab signs in as a different account this tab reloads. Staff are stamped as `owner/username`.
