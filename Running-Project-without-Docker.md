<html>
<body>
<hr>
<h2>🚀 <strong>Step 1: Install XAMPP (PHP 8.1)</strong></h2>
<p>XAMPP provides <strong>Apache, MySQL, and PHP</strong> in a single package.</p>
<ol>
<li>
<p><strong>Download XAMPP (PHP 8.1)</strong><br>
📥 <a href="https://downloadsapachefriends.global.ssl.fastly.net/7.4.30/xampp-windows-x64-7.4.30-1-VC15-installer.exe?from_af=true">Click Here to Download</a></p>
</li>
<li>
<p><strong>Install XAMPP:</strong></p>
<ul>
<li>Run the <strong>installer</strong> and follow the setup instructions.</li>
<li>Select <strong>Apache, MySQL, PHP, and phpMyAdmin</strong>.</li>
<li>Install to <code inline="">C:\xampp</code> (recommended).</li>
</ul>
</li>
<li>
<p><strong>Start Apache &amp; MySQL:</strong></p>
<ul>
<li>Open <strong>XAMPP Control Panel</strong>.</li>
<li>Click <strong>Start</strong> for <strong>Apache</strong> and <strong>MySQL</strong>.</li>
</ul>
</li>
</ol>
<hr>
<h2>🌍 <strong>Step 2: Install Node.js</strong></h2>
<p>Laravel uses Node.js for frontend asset compilation.</p>
<ol>
<li><strong>Download &amp; Install NVM for Windows:</strong><br>
📥 <a href="https://github.com/coreybutler/nvm-windows/releases">NVM for Windows</a></li>
<li><strong>Open Command Prompt (cmd) and run:</strong>
<pre><code class="language-sh">nvm install 20.0
nvm use 20.0
</code></pre>
<strong>Check if Node.js is installed:</strong>
<pre><code class="language-sh">node -v
npm -v
</code></pre>
<ul>
<li>This ensures that <strong>Node.js 20.0</strong> is active.</li>
</ul>
</li>
</ol>
<hr>
<h2>📂 <strong>Step 3: Set Up the Database</strong></h2>
<h3><strong>1. Create a MySQL Database</strong></h3>
<ul>
<li>Open <strong>phpMyAdmin</strong> (<code inline="">http://localhost/phpmyadmin</code>).</li>
<li>Click <strong>Databases → Create new database</strong>.</li>
<li>Name it: <strong>db</strong>.</li>
<li>Click <strong>Create</strong>.</li>
</ul>
<h3><strong>2. Import SQL Files</strong></h3>
<h4><strong>Option 1: Run SQL Files Manually</strong></h4>
<ul>
<li>In phpMyAdmin, <strong>import the following SQL files</strong> (found in the source code):
<ol>
<li><code inline="">db.sql</code></li>
<li><code inline="">user_ann_models.sql</code></li>
</ol>
</li>
<li>Manually <strong>add primary keys</strong> to every table.</li>
</ul>
<h4><strong>Option 2: Run Laravel Migrations</strong></h4>
<p>If you prefer using Laravel migrations:</p>
<pre><code class="language-sh">php artisan migrate
</code></pre>
<p>Alternatively, <strong>get a database dump</strong> from someone else and import it.</p>
<hr>
<h2>📁 <strong>Step 4: Create Required Directories</strong></h2>
<p>Run the following commands to create <strong>storage</strong> directories:</p>
<pre><code class="language-sh">mkdir -p /home/nomilyskills/public_html/storage/app 
mkdir -p /home/nomilyskills/public_html/storage/framework/cache
mkdir -p /home/nomilyskills/public_html/storage/framework/sessions 
mkdir -p /home/nomilyskills/public_html/storage/framework/views
mkdir -p /home/nomilyskills/public_html/storage/logs
</code></pre>
<hr>
<h2>🎼 <strong>Step 5: Install Dependencies</strong></h2>
<h3><strong>1. Install PHP Dependencies (Composer)</strong></h3>
<p>Run the following command in the <strong>project root</strong>:</p>
<pre><code class="language-sh">composer install
</code></pre>
<blockquote>
<p>⚠️ If <code inline="">composer</code> is not installed, <a href="https://getcomposer.org/download/">download it</a> first.</p>
</blockquote>
<h3><strong>2. Install JavaScript Dependencies (NPM)</strong></h3>
<pre><code class="language-sh">npm install
</code></pre>
<hr>
<h2>🚀 <strong>Step 6: Serve Laravel Locally</strong></h2>
<p>Run the Laravel development server:</p>
<pre><code class="language-sh">php artisan serve --port=8081
</code></pre>
<p>Your application should now be available at:</p>
<pre><code>http://localhost:8081
</code></pre>
<hr>
<h2>🛠 <strong>Troubleshooting &amp; Fixes</strong></h2>

Issue | Solution
-- | --
PHP version mismatch | Check php -v, update PHP in XAMPP
Database connection error | Ensure .env has DB_HOST=127.0.0.1, DB_DATABASE=db
Node.js not detected | Run nvm use 20.0
Storage not writable | Run php artisan storage:link


<hr>
<p>This <strong>completes your Laravel setup</strong> on Windows with XAMPP, Node.js, and database integration! 🚀 Let me know if you need any modifications. 🎯</p></body></html><!--EndFragment-->
</body>
</html>Here’s a **comprehensive step-by-step guide** based on the provided commands. This will help you **set up Laravel** with XAMPP, Node.js, and the required configurations.

---

## 🚀 **Step 1: Install XAMPP (PHP 8.1)**
XAMPP provides **Apache, MySQL, and PHP** in a single package.

1. **Download XAMPP (PHP 8.1)**  
   📥 [[Click Here to Download](https://downloadsapachefriends.global.ssl.fastly.net/7.4.30/xampp-windows-x64-7.4.30-1-VC15-installer.exe?from_af=true)](https://downloadsapachefriends.global.ssl.fastly.net/7.4.30/xampp-windows-x64-7.4.30-1-VC15-installer.exe?from_af=true)
2. **Install XAMPP:**
   - Run the **installer** and follow the setup instructions.
   - Select **Apache, MySQL, PHP, and phpMyAdmin**.
   - Install to `C:\xampp` (recommended).

3. **Start Apache & MySQL:**
   - Open **XAMPP Control Panel**.
   - Click **Start** for **Apache** and **MySQL**.

---

## 🌍 **Step 2: Install Node.js**
Laravel uses Node.js for frontend asset compilation.

1. **Download & Install [NVM for Windows](https://github.com/coreybutler/nvm-windows/releases):**  
   📥 [NVM for Windows](https://github.com/coreybutler/nvm-windows/releases)
2. **Open Command Prompt (cmd) and run:**
   ```sh
   nvm install 20.0
   nvm use 20.0
   ```
   **Check if Node.js is installed:**  
   ```sh
   node -v
   npm -v
   ```
   - This ensures that **Node.js 20.0** is active.

---

## 📂 **Step 3: Set Up the Database**
### **1. Create a MySQL Database**
- Open **phpMyAdmin** (`http://localhost/phpmyadmin`).
- Click **Databases → Create new database**.
- Name it: **db**.
- Click **Create**.

### **2. Import SQL Files**
#### **Option 1: Run SQL Files Manually**
- In phpMyAdmin, **import the following SQL files** (found in the source code):
  1. `db.sql`
  2. `user_ann_models.sql`
- Manually **add primary keys** to every table.

#### **Option 2: Run Laravel Migrations**
If you prefer using Laravel migrations:
```sh
php artisan migrate
```
Alternatively, **get a database dump** from someone else and import it.

---

## 📁 **Step 4: Create Required Directories**
Run the following commands to create **storage** directories:
```sh
mkdir -p storage/app 
mkdir -p storage/framework/cache
mkdir -p storage/framework/sessions 
mkdir -p storage/framework/views
mkdir -p storage/logs
```

---

## 🎼 **Step 5: Install Dependencies**
### **1. Install PHP Dependencies (Composer)**
Run the following command in the **project root**:
```sh
composer install
```
> ⚠️ If `composer` is not installed, [[download it](https://getcomposer.org/download/)](https://getcomposer.org/download/) first.

### **2. Install JavaScript Dependencies (NPM)**
```sh
npm install
```

---

## 🚀 **Step 6: Serve Laravel Locally**
Run the Laravel development server:
```sh
php artisan serve --port=8081
```
Your application should now be available at:
```
http://localhost:8081
```

---

## 🛠 **Troubleshooting & Fixes**
| Issue | Solution |
|-------|----------|
| `PHP version mismatch` | Check `php -v`, update PHP in XAMPP |
| `Database connection error` | Ensure `.env` has `DB_HOST=127.0.0.1`, `DB_DATABASE=db` |
| `Node.js not detected` | Run `nvm use 20.0` |
| `Storage not writable` | Run `php artisan storage:link` |

---

This **completes your Laravel setup** on Windows with XAMPP, Node.js, and database integration! 🚀 Let me know if you need any modifications. 🎯