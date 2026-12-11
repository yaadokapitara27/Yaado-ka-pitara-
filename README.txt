YAADON KA PITARA — WEBSITE MANAGEMENT V3

FILES
- index.html: public storefront; loads website settings and products from Supabase.
- admin.html: sign-in, product manager and new Website Customiser.
- SUPABASE_SETUP.sql: creates the site_settings table and access policies.

IMPORTANT FIRST STEP
Before using the Website Customiser, open Supabase > SQL Editor, paste the contents of SUPABASE_SETUP.sql and run it. It uses your existing public.admins table for admin-only changes. If your admins table has a different structure, stop and ask for help rather than weakening security.

PUBLISH ON GITHUB
1. Keep a backup of your current index.html and admin.html.
2. In your GitHub repository, replace index.html and admin.html with these new files (same names, repository root).
3. Commit to main. GitHub Pages will redeploy automatically.
4. Open your website and /admin.html. Sign in with your existing admin account.

WEBSITE CUSTOMISER
The admin page now includes brand/header, announcement bar, homepage text, About Us, footer, WhatsApp, phone, Instagram, email, theme colours, navigation menu and collection cards.
Menu format: one per line, Label|#section
Collection format: one per line, Name|Short description|Emoji|filter
Allowed filters: embroidery, crochet, hampers, custom.

LOGO
Paste a publicly accessible image URL in Logo image URL. A later enhancement can add direct logo upload. Do not paste private file links.

SECURITY
- Never put a Supabase secret/service_role key in GitHub or browser code.
- Keep RLS enabled. Only signed-in users listed in public.admins can edit settings.
- Public website can read the settings row, so only put public business information there.
- Use a public customer-facing WhatsApp Business contact number, not a private number.
- Product photos must be public marketing images only.
- This is an enquiry storefront, not a payment checkout.
