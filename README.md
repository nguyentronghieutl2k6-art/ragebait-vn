# 🌶️ ragebait-vn

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Format-Agent%20Skill-blue.svg)](SKILL.md)
[![Language: Vietnamese](https://img.shields.io/badge/Language-Ti%E1%BA%BFng%20Vi%E1%BB%87t-red.svg)](#)

**Agent Skill tạo câu ragebait, thả mồi cà khịa và lý sự cùn bằng tiếng Việt tự nhiên — chỉ để chọc vui trong nhóm bạn.**

Khác với câu trả lời AI thông thường hay bị dài dòng, văn viết cứng hoặc nhồi nhét từ lóng gượng ép, `ragebait-vn` viết theo đúng nhịp chat ngắn của Zalo / Messenger / Discord, phân sẵn 3 mức độ "cay" tăng dần và luôn giữ ranh giới an toàn cho tình bạn.

---

## ✨ Tính năng chính

- **Tự nhận diện 3 chế độ chơi:**
  1. **Rep cà khịa:** Dán tin nhắn bạn bè vừa gửi → nhận ngay câu rep ngắn thả vào nhóm.
  2. **Mở kèo:** Đưa 1 chủ đề (ăn uống, game, phim, du lịch...) → nhận phát ngôn ngược đời câu tranh luận.
  3. **Phản biện / Lý sự cùn:** Bạn bè cắn câu và cãi lại → tiếp chiêu cãi ngang có duyên, **luôn kèm Nút hạ nhiệt** để quay về cười xòa khi cần.
- **Đầu ra chuẩn 3 mức cay tăng dần:**
  - `Nhẹ` (Vô tri / Ngược đời)
  - `Vừa` (Giả ngây / Đá xoáy)
  - `Hơi gắt` (Cà khịa trực diện)
- **Khử "mùi AI" tiếng Việt:** Cắt gọn còn 1–2 dòng đúng nhịp chat, bỏ dấu gạch ngang dài `—`, bỏ mở bài giáo điều, dùng từ lóng giới trẻ tiết chế (tối đa 1–2 từ/câu).
- **Kho văn phong tự nâng cấp (`references/style-bank.md`):** Hỗ trợ học văn phong theo 3 tầng:
  1. Dán bình luận / ảnh chụp mẫu (tự động lọc bỏ tên thật & link cá nhân).
  2. Đọc lướt link công khai hoặc trang bạn tự mở trên trình duyệt tích hợp.
  3. Tùy chọn đọc nhanh ngữ cảnh nhóm từ Zalo MCP (khi bạn chỉ định rõ nhóm).
- **Ranh giới an toàn cứng:** Tuyệt đối không công kích ngoại hình (body-shaming), gia đình, tôn giáo, chính trị, vùng miền hay miệt thị nặng — khi gặp yêu cầu nhạy cảm sẽ tự động lái sang trêu vô hại (góc chụp, app, độ lười, bùng kèo...).

---

## 💬 Ví dụ thực tế

**Đầu vào:**
> Bạn mình nhắn trong nhóm Zalo: *"Ăn phở mà không cho tương ớt thì đừng ăn nữa"*

**Đầu ra với `ragebait-vn`:**
- **Nhẹ (Vô tri / Ngược đời):** Ăn phở mà chan đầy tương ớt thì tao thấy giống mày đang ăn tương ớt topping bánh phở hơn á.
- **Vừa (Giả ngây / Đá xoáy):** Ủa tưởng tương ớt sinh ra là để chấm quẩy với cứu mấy tô nước dùng lạt nhách chứ ta?
- **Hơi gắt (Cà khịa trực diện):** Nói thẳng đi, quán mày ăn nước dùng dở quá nên phải đổ tương ớt vô chữa cháy đúng không?
- **Nút hạ nhiệt:** Đùa xíu thôi, sáng mai đi ăn phở tao để mày chan hẳn nửa chai luôn cho thỏa đam mê.

---

## 📦 Cài đặt

### Dùng với Antigravity (Personal Skill)
```bash
git clone https://github.com/nguyentronghieutl2k6-art/ragebait-vn.git ~/.gemini/config/skills/ragebait-vn
```

### Dùng trong một dự án cụ thể (Workspace Skill)
```bash
git clone https://github.com/nguyentronghieutl2k6-art/ragebait-vn.git .agents/skills/ragebait-vn
```

---

## 🗂️ Cấu trúc thư mục

```text
ragebait-vn/
├── SKILL.md                  # Quy tắc chính, hợp đồng đầu ra, ranh giới an toàn & luồng học văn phong
├── references/
│   └── style-bank.md         # Bảng khử mùi AI, kho từ lóng tiết chế, công thức 3 kiểu & mẫu đã học
├── LICENSE                   # MIT License
└── README.md                 # Tài liệu giới thiệu này
```

---

## 🚀 Cách dùng nhanh

Sau khi cài đặt, bạn có thể gọi trực tiếp trong khung chat:
- *"Dùng ragebait-vn rep tin nhắn này của bạn mình: [dán tin nhắn]"*
- *"Dùng ragebait-vn mở kèo chủ đề ăn bún đậu / chơi game"*
- *"Nó cãi lại là [dán câu cãi], dùng ragebait-vn lý sự cùn tiếp"*
- *"Học văn phong từ mấy comment này vào style-bank của ragebait-vn: [dán mẫu]"*

---

## 🗺️ Lộ trình nâng cấp (Roadmap)

- [x] **v1:** 3 chế độ (Rep / Mở kèo / Phản biện kèm nút hạ nhiệt), 3 mức cay, khử mùi AI tiếng Việt, học văn phong 3 tầng.
- [ ] **v2:**
  - Sổ tự học sau những lần tranh luận / ragebait "thua" (`references/battle-log.md`).
  - **Chế độ Nghiêm túc (`Hardcore`):** kết hợp **mẹo tâm lý & học thuyết nhận thức** (*Cunningham's Law*, *Framing*, *Anchoring*, hỏi ngược kiểu Socrates) + **khung logic sắc bén** (*Reductio ad absurdum*, *Steelman → Bẻ lái*, bắt lỗi ngụy biện nhanh) để tạo ragebait "căng" hơn theo kiểu bình tĩnh – chặt chẽ nhiều hiệp, kèm combo 2 tin ngắn và cảnh báo hạ nhiệt tự động.
- [ ] **v3:** Ứng dụng có giao diện (Copilot UI) đọc tin nhắn thời gian thực (Zalo / Discord / Telegram) và gợi ý câu phản bác 1 chạm.

---

## ⚠️ Lưu ý sử dụng

Skill này được tạo ra **chỉ để giải trí lành mạnh giữa nhóm bạn bè thân thiết**. Không sử dụng để quấy rối, công kích cá nhân, gây thù ghét hay spam trên mạng xã hội.

## 📄 License

Phát hành theo giấy phép [MIT](LICENSE).
