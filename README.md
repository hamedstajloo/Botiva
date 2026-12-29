# BOTIVA Tunnel

## 🚀 نصب (Ubuntu / Debian)

```bash
sudo apt update && sudo apt install -y git curl unzip snapd &&
sudo snap install go --classic &&
cd ~ && rm -rf botiva &&
git clone https://github.com/hamedstajloo/Botiva.git botiva &&
cd botiva && { [ ! -f botiva-tunnel-source.zip ] || unzip -o botiva-tunnel-source.zip; } &&
cd "$(dirname "$(find . -name go.mod | head -1)")" &&
sudo env "PATH=$PATH:/snap/bin" bash install.sh
```

اجرای منو:

```bash
sudo botiva-manager
```

---

## 🤝 مشارکت

در صورت تمایل می‌توانید پیشنهادات و Pull Requestهای خود را ارسال کنید.

---

## 📄 License

This project is licensed under the MIT License.  
Based on WatTunnel (MIT). See LICENSE.

---

**ساخته شده با ❤️ توسط بمبئی | VPN**
