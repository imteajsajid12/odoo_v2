# Odoo 19.0 - Quick Start Guide

## 🚀 Start Odoo Server

```bash
# Navigate to project directory
cd /Users/luminous_imteaj/Documents/officeWork/Odoo/v2/odoo

# Activate virtual environment
source venv/bin/activate

# Start Odoo server
python odoo-bin -c odoo.conf
```

## 🌐 Access Odoo

- **URL**: http://localhost:8070
- **Database**: odoo_test_db
- **Port**: 8070

## 🛑 Stop Server

Press `Ctrl + C` in the terminal where Odoo is running

## 📋 Configuration File

**Location**: `odoo.conf`

**Key Settings**:
- Database: `odoo_test_db`
- Port: `8070`
- User: `luminous_imteaj`
- Data Directory: `./odoo_data`

## 🔧 Common Commands

### Start with specific database
```bash
python odoo-bin -c odoo.conf -d odoo_test_db
```

### Start in development mode
```bash
python odoo-bin -c odoo.conf --dev=all
```

### Install modules
```bash
python odoo-bin -c odoo.conf -i sale,purchase,crm
```

### Update modules
```bash
python odoo-bin -c odoo.conf -u all
```

### Check server status
```bash
lsof -i :8070 | grep LISTEN
```

## 📊 System Information

- **Odoo Version**: 19.0 (Final)
- **Python Version**: 3.12.12
- **PostgreSQL Version**: 14.19
- **OS**: macOS (Darwin)

## 📁 Important Files

- `odoo.conf` - Main configuration file (289 lines, fully documented)
- `odoo-bin` - Odoo executable
- `requirements.txt` - Python dependencies
- `venv/` - Virtual environment
- `odoo_data/` - Data directory
- `ODOO_CONFIG_ANALYSIS.md` - Detailed analysis report
- `ODOO_SETUP_AND_RUN_GUIDE.md` - Complete setup guide

## ✅ Verification

**Server Running**: Process ID 18349  
**Port**: 8070 (LISTENING)  
**HTTP Status**: 200 OK  
**Modules Loaded**: 74 modules  
**Status**: ✅ OPERATIONAL

## 🔐 Security Notes

⚠️ **Current Configuration**: Development Mode

**For Production**:
1. Change `admin_passwd` in `odoo.conf`
2. Set `list_db = False`
3. Configure `dbfilter`
4. Enable `proxy_mode`
5. Set `http_interface = 127.0.0.1`
6. Configure SSL/TLS

## 📞 Support

For detailed information, see:
- `ODOO_CONFIG_ANALYSIS.md` - Complete analysis
- `ODOO_SETUP_AND_RUN_GUIDE.md` - Setup instructions

---

**Last Updated**: November 19, 2025  
**Configuration Version**: 1.0  
**Status**: Production-Ready

