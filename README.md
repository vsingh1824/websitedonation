# ZeroHunger 

## 📌 Overview
ZeroHunger is a **static web application** inspired by FreeRice. Users answer multiple-choice questions, and for each correct answer a "simulated" donation of $0.10 is added to a counter for hunger relief.  

While the donation tally is simulated, the app integrates a real PayPal Donate button wired to a business account, allowing users to make actual contributions.

---

## 🎯 Features
- **Dynamic quiz loading** from `activity.json` using jQuery (`$.getJSON()`).
- **Score tracking**: total questions answered and correct answers shown at the end.
- **Frontend only**: no backend or database; everything runs in-browser.
- **PayPal Donate integration** with a business account.
- **Lightweight stack**: HTML, CSS, jQuery, JSON.

---

## 🗂️ Project Structure
```
websitedonation/
├── index.html        # Homepage with quiz + PayPal button
├── about.html        # About page with PayPal button
├── controller.js     # Quiz logic (load JSON, track score, render UI)
├── activity.json     # Quiz data source (4 demo questions)
├── css/              # Bootstrap + styles
├── images/           # Assets
├── jquery.js         # jQuery library
└── main.css          # Custom CSS
```

---

## ⚙️ How to Run

Because Chrome blocks `file://` JSON requests, you must run the site from a local server.

### 🖥️ On macOS / Linux
1. Open **Terminal** and navigate to the project folder:
   ```bash
   cd path/to/websitedonation
   ```
2. Run:
   ```bash
   python3 -m http.server 8080
   ```
3. Open a browser and go to:  
   `http://localhost:8080/index.html`

> ⚠️ Note: When offline, it will not work in Chrome due to security restrictions. Use Firefox or Safari instead.

### 🪟 On Windows
1. Open **Command Prompt** or **PowerShell** and navigate to the project folder:
   ```powershell
   cd path\to\websitedonation
   ```
2. Run:
   ```powershell
   python -m http.server 8080
   ```
   (use `py -m http.server 8080` if `python` isn’t recognized)
3. Open a browser and go to:  
   `http://localhost:8080/index.html`

---

## 📈 Future Improvements
If developed further, this project could include:
- **Backend + Database** to store quiz questions and track results.
- **Server-side validation** so scoring cannot be faked.
- **PayPal API + Webhooks** to tie real donations to quiz results.
- **Admin dashboard** for managing questions through a UI.
- **Leaderboard/analytics** to increase engagement.
- **React/Vue migration** for better state management and modularity.

## 📸 Demo Flow
1. Launch the site → Quiz intro and Donate button are visible.  
2. Answer questions → Score increments client-side.  
3. Finish → Results screen displays totals.  
4. Optional → Click Donate → Redirects to PayPal donation flow.  
