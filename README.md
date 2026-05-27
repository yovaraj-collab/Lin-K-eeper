Preview:

<img width="684" height="894" alt="Recording 2026-05-27 220204" src="https://github.com/user-attachments/assets/a5985f7a-1143-4453-8384-07116dd1fd6a" />

<img width="736" height="420" alt="image" src="https://github.com/user-attachments/assets/7dc6fb6c-c7f7-497d-8bf7-f2e07dfd22a5" />

**Step 1 — Create a MySQL Database (cPanel)**

1. Log into cPanel → scroll to the Databases section → click MySQL Databases
2. Under Create New Database, type a name (e.g. linktree) → click Create Database
3. Under MySQL Users → Add New User, enter a username and strong password → Create User
4. Under Add User To Database, select your new user and database → Add → grant All Privileges

**Note down:**

Database name: cpanelusername_linktree

Username: cpanelusername_dbuser

Password: whatever you set

Host: localhost (almost always)

*cPanel prefixes your username to both the DB name and DB user automatically.

**Step 2 — Configure the App**
Open config.php and fill in your values:

<img width="737" height="352" alt="image" src="https://github.com/user-attachments/assets/95d267a5-b82e-4c48-a900-5043b5742783" />

**Step 3 — Upload to Hosting**
1. In cPanel → File Manager, navigate to public_html (or a subfolder like public_html/links)
2. Click Upload → upload linktree.zip
3. Right-click the zip → Extract → extract into your chosen folder
4. Make sure all files from inside the linktree/ folder land directly in public_html/ (or your subfolder)

Or via FTP (FileZilla etc.): connect → drag the extracted linktree/ contents into public_html/

**Step 4 — Initialize the Database**
1. Visit https://yourdomain.com/install.php in your browser
2. You should see: ✅ Table links created successfully!
3. Delete install.php immediately — it's a security risk if left on the server

**Step 5 — Log In & Add Links**
1. Visit https://yourdomain.com/admin/ → log in with your admin credentials
2. Add links with a title, URL, icon (Font Awesome), accent color, and sort order
3. Drag rows to reorder them
4. Toggle the power button to show/hide a link without deleting it
5. View your live page at https://yourdomain.com/

<img width="723" height="421" alt="image" src="https://github.com/user-attachments/assets/e7f8defc-2d13-4155-b93d-4dc9d284d28b" />

**Free webhosting**
1. **InfinityFree** (recommended): Offers unlimited bandwidth, 5GB of disk space, and zero forced ads. Includes an auto-installer for WordPress and your own custom domains.FreeHosting: Provides unmetered bandwidth and 10GB of storage on a free plan, ideal for users who want a standard cPanel interface.AwardSpace: A great beginner-friendly host that gives you free subdomains, 1GB of disk space, and 5GB of bandwidth.Freehostia: Uses a cluster technology designed to prevent server lag. Features pre-installed WordPress tools and a dedicated control panel.
2. **Wix**: A comprehensive, drag-and-drop site builder that includes free, secure web hosting, though your site will display aWix branded subdomain and banner ad.Google Sites: A 100% free, minimalist website builder from Google. Perfect for simple portfolios or team pages, with built-in SSL and custom domain mapping.
3. **Firebase Hosting**: Powered by Google Cloud, this is the go-to for modern web apps. It provides production-grade, fast static and dynamic content hosting with an automated global CDN.
4. **GitHub** Pages: The industry standard for developers. Lets you host static websites, documentation, and portfolios directly from a GitHub repository for free.
5. **Netlify**: A premium platform for modern, JavaScript-heavy frontends (Jamstack) that provides free continuous deployment, custom domain support, and serverless functions.
6. **Vercel**: Excellent for frontend developers and frameworks like Next.js. Offers blazing-fast static and edge-rendered serverless hosting at no cost for hobbyists.


