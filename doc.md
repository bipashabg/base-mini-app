## **Project Overview: NFC + Contacts Payments Mini-App**

### **Summary**

A Farcaster Mini-App (Base network compatible) enabling:

1. **Google Sign-In** for first-time onboarding.
2. **Payments to contacts** fetched from Google Contacts (stored with onchain address mapping in a remote DB).
3. **Tap-to-Pay via NFC** — tapping an NFC card launches the Mini-App directly on a pre-filled payment page.

The Mini-App is a web app packaged for Farcaster, following a clean modular structure.

---

### **Core Features & Flow**

#### **1. First-Time Login**

* **Step 1:** User lands on login page.
* **Step 2:** Login via Google OAuth.
* **Step 3:** On successful login:

  * Fetch user’s Google Contacts.
  * Store contacts → address mappings in remote DB (Firebase or Supabase).
  * Create user session (in-memory Redis optional).

---

#### **2. Home Page**

* Shows main dashboard.
* Side navigation has “Search Contacts” button.

---

#### **3. Contacts Page**

* Displays user’s contacts by name (from DB).
* User clicks a contact → opens **Payment Page**.

---

#### **4. Payment Page (Manual Contact Selection)**

* Fields:

  * **Recipient Address** (autofilled from contact mapping).
  * **Amount** (user-entered).
  * **Token Selector** (dropdown).
* **Confirm Button** triggers onchain transaction on Base.

---

#### **5. NFC Tap-to-Pay Flow**

* Merchant’s NFC card contains Universal Link, e.g.:

  ```
  https://farcaster.xyz/nfc-app/transfer?amount=5&token=USDC&user=0xABC123
  ```
* On tap:

  * Farcaster app opens Mini-App directly to **Payment Page**.
  * Fields (address, amount, token) pre-filled from URL params.
  * User clicks **Confirm** → transaction is broadcast.

---

### **Tech Architecture**

**Platform:** Farcaster Mini-App (web app)
**Blockchain:** Base Network (supports smart accounts + Face ID auth for transactions)
**Auth:** Google OAuth for login & contact sync
**Backend:**

* **Contacts storage:** Firebase / Supabase
* **Session storage (optional):** Redis (in-memory)

---

### **File Structure**

```
app/
  components/    // UI components for login, contacts list, payment form, NFC handler
  page.tsx       // Entry point
  layout.tsx     // Global layout wrapper (header, nav, etc.)
  theme.css      // App-wide styles and color themes
```

---

### **Key Data Flows**

1. **Login & Contact Sync:** Google OAuth → Fetch contacts → Store in remote DB with address mapping.
2. **Manual Payment:** Contact click → Autofill Payment Page → User enters amount/token → Confirm → Onchain send.
3. **NFC Payment:** NFC URL → Direct Payment Page with prefilled fields → Confirm → Onchain send.

---
