# iCast — tải về cho máy Mac

iCast là xưởng làm video AI chạy ngay trên máy Mac của bạn: biến truyện, bài viết, ý tưởng thành video có
lồng tiếng Việt, hình ảnh và phụ đề. Dữ liệu của bạn nằm trên máy của bạn.

## ⬇️ Tải về

| Máy của bạn | Tải |
|---|---|
| **Mac chip Intel** (macOS 12 trở lên) | **[iCast-Mac-Intel.dmg](https://github.com/dienmoc86/icast-download/releases/latest/download/iCast-Mac-Intel.dmg)** (43 MB) — hoặc bản [.zip](https://github.com/dienmoc86/icast-download/releases/latest/download/iCast-Mac-Intel.zip) |
| Mac chip Apple (M1, M2, M3…) | Bản ở trang này **không chạy** trên chip Apple — hỏi người gửi iCast cho bạn để lấy bản dành cho chip Apple. |

Bản mới nhất: **1.3.0** (26/11/2026) — [xem các bản phát hành và mã kiểm tra SHA-256](https://github.com/dienmoc86/icast-download/releases).

> **Máy mình chip gì?** Bấm biểu tượng quả táo ở góc trái trên màn hình → **Giới thiệu về máy Mac này**
> (About This Mac). Có dòng **Chip: Apple M…** là chip Apple; dòng **Bộ xử lý: … Intel …** là chip Intel.

## Yêu cầu

- Mac chip Intel, macOS 12 (Monterey) trở lên. Riêng AI viết chạy ngay trên máy (Qwen) cần macOS 13.3 trở lên.
- Ổ đĩa còn trống khoảng 3 GB (cần thêm chỗ nếu tải các mô hình AI chạy trên máy).
- Có Internet (để cài lần đầu và dùng các dịch vụ AI).
- Tài khoản máy Mac có quyền quản trị (Administrator): trình cài có thể hỏi mật khẩu máy.

## Cài đặt (một lần, khoảng 10–30 phút)

1. Bấm đúp file **iCast-Mac-Intel.dmg** vừa tải, rồi **kéo cả thư mục "iCast"** vào biểu tượng
   **Applications** bên cạnh. Đừng cài ngay trong cửa sổ .dmg.
2. Mở **Applications → iCast**, bấm đúp **"Cài đặt iCast.app"**.
3. Nếu macOS báo không mở được vì "nhà phát triển không xác định" hoặc "Apple không thể kiểm tra…",
   làm một trong hai cách:
   - **Cách 1:** bấm chuột phải (hoặc giữ Control rồi bấm) vào "Cài đặt iCast.app" → **Mở (Open)** →
     bấm **Mở** lần nữa.
   - **Cách 2** (macOS 15 trở lên thường phải dùng cách này): **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**
     → kéo xuống dưới cùng, bấm **"Vẫn mở" (Open Anyway)** → nhập mật khẩu máy → **Mở**.
     macOS 12: **Tuỳ chọn hệ thống → Bảo mật & Quyền riêng tư → Cài đặt chung → "Vẫn mở"**.
4. Nếu macOS hỏi "Cài đặt iCast" muốn điều khiển "Terminal" → bấm **OK**.
5. Một cửa sổ Terminal (toàn chữ) hiện ra và tự cài mọi thứ. **Đừng đóng** cho tới khi thấy chữ **HOÀN TẤT**.
   - Khi hỏi mật khẩu (Password): gõ **mật khẩu đăng nhập máy Mac** rồi bấm Enter. Lúc gõ **không hiện ký tự
     nào** — đó là bình thường.
   - Thấy dòng "Press RETURN/ENTER to continue" thì bấm Enter.
   - Có lúc vài phút không hiện gì — máy vẫn đang tải, cứ chờ.
6. Thấy **HOÀN TẤT**, bấm Enter để mở iCast.

## Kích hoạt (một lần cho mỗi máy — miễn phí)

iCast miễn phí, key kích hoạt cũng miễn phí. Nếu có ai thu tiền bạn để cài iCast thì đó không phải là tác giả.

1. Lần đầu mở, iCast hiện màn hình **Kích hoạt iCast** có **mã máy** của bạn. Bấm **"Mở bot @Kichhoatkey_bot"**:
   Telegram mở bot với mã máy điền sẵn.
2. Trong Telegram bấm **"Yêu cầu kích hoạt"**, trả lời câu xác minh của bot, rồi chờ tác giả duyệt.
3. Bot gửi **key kích hoạt** ngay trong Telegram — chép key, dán vào iCast rồi bấm **Kích hoạt**.

Cài lại hay cập nhật iCast trên cùng máy **không cần** key mới.

## Lần đầu dùng: khoá Gemini miễn phí

iCast hướng dẫn ngay trên màn hình: vào <https://aistudio.google.com/apikey>, đăng nhập Google, bấm
**Create API key**, sao chép khoá rồi dán vào iCast. Khoá chỉ lưu trên máy bạn — đừng gửi cho ai.

## Dùng hằng ngày

- **Mở:** bấm đúp **iCast.app** (nên kéo nó xuống thanh Dock).
- **Tắt hẳn:** bấm đúp **Tắt iCast.app**. Đóng cửa sổ thì iCast vẫn chạy ngầm để làm nốt video đang dựng.
- **Mô hình AI chạy trên máy** (giọng đọc VieNeu, chép lời, xoá nền, AI viết): vào **Cài đặt → Mô hình AI chạy
  trên máy**; mỗi mô hình tự tải khi dùng lần đầu.

## Cập nhật bản mới

Dữ liệu nằm **ngoài** thư mục iCast (`~/Library/Application Support/iCast`), nên cập nhật không mất video,
dự án, khoá hay key kích hoạt:

1. Bấm đúp **Tắt iCast.app**.
2. Tải bản mới ở trang này, mở file .dmg, kéo thư mục **iCast** vào **đúng chỗ cũ** (Applications), bấm
   **Thay thế (Replace)**.
3. Bấm đúp **Cài đặt iCast.app** trong thư mục vừa thay — lần này nhanh hơn lần đầu.
4. Mở **iCast.app**.

Muốn chắc ăn: trước khi cập nhật, vào **Cài đặt → Dữ liệu & sao lưu → "Sao lưu ngay"**.

## Gặp lỗi?

- Cách sửa hiệu quả nhất: bấm đúp lại **Cài đặt iCast.app**. Trình cài chỉ làm phần còn thiếu, **không xoá**
  dữ liệu của bạn.
- iCast không mở hoặc ra trang trắng: bấm **Tắt iCast.app**, đợi vài giây rồi mở lại **iCast.app**.
- Báo "key dành cho máy khác": gửi cho bot mã máy đang hiện trên màn hình Kích hoạt của **chính máy này**.
- Cần người xem giúp: trong iCast vào **Cài đặt → Dữ liệu & sao lưu → "Xuất gói hỗ trợ"**, rồi gửi file
  `iCast-ho-tro-….zip` (trong thư mục Tải về) cho người đã gửi iCast cho bạn. Khoá trong đó đã được che.

Hướng dẫn đầy đủ nằm trong file **HƯỚNG DẪN CÀI ĐẶT.txt** ngay trong bộ cài. Danh sách thư viện mã nguồn mở
và mô hình AI iCast dùng (kèm giấy phép) nằm trong file **THIRD_PARTY_NOTICES.md** trong bộ cài.
