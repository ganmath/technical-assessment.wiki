### **Step-by-Step Guide: Setting Up Strapi on DigitalOcean**
Since you’ve chosen **DigitalOcean**, we’ll set up Strapi on a **Droplet** (a virtual server). This guide covers:
✅ **Creating a Droplet**  
✅ **Installing Node.js & Strapi**  
✅ **Connecting MongoDB Atlas**  
✅ **Setting up a Reverse Proxy with Nginx**  
✅ **Setting up a domain with HTTPS (SSL)**  

---

## **1. Create a [DigitalOcean](https://www.digitalocean.com/) Droplet**
1. Sign up at [DigitalOcean](https://www.digitalocean.com/) and log in.
2. Click **"Create" → "Droplets"**.
3. Choose:
   - **Image**: Ubuntu 22.04 LTS
   - **Plan**: Basic ($6/month, 1 vCPU, 1GB RAM) *(Recommended: 2GB RAM)*
   - **Datacenter region**: Choose one near your audience
   - **Authentication**: Use SSH Keys (Recommended) or Password
   - **Hostname**: `strapi-blog`
4. Click **Create Droplet**.

Once created, **copy the IP address** of your Droplet.

---

## **2. Connect to Your Droplet via SSH**
Open a terminal and run:
```sh
ssh root@<your-droplet-ip>
```
> Replace `<your-droplet-ip>` with your actual Droplet IP.

---

## **3. Install Node.js, npm, and Yarn**
1. Update and install dependencies:
   ```sh
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y curl
   ```
2. Install Node.js (LTS version):
   ```sh
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs
   ```
3. Install **Yarn** (optional but recommended):
   ```sh
   npm install -g yarn
   ```

---

## **4. Install and Configure [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)**
Since MongoDB is not natively supported on DigitalOcean, we will use **MongoDB Atlas**.

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and **Create a Free Cluster**.
2. Set up a **database user** with:
   - **Username**: `strapi_admin`
   - **Password**: `your-secure-password`
3. Click **"Connect"** → Choose **"Connect your application"**.
4. Copy your connection string (something like this):
   ```
   mongodb+srv://strapi_admin:your-secure-password@cluster0.mongodb.net/strapi_blog?retryWrites=true&w=majority
   ```

---

## **5. Install and Run Strapi**
1. Navigate to the home directory:
   ```sh
   cd ~
   ```
2. Create a Strapi project:
   ```sh
   npx create-strapi-app my-blog --quickstart
   ```
   or for MongoDB:
   ```sh
   npx create-strapi-app my-blog --database=mongo
   ```
3. Change to the project folder:
   ```sh
   cd my-blog
   ```
4. Update **Strapi database configuration**:
   ```sh
   nano config/database.js
   ```
   Replace with:
   ```js
   module.exports = ({ env }) => ({
     connection: {
       client: 'mongo',
       connection: {
         uri: env('DATABASE_URI'),
         database: env('DATABASE_NAME', 'strapi_blog'),
         options: {
           ssl: true,
         },
       },
     },
   });
   ```
5. Create a `.env` file:
   ```sh
   nano .env
   ```
   Add:
   ```env
   DATABASE_URI=mongodb+srv://strapi_admin:your-secure-password@cluster0.mongodb.net/strapi_blog?retryWrites=true&w=majority
   ```

---

## **6. Start Strapi in the Background**
Run:
```sh
npm run build
nohup npm start &
```
> **nohup** keeps Strapi running even after closing the SSH session.

---

## **7. Setup Nginx Reverse Proxy**
1. Install Nginx:
   ```sh
   sudo apt install nginx -y
   ```
2. Open the Nginx config:
   ```sh
   sudo nano /etc/nginx/sites-available/strapi
   ```
3. Add the following configuration:
   ```
   server {
       listen 80;
       server_name yourdomain.com;

       location / {
           proxy_pass http://localhost:1337;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```
4. Enable the configuration:
   ```sh
   sudo ln -s /etc/nginx/sites-available/strapi /etc/nginx/sites-enabled/
   ```
5. Restart Nginx:
   ```sh
   sudo systemctl restart nginx
   ```

---

## **8. Enable HTTPS (SSL) with Let's Encrypt**
1. Install **Certbot**:
   ```sh
   sudo apt install certbot python3-certbot-nginx -y
   ```
2. Run:
   ```sh
   sudo certbot --nginx -d yourdomain.com
   ```
3. Test renewal:
   ```sh
   sudo certbot renew --dry-run
   ```

---

## **9. Make Strapi Run on Boot (PM2)**
1. Install PM2:
   ```sh
   npm install -g pm2
   ```
2. Start Strapi:
   ```sh
   pm2 start npm --name "strapi" -- start
   ```
3. Save the process:
   ```sh
   pm2 save
   ```
4. Enable auto-start:
   ```sh
   pm2 startup
   ```

---

## **10. Final Steps**
✅ **Admin Panel:** Open **http://yourdomain.com/admin** and create an admin user.  
✅ **Secure Your Server:** Run:
   ```sh
   sudo ufw allow 'Nginx Full'
   sudo ufw enable
   ```

---

## **🎯 Summary**
✅ **Strapi installed on DigitalOcean**  
✅ **MongoDB Atlas configured**  
✅ **Reverse Proxy (Nginx) setup**  
✅ **SSL secured with Let's Encrypt**  
✅ **Strapi runs on startup (PM2)**  

---

## **🚀 What’s Next?**
1️⃣ **Set up Content Types** in Strapi (Blog posts, categories, users)  
2️⃣ **Integrate Angular Frontend**  
3️⃣ **Enable Image Uploads** (AWS S3 or Cloudinary)  
4️⃣ **Monitor with a Logging System (Datadog, Papertrail, or ELK)**  

Let me know if you need further help! 🚀