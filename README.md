# Tao Thao Claw (Bối Bối)

> Trợ lý ảo cá nhân chạy ngay trên máy Windows của bạn. Chat qua Telegram, đặt nhắc nhở, đọc Gmail, tạo Google Doc — tất cả không cần code, không cần server.

[![Latest Release](https://img.shields.io/github/v/release/lamvbg/taothaoclaw-public?label=Tải%20mới%20nhất&color=7C3AED)](https://github.com/lamvbg/taothaoclaw-public/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/lamvbg/taothaoclaw-public/total?color=10B981)](https://github.com/lamvbg/taothaoclaw-public/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)](https://github.com/lamvbg/taothaoclaw-public/releases/latest)

---

## Tải về

👉 **[TaoThaoClaw-Setup-0.4.1.exe](https://github.com/lamvbg/taothaoclaw-public/releases/latest)** (~188 MB)

Windows 10/11 x64 · Không cần cài Python / Node / Docker.

> Windows SmartScreen sẽ cảnh báo "Unknown publisher" (installer chưa code-sign). Bấm **More info → Run anyway** là chạy được. Source code mã nguồn mở — minh bạch.

---

## Bối Bối làm được gì

- 💬 **Chat tiếng Việt tự nhiên** qua Telegram hoặc UI desktop
- ⏰ **Đặt nhắc nhở** kiểu *"Nhắc tao 11h gọi anh Tuấn"* — bot ping đến khi anh xác nhận
- 📧 **Đọc Gmail quan trọng** mỗi sáng — lọc bỏ newsletter/promo
- 📄 **Tạo Google Doc / Sheet** thay bạn
- 🧩 **Skills mở rộng vô hạn** từ 6 template không cần code
- 🎭 **Persona tuỳ chỉnh** — sửa file Markdown đổi tính cách bot
- 🔒 **100% local** — chạy trên máy bạn, không có server tập trung

---

## Bắt đầu trong 3 phút

### Bước 1 — Cài đặt
Tải [installer](https://github.com/lamvbg/taothaoclaw-public/releases/latest) → double-click → Next → Done.

### Bước 2 — Onboarding wizard (tự hiện lần đầu)

| Step | Cần gì | Cách lấy |
|---|---|---|
| **Telegram bot** | Bot token + Owner ID | Chat [@BotFather](https://t.me/BotFather) → `/newbot` · [@userinfobot](https://t.me/userinfobot) |
| **Google OAuth** | Client ID + Secret | [Google Cloud Console](https://console.cloud.google.com) → Credentials → Desktop OAuth |
| **9Router AI** | 1 API key | [Anthropic](https://console.anthropic.com) hoặc [OpenAI](https://platform.openai.com/api-keys) hoặc [Gemini](https://aistudio.google.com/apikey) |

### Bước 3 — Chat với Bối Bối
Mở Telegram, nhắn bot:
- *"Nhắc tao 5 phút nữa uống nước"*
- *"Đọc gmail có gì quan trọng không"*
- *"Tạo doc 'Meeting notes' với nội dung sau: ..."*
- *"Có lịch gì sắp tới"*

---

## Một ngày với Bối Bối

```
🕗 7:30  📬 "Mail quan trọng hôm nay: Sếp, Bank, Khách hàng A"
🕘 9:15  Bạn:  "Nhắc tao 11h gọi anh Tuấn"
         Bot:  "⏰ Ok đặt rồi anh"
🕚 11:00 Bot:  "⏰ Đến giờ gọi anh Tuấn rồi nha"
         Bạn:  "ok"
🕝 14:30 Bạn:  "Tạo doc Q3 review tóm tắt: doanh thu +12%..."
         Bot:  "📄 https://docs.google.com/document/d/..."
🕘 21:00 Bạn:  "Nhắc 7h sáng mai uống thuốc"
         Bot:  "Đã đặt, ngủ ngon anh."
```

---

## Tray mode — Bot 24/7

Bấm X trên cửa sổ app **chỉ ẩn xuống tray** — bot Telegram + reminder vẫn chạy nền. Right-click tray icon (góc phải taskbar) để mở lại hoặc **Thoát hẳn**.

→ Reminder anh đặt lúc 9h sáng vẫn fire ngay cả khi anh không mở app.

---

## Skills có sẵn

| Skill | Mô tả | Ví dụ |
|---|---|---|
| `secretary` | Đặt nhắc nhở với ack-retry | *"Nhắc 3h chiều họp"* |
| `gmail-check` | Lọc mail quan trọng, push hàng sáng | Auto cron `0 8 * * *` |
| `google-docs` | Tạo/đọc/append Google Doc & Sheet | *"Tạo doc..."* |

**Thêm skill mới không cần code** — 6 template có sẵn:
`daily_cron` · `http_api_caller` · `note_to_doc` · `sheet_logger` · `webhook_ping` · `custom_chat`

Vào tab **Skills → + New skill** → chọn template → điền form → done.

---

## Bảo mật & dữ liệu

🔒 **Chạy hoàn toàn local — không có server tập trung của chúng tôi**

- API key, token, chat history → lưu `%APPDATA%\TaoThaoClaw\`, chỉ user Windows của bạn đọc được
- Câu chat gửi tới AI provider bạn chọn (Claude / GPT / Gemini) — không qua chúng tôi
- Gmail / Drive chỉ đọc khi bạn chủ động hỏi — không upload đi đâu khác
- Update bản mới: data trong `%APPDATA%` được giữ nguyên

---

## System requirements

- Windows 10 hoặc 11 (64-bit)
- ~500 MB ổ cứng
- Internet (lần đầu cài + khi chat / cron)

---

## FAQ

**Q: App có miễn phí không?**
A: App miễn phí + mã nguồn mở. Chi phí AI tuỳ provider bạn chọn (Claude/OpenAI/Gemini đều có free tier).

**Q: Có chạy trên macOS / Linux không?**
A: Hiện tại chỉ Windows. macOS/Linux trong roadmap.

**Q: Nếu tôi tắt máy thì reminder có mất không?**
A: Không — reminder lưu vào SQLite persistent. Mở máy + app lên thì reminder vẫn fire (có thể trễ tới khi app start).

**Q: Update bản mới có mất chat history không?**
A: Không. Data trong `%APPDATA%\TaoThaoClaw\` giữ nguyên qua mọi lần update.

**Q: Lỡ tay bấm Thoát hẳn?**
A: Mở lại shortcut TaoThaoClaw — bot tự start lại trong ~10 giây.

**Q: Reset onboarding lại?**
A: Xoá file `%APPDATA%\TaoThaoClaw\first_run_done` rồi mở app — wizard hiện lại.

---

## Báo bug / góp ý

- Issues: [github.com/lamvbg/taothaoclaw-public/issues](https://github.com/lamvbg/taothaoclaw-public/issues)
- Telegram: [@lamvbg](https://t.me/lamvbg)

---

## License

MIT — dùng tự do, kể cả thương mại.

---

> *"Mỗi người đáng có một trợ lý riêng. Bối Bối không phải SaaS, không phải chatbot quảng cáo — là người bạn nhỏ sống trong máy bạn, biết bạn — và chỉ bạn."*
