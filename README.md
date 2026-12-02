# 📚 Student Attendance & Notes System

A single-file, offline-first student management web app built as a 2nd-year
micro project for **Electronics & Computer Engineering**.

Mark attendance by date, track late arrivals, view per-student history,
save subject notes, export to CSV, and back up everything as JSON — all
without a server or database.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Made with](https://img.shields.io/badge/made%20with-HTML%20%7C%20CSS%20%7C%20JS-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![No backend](https://img.shields.io/badge/backend-none-lightgrey)

---

## ✨ Features

### Attendance
- **Date-based marking** — every date has its own attendance record
- **Present / Late / Absent** statuses (Late counts as attended)
- **Live stats** — total, present, late, absent, overall %
- **Bulk actions** — mark all Present / Late / Absent or reset the day
- **Filters & sorting** — by name, roll, branch, status; sortable columns
- **Per-student profile** — attendance % and full history of marked dates

### Notes
- Subject-wise notes with **colour tags** (blue / green / amber / pink / violet)
- **Pin** important notes to the top
- **Search** across title and body
- **Edit** any note in place

### Data
- **Auto-save** in the browser's LocalStorage (no login, no server)
- **Export CSV** — either current date only or **all recorded dates**
- **JSON backup & restore** — move data between devices
- **Import students** — paste one line per student
- **Undo / redo** for every change (up to 80 steps)

### UI / UX
- 🌙 **Dark mode** with one click
- 📱 **Mobile-friendly** — table becomes cards under 700 px
- 🖨️ **Print-ready** report layout
- 🎉 **Confetti** when everyone is present
- ⌨️ **Keyboard shortcuts** for power users

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Vanilla CSS (custom properties, grid, flexbox, media queries) |
| Logic | Vanilla JavaScript (ES6+) |
| Storage | Browser `localStorage` |
| Dependencies | **None** — single self-contained file |

No frameworks, no build step, no npm. Open the file and it runs.

---

## 🚀 Getting Started

### Option 1 — Open locally
1. Download or clone this repository.
2. Double-click `index.html`.
3. Done. Your data lives in the browser for that file/origin.

> **Tip:** For reliable persistence, serve it over `http://` rather than
> `file://`. On desktop, `python -m http.server` in the folder works fine.

### Option 2 — GitHub Pages (recommended)
1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Source: **Deploy from branch** → `main` → `/ (root)`.
4. Open `https://<your-username>.github.io/student-attendance-notes-system/`.

### Option 3 — Any static host
Netlify, Vercel, Cloudflare Pages, Surge — drop the folder in and you're live.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `/` | Focus search |
| `N` | New student (focus name field) |
| `T` | Toggle dark / light theme |
| `E` | Export CSV |
| `D` | Jump to today's date |
| `?` | Show shortcuts dialog |
| `Ctrl + Z` / `⌘ + Z` | Undo |
| `Ctrl + Y` / `⌘ + Shift + Z` | Redo |

---

## 💾 How Data Is Stored

Everything is saved in **`localStorage`** under the key `sms_pro_v2`.

Each student carries a `history` object keyed by date (`YYYY-MM-DD`):

```json
{
  "id": "s1a2b3c",
  "name": "Priya Sharma",
  "roll": "01",
  "branch": "Electronics & Computer",
  "history": {
    "2026-12-01": "Present",
    "2026-12-02": "Late",
    "2026-12-03": "Absent"
  }
}
```

### ⚠️ Important
- Data is **per browser, per device**. It does not sync.
- Clearing site data / cache **deletes everything**.
- Private/Incognito windows do **not** persist data after closing.
- **Export a JSON backup regularly** (Import/Backup dialog → 💾 Download Backup).

---

## 📤 Exporting

Click **Export CSV** in the Attendance card. Two scopes:

| Scope | Output |
|---|---|
| **All dates** | One column per recorded date + Overall % |
| **Current date only** | Single-day sheet for that date |

CSV opens cleanly in Excel, Google Sheets, and LibreOffice.

---

## 📱 Mobile Support

Works in modern mobile browsers:
- ✅ Chrome (Android)
- ✅ Safari (iOS 15.4+)
- ✅ Firefox, Edge, Samsung Internet

Below 700 px the table becomes a stacked card layout with larger tap targets.
Add to Home Screen for a shortcut (this is not a full PWA — no service worker
is included, keeping the project a single self-contained file).

---

## 🗺 Roadmap

Ideas for future versions:
- [ ] Monthly attendance report
- [ ] Multi-day range export
- [ ] Subject-wise separate attendance
- [ ] Optional Firebase / Supabase sync
- [ ] PWA install support
- [ ] Photo / avatar upload per student

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!
Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

---

## 👥 Team

Built with ❤ by students of **Electronics & Computer Engineering**:

- **Naitik**
- **Sarthak**
- **Varun**
- **Amit**
- **Aditya**

---

## 📄 License

Released under the [MIT License](LICENSE).

You are free to use, modify and distribute this project with attribution.

---

## 🙏 Acknowledgements

- The open-source community for CSS inspiration
- Our faculty for guidance on the micro project
- Every student who tested it on their phone
