# 📝 Date Notes

> A minimalist, privacy-first, client-side encrypted daily note-taking & journaling web application.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-ready-brightgreen.svg)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success.svg)
![Cloud Sync](https://img.shields.io/badge/Cloud%20Sync-Supabase-3ecf8e.svg)

---

## ✨ Features

- 🔒 **Client-Side Encryption (Zero-Knowledge)**
  - AES-GCM 256-bit encryption with PBKDF2 key derivation (250,000 iterations, SHA-256).
  - All notes are encrypted on your device—passwords and plaintexts never leave your browser.
  - Automatic session timeout & lock after 5 minutes of inactivity.
- ☑️ **Smart Checklists & Interactive Tasks**
  - **Tick while typing**: Press Enter on any checklist item (- [ ]) to automatically continue with another checkbox! Press Enter on an empty checkbox to cancel.
  - **Quick conversion**: Type []  to automatically convert to - [ ].
  - **Interactive Checklist View**: Switch to the ☑️ Checklist tab to click and tick off tasks with live strike-through and completion animations.
  - **Task Progress Bar**: Live progress bar showing completed tasks (3 of 5 done - 60%).
  - **Board Task Badges**: Cards on the board show badges (e.g. ✓ 2/5 or ✓ Done) and checklist icons (☐, ☑).
  - **Filters**: Quickly filter notes with tasks or pending tasks.
  - **Toolbar actions**: One-click Checkbox, Tick Done, Bullet item, Numbered list, Timestamp (🕒), Note templates (Daily To-Do, Meeting, Shopping, Habits), Copy to clipboard, and Export to Markdown/Text.
- ☁️ **Free Cloud Sync via Supabase**
  - Zero-knowledge cloud storage backed by your own free Supabase project.
  - Auto-pushes encrypted notes on save, and auto-pulls on unlock and tab focus.
  - Sync across devices: Phone, tablet, or work laptop can restore and sync the encrypted vault with your Supabase URL, Anon Key, and Vault ID.
  - 100% Zero-knowledge: Supabase only receives AES-GCM encrypted ciphertext; plaintext notes cannot be read by anyone without your password.
- 📌 **Visual Sticky-Note Board**
  - Tactile corkboard feel with organic note tilts and 5 pastel color choices.
  - Pin important notes to keep them at the top.
- 📅 **Monthly Calendar View**
  - Switch between Board and Calendar views.
  - Interactive month picker with color-coded dot indicators for days containing notes.
- 🏷️ **Tagging & Instant Filter**
  - Add comma-separated tags to any note.
  - One-click filter chips to quickly view notes by tag.
- 🔍 **Real-Time Search**
  - Filter notes instantly across titles, body text, and tags.
- 💡 **Daily Motivation & Reminders**
  - Rotating motivational quotes with manual refresh.
  - Notification banner showing notes for today and upcoming events in the next 7 days.
- 🌓 **Dark / Light Theme**
  - Toggle between dark and light themes with automatic system preference detection.
- 🚀 **Zero Dependencies**
  - Fully self-contained in standard HTML/CSS/JavaScript. No build step or node modules required!

---

## ☁️ How to Setup Free Cloud Sync (Supabase)

1. **Create a Supabase Project & Table**:
   - Create a free project at [supabase.com](https://supabase.com).
   - Open **SQL Editor** in your Supabase dashboard and run:
     ```sql
     create table if not exists date_notes_vaults (
       id text primary key,
       vault jsonb not null,
       updated_at timestamptz default now()
     );
     ```
   - Go to **Project Settings → API** and copy your **Project URL** (`https://xxxx.supabase.co`) and **anon / public** key.

2. **Connect in Date Notes**:
   - Open Date Notes and click **☁️ Cloud Sync** in the top bar.
   - Paste your **Supabase Project URL**, **Supabase Anon Key**, and choose a **Vault ID** (e.g. `my-notes`).
   - Click **Push to Supabase**.

3. **Access on Another Device (Phone / Tablet)**:
   - Open the web app on your phone.
   - On the lock screen, click **📥 Restore vault from Supabase**.
   - Enter the same **Project URL**, **Anon Key**, and **Vault ID**, then click **Pull from Supabase**.
   - Enter your password to unlock! From then on, notes auto-push on save and auto-pull on unlock or when switching back to the tab.

---

## 🚀 Quick Start

### Run Locally
Simply open `index.html` (or `date-notes.html`) in any modern web browser:
```bash
# On Windows PowerShell
Start-Process index.html

# On macOS
open index.html

# On Linux
xdg-open index.html
```

### GitHub Pages Deployment
1. Go to your repository settings on GitHub: **Settings** > **Pages**.
2. Under **Build and deployment** > **Branch**, select `main` and root `/`.
3. Click **Save**. Your site will be live at `https://ragulk07.github.io/Date-Notes/`.

---

## 🔐 Security Overview

| Parameter | Specification |
|---|---|
| **Cipher** | AES-GCM (256-bit key length) |
| **Key Derivation** | PBKDF2 (`HMAC-SHA-256`) |
| **Iterations** | 250,000 rounds |
| **Salt & IV** | Cryptographically secure random values via Web Crypto API (`crypto.getRandomValues`) |
| **Cloud Storage** | Supabase `date_notes_vaults` table (stores AES-GCM ciphertext only) |
| **Local Storage** | Encrypted vault in browser `localStorage` |

> ⚠️ **Important**: Because encryption is zero-knowledge and runs entirely client-side, **forgotten passwords cannot be recovered**. 

---

## 📄 License
This project is open source and available under the [MIT License](LICENSE).
