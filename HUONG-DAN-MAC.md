# iCast Pro cho Mac — cài đặt & cập nhật

[← Về trang tải iCast Pro](README.md)

iCast Pro là xưởng làm video AI chạy ngay trên máy Mac của bạn: biến truyện, bài viết, ý tưởng thành video có
lồng tiếng Việt, hình ảnh và phụ đề. Dữ liệu của bạn nằm trên máy của bạn.

## ⬇️ Tải về

| Máy của bạn | Tải |
|---|---|
| **Mac chip Apple** (M1, M2, M3, M4… · macOS 14 trở lên) | **[iCast-Pro-Mac-Apple.dmg](https://github.com/dienmoc86/icast-download/releases/download/v1.8.0-mac/iCast-Pro-Mac-Apple.dmg)** (45 MB) — hoặc bản [.zip](https://github.com/dienmoc86/icast-download/releases/download/v1.8.0-mac/iCast-Pro-Mac-Apple.zip) |
| **Mac chip Intel** (macOS 14 trở lên) | **[iCast-Pro-Mac-Intel.dmg](https://github.com/dienmoc86/icast-download/releases/download/v1.8.0-mac/iCast-Pro-Mac-Intel.dmg)** (khoảng 360 MB, đã gói sẵn mọi thứ) |

Bản Mac hiện có: **1.8.0** cho cả chip Apple và chip Intel (12/12/2026) —
[bản phát hành và mã kiểm tra SHA-256](https://github.com/dienmoc86/icast-download/releases/tag/v1.8.0-mac).

> **Máy mình chip gì?** Bấm biểu tượng quả táo ở góc trái trên màn hình → **Giới thiệu về máy Mac này**
> (About This Mac). Có dòng **Chip: Apple M…** là chip Apple; dòng **Bộ xử lý: … Intel …** là chip Intel.

## Yêu cầu

- **Mac chip Apple:** macOS 14 (Sonoma) trở lên, nên dùng **macOS 15 trở lên**. Máy macOS 14 chưa có sẵn ffmpeg và Node.js
  thì trình cài phải tự dựng hai phần này, có thể mất hàng giờ — cập nhật macOS trước sẽ nhanh hơn nhiều.
- **Mac chip Intel:** macOS 14 (Sonoma) trở lên. macOS 13 trở xuống không dùng được — hãy cập nhật macOS trước.
- Tải **đúng bản theo chip** (xem cách kiểm tra chip ở trên): bản chip Apple không chạy trên Mac Intel.
- Ổ đĩa còn trống khoảng 3 GB với chip Apple, 5 GB với chip Intel (cần thêm chỗ nếu tải các mô hình AI chạy trên máy).
- Có Internet để dùng các dịch vụ AI (chip Apple cần cả lúc cài lần đầu).
- Tài khoản máy Mac có quyền quản trị (Administrator): máy có thể hỏi mật khẩu lúc cài hoặc mở lần đầu.

## Cài trên Mac chip Intel (khoảng 2 phút)

Bản Intel gói sẵn Python, Node.js và ffmpeg: không cần Homebrew, không có cửa sổ Terminal.

1. Bấm đúp file **iCast-Pro-Mac-Intel.dmg**, kéo biểu tượng **iCast Pro** vào **Applications** bên cạnh, chờ chép xong.
   Đừng mở ngay trong cửa sổ .dmg.
2. Mở **Applications**, bấm đúp **iCast Pro**. Lần đầu macOS sẽ chặn để hỏi lại:
   - **macOS 14:** bấm chuột phải (hoặc giữ Control rồi bấm) vào iCast Pro → **Mở** → bấm **Mở** lần nữa.
   - **macOS 15 trở lên:** bấm **Xong**, rồi vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống dưới cùng bấm
     **"Vẫn mở" (Open Anyway)** → nhập mật khẩu máy → **Vẫn mở**.
3. Chờ 20–60 giây, iCast Pro tự mở cửa sổ. Làm tiếp phần [Kích hoạt](#kích-hoạt-một-lần-cho-mỗi-máy--miễn-phí) bên dưới.

**Tắt hẳn:** mở iCast Pro lần nữa → bấm **Tắt iCast Pro**.

**Đang dùng bản Intel cũ** (dạng thư mục, có "Cài đặt iCast Pro.app" bên trong):

1. Mở thư mục cũ, bấm đúp **Tắt iCast Pro.app**. Phải tắt trước, nếu không máy sẽ mở lại bản cũ.
2. Cài bản mới như trên. Dự án, video và key tự hiện lại, **không cần key mới**.
3. Thấy đủ dự án rồi hãy bỏ thư mục cũ vào Thùng rác.

Những lần cập nhật sau: tắt iCast Pro, kéo bản mới vào Applications, bấm **Thay thế (Replace)**.

## Cài trên Mac chip Apple (một lần, khoảng 10–30 phút)

1. Bấm đúp file **iCast-Pro-Mac-Apple.dmg** vừa tải, rồi **kéo cả thư mục "iCast Pro"** vào biểu tượng
   **Applications** bên cạnh. Đừng cài ngay trong cửa sổ .dmg.
2. Mở **Applications → iCast Pro**, bấm đúp **"Cài đặt iCast Pro.app"**.
3. Nếu macOS báo không mở được vì "nhà phát triển không xác định" hoặc "Apple không thể kiểm tra…",
   làm một trong hai cách:
   - **Cách 1:** bấm chuột phải (hoặc giữ Control rồi bấm) vào "Cài đặt iCast Pro.app" → **Mở (Open)** →
     bấm **Mở** lần nữa.
   - **Cách 2** (macOS 15 trở lên thường phải dùng cách này): **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**
     → kéo xuống dưới cùng, bấm **"Vẫn mở" (Open Anyway)** → nhập mật khẩu máy → **Mở**.
4. Nếu macOS hỏi "Cài đặt iCast Pro" muốn điều khiển "Terminal" → bấm **OK**.
5. Một cửa sổ Terminal (toàn chữ) hiện ra và tự cài mọi thứ. **Đừng đóng** cho tới khi thấy chữ **HOÀN TẤT**.
   - Khi hỏi mật khẩu (Password): gõ **mật khẩu đăng nhập máy Mac** rồi bấm Enter. Lúc gõ **không hiện ký tự
     nào** — đó là bình thường.
   - Thấy dòng "Press RETURN/ENTER to continue" thì bấm Enter.
   - Có lúc vài phút không hiện gì — máy vẫn đang tải, cứ chờ.
6. Thấy **HOÀN TẤT**, bấm Enter để mở iCast Pro.

## Kích hoạt (một lần cho mỗi máy — miễn phí)

iCast Pro miễn phí, key kích hoạt cũng miễn phí. Nếu có ai thu tiền bạn để cài iCast Pro thì đó không phải là tác giả.

1. Lần đầu mở, iCast Pro hiện màn hình **Kích hoạt iCast Pro** có **mã máy** của bạn. Bấm **"Mở bot @Kichhoatkey_bot"**:
   Telegram mở bot với mã máy điền sẵn.
2. Trong Telegram bấm **"Yêu cầu kích hoạt"**, trả lời câu xác minh của bot, rồi chờ tác giả duyệt.
3. Bot gửi **key kích hoạt** ngay trong Telegram — chép key, dán vào iCast Pro rồi bấm **Kích hoạt**.

Cài lại hay cập nhật iCast Pro trên cùng máy **không cần** key mới.

## Lần đầu dùng: khoá Gemini miễn phí

iCast Pro hướng dẫn ngay trên màn hình: vào <https://aistudio.google.com/apikey>, đăng nhập Google, bấm
**Create API key**, sao chép khoá rồi dán vào iCast Pro. Khoá chỉ lưu trên máy bạn — đừng gửi cho ai.

## Dùng hằng ngày

- **Mở:** bấm đúp **iCast Pro.app** (nên kéo nó xuống thanh Dock).
- **Tắt hẳn:** chip Apple bấm đúp **Tắt iCast Pro.app**; chip Intel mở iCast Pro lần nữa rồi bấm **Tắt iCast Pro**. Đóng cửa sổ thì iCast Pro vẫn chạy ngầm để làm nốt video đang dựng.
- **Mô hình AI chạy trên máy** (giọng đọc VieNeu, chép lời, xoá nền, AI viết): vào **Cài đặt → Mô hình AI chạy
  trên máy**; mỗi mô hình tự tải khi dùng lần đầu.

## Cập nhật bản mới (chip Apple)

Chip Intel: xem phần *Cài trên Mac chip Intel* ở trên.

Dữ liệu nằm **ngoài** thư mục iCast Pro (`~/Library/Application Support/iCast`), nên cập nhật không mất video,
dự án, khoá hay key kích hoạt:

1. Bấm đúp **Tắt iCast Pro.app**.
2. Tải bản mới ở trang này, mở file .dmg, kéo thư mục **iCast Pro** vào **đúng chỗ cũ** (Applications), bấm
   **Thay thế (Replace)**.
3. Bấm đúp **Cài đặt iCast Pro.app** trong thư mục vừa thay — lần này nhanh hơn lần đầu.
4. Mở **iCast Pro.app**.

Muốn chắc ăn: trước khi cập nhật, vào **Cài đặt → Dữ liệu & sao lưu → "Sao lưu ngay"**.

## Gặp lỗi?

- **Chip Intel:** tắt iCast Pro rồi mở lại. Vẫn lỗi thì kéo lại iCast Pro từ file .dmg vào Applications, bấm **Thay thế**.
- **Chip Apple:** cách sửa hiệu quả nhất là bấm đúp lại **Cài đặt iCast Pro.app**. Trình cài chỉ làm phần còn thiếu, **không xoá**
  dữ liệu của bạn.
- iCast Pro không mở hoặc ra trang trắng: tắt hẳn (xem *Dùng hằng ngày*), đợi vài giây rồi mở lại **iCast Pro.app**.
- Báo "key dành cho máy khác": gửi cho bot mã máy đang hiện trên màn hình Kích hoạt của **chính máy này**.
- Cần người xem giúp: trong iCast Pro vào **Cài đặt → Dữ liệu & sao lưu → "Xuất gói hỗ trợ"**, rồi gửi file
  `iCast-ho-tro-….zip` (trong thư mục Tải về) cho người đã gửi iCast Pro cho bạn. Khoá trong đó đã được che.

Hướng dẫn đầy đủ nằm trong file **HƯỚNG DẪN CÀI ĐẶT.txt** ngay trong bộ cài. Danh sách thư viện mã nguồn mở
và mô hình AI iCast Pro dùng (kèm giấy phép) nằm trong file **THIRD_PARTY_NOTICES.md** trong bộ cài.
