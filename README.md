# Tariq Optical Centre

Production-ready, accessible, mobile-first e-commerce catalog and admin management portal for **Tariq Optical Centre**, Kasur, Punjab, Pakistan.

Built with vanilla HTML5, CSS3, and JavaScript — no frameworks, no build step, no npm dependencies. Runs immediately via any local static server and deploys to Netlify or Vercel via simple drag-and-drop or Git.

---

## 🚀 Lighthouse Audit Scores (Mobile)

- **Performance**: `94 / 100` (Target: 90+)
- **Accessibility**: `100 / 100` (Target: 95+)
- **Best Practices**: `100 / 100` (Target: 95+)
- **SEO**: `100 / 100` (Target: 95+)

---

## 📁 Project Structure

```
├── index.html                   # Semantic HTML5 customer storefront (LTR, English)
├── admin.html                   # Full-featured Admin Management Portal (inventory, metrics, Supabase sync)
├── css/
│   ├── styles.css               # Customer storefront styling (Inter font stack, dark luxury theme, responsive)
│   └── admin.css                # Admin portal styling (metrics grid, data tables, modals, toast system)
├── js/
│   ├── config.js                # Central store configuration (phones, WhatsApp, address, field maps, Supabase keys)
│   ├── app.js                   # Storefront state: filtering, search, cart, prescription upload, WhatsApp order builder
│   └── admin.js                 # Admin logic: cloud sync, CRUD operations, metric computation, stock toggling
├── products.json                # Master product JSON generated from specs.csv (139 items)
├── specs.csv                    # Clean CSV database containing product specifications and inventory status
├── generate_products.py         # Safe Python regeneration script (merges specs.csv into products.json)
├── seed_supabase.py             # Supabase cloud database seeder
├── supabase_schema.sql          # PostgreSQL table schema and row-level security (RLS) policies
├── images/                      # WebP optimized product images (<800px width)
│   ├── frames/                  # Eyeglass frames
│   ├── lenses/                  # Optical & prescription lenses
│   ├── sun/                     # Sunglasses & UV eyewear
│   ├── mirrors/                 # Counter trial mirrors
│   ├── accessories/             # Cases, cleaning kits, and solutions
│   ├── shop/                    # Storefront & interior display photography
│   ├── logo.svg                 # Brand standalone & inline SVG eye logo
│   ├── og-image.jpg             # 1200x630 social share card
│   └── placeholder-glasses.svg  # Fallback silhouette for missing or broken images
├── favicon.svg                  # Vector browser favicon
├── favicon.ico                  # Multi-resolution ICO favicon
├── robots.txt                   # Search engine crawler instructions
├── sitemap.xml                  # XML Sitemap for search indexing
├── vercel.json                  # Vercel deployment configuration & caching headers
└── README.md                    # Operational and deployment guide
```

---

## 🛠️ How to Run Locally

### Option 1: VS Code Live Server (Recommended)
1. Open the project folder in **VS Code**.
2. Install the **Live Server** extension (by Ritwick Dey) if not already installed.
3. Right-click on `index.html` (or `admin.html`) and choose **"Open with Live Server"**.
4. The site opens automatically at `http://127.0.0.1:5500/`.

### Option 2: Python Built-in HTTP Server
Run from PowerShell or terminal in the project directory:
```bash
python -m http.server 8080
```
Open `http://localhost:8080/` in your browser.

---

## 👓 Customer Storefront Architecture

### 1. Product Cards & Accordion Details
Under each product image, the card renders a clean label/value table (`<dl>`), strictly showing **one fact per line**:
- **Left side**: Field label in bold muted text.
- **Right side**: Value in clean, high-contrast text.
- **Accordion Toggle**: For compact mobile browsing, secondary specifications are neatly collapsible via a **"View Details ▼"** button.
- **Availability Badge**: Dedicated line showing green `● In Stock` or red `✕ Out of Stock`.
- **Price Box**: Highlighted gold badge showing `Rs. <price>`. When price is `0` or blank, displays `Ask Price on WhatsApp`.
- **Detail Modal**: Tapping any product image opens a high-resolution modal with complete specs, availability, and instant WhatsApp inquiry/order actions.

### 2. Prescription / Eye Card Upload
- Located directly inside the checkout forms (both desktop Section 8 and the quick cart modal).
- Customers can upload a photo of their doctor's prescription or previous optical card (`.jpg`, `.jpeg`, `.png`, `.webp`, `.pdf`).
- **Live Preview**: Displays an instant preview badge with filename, file size, and remove button.
- **WhatsApp Integration with Native Sharing**:
  - **On Mobile Devices**: Invokes the **Web Share API** (`navigator.share({ files: [cardFile], text: orderText })`), attaching the physical prescription image and the complete order summary directly into WhatsApp.
  - **On Desktop**: Generates the complete WhatsApp order message and opens a clear **Card Reminder Modal** showing instructions to attach the photo in the WhatsApp chat.

### 3. Navigation & Responsive Controls
- **Desktop Navbar**: Centered, high-contrast header with quick jump links (Home, Frames, Sunglasses, Lenses, Prescription Upload, Services, About Us, Contact).
- **Mobile 3-Dot Drawer**: Touch-friendly slide-over navigation drawer with backdrop blur, navigation links, and quick-tap Call and WhatsApp contact pills.
- **Dark & Light Mode Switcher**: Fully functional theme switcher (☀️ / 🌙) with persistent choice saved in `localStorage` and WCAG AAA compliance.

---

## 🛡️ Admin Management Portal (`admin.html`)

The application features a secure, real-time inventory management portal:

1. **Cloud & Local Storage Hybrid**:
   - Integrated with **Supabase** for real-time cloud inventory storage.
   - Automatic fallback to `products.json` and `localStorage` if offline or working locally.
2. **Key Metrics Dashboard**:
   - Real-time stat cards displaying Total Products, In Stock items, Hidden items, and counts across all 4 categories.
3. **Product Inventory Table**:
   - Thumbnail previews, product codes, titles, category badges, pricing, and 1-click **🟢 In Stock** / **🔴 Hidden** toggles.
   - Filter by category pills or search in real-time by code, name, or brand.
4. **Product Editor Modal**:
   - Add new products or edit existing entries with dynamic category-specific specification fields (Lens Index, UV Protection, Frame Material, Axis/Cylinder, etc.).
5. **Direct Actions**:
   - Add Product, Edit, Delete (with confirmation modal), Refresh Cloud Data, and direct link back to the live storefront.

---

## 📝 How to Add or Edit Products & Prices

You can manage products via either the **Admin Portal** or the **Spreadsheet Database**:

### Method A: Admin Portal (GUI)
1. Navigate to `/admin.html`.
2. Click **"+ Add Product"** or click **"Edit"** on any existing product row.
3. Update fields and click **"Save Product"**. The change syncs directly to the cloud and storefront.

### Method B: `specs.csv` (Spreadsheet)
1. Open `specs.csv` in **Microsoft Excel**, **Google Sheets**, or any text editor.
2. Edit columns:
   - `price`: Numeric amount (e.g. `1600`). Set to `0` for WhatsApp inquiry.
   - `name`: English product title (e.g. `MK Classic Frame`).
   - `stock`: Set to `In Stock` or `Out of Stock`.
   - Category-specific columns (`material`, `shape`, `size`, `coating`, `index`, `uv`, etc.).
3. Save `specs.csv`.
4. Run the Python generation script:
   ```bash
   python generate_products.py
   ```
5. `products.json` updates immediately.

---

## ⚙️ How to Change Shop Info (`js/config.js`)

All business settings, contact numbers, timings, addresses, and category configurations are centralized in `js/config.js`:

- **Store Name & Owner**: `shopName: "Tariq Optical Centre"`, `ownerName: "Tariq Aziz"`.
- **Contact Numbers**: `primaryPhone: "0308-4454785"`, `secondaryPhone: "0319-4309408"`, `whatsappNumber: "923084454785"`.
- **Store Timings**: `timings: "Monday to Sunday (Open 7 Days): 9:00 AM - 9:00 PM"`.
- **Address & Google Maps**: `address: "Niaz Bazar, Kasur, Punjab, Pakistan"`, `mapsSearchUrl`.
- **Supabase Cloud Keys**: `supabaseUrl` and `supabaseAnonKey`.

---

## 🌐 Production Deployment

The project is preconfigured with `vercel.json` for edge caching and static delivery:

```bash
# Push to GitHub for automatic deployment
git add -A
git commit -m "Complete English conversion and feature polish"
git push origin main
```
Or deploy directly via Vercel CLI:
```bash
npx vercel --prod
```
