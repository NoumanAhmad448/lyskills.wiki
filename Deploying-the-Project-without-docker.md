

### **Lyskills Laravel Deployment Process**

This GitHub Actions workflow is designed to deploy the **Lyskills** project when changes are pushed to the `master` branch. The workflow is also manually triggerable via `workflow_dispatch`.

#### **Trigger Conditions**
- Runs on `push` to the `master` branch.
- Can be triggered manually with a `workflow_dispatch` input (`normal` or `docker`, but we are using only `normal`).
- Executes **only if `DEPLOY_TYPE` is `laravel`** and the GitHub actor is **NoumanAhmad448**.

---

### **Secrets and Environment Variables**
The `.env` file is generated dynamically using the following GitHub secrets:

- **Database Configuration**
  ```
  DB_CONNECTION=${{secrets.DB_CONNECTION}}
  DB_HOST=${{secrets.DB_HOST}}
  DB_PORT=${{secrets.DB_PORT}}
  DB_DATABASE=${{secrets.DB_DATABASE}}
  DB_USERNAME=${{secrets.DB_USERNAME}}
  DB_PASSWORD=${{secrets.DB_PASSWORD}}
  ```
  
- **Mail Configuration**
  ```
  MAIL_HOST=${{secrets.MAIL_HOST}}
  MAIL_USERNAME=${{secrets.MAIL_USERNAME}}
  MAIL_PASSWORD=${{secrets.MAIL_PASSWORD}}
  MAIL_FROM_ADDRESS=${{secrets.MAIL_FROM_ADDRESS}}
  ```
  
- **AWS Configuration**
  ```
  AWS_ACCESS_KEY_ID=${{secrets.AWS_ACCESS_KEY_ID}}
  AWS_SECRET_ACCESS_KEY=${{secrets.AWS_SECRET_ACCESS_KEY}}
  AWS_DEFAULT_REGION=${{secrets.AWS_DEFAULT_REGION}}
  AWS_BUCKET=${{secrets.AWS_BUCKET}}
  ```
  
- **Third-party Integrations**
  ```
  NOCAPTCHA_SITEKEY=${{secrets.NOCAPTCHA_SITEKEY}}
  NOCAPTCHA_SECRET=${{secrets.NOCAPTCHA_SECRET}}
  GOOGLE_APP_KEY=${{secrets.GOOGLE_APP_KEY}}
  GOOGLE_SECURITY_KEY=${{secrets.GOOGLE_SECURITY_KEY}}
  FACEBOOK_APP_KEY=${{secrets.FACEBOOK_APP_KEY}}
  FACEBOOK_SECURITY_KEY=${{secrets.FACEBOOK_SECURITY_KEY}}
  LINKEDIN_APP_KEY=${{secrets.LINKEDIN_APP_KEY}}
  LINKEDIN_SECURITY_KEY=${{secrets.LINKEDIN_SECURITY_KEY}}
  ```

- **Payment Gateway Configuration**
  ```
  STRIPE_KEY=${{secrets.STRIPE_KEY}}
  STRIPE_SECRET=${{secrets.STRIPE_SECRET}}
  PAYPAL_SANDBOX_CLIENT_ID=${{secrets.PAYPAL_SANDBOX_CLIENT_ID}}
  PAYPAL_SANDBOX_CLIENT_SECRET=${{secrets.PAYPAL_SANDBOX_CLIENT_SECRET}}
  PAYPAL_LIVE_CLIENT_ID=${{secrets.PAYPAL_LIVE_CLIENT_ID}}
  PAYPAL_LIVE_CLIENT_SECRET=${{secrets.PAYPAL_LIVE_CLIENT_SECRET}}
  ```

---

### **Deployment Steps**
#### **1. Checkout Repository**
- Clones the entire repository with `fetch-depth: 0` to ensure access to all commit history.

#### **2. Environment Setup**
- A `.env` file is generated dynamically with all necessary environment variables.

#### **3. Code Styling**
- **Runs Pint** (`pint --config pint.json`) for Laravel code styling.

#### **4. Create Essential Directories**
- Creates required Laravel storage and cache directories:
  ```
  storage/app
  storage/framework/cache
  storage/framework/sessions
  storage/framework/views
  storage/logs
  bootstrap/cache
  ```

#### **5. File Permissions**
- Grants **777 permissions** to `storage/` and `bootstrap/cache/` to avoid permission issues.

#### **6. Install Dependencies**
- **Composer** is used to install PHP dependencies:
  ```
  composer install --no-interaction --prefer-dist --optimize-autoloader --no-cache
  ```
- **Node.js and NPM** are used for frontend dependencies:
  ```
  npm install
  npm run production
  ```

#### **7. Run Database Migrations**
- Executes Laravel migrations:
  ```
  php artisan migrate --force
  ```

#### **8. Verify Deployment**
- Runs `ls -l` to confirm file structure.
- Checks the user running the script with `whoami`.

---

### **Highlighting the `.sh` Script Execution**
At the end of the deployment, a shell script (`deploy.sh`) is executed. This script is **manually executed** on the server after syncing the repository.

#### **Running the Script**
Ensure the `.sh` script is executable and then run:
```sh
sudo chmod +x deploy.sh
./deploy.sh
```

This script is responsible for:
- Restarting necessary services.
- Clearing cache.
- Ensuring all Laravel services are up.

---

### **Final Notes**
- **Docker jobs have been ignored**, and only Laravel-based deployment is considered.
- The `.env` file dynamically pulls secrets from GitHub.
- Proper permissions are assigned to avoid permission-related issues.
- The `deploy.sh` script plays a key role in the final execution.

