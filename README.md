# KB MART — Complete E-Commerce Website

A modern, responsive, production-ready online shopping website built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, and **Supabase** (PostgreSQL Database, Authentication, Storage, and Row Level Security), featuring **Direct WhatsApp Ordering** and a **Separate Secure Admin Dashboard**.

---

## Features

### Customer Storefront
- **Home (`/`)** — Hero banner, how-to-order guide, category grid, featured & latest products from Supabase (no hardcoded products).
- **All Products (`/products`)** — Real-time search by name, category filter pills, and sorting (Newest, Price Low/High, Biggest Discount).
- **Product Details (`/products/[slug]`)** — Multi-image gallery, discount badge, MRP vs sale price in ₹ INR, stock availability, quantity selector, **Add to Cart**, and quick **Order on WhatsApp**.
- **Shopping Cart (`/cart`)** — Full cart management, Indian delivery details form (Name, Mobile, Address, City, State, 6-digit PIN), server-verified order saving, and automatic **Order on WhatsApp** click-to-chat message containing **all ordered items in one formatted message**.
- **My Orders (`/orders`)** — Customers can view recent orders placed on their device and track any order securely using **Order ID + Mobile Number**.
- **About Us (`/about`)** & **Contact Us (`/contact`)** — Clean info pages with direct WhatsApp contact form.

### Separate Secure Admin Dashboard (`/admin`)
- Protected by **Supabase Auth**, **Next.js Middleware**, server-side checks, and **Postgres Row Level Security (RLS)**.
- Not linked on the customer website and excluded from `robots.txt` and `sitemap.xml`.
- **Add / Edit / Delete products** anytime (multiple image upload to Supabase Storage, MRP, discount %, auto-calculated final price, stock, unit, SKU, featured & publish/unpublish toggles).
- **Manage Categories** (add, edit, delete, optional image, display order, visibility toggle).
- **Manage Orders** (view saved orders, search/filter by status, update order status from Pending → Confirmed → Packed → Shipped → Delivered / Cancelled, message customers on WhatsApp).

---

## Step 1: Set Up Supabase (Free Tier Works!)

1. Go to [https://supabase.com](https://supabase.com) and create a new project (choose a strong database password and select **South Asia (Mumbai)** region for fastest loading in India).
2. Wait 1–2 minutes for the project to finish setting up.
3. In the left sidebar, open **SQL Editor** → **New query**.
4. Copy the entire contents of [`supabase/schema.sql`](./supabase/schema.sql), paste it into the SQL Editor, and click **Run**.
   - This creates: `admin_users`, `categories`, `products`, `orders`, `order_items`, the atomic `create_customer_order` function, all RLS security policies, and the `product-images` Storage bucket.
5. **Create Your Admin Login Account:**
   - Go to **Authentication** → **Users** → **Add user** → **Create new user**.
   - Enter **your own email** and a **strong password**. (Keep *Auto Confirm User* enabled.)
   - Copy the newly created user's **UID**.
6. **Grant Admin Privileges ONLY to Your Account:**
   - Go back to **SQL Editor** → **New query** and run:
   ```sql
   insert into public.admin_users (user_id, email, full_name, role, is_active)
   values (
     'PASTE-YOUR-USER-UID-HERE',
     'your-admin-email@example.com',
     'KB MART Owner',
     'owner',
     true
   )
   on conflict (user_id) do update
   set is_active = true, role = 'owner';
   ```
7. **Copy Your API Keys:**
   - Go to **Settings** → **API** (or **API Keys**).
   - Copy:
     - **Project URL** (`NEXT_PUBLIC_SUPABASE_URL`)
     - **anon public** key (`NEXT_PUBLIC_SUPABASE_ANON_KEY`)
     - **service_role secret** key (`SUPABASE_SERVICE_ROLE_KEY`) — *never share this or expose it with `NEXT_PUBLIC_`!*

---

## Step 2: Run Locally on Your Computer

1. Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
   (On Windows PowerShell: `Copy-Item .env.example .env.local`)
2. Open `.env.local` and fill in your Supabase URL, Anon Key, and Service Role Key.
3. Verify `NEXT_PUBLIC_WHATSAPP_NUMBER` (digits only, with country code, no `+` or spaces):
   ```env
   NEXT_PUBLIC_WHATSAPP_NUMBER=9182388545206
   ```
   > **Note:** Please double-check your WhatsApp number! Indian mobile numbers normally have **10 digits** after `91`. If yours has an extra digit, update `NEXT_PUBLIC_WHATSAPP_NUMBER` here and in Vercel.
4. Install packages and start the app:
   ```bash
   npm install
   npm run dev
   ```
5. Open `http://localhost:3000` for the customer store and `http://localhost:3000/admin/login` for your Admin Dashboard.

---

## Step 3: Deploy on Vercel (Share With Family & Customers)

1. Push this project folder to a **GitHub** repository (make sure `.env.local` is NOT committed — it is already in `.gitignore`).
2. Go to [https://vercel.com](https://vercel.com) → **Add New** → **Project** → import your GitHub repository.
3. In **Environment Variables**, add all variables from `.env.example`:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `NEXT_PUBLIC_STORE_NAME` = `KB MART`
   - `NEXT_PUBLIC_WHATSAPP_NUMBER` = your digits-only WhatsApp number
   - `NEXT_PUBLIC_STORE_EMAIL` = your support email (optional)
   - `NEXT_PUBLIC_STORE_LOCATION` = your city/state, India
   - `NEXT_PUBLIC_STORE_HOURS` = e.g. `Mon - Sun, 9:00 AM - 9:00 PM IST`
   - `NEXT_PUBLIC_SITE_URL` = `https://your-project-name.vercel.app` (update after deploying if using a custom domain)
4. Click **Deploy**.
5. *(Optional)* To use a custom link (like `kbmart.in`), go to **Vercel Project → Settings → Domains** and follow the DNS instructions.
6. In **Supabase → Authentication → URL Configuration**, set **Site URL** to your live Vercel URL.

---

## How to Manage Products (Beginner Guide)

1. Visit `https://your-site.vercel.app/admin/login` and sign in with your admin email & password.
2. **Add Categories first:** Click **Categories** in the sidebar → enter name (e.g., *Electronics*, *Clothing*, *Grocery*) → click **Add Category**.
3. **Add a Product:** Click **Add Product** → enter Name, Description, MRP price, Discount %, Stock, pick Category, upload **one or more product photos**, keep **Publish Product** checked → click **Save & Publish Product**. It appears **immediately** on the customer website!
4. **Edit a Product / Change Price:** Click **Products** → click **Edit** next to the item → update price, discount, stock, photos, or description → click **Save Changes**.
5. **Temporarily Hide a Product:** Click the green **Published** badge in the Products list to switch it to **Hidden** (customers won't see it, and it stays saved).
6. **Delete a Product:** Click **Delete** next to the item and confirm. It disappears from the website and cleans up its images from Supabase Storage.
7. **Manage Orders:** Click **Orders** to see saved customer orders, expand items, update the status dropdown, or click **WhatsApp** to message the customer.

---

## Security Notes
- `SUPABASE_SERVICE_ROLE_KEY` is imported with `server-only` and used **only** inside `/api/orders` and `/api/orders/lookup`. It is never sent to the browser.
- Customers cannot insert/edit/delete products, categories, or storage images (blocked by Supabase RLS).
- Customers cannot browse other customers' orders; `/api/orders/lookup` requires matching both **Order ID** and **Mobile Number**.
- Admin routes (`/admin/**`) enforce authentication and `admin_users` membership in both middleware and server layouts.
