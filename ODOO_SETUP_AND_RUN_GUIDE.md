# Odoo 19.0 - Setup and Run Guide

## 📋 Project Overview

This is an **Odoo 19.0** installation - a comprehensive open-source ERP and CRM system.

### Project Information

- **Version**: Odoo 19.0 (Final)
- **Python Version Required**: 3.10 - 3.13
- **PostgreSQL Version Required**: >= 13
- **License**: LGPL-3

### Main Features

- Accounting (Analytic and Financial)
- Stock Management
- Sales and Purchases Management
- Task Automation
- Marketing Campaigns
- Help Desk
- Point of Sale (POS)
- And many more business applications

---

## 🔧 System Requirements

### Prerequisites

1. **Python**: 3.10 or higher (tested with Python 3.12.12)
2. **PostgreSQL**: Version 13 or higher
3. **Operating System**: macOS, Linux, or Windows
4. **Disk Space**: At least 2GB free space

### Current System Configuration

- **Python Version**: 3.12.12 (located at `/opt/homebrew/bin/python3.12`)
- **PostgreSQL**: Running on localhost:5432
- **Database Name**: `odoo_test_db`
- **Server Port**: 8070

---

## 📦 Installation Steps

### Step 1: Clone or Navigate to Project Directory

```bash
cd /Users/luminous_imteaj/Documents/officeWork/Odoo/v2/odoo
```

### Step 2: Create Python Virtual Environment

```bash
# Create virtual environment with Python 3.12
python3.12 -m venv venv
```

### Step 3: Activate Virtual Environment

```bash
# On macOS/Linux
source venv/bin/activate

# On Windows
# venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
# Upgrade pip first
pip install --upgrade pip

# Install all required packages
pip install -r requirements.txt
```

This will install all necessary packages including:

- psycopg2 (PostgreSQL adapter)
- Werkzeug (WSGI web application library)
- lxml (XML processing)
- Pillow (Image processing)
- Babel (Internationalization)
- Jinja2 (Template engine)
- And 50+ other dependencies

---

## 🗄️ Database Setup

### Verify PostgreSQL is Running

```bash
# Check if PostgreSQL is accepting connections
pg_isready

# List all databases
psql -l
```

### Database Configuration

The database `odoo_test_db` is already created and configured.

**Database Details:**

- **Name**: odoo_test_db
- **Owner**: luminous_imteaj
- **Host**: localhost
- **Port**: 5432
- **Encoding**: UTF8

---

## ⚙️ Configuration File

The project uses a configuration file `odoo.conf` with the following settings:

```ini
[options]
# Database configuration
db_host = localhost
db_port = 5432
db_user = luminous_imteaj
db_password = False
db_name = odoo_test_db

# Server configuration
http_port = 8070
http_interface = 0.0.0.0

# Addons path
addons_path = ./odoo/addons,./addons

# Admin password (change this in production!)
admin_passwd = admin

# Logging
log_level = info
log_handler = :INFO

# Data directory
data_dir = ./odoo_data

# Other settings
default_productivity_apps = True
```

---

## 🚀 Running the Odoo Server

### Method 1: Using the Configuration File (Recommended)

```bash
# Activate virtual environment
source venv/bin/activate

# Run Odoo with configuration file
python odoo-bin -c odoo.conf
```

### Method 2: Using Command Line Arguments

```bash
# Activate virtual environment
source venv/bin/activate

# Run with inline parameters
python odoo-bin -d odoo_test_db -p 8070 --db_host=localhost --db_user=luminous_imteaj
```

### Method 3: Initialize with Specific Modules

```bash
# Install specific modules on startup
python odoo-bin -c odoo.conf -i base,web,sale,purchase

# Update existing modules
python odoo-bin -c odoo.conf -u sale,purchase
```

---

## 🌐 Accessing Odoo

Once the server is running, you can access Odoo through your web browser:

### URLs

- **Main Interface**: http://localhost:8070
- **Web Client**: http://localhost:8070/web
- **Database Manager**: http://localhost:8070/web/database/manager

### Default Credentials

- **Master Password**: admin (as configured in odoo.conf)
- **Database**: odoo_test_db

### First Time Setup

1. Open http://localhost:8070 in your browser
2. You'll see the Odoo login page
3. If it's a fresh database, you may need to create an admin user
4. Follow the on-screen instructions to complete setup

---

## ✅ Verification and Testing

### Check Server Status

```bash
# Check if Odoo is running on port 8070
lsof -i :8070 | grep LISTEN

# Test HTTP response
curl -I http://localhost:8070/web
```

### Expected Output

When the server starts successfully, you should see:

```
2025-11-19 06:42:25,104 7222 INFO ? odoo: Odoo version 19.0
2025-11-19 06:42:25,104 7222 INFO ? odoo: Using configuration file at /path/to/odoo.conf
2025-11-19 06:42:33,485 7222 INFO ? odoo.service.server: HTTP service (werkzeug) running on localhost:8070
2025-11-19 06:42:37,932 7222 INFO odoo_test_db odoo.modules.loading: Modules loaded.
```

### Test Database Connection

```bash
# Connect to the database
psql -d odoo_test_db -U luminous_imteaj

# List tables (should show Odoo tables if initialized)
\dt

# Exit
\q
```

---

## 🛠️ Common Commands

### Server Management

```bash
# Start server
source venv/bin/activate && python odoo-bin -c odoo.conf

# Start server with specific database
python odoo-bin -c odoo.conf -d odoo_test_db

# Start server and install modules
python odoo-bin -c odoo.conf -i sale,purchase,crm

# Update modules
python odoo-bin -c odoo.conf -u all

# Stop server
# Press Ctrl+C in the terminal where Odoo is running
```

### Database Operations

```bash
# Create a new database (from Odoo CLI)
python odoo-bin -c odoo.conf -d new_database --init=base --stop-after-init

# Backup database
pg_dump odoo_test_db > odoo_test_db_backup.sql

# Restore database
psql odoo_test_db < odoo_test_db_backup.sql

# Drop database (be careful!)
dropdb odoo_test_db
```

### Development Mode

```bash
# Run in development mode with auto-reload
python odoo-bin -c odoo.conf --dev=all

# Development mode options:
# --dev=xml     : Reload XML files
# --dev=reload  : Auto-reload on code changes
# --dev=qweb    : Reload QWeb templates
# --dev=all     : Enable all development features
```

---

## 📁 Project Structure

```
odoo/
├── addons/                 # Standard Odoo modules
│   ├── account/
│   ├── sale/
│   ├── purchase/
│   ├── crm/
│   └── ... (500+ modules)
├── odoo/                   # Core Odoo framework
│   ├── addons/            # Base modules
│   ├── cli/               # Command-line interface
│   ├── tools/             # Utility functions
│   ├── http.py            # HTTP server
│   └── ...
├── odoo-bin               # Main executable script
├── requirements.txt       # Python dependencies
├── odoo.conf             # Configuration file
├── venv/                 # Virtual environment (created)
├── odoo_data/            # Data directory (created at runtime)
└── README.md             # Project documentation
```

---

## 🔍 Troubleshooting

### Issue 1: Python Version Error

**Error**: `AssertionError: Outdated python version detected`

**Solution**: Use Python 3.10 or higher

```bash
# Check Python version
python3 --version

# Use specific Python version
python3.12 -m venv venv
```

### Issue 2: PostgreSQL Connection Error

**Error**: `FATAL: database "odoo_test_db" does not exist`

**Solution**: Create the database

```bash
createdb odoo_test_db
```

### Issue 3: Port Already in Use

**Error**: `OSError: [Errno 48] Address already in use`

**Solution**: Change port or kill existing process

```bash
# Find process using port 8070
lsof -i :8070

# Kill the process (replace PID with actual process ID)
kill -9 PID

# Or use a different port in odoo.conf
http_port = 8071
```

### Issue 4: Missing Dependencies

**Error**: `ModuleNotFoundError: No module named 'psycopg2'`

**Solution**: Install requirements

```bash
source venv/bin/activate
pip install -r requirements.txt
```

### Issue 5: Permission Denied

**Error**: `PermissionError: [Errno 13] Permission denied`

**Solution**: Check file permissions

```bash
# Make odoo-bin executable
chmod +x odoo-bin

# Check data directory permissions
chmod -R 755 odoo_data
```

---

## 🔐 Security Recommendations

### For Production Deployment

1. **Change Admin Password**

   - Edit `odoo.conf` and set a strong `admin_passwd`
   - This password protects database operations

2. **Use Strong Database Password**

   ```ini
   db_password = your_strong_password_here
   ```

3. **Restrict Database Access**

   ```ini
   list_db = False
   db_filter = ^odoo_test_db$
   ```

4. **Use Proxy Mode**

   ```ini
   proxy_mode = True
   ```

5. **Enable HTTPS**

   - Use nginx or Apache as reverse proxy
   - Configure SSL certificates

6. **Limit Database Operations**
   ```ini
   # Disable database manager
   list_db = False
   ```

---

## 📊 Performance Optimization

### Configuration Tweaks

```ini
[options]
# Worker processes (for production)
workers = 4

# Memory limits
limit_memory_hard = 2684354560
limit_memory_soft = 2147483648

# Time limits
limit_time_cpu = 60
limit_time_real = 120

# Database connection pool
db_maxconn = 64
```

### Database Optimization

```sql
-- Create indexes for better performance
-- Run these in PostgreSQL

-- Vacuum database regularly
VACUUM ANALYZE;

-- Reindex database
REINDEX DATABASE odoo_test_db;
```

---

## 📚 Additional Resources

### Official Documentation

- **Odoo Documentation**: https://www.odoo.com/documentation/19.0/
- **Developer Tutorials**: https://www.odoo.com/documentation/19.0/developer/
- **API Reference**: https://www.odoo.com/documentation/19.0/developer/reference/

### Community Resources

- **Odoo Forum**: https://www.odoo.com/forum/help-1
- **GitHub Repository**: https://github.com/odoo/odoo
- **Odoo Apps Store**: https://apps.odoo.com/

### Learning Resources

- **Odoo eLearning**: https://www.odoo.com/slides
- **Scale-up Business Game**: https://www.odoo.com/page/scale-up-business-game

---

## 🧪 Testing the Installation

### Quick Test Checklist

- [ ] Python 3.12 is installed and accessible
- [ ] Virtual environment is created and activated
- [ ] All dependencies are installed successfully
- [ ] PostgreSQL is running and accessible
- [ ] Database `odoo_test_db` exists
- [ ] Configuration file `odoo.conf` is properly set
- [ ] Odoo server starts without errors
- [ ] Server is accessible at http://localhost:8070
- [ ] Login page loads correctly
- [ ] Can create/login with admin user

### Running Automated Tests

```bash
# Run Odoo tests for specific module
python odoo-bin -c odoo.conf -d odoo_test_db --test-enable --stop-after-init -i sale

# Run tests with coverage
python odoo-bin -c odoo.conf -d odoo_test_db --test-enable --test-tags /sale
```

---

## 🎯 Quick Start Summary

**For first-time setup:**

```bash
# 1. Navigate to project
cd /Users/luminous_imteaj/Documents/officeWork/Odoo/v2/odoo

# 2. Create and activate virtual environment
python3.12 -m venv venv
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run Odoo
python odoo-bin -c odoo.conf
```

**For subsequent runs:**

```bash
# Navigate to project and activate venv
cd /Users/luminous_imteaj/Documents/officeWork/Odoo/v2/odoo
source venv/bin/activate

# Run Odoo
python odoo-bin -c odoo.conf
```

**Access the application:**

- Open browser: http://localhost:8070
- Database: odoo_test_db
- Create admin user on first login

---

## 📝 Current Status

### ✅ Verified Working Configuration

**System Information:**

- OS: macOS (Darwin)
- Python: 3.12.12
- PostgreSQL: Running on localhost:5432
- Odoo Version: 19.0 (Final)

**Server Status:**

- Status: ✅ Running
- Port: 8070
- Database: odoo_test_db
- Process ID: 7222
- HTTP Service: Active (Werkzeug)

**Modules Loaded:**

- Base modules: 74 modules loaded successfully
- Load time: ~4.4 seconds
- Status: Ready for use

**Access Points:**

- Web Interface: http://localhost:8070/web
- Database Manager: http://localhost:8070/web/database/manager
- API Endpoint: http://localhost:8070/xmlrpc/2/common

---

## 🆘 Support and Contact

### Getting Help

1. Check the official documentation first
2. Search the Odoo forum for similar issues
3. Check GitHub issues: https://github.com/odoo/odoo/issues
4. Join Odoo community discussions

### Reporting Issues

- GitHub Issues: https://github.com/odoo/odoo/issues
- Security Issues: https://www.odoo.com/security-report

---

## 📄 License

This project is licensed under LGPL-3 (GNU Lesser General Public License v3).

**Copyright**: OpenERP S.A. (Odoo)
**Website**: https://www.odoo.com

---

**Last Updated**: November 19, 2025
**Document Version**: 1.0
**Tested Configuration**: macOS with Python 3.12.12 and PostgreSQL 13+
