# BOTIVA Tunnel

## 🚀 نصب (Ubuntu / Debian)

```bash
echo "⏳ Installing BOTIVA..." &&
sudo apt-get update -qq &&
sudo apt-get install -y -qq git curl unzip snapd >/dev/null &&
sudo snap install go --classic >/dev/null &&
cd ~ && rm -rf botiva &&
git clone -q https://github.com/hamedstajloo/Botiva.git botiva &&
cd botiva && unzip -oq botiva-tunnel-source.zip &&
cd botiva-tunnel &&
sudo env "PATH=$PATH:/snap/bin" bash install.sh
```

اجرای منو:

```bash
sudo botiva
```

حذف:

```bash
sudo bash ~/botiva/botiva-tunnel/install.sh --uninstall
```

---

## 🤝 مشارکت

در صورت تمایل می‌توانید پیشنهادات و Pull Requestهای خود را ارسال کنید.

---

## 📄 License

This project is licensed under the MIT License.  
Based on WatTunnel (MIT). See LICENSE inside the zip.

---

**ساخته شده با ❤️ توسط بمبئی | VPN**
