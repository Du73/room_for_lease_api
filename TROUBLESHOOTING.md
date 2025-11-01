# 🔍 Troubleshooting: Redirect về /lander

## ✅ Đã thực hiện

### **1. Kiểm tra Code (Program.cs):**
- ✅ Không có `Redirect()` trong code
- ✅ Không có `MapGet("/")` redirect về /lander
- ✅ Không có `DefaultFilesOptions` gây redirect
- ✅ Đã thêm root endpoint `/` trả về JSON thay vì redirect
- ✅ Đã thêm logging middleware để debug requests

### **2. Cấu hình Swagger:**
- ✅ Swagger được map trước các middleware khác
- ✅ Route prefix: `/swagger`
- ✅ Endpoint: `/swagger/v1/swagger.json`

### **3. Web.config:**
- ✅ Đã tạo `web.config` với rule block redirect cho `/swagger` và `/api`
- ✅ Disabled default document redirect

---

## 🔍 Các bước Debug tiếp theo

### **Bước 1: Kiểm tra Logs trong IIS**

1. **Windows Event Viewer:**
   - Mở Event Viewer
   - Windows Logs → Application
   - Tìm logs từ `room_for_lease_api`
   - Xem request `/swagger` được xử lý như thế nào

2. **Application Logs:**
   - File: `publish\logs\stdout*.log` (nếu stdoutLogEnabled = true)
   - Hoặc: `C:\inetpub\wwwroot\room-for-lease-api\logs\`

3. **IIS Logs:**
   - File: `C:\inetpub\logs\LogFiles\W3SVC{site-id}\`
   - Xem request `/swagger` có status code 302 (Redirect) hay 200

### **Bước 2: Test trực tiếp với IP**

Bypass DNS để test:

```bash
# Lấy IP server của bạn
ipconfig

# Test với IP trực tiếp (thay YOUR_SERVER_IP)
http://YOUR_SERVER_IP:80/swagger
https://YOUR_SERVER_IP:443/swagger
```

**Nếu hoạt động với IP → Vấn đề ở DNS/hosting**

### **Bước 3: Kiểm tra IIS Server Level Rules**

1. **Mở IIS Manager**
2. **Click vào Server name (LAPTOPVJPRO123)** - Top level
3. **Double-click "URL Rewrite"**
4. **Kiểm tra tất cả rules:**
   - Nếu có rule redirect về `/lander` → Xóa hoặc Disable
   - Đặc biệt chú ý rule có pattern `.*` hoặc `^$`

### **Bước 4: Kiểm tra Default Web Site**

1. **Click "Default Web Site"**
2. **Kiểm tra Bindings:**
   - Nếu có binding `roomapi.com` → Xóa
3. **Kiểm tra URL Rewrite:**
   - Xóa tất cả rules redirect về `/lander`

### **Bước 5: Kiểm tra DNS và Hosting Provider**

```powershell
# Kiểm tra DNS
nslookup roomapi.com
Resolve-DnsName roomapi.com

# Ping để xem IP
ping roomapi.com
```

**Nếu DNS trỏ về IP khác → Vấn đề ở hosting provider**

**Kiểm tra:**
- Cloudflare Page Rules có redirect?
- Domain registrar có redirect?
- CDN/hosting có default landing page?

### **Bước 6: Test các endpoint**

```bash
# Test root
curl https://roomapi.com/
# Expected: {"message":"Room For Lease API","version":"v1",...}

# Test health
curl https://roomapi.com/health
# Expected: {"status":"healthy"}

# Test swagger
curl https://roomapi.com/swagger
# Expected: HTML Swagger UI

# Test API
curl https://roomapi.com/api/rooms
# Expected: JSON response hoặc 401
```

### **Bước 7: Kiểm tra Application Pool**

1. **Application Pools → RoomForLeaseAPI**
2. **Advanced Settings:**
   - .NET CLR Version: `No Managed Code`
   - Start Mode: `AlwaysRunning` (nếu có)
3. **Restart Application Pool**

---

## 🛠️ Các bước khắc phục

### **Nếu redirect từ DNS/Hosting:**

1. **Kiểm tra DNS Control Panel:**
   - Đảm bảo A record trỏ đúng IP server
   - Tắt Cloudflare Proxy (nếu có)
   - Xóa Page Rules redirect

2. **Kiểm tra Hosting Provider:**
   - Xóa default landing page
   - Tắt auto-redirect rules
   - Đảm bảo domain trỏ đúng đến IIS server

### **Nếu redirect từ IIS:**

1. **Xóa tất cả redirect rules:**
   - Server Level → URL Rewrite → Xóa rules có `/lander`
   - Site Level → URL Rewrite → Xóa rules redirect
   - Default Web Site → Xóa rules

2. **Kiểm tra Custom Error Pages:**
   - IIS → Error Pages
   - Đảm bảo không có redirect ở đây

### **Re-publish và Deploy:**

```bash
# 1. Rebuild
dotnet publish -c Release -o ./publish

# 2. Copy web.config vào publish (nếu chưa tự động)
copy web.config publish\web.config

# 3. Copy publish folder vào IIS
# C:\inetpub\wwwroot\room-for-lease-api\

# 4. Restart IIS
iisreset

# Hoặc restart Application Pool
# IIS → Application Pools → RoomForLeaseAPI → Restart
```

---

## 📊 Kiểm tra Response Headers

```bash
# Kiểm tra response headers
curl -I https://roomapi.com/swagger

# Expected (Không có Location header):
HTTP/1.1 200 OK
Content-Type: text/html

# Nếu thấy Location: /lander → Redirect từ đâu đó
HTTP/1.1 302 Found
Location: /lander  ← Đây là vấn đề!
```

---

## ✅ Checklist cuối cùng

- [ ] Code không có redirect về /lander
- [ ] IIS Server Level không có redirect rule
- [ ] Default Web Site không có redirect rule
- [ ] web.config đã được deploy vào publish folder
- [ ] DNS trỏ đúng IP server
- [ ] Application Pool đã restart
- [ ] IIS đã restart
- [ ] Logs được enable để debug
- [ ] Test với IP trực tiếp hoạt động

---

## 🔗 URLs test

Sau khi fix, các URL này phải hoạt động:

- ✅ `https://roomapi.com/` → JSON response
- ✅ `https://roomapi.com/health` → `{"status":"healthy"}`
- ✅ `https://roomapi.com/swagger` → Swagger UI
- ✅ `https://roomapi.com/api/rooms` → API response

