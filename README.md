<div align="center">

<a href="#-install-and-run"><img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"></a>
<a href="#-install-and-run"><img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS"></a>
<a href="#-install-and-run"><img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"></a>

<br><br>

<img width="3464" height="1319" alt="1000330342" src="https://github.com/user-attachments/assets/5917cb88-7ac6-41bd-8c4a-c0a3ce08c4aa" />


# Yasho Invoice

**Beautiful, free, open-source invoicing that lives on your own computer.**
Any language · Any currency · Any country · No subscription · No cloud

<img src="https://img.shields.io/badge/version-2.0.0-0B57D0?style=flat-square" alt="Version 2.0.0">
<img src="https://img.shields.io/badge/python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.9+">
<img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="MIT">
<img src="https://img.shields.io/badge/open%20source-100%25-brightgreen?style=flat-square" alt="Open source">
<img src="https://img.shields.io/badge/works-offline-8A2BE2?style=flat-square" alt="Offline">

<a href="https://www.instagram.com/yashwanthan.mj?knvt=MWNwczQ1aTVobGVveg=="><img src="https://img.shields.io/badge/Instagram-Follow-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Follow on Instagram"></a>
<a href="https://youtube.com/@fixmejo?si=UAZIv7ANeBsgr5WB"><img src="https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="Subscribe on YouTube"></a>

**Powered by: Softwo A Fixmejo Company**

</div>

<p align="center">
<img width="1600" height="760" alt="1000331050" src="https://github.com/user-attachments/assets/892d518e-0472-4e68-b133-7c19e6a29bb9" />
<img width="1600" height="754" alt="1000331049" src="https://github.com/user-attachments/assets/13543259-c647-4e5a-bff3-74266a3843c4" />
<img width="1600" height="760" alt="1000331048" src="https://github.com/user-attachments/assets/4a75d31a-d91c-431e-a672-9d6432f24c31" />
<img width="1600" height="769" alt="1000331047" src="https://github.com/user-attachments/assets/64fdc746-6bbe-4070-b01c-958df7886c28" />
<img width="1600" height="764" alt="1000331046" src="https://github.com/user-attachments/assets/c4fac918-01a8-4164-806f-05d30d9c4cc7" />

</p>

---

## ✨ Why Yasho Invoice?

| 🔒 Private | 🌍 Worldwide | 💸 Get paid faster | ⚡ Fast |
|---|---|---|---|
| Runs only on your computer. Your data never leaves it. API keys are stored encrypted. | About 110 app languages (with right-to-left layouts), 150+ currencies, GST and VAT / Sales tax. | WhatsApp and e-mail reminders, plus Stripe, PayPal and Razorpay payment links. | One-click PDF, instant start, works offline. |

## 📑 Contents

[Features](#-features) · [System requirements](#-system-requirements) · [Install and run](#-install-and-run) · [First-time setup](#-first-time-setup) · [How to use](#-how-to-use) · [Language and currency](#-language-and-currency) · [Integrations](#-integrations) · [Data and backups](#-your-data-and-backups) · [Troubleshooting](#-troubleshooting) · [Development](#-development) · [Support](#-support) · [Licence](#-licence)

---

## 🚀 Features

**Core**
- Company profile with logo, signature, address, tax IDs, bank / UPI details and invoice colour
- Clients, items & services catalogue, invoice builder with live totals (quantity, rate, unit, per-line tax, percent or flat discount, shipping, round-off)
- One click to a professional **PDF**, invoice tracker (Draft / Unpaid / Partly paid / Overdue / Paid / Cancelled), partial payments, duplicate invoice

**🌍 Worldwide**
- **App language** setting: about 110 languages, right-to-left layout for Arabic, Hebrew, Persian, Urdu and more
- **150+ ISO currencies** with correct decimals, symbols, amount in words, lakh / crore grouping for INR / PKR / BDT / NPR
- **GST** (CGST + SGST / IGST) for India and **VAT / Sales tax** with your own tax name for everywhere else
- Your choice of date format

**💸 Get paid faster**
- **Payment links** with Stripe, PayPal and Razorpay, added to messages and shown as a QR code on the PDF. Paid links are recorded automatically
- Send by **WhatsApp** (Meta Cloud API, or the no-setup "Open in WhatsApp" button) or **Gmail / e-mail** with the PDF attached
- **Automatic reminders** before the due date, on the due date and when overdue, until the invoice is paid

**📈 Business tools**
- **Quotations** with one-click *Convert to invoice*
- **Recurring invoices** (weekly, monthly, quarterly, yearly) with optional auto-send
- **Expenses and profit** tracking
- **Aging report**, client **statement of account**, reports by month, client and tax
- Global **search**, daily **automatic backup**, Excel workbook export
- Import clients and items from **Excel / CSV / Google Sheets**; turn **Google Forms / Zoho Forms** responses into draft invoices

**🛡️ Safe by design**: listens on `127.0.0.1` only, CSRF protection, encrypted secrets, no tracking, no CDN.

| Invoices | New invoice | Sample PDF |
|---|---|---|
| ![Invoices](docs/invoices.png) | ![New invoice](docs/new-invoice.png) | ![PDF](docs/sample-invoice-1.png) |

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **Operating system** | Windows 10, macOS 11, or a current Linux (Ubuntu 20.04 or newer, Debian, Fedora...) | Windows 11, latest macOS, Ubuntu 22.04 or newer |
| **Python** | 3.9 | 3.11 or newer (not needed if you use the Windows `.exe`) |
| **Memory** | 2 GB RAM | 4 GB RAM or more |
| **Disk space** | About 300 MB free (app, libraries, your data) | 1 GB or more |
| **Browser** | Any current Chrome, Edge, Firefox, Safari or Brave | Chrome or Edge |
| **Internet** | Only for the first install and for integrations (WhatsApp, Gmail, payments, translation, Google) | - |

Python libraries (installed automatically): Flask, ReportLab, Pillow, Requests, Cryptography, openpyxl, waitress.

---

## 📦 Install and run

### The easy way: double-click

| System | Start the app |
|---|---|
| <img src="https://img.shields.io/badge/-Windows-0078D6?logo=windows&logoColor=white" alt="Windows"> | Install Python 3.9+ from https://www.python.org/downloads/ (tick **Add Python to PATH**), then double-click **`run.bat`** |
| <img src="https://img.shields.io/badge/-macOS-000000?logo=apple&logoColor=white" alt="macOS"> | Install Python 3 (https://www.python.org/downloads/ or `brew install python`), then double-click **`Yasho Invoice.command`** (first time: right-click, Open) |
| <img src="https://img.shields.io/badge/-Linux-FCC624?logo=linux&logoColor=black" alt="Linux"> | Install Python 3 and venv, then run **`./run.sh`** (or double-click `yasho-invoice.desktop`) |

The first start installs the libraries (about a minute, internet needed once). After that the app starts in seconds and opens in your browser. Keep the terminal window open while you work and press `Ctrl+C` to stop.

### Command line

**Windows (PowerShell)**
```powershell
git clone https://github.com/fixmejo/yasho-invoice.git
cd yasho-invoice
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python run.py
```

**macOS**
```bash
git clone https://github.com/fixmejo/yasho-invoice.git
cd yasho-invoice
chmod +x run.sh "Yasho Invoice.command"
./run.sh
```

**Linux (Debian / Ubuntu)**
```bash
sudo apt update && sudo apt install -y python3 python3-venv python3-pip git
git clone https://github.com/fixmejo/yasho-invoice.git
cd yasho-invoice
chmod +x run.sh
./run.sh
```

> Replace the GitHub address with your own repository address if it is different.

### Run it as a desktop window (optional)
```bash
pip install -r requirements-desktop.txt
python run.py
```
The app then opens in its own window instead of a browser tab. Add `--browser` to use the browser again, or `--no-open` to start silently.

### Windows `.exe` (no Python needed for your users)
Run **`build_exe.bat`** to create `dist\YashoInvoice.exe`, then double-click it. Pushing a tag such as `v2.0.0` to GitHub builds the `.exe` automatically (`.github/workflows/release-windows.yml`).

### Options (environment variables)
| Variable | Meaning | Default |
|---|---|---|
| `YASHO_PORT` | Port to listen on | 5000 (next free port if busy) |
| `YASHO_DATA_DIR` | Where your data is stored | `./data` |
| `YASHO_NO_BROWSER=1` | Do not open a browser or window | off |
| `YASHO_PDF_FONT` | Font file for other scripts in PDFs | DejaVu Sans |

---

## 🧭 First-time setup

1. **Company profile**: name, address, logo, tax ID, bank / UPI details, **currency**, default tax type, invoice prefix.
2. **Settings → Language & region**: choose the app language and date format.
3. Add **Clients** and **Items & services**, or import them from Excel / CSV in *Integrations*. *Settings → Your data → Load sample data* fills an empty workspace with examples.
4. Optional: connect **WhatsApp**, **Gmail** and a **payment provider** (see [Integrations](#-integrations)).

## 🛠️ How to use

- **Create an invoice**: *New invoice* → choose the client, add items → *Save & create invoice*. The PDF is ready instantly; download it or send it by WhatsApp or e-mail.
- **Get paid online**: open an invoice → *Online payment link* → Stripe, PayPal or Razorpay. Or pick a default provider in *Integrations* so every sent invoice gets a link.
- **Record a payment**: open the invoice → *Record a payment* (partial payments are fine) or *Mark as paid*.
- **Reminders**: *Settings → Automatic payment reminders*. The app checks every 10 minutes while it runs and catches up missed days on start. Edit the wording in *Message templates*.
- **Quotation**: *Quotations → New quotation*. When the client accepts, press *Convert to invoice*.
- **Recurring**: open an invoice → *Repeat this invoice automatically*. Manage schedules under *Recurring*.
- **Expenses**: add costs and see income, expenses and profit for any period.
- **Reports**: monthly, top clients, tax, *Unpaid by age*, and a printable *Statement of account* on each client page.

---

## 🌐 Language and currency

**App language** (*Settings → Language & region*). The main screens ship translated in Tamil, Hindi, Spanish, French, German and Arabic. For **any other language**, or to translate every remaining screen, press **Translate the app**. The interface text is translated once through a LibreTranslate-compatible service and saved in `data/locales/<code>.json`, so afterwards it is instant and works offline. Untranslated text stays in English.

Run your own free translation server (nothing leaves your machine):
```bash
docker run -p 5001:5000 libretranslate/libretranslate
```
Then set the *Translation service URL* to `http://localhost:5001`. A hosted service URL with an API key also works. You can edit `data/locales/<code>.json` by hand to polish the wording.

**PDF fonts**: invoices use DejaVu Sans (Latin, Greek, Cyrillic and many symbols). For Tamil, Hindi, Thai, Chinese, Japanese, Korean and similar scripts, point to a TrueType font that has them:
```powershell
set YASHO_PDF_FONT=C:\Windows\Fonts\Nirmala.ttf
```
```bash
export YASHO_PDF_FONT=/usr/share/fonts/truetype/noto/NotoSansTamil-Regular.ttf
```
An optional bold file can be set with `YASHO_PDF_FONT_BOLD`. Arabic and other joined scripts in the PDF need a shaping-aware setup and are not guaranteed.

**Currencies**: choose your company currency in *Company profile*. Totals are calculated to 2 decimals; currencies with 0 or 3 decimals are displayed in their own format.

---

## 🔌 Integrations

Open **Integrations** in the sidebar. Every key is stored encrypted on your computer.

| Integration | What it does | Setup |
|---|---|---|
| <img src="https://img.shields.io/badge/-WhatsApp-25D366?logo=whatsapp&logoColor=white" alt="WhatsApp"> | Send invoices and reminders with the PDF | developers.facebook.com → your app → WhatsApp → API Setup. Copy the *Phone number ID* and token into *Settings → WhatsApp*. Free-form messages only work within 24 hours of the customer's last message; for reminders create an approved template with 4 variables (name, invoice no., amount due, due date). No API? Use **Open in WhatsApp**. |
| <img src="https://img.shields.io/badge/-Gmail-EA4335?logo=gmail&logoColor=white" alt="Gmail"> | Send invoices by e-mail with the PDF | Google Account → Security → turn on 2-Step Verification → **App passwords** → create one and paste it in *Settings → E-mail*. Any SMTP server works. |
| <img src="https://img.shields.io/badge/-Stripe-635BFF?logo=stripe&logoColor=white" alt="Stripe"> | Payment links (Checkout) | Dashboard → Developers → API keys → *Secret key*. |
| <img src="https://img.shields.io/badge/-PayPal-003087?logo=paypal&logoColor=white" alt="PayPal"> | Payment links (Orders API) | developer.paypal.com → Apps & Credentials → Client ID and Secret. Tick *live mode* only for real money. |
| <img src="https://img.shields.io/badge/-Razorpay-0C2451?logo=razorpay&logoColor=white" alt="Razorpay"> | Payment links | Dashboard → API Keys → Key ID and Key Secret. |
| <img src="https://img.shields.io/badge/-Excel-217346?logo=microsoftexcel&logoColor=white" alt="Excel"> | Export one workbook, import clients and items | *Integrations → Microsoft Excel & CSV*. The first row must be column names (Name, Email, Phone, Address, Rate...). |
| <img src="https://img.shields.io/badge/-Google%20Sheets-34A853?logo=googlesheets&logoColor=white" alt="Google Sheets"> | Push invoices to a sheet, import from a sheet link | Push: deploy `docs/google-sheets-script.gs` as an Apps Script web app and paste its URL. Import: share the sheet as "Anyone with the link: Viewer" and paste the link. |
| <img src="https://img.shields.io/badge/-Google%20Forms-7248B9?logo=googleforms&logoColor=white" alt="Google Forms"> | Responses become clients and draft invoices | Form → Responses → *Link to Sheets*, share that sheet as viewer, paste its link, press *Import new responses*. Questions such as Name, Email, Phone, Product, Quantity and Price are recognised. |
| **Zoho Forms** | Same as above | Export the responses as Excel / CSV and upload them, or use the optional webhook (needs a tunnel such as ngrok, because the app is local-only). |

Online payments are checked every 10 minutes while the app runs, or press *Check payments*. A paid link records the payment, marks the invoice paid and stops reminders.

---

## 💾 Your data and backups

Everything lives in the `data/` folder: `yasho_invoice.db` (SQLite), `uploads/` (logo, signature), `invoices/` (PDFs), `locales/` and `backups/`.

- A copy of the database is saved automatically every day (the last 14 are kept; switch it off in *Integrations*).
- *Settings → Download backup* gives a full `.zip`.
- To restore: close the app and copy the files back.

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| "Python is required" | Install Python 3.9+ and tick **Add Python to PATH**. |
| Port already in use | The app picks the next free port automatically. |
| Squares instead of letters in a PDF | Set `YASHO_PDF_FONT` to a font that has your script. |
| WhatsApp / e-mail test fails | Read the message under the button. Temporary WhatsApp tokens expire in 24 hours; Gmail needs an App Password, not your normal password. |
| Google Sheet will not import | Share it as *Anyone with the link: Viewer*. |
| Reminders or recurring invoices did not run | They only run while the app is open and catch up at the next start. |

## 🧪 Development

```bash
pip install -r requirements.txt
python tests/smoke_test.py      # core end-to-end tests
python tests/test_v2.py         # v2 features (external services are mocked)
```
Stack: Flask, SQLite, ReportLab, Pillow, Requests, Cryptography, openpyxl (waitress optional). The UI works offline. Payment-provider and Google calls are covered by mocked tests, so please try your sandbox / test keys before going live.

## 🤝 Support

Contact our support team: **fixmejo@gmail.com** or WhatsApp **9025012360**.

<a href="https://www.instagram.com/yashwanthan.mj?knvt=MWNwczQ1aTVobGVveg=="><img src="https://img.shields.io/badge/Instagram-@yashwanthan.mj-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram"></a>
<a href="https://youtube.com/@fixmejo?si=UAZIv7ANeBsgr5WB"><img src="https://img.shields.io/badge/YouTube-@fixmejo-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"></a>

## 📜 Licence

MIT, see [LICENSE](LICENSE). Bundled font: DejaVu Sans (free licence).

---

<div align="center">

⭐ **If Yasho Invoice helps you, please star the repository!**

**Powered by: Softwo A Fixmejo Company**

<a href="https://www.instagram.com/yashwanthan.mj?knvt=MWNwczQ1aTVobGVveg=="><img src="https://img.shields.io/badge/-Instagram-E4405F?logo=instagram&logoColor=white" height="20" alt="Instagram"></a>
<a href="https://youtube.com/@fixmejo?si=UAZIv7ANeBsgr5WB"><img src="https://img.shields.io/badge/-YouTube-FF0000?logo=youtube&logoColor=white" height="20" alt="YouTube"></a>

<img width="2225" height="1080" alt="1000331884" src="https://github.com/user-attachments/assets/4ca70086-e9e8-43bb-af39-47fbf0e4d343" />

</div>
