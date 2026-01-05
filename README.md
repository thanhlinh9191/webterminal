# Web Terminal 🖥️

Terminal trên trình duyệt web với tích hợp Claude Code Sessions. Truy cập terminal từ điện thoại, tablet hoặc bất kỳ thiết bị nào.

## ✨ Tính Năng

- 🖥️ Terminal đầy đủ tính năng trên web (xterm.js)
- 🤖 Tích hợp Claude Code Sessions - resume session dễ dàng
- 🎯 Hỗ trợ nhiều AI Profiles: Claude, Agy, GLM, Codex
- 📁 Directory picker - chọn thư mục làm việc
- 📱 Truy cập từ điện thoại/tablet qua mạng LAN
- 🔄 Tự động chạy với Windows (PM2 Service)
- ⚡ Không cần đăng nhập - mở là dùng

## 🚀 Cài Đặt

### Yêu Cầu
- [Node.js](https://nodejs.org) v18+
- [Git](https://git-scm.com) (cho Git Bash trên Windows)
- Windows hoặc macOS

### Windows - 1 Click Setup
```bash
# Clone repo
git clone https://github.com/TUAN130294/webterminal.git
cd webterminal

# Cài dependencies
npm install
```

Sau đó chạy **MANAGER.bat** → Bấm **1**

### macOS Setup

```bash
# Clone repo
git clone https://github.com/TUAN130294/webterminal.git
cd webterminal

# Cài dependencies (node-pty sẽ tự build cho macOS)
npm install

# Cài PM2 global (nếu chưa có)
npm install -g pm2

# Khởi động với PM2
pm2 start ecosystem.config.js

# Mở trình duyệt
open http://localhost:9000
```

#### Lệnh quản lý PM2 trên macOS

| Lệnh | Mô tả |
|------|-------|
| `pm2 start ecosystem.config.js` | Khởi động |
| `pm2 stop web-terminal` | Dừng |
| `pm2 restart web-terminal` | Khởi động lại |
| `pm2 list` | Xem trạng thái |
| `pm2 logs web-terminal` | Xem logs |
| `pm2 logs web-terminal --lines 50 --nostream` | Xem 50 dòng log gần nhất |

#### Tự động chạy khi macOS khởi động

```bash
pm2 startup
pm2 save
```

#### Lưu ý khi dùng NVM trên macOS

Nếu dùng NVM, cần source NVM trước khi chạy PM2:
```bash
source ~/.nvm/nvm.sh
pm2 list
```

## 🛠️ Quản Lý - MANAGER.bat

```
===== WEB TERMINAL MANAGER =====

  1. Cài đặt và khởi động (PM2)
  2. Khởi động
  3. Dừng
  4. Khởi động lại
  5. Xem trạng thái
  6. Xem logs
  7. Cài Windows Service
  0. Thoát
```

### Cài Windows Service (Tự động chạy khi boot)
1. Chạy **MANAGER.bat** as Administrator
2. Bấm **7** - Cài Windows Service
3. PM2 sẽ tự khởi động cùng Windows

## 💻 Sử Dụng

1. Truy cập: **http://localhost:9000**
2. Sidebar trái hiển thị Claude Sessions
3. Bấm **+ New Terminal** hoặc click session để resume
4. Chọn thư mục → Chọn AI Profile → Confirm

### AI Profiles
| Profile | Mô tả |
|---------|-------|
| 🤖 Claude | Claude Code mặc định |
| 🧠 Agy | Antigravity mode |
| 🧬 GLM | GLM mode |
| 📜 Codex | Codex mode |
| 💻 Bash Only | Terminal thuần, không AI |

## 📱 Truy Cập Từ Điện Thoại

1. Tìm IP máy tính:
   - **Windows:** `ipconfig`
   - **macOS:** `ipconfig getifaddr en0`
2. Kết nối cùng WiFi
3. Truy cập: `http://<IP>:9000`

## 📁 Cấu Trúc

```
webterminal/
├── server.js              # Express + Socket.IO server
├── ecosystem.config.js    # PM2 config
├── package.json
├── public/
│   └── index.html         # Frontend (xterm.js)
├── logs/                   # PM2 logs
├── MANAGER.bat            # 🚀 Quản lý chính
└── CLAUDE.md              # Hướng dẫn cho Claude Code
```

## 🔧 Cấu Hình

### Đổi Port
Sửa `ecosystem.config.js`:
```javascript
env: {
    PORT: 9000  // Đổi port ở đây
}
```

### Đổi User Profile Path
Sửa `server.js` dòng 53:
```javascript
const ACTUAL_USER_HOME = 'C:\\Users\\YOUR_USERNAME';
```

## ❌ Khắc Phục Sự Cố

### "No sessions found"
- Bình thường nếu chưa có Claude history
- Bấm **+ New Terminal** để tạo mới

### Terminal không hiển thị
1. Kiểm tra PM2: `pm2 list`
2. Xem logs: `pm2 logs web-terminal`
3. Restart: `pm2 restart web-terminal`

### Lỗi khi chạy CCS
- Đảm bảo Git đã cài và trong PATH
- Kiểm tra `CLAUDE_CODE_GIT_BASH_PATH` trong server.js

### macOS: "posix_spawnp failed"
Lỗi này xảy ra khi `node-pty` chưa được build cho macOS:
```bash
# Rebuild node-pty
npm uninstall node-pty
npm install node-pty

# Kiểm tra build thành công
ls node_modules/node-pty/build/Release/
# Phải có: pty.node và spawn-helper

# Restart PM2
pm2 restart web-terminal
```

### macOS: "command not found: pm2"
Nếu dùng NVM, PM2 không có trong PATH mặc định:
```bash
# Thêm vào ~/.zshrc hoặc ~/.bashrc
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Hoặc chạy trực tiếp
source ~/.nvm/nvm.sh && pm2 list
```

## 🌐 Truy Cập Từ Xa với Tailscale

[Tailscale](https://tailscale.com) cho phép truy cập web terminal từ bất kỳ đâu qua mạng VPN an toàn.

### Cài đặt Tailscale trên macOS

```bash
# Cài qua Homebrew
brew install tailscale

# Hoặc tải app từ Mac App Store
# https://apps.apple.com/app/tailscale/id1475387142
```

### Thiết lập

1. Khởi động Tailscale:
   ```bash
   # Nếu cài qua Homebrew
   sudo tailscaled &
   tailscale up
   ```
   Hoặc mở app Tailscale từ Applications

2. Đăng nhập tài khoản Tailscale (Google/Microsoft/GitHub)

3. Lấy IP Tailscale:
   ```bash
   tailscale ip -4
   # Ví dụ: 100.x.x.x
   ```

4. Truy cập từ thiết bị khác (đã cài Tailscale):
   ```
   http://100.x.x.x:9000
   ```

### Cài Tailscale trên thiết bị khác

- **iOS/Android:** Tải app Tailscale từ App Store/Play Store
- **Windows:** Tải từ https://tailscale.com/download
- **Linux:** `curl -fsSL https://tailscale.com/install.sh | sh`

Đăng nhập cùng tài khoản → Tự động kết nối VPN → Truy cập web terminal!

## 🛡️ Bảo Mật

- Chỉ sử dụng trong mạng LAN tin cậy hoặc qua Tailscale VPN
- Không expose trực tiếp ra Internet công cộng
- Tailscale mã hóa end-to-end, an toàn hơn port forwarding

## 📄 License

MIT License

---

**Chạy `MANAGER.bat` → Bấm 1 → Xong! 🚀**
