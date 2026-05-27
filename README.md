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
