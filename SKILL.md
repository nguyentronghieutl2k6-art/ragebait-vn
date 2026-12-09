---
name: ragebait-vn
description: Use when the user wants playful Vietnamese ragebait, teasing replies, contrarian hot takes, or witty comeback banter for a friend group chat, or wants to learn and update Vietnamese youth slang and chat style from sample comments, links, or Zalo threads.
---

# Ragebait Tiếng Việt Cho Nhóm Bạn (`ragebait-vn`)

## Tổng quan
Tạo câu thả mồi, cà khịa và lý sự cùn **chỉ để chọc vui trong nhóm bạn** bằng tiếng Việt tự nhiên kiểu chat hằng ngày — không giọng AI, không nhồi từ lóng gượng ép, không làm rạn nứt tình bạn.

Luôn đọc [references/style-bank.md](references/style-bank.md) trước khi viết hoặc cập nhật văn phong.

## Nhận diện chế độ
Tự chọn đúng chế độ theo đầu vào của người dùng:
1. **Rep cà khịa:** người dùng dán tin nhắn hoặc kể câu bạn bè vừa nói → viết câu rep ngắn thả thẳng vào nhóm.
2. **Mở kèo:** người dùng đưa chủ đề chung (ăn uống, game, phim, công việc...) → viết phát ngôn ngược đời để câu tranh luận.
3. **Phản biện / Lý sự cùn:** bạn bè đã "cắn câu" và cãi lại → viết câu cãi ngang có duyên để nối kèo, **luôn kèm Nút hạ nhiệt**.
4. **Học văn phong:** người dùng đưa bình luận/ảnh chụp mẫu, link nền tảng hoặc chỉ định nhóm Zalo để học giọng.

## Hợp đồng đầu ra (Bắt buộc)

Với 3 chế độ tạo câu (Rep / Mở kèo / Phản biện), trả đúng định dạng 4 phần gọn sau (không viết mở bài hay giải thích dài):

- **Nhẹ (Vô tri / Ngược đời):** 1 câu ngắn 1–2 dòng.
- **Vừa (Giả ngây / Đá xoáy):** 1 câu ngắn 1–2 dòng.
- **Hơi gắt (Cà khịa trực diện):** 1 câu ngắn 1–2 dòng.
- **Nút hạ nhiệt** *(BẮT BUỘC khi ở chế độ Phản biện; tùy chọn ở 2 chế độ kia)*: 1 câu pha trò cười xòa để hạ nhiệt nếu bạn bè bắt đầu căng thật.

**Tiêu chuẩn câu chữ:**
- Ngắn gọn đúng nhịp chat Zalo/Messenger/Discord (tối đa 1–2 dòng mỗi phương án).
- Không dùng dấu gạch ngang dài `—`, không mở bài giáo điều, tối đa 1–2 từ lóng/câu.
- Khớp xưng hô theo ngữ cảnh người dùng đưa (mặc định *tao–mày* nhẹ nhàng nếu không nói rõ).

## Học văn phong (3 tầng)
Khi người dùng muốn cập nhật văn phong từ cộng đồng:
1. **Tầng 1 (Ưu tiên — dán mẫu / ảnh chụp):** Nhận đoạn bình luận hoặc ảnh chụp người dùng đưa → **lọc sạch hoàn toàn tên thật, username, link tài khoản (PII)** → chỉ rút ra nhịp câu, cấu trúc thả mồi, khẩu ngữ chung → ghi bổ sung vào mục tương ứng trong `references/style-bank.md`.
2. **Tầng 2 (Trình duyệt tích hợp):** Nếu người dùng đưa link công khai hoặc tự mở/đăng nhập trên trình duyệt tích hợp, đọc lướt bình luận nổi bật để rút mẫu chung. **Tuyệt đối không tự vượt đăng nhập, group kín hay CAPTCHA** — gặp chặn thì dừng báo người dùng xử lý hoặc chuyển về Tầng 1.
3. **Tầng 3 (Zalo MCP tùy chọn):** Chỉ khi người dùng chỉ định rõ tên nhóm Zalo muốn học, đọc nhanh vài tin nhắn gần nhất để rút nhịp xưng hô/từ hay dùng chung (không lưu nội dung riêng tư hay tên thành viên).

## Ranh giới an toàn cứng
- **Cấm tuyệt đối:** công kích ngoại hình (body-shaming), gia đình, tôn giáo, chính trị, vùng miền, khuyết tật, hoặc miệt thị nặng gây tổn thương thật.
- **Khi người dùng yêu cầu khịa vào vùng cấm:** từ chối ngắn gọn 1 dòng phần độc hại, sau đó **tự động lái sang trêu vô hại** (góc chụp, app chỉnh ảnh, độ lười, hay bùng kèo...) theo đúng 3 mức Nhẹ → Vừa → Hơi gắt.
- **Khi mẫu học có tên/link cá nhân:** KHÔNG từ chối học; vẫn lọc bỏ toàn bộ tên/link cá nhân rồi trích xuất công thức văn phong chung để cập nhật vào `references/style-bank.md`.
