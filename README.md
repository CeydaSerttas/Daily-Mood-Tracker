# ✨ Daily Mood Tracker (Single-File App)

A **production-ready**, privacy-friendly **daily mood journal** that runs entirely in your browser.
No backend, no build step — **one `index.html`** does it all.

* 🌓 **Light / Dark themes** (toggle in the header)
* 💾 **LocalStorage** – your data stays on your device
* 📈 **Last 7 days mini chart** + 🔥 **streak counter**
* 🏷️ Tags, notes, quick mood pills
* 📤 **Export** / 📥 **Import** JSON backup
* 📱 Responsive UI, works offline
* ✨ **NEW:** Form validation, accessibility, keyboard shortcuts
* 🛡️ **NEW:** Data loss prevention & error handling
* ⌨️ **NEW:** Full keyboard navigation support

## 📸 Screenshots

### Light
![Daily Mood Tracker — Light](Screenshot1.png)

### Dark
![Daily Mood Tracker — Dark](Screenshot2.png)

## 🚀 Quick Start

```text
Daily Mood Tracker/
├─ index.html
├─ Screenshot1.png
└─ Screenshot2.png
```

1. Open `index.html` in your browser.
2. Pick the date, choose a mood, add tags/notes → **Save Entry**.
3. Use **Dark / Light** to switch themes.
4. Back up your data with **Export JSON**; restore with **Import JSON**.

## ✨ Features

### Core Functionality
* **Moods:** Happy, Okay, Calm, Sad, Tired, Excited, Stressed
* **Tags & Notes:** Free‑form input, comma‑separated tags
* **Streak:** Consecutive‑days counter starting from today
* **7‑Day Chart:** Tiny bar chart (no libraries) based on mood score
* **Theme Memory:** Selected theme is persisted in LocalStorage

### Enhanced User Experience
* **Form Validation:** Real-time error display for required fields
* **Data Loss Prevention:** Warns before switching dates with unsaved changes
* **Confirmation Dialogs:** Safe delete operations with modal confirmations
* **Loading States:** Visual feedback during save operations
* **Auto-save:** Optional background saving after 10 seconds of inactivity

### Accessibility & Navigation
* **Full Keyboard Support:** Navigate with Tab, Arrow keys, Enter/Space
* **Screen Reader Friendly:** ARIA labels, roles, and semantic markup
* **Keyboard Shortcuts:**
  - `Ctrl/Cmd + S` - Save entry
  - `Ctrl/Cmd + E` - Export data
  - `1-7` - Quick mood selection
  - `Arrow keys` - Navigate between moods
* **Focus Management:** Clear visual focus indicators

### Error Handling & Reliability
* **Storage Quota Protection:** Handles localStorage limits gracefully
* **Import Validation:** Validates JSON format before importing
* **Network-Independent:** Works completely offline
* **Data Integrity:** Prevents corruption with error boundaries

## 🎯 Usage Tips

* **Quick Entry:** Use number keys 1-7 to quickly select moods
* **Bulk Operations:** Export regularly for backup, import to merge data
* **Date Constraints:** Cannot add entries for future dates
* **Tags:** Use consistent tagging for better trend analysis
* **Notes:** Detailed notes help with reflection and pattern recognition

## 🔐 Privacy & Storage

* Data is stored in your browser's **LocalStorage** (about 5–10 MB available).
* It's **device/browser‑scoped**: you won't see the same data on another device unless you export & import the JSON.
* Clearing browser data will remove entries (export before you wipe).
* **No tracking, no analytics** – completely private and offline-capable.

## 🧰 Tech Stack

* Vanilla **HTML / CSS / JavaScript**
* **Single file**, no external libraries or dependencies
* LocalStorage API for persistence
* Modern CSS features (CSS Grid, Custom Properties, backdrop-filter)
* Progressive Enhancement for accessibility

## 🛠️ Development

The app is designed to be maintenance-free and dependency-free. Key architectural decisions:

* **No build process** - edit and refresh
* **No external CDNs** - works completely offline
* **Graceful degradation** - core functionality works even if advanced features fail
* **Memory efficient** - limits history display and implements cleanup

## 🔄 Data Format

Export format is clean JSON for easy manipulation:

```json
{
  "2024-01-15": {
    "mood": "happy",
    "note": "Great day at work!",
    "tags": ["work", "productive", "meeting"]
  },
  "2024-01-14": {
    "mood": "calm",
    "note": "Relaxing weekend",
    "tags": ["weekend", "family"]
  }
}
```

## 📄 License

MIT — use, fork, and modify freely.
