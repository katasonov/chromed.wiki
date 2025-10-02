# File Handling

ChromEd supports both **local files** and **Google Drive files**.

---

## 💾 Local Files
- Uses the **File System Access API** for modern browsers
- Open, Save, Save As, and Reload supported
- Detects **external modifications**:
  - If a file changes outside ChromEd, you’ll see a **“File Changed” dialog**
  - Options: **Reload** or **Keep Current Version**
- If FSA is not supported, ChromEd will **download files** instead

---

## ☁️ Google Drive Files
- Authenticate with your Google account using **Chrome Identity API**
- Supported actions:
  - Open from Google Drive (Root, Shared, Starred, Recent)
  - Save and Save As into Google Drive
  - Create folders directly from dialog
- Overwrite confirmation if a file with the same name exists
- Paths are tracked, and files can provide a **sharing link**
