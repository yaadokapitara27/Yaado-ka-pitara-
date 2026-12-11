YAADON KA PITARA — PREMIUM WEBSITE V2

CONTENTS
- index.html: redesigned responsive storefront with inline vector brand mark, collections, product search and filters, product detail pop-up, enquiry links, and Supabase product/image loading.
- admin.html: the same admin panel from the previous package.
- README.txt: these instructions.

DEPLOY UPDATE
1. Keep a backup of your currently deployed files.
2. Extract this ZIP on your phone/computer.
3. In Netlify, open your existing site dashboard.
4. Go to Deploys, then use the manual deploy/upload area to upload the extracted folder (containing index.html and admin.html). This updates the existing site; do not create a new site.
5. After deploy, open the site in a private/incognito tab or refresh with cache cleared.

BRAND MARK
A custom flower/thread-inspired SVG mark is built directly into index.html, so there is no separate logo image to go missing. If you later provide your final logo file, it can replace this mark.

SUPABASE
The storefront queries public.products with select=* and filters published=true, available=true. It then attempts to load matching product_images rows. The admin page still expects:
products: id, name, slug, description, regular_price, discount_price, category_id, published, available, customisable, created_at
product_images: product_id, image_url, alt_text, sort_order
Storage bucket: product-images (public)
Keep RLS enabled. Never use a Supabase secret/service_role key in browser code.

IMPORTANT
- The website is an enquiry storefront, not a payment checkout. It does not collect card/bank details or process payments.
- WhatsApp number is intentionally blank. Add your public customer-enquiry WhatsApp Business number in index.html at WHATSAPP_NUMBER, digits only, including 91 for India. Until then, enquiries go to Instagram.
- Product photos show placeholders until uploaded from admin.
- Check that your database RLS policies allow public SELECT only for published/available products and corresponding public product image records.
- Never upload customer/private photos to the public product-images bucket.
- Ask a trusted adult to help with business account ownership, payments, shipping and customer data arrangements.
