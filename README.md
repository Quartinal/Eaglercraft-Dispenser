# FreeDNS + Nginx Dynamic Proxy Setup Guide

## Prerequisites

- Ubuntu/Debian server with root access
- Domain from FreeDNS (sign up at freedns.afraid.org)
- Node.js 16+ installed
- Nginx installed
- Certbot installed

## Step 1: Install Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install Nginx
sudo apt install -y nginx

# Install Certbot for SSL
sudo apt install -y certbot python3-certbot-nginx

# Install npm packages
npm install express axios
```

## Step 2: Get FreeDNS API Key

1. Go to https://freedns.afraid.org/
2. Create an account or login
3. Go to "Dynamic DNS" section
4. Copy your API key (SHA hash)
5. Choose a domain (e.g., mooo.com, chickenkiller.com, etc.)

## Step 3: Configure Environment Variables

```bash
# Create .env file
cat > .env << EOF
FREEDNS_API_KEY=your_api_key_here
CERTBOT_EMAIL=your-email@example.com
PORT=3000
EOF
```

## Step 4: Setup the Node.js Server

1. Save the `server.js` code from the artifact
2. Create the required directories:

```bash
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
sudo mkdir -p /var/www/html
```

3. Give Node.js permission to modify Nginx configs:

```bash
# Add your user to www-data group
sudo usermod -a -G www-data $USER

# Set permissions
sudo chown -R www-data:www-data /etc/nginx/sites-available
sudo chown -R www-data:www-data /etc/nginx/sites-enabled
sudo chmod -R 775 /etc/nginx/sites-available
sudo chmod -R 775 /etc/nginx/sites-enabled

# Allow Node.js to reload Nginx without password
echo "$USER ALL=(ALL) NOPASSWD: /usr/sbin/nginx, /bin/systemctl reload nginx" | sudo tee /etc/sudoers.d/nginx-reload
```

## Step 5: Setup Nginx Main Config

Edit `/etc/nginx/nginx.conf` to include sites-enabled:

```nginx
http {
    # ... other config ...
    
    include /etc/nginx/sites-enabled/*;
}
```

## Step 6: Create Main Server Config

```bash
sudo nano /etc/nginx/sites-available/default
```

Add this content:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    root /var/www/html;
    index index.html;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable and restart Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## Step 7: Run the Application

```bash
# Install PM2 for process management
sudo npm install -g pm2

# Start the server
pm2 start server.js --name freedns-proxy

# Save PM2 config
pm2 save

# Setup PM2 to start on boot
pm2 startup
```

## Step 8: Test the System

1. Open your browser to `http://your-server-ip`
2. Enter a subdomain name (e.g., "test123")
3. Click "Generate Link"
4. Wait 60 seconds for DNS propagation and SSL setup
5. Your new subdomain should be live at `https://test123.mooo.com`

## How It Works

1. **User submits subdomain request** → Frontend sends POST to `/create-subdomain`
2. **FreeDNS subdomain created** → API call creates DNS record pointing to your server
3. **DNS propagation wait** → 30 second delay for DNS to propagate
4. **Nginx config generated** → Creates site config with HTTP redirect
5. **SSL certificate obtained** → Certbot gets Let's Encrypt certificate
6. **Nginx config updated** → Adds SSL configuration and reverse proxy to fastest.eaglercraft.win
7. **Nginx reloaded** → New subdomain is live with HTTPS

## Key Features

- ✅ Automatic DNS creation via FreeDNS API
- ✅ Dynamic Nginx configuration generation
- ✅ Automatic SSL certificate provisioning with Let's Encrypt
- ✅ Full reverse proxy to fastest.eaglercraft.win
- ✅ WebSocket support for Eaglercraft
- ✅ All routes proxied (/)

## Troubleshooting

**DNS not resolving:**
```bash
# Check DNS propagation
dig test123.mooo.com
nslookup test123.mooo.com
```

**Nginx errors:**
```bash
# Check Nginx logs
sudo tail -f /var/log/nginx/error.log

# Test Nginx config
sudo nginx -t
```

**Certbot failures:**
```bash
# Check Certbot logs
sudo cat /var/log/letsencrypt/letsencrypt.log

# Manually test certificate
sudo certbot certonly --nginx -d test.mooo.com
```

**Node.js server issues:**
```bash
# Check PM2 logs
pm2 logs freedns-proxy

# Restart server
pm2 restart freedns-proxy
```

## Security Considerations

1. **Rate limiting**: Add rate limiting to prevent abuse
2. **Authentication**: Consider adding user authentication
3. **Subdomain validation**: Already implemented (a-z0-9- only)
4. **Firewall**: Configure UFW to only allow 80, 443, and SSH
5. **API key protection**: Never expose FREEDNS_API_KEY in frontend

## Production Enhancements

- Add Redis for tracking created subdomains
- Implement subdomain expiration/cleanup
- Add webhook notifications
- Monitor SSL certificate expiration
- Add analytics and logging
- Implement subdomain deletion endpoint