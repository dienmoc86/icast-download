# iCast Pro — xưởng làm video AI tiếng Việt

iCast Pro biến một câu ý tưởng, một bài báo hay cả cuốn truyện thành **video hoàn chỉnh**: AI viết kịch bản, vẽ hình,
đọc giọng Việt, thêm phụ đề và nhạc nền. Làm thêm được video và ảnh hàng loạt bằng **tài khoản Muse** và **tài khoản
Google Flow** của chính bạn, nhiều tài khoản chạy cùng lúc. Phần mềm chạy ngay trên máy bạn, **dùng AI miễn phí**.

![Trang Tổng quan của iCast Pro](anh/tong-quan.jpg)

## ⬇️ Tải về

| Máy của bạn | Tải bộ cài |
|---|---|
| 🪟 **Windows 10 / 11** (64-bit) | [**⬇️ Tải iCast Pro cho Windows**](https://github.com/dienmoc86/icast-download/releases/latest/download/iCast-Pro-Setup.exe) · iCast-Pro-Setup.exe · khoảng 360 MB · bản **1.8.0** |
| 🍏 **Mac chip Intel** (macOS 14 trở lên) | [**⬇️ Tải iCast Pro cho Mac Intel**](https://github.com/dienmoc86/icast-download/releases/download/v1.7.9-mac/iCast-Pro-Mac-Intel.dmg) · .dmg · khoảng 360 MB, gói sẵn mọi thứ · bản 1.7.9 — cách cài xem [Hướng dẫn cho Mac](HUONG-DAN-MAC.md) |
| 🍎 **Mac chip Apple** (M1, M2, M3, M4… · macOS 14 trở lên) | [**⬇️ Tải iCast Pro cho Mac chip Apple**](https://github.com/dienmoc86/icast-download/releases/download/v1.7.9-mac/iCast-Pro-Mac-Apple.dmg) · .dmg · 45 MB · bản 1.7.9 — cách cài xem [Hướng dẫn cho Mac](HUONG-DAN-MAC.md) |

📖 **Hướng dẫn dùng từng xưởng:** [HUONG-DAN.md](HUONG-DAN.md) · Bản Word để in: tải `Huong-dan-su-dung-iCast-Windows.docx` ở mục
[Releases](https://github.com/dienmoc86/icast-download/releases/latest).
Mọi phiên bản, ghi chú thay đổi và mã kiểm tra SHA-256: mục [Releases](https://github.com/dienmoc86/icast-download/releases).

**Máy Windows cần có:** Windows 10/11 64-bit, ổ đĩa trống khoảng 4 GB, có Internet. Không cần cài Python, Node hay FFmpeg —
bộ cài đã gói sẵn tất cả. Dùng Muse / Google Flow thì cần thêm [Google Chrome](https://www.google.com/chrome/) (riêng Muse dùng được
cả Edge, Brave, Cốc Cốc…) và nên có RAM 8 GB trở lên (mỗi tài khoản chạy cùng lúc là một cửa sổ trình duyệt).

## Cài đặt trên Windows

1. Bấm đúp file **iCast-Pro-Setup.exe** vừa tải. Bộ cài toàn tiếng Việt, **không cần quyền quản trị**.
2. Nếu Windows hiện bảng xanh *"Windows đã bảo vệ máy tính của bạn"* (SmartScreen): bấm **Thông tin bổ sung** → **Vẫn chạy**
   (bản tiếng Anh: **More info** → **Run anyway**). Đây là cảnh báo bình thường với phần mềm mới.
3. Bấm **Tiếp tục** qua các trang (có thể chọn ổ đĩa cài và tích *Tạo biểu tượng iCast ngoài màn hình*) → **Cài đặt**, chờ vài
   phút.
4. Bấm **Hoàn tất** — iCast tự mở. Lần sau mở bằng biểu tượng **iCast** ngoài màn hình hoặc gõ "iCast" ở menu Start.
5. **Tắt hẳn:** menu Start → **Tắt iCast**. Đóng cửa sổ thì iCast vẫn chạy ngầm để làm nốt video đang dựng.

## Kích hoạt (một lần cho mỗi máy — miễn phí)

iCast Pro miễn phí, key kích hoạt cũng miễn phí. Nếu có ai thu tiền bạn để cài iCast Pro thì đó không phải là tác giả.

1. Lần đầu mở, iCast hiện màn hình **Kích hoạt** có **mã máy** của bạn. Bấm **Mở bot @Kichhoatkey_bot**: Telegram mở bot với
   mã máy điền sẵn. (Hoặc bấm **Chép** rồi tự gửi mã máy cho [@Kichhoatkey_bot](https://t.me/Kichhoatkey_bot).)
2. Trong Telegram bấm **Yêu cầu kích hoạt**, trả lời câu xác minh của bot, rồi chờ tác giả duyệt.
3. Bot gửi **key kích hoạt** ngay trong Telegram — chép key, dán vào iCast rồi bấm **Kích hoạt**.

Cài lại hay cập nhật iCast trên cùng máy **không cần** key mới. Báo *"Key dành cho máy khác"*: gửi cho bot mã máy đang hiện
trên màn hình Kích hoạt của **chính máy này**. Hạn dùng xem ở *Cài đặt → Bản quyền iCast*.

## Bắt đầu trong 3 bước

1. **Lấy khoá Gemini miễn phí** (khoảng 1 phút) — màn hình *Thiết lập nhanh* dẫn từng bước: vào
   [aistudio.google.com/apikey](https://aistudio.google.com/apikey), đăng nhập Google, bấm **Create API key**, chép khoá dán
   vào iCast. Chỉ một khoá này là chạy được trọn bộ: AI viết kịch bản, giọng đọc, ảnh, phụ đề, nhạc nền. Khoá chỉ lưu trên máy
   bạn — đừng gửi cho ai.
2. **Làm video đầu tiên** — ở trang *Tổng quan* gõ ý tưởng vào ô *"Hôm nay bạn muốn làm video gì?"* rồi bấm **Tạo video**.
   Khoảng 3–5 phút sau là có video để xem và tải về.
3. **Thêm tài khoản** (tuỳ chọn) — *Tài khoản & kết nối → Kho tài khoản AI*: thêm tài khoản Muse, tài khoản Google Flow để
   làm video AI chuyển động thật mà không tốn tiền API.

Trong app có trang **Hướng dẫn** (thanh bên trái) giải thích từng xưởng và câu hỏi thường gặp.

## Có gì mới ở bản 1.8.0 cho Windows (12/12/2026)

- **Hàng đợi ở Muse Studio và Tạo video hàng loạt hết chật** — ô tìm kiếm của Muse Studio không còn đè sang cột *Chi tiết kết quả*;
  bộ lọc *Tất cả, Đang chạy, Nháp, Hoàn tất, Lỗi* luôn hiện đủ, màn hình laptop cũng không phải vuốt ngang mới thấy.
- **Hướng dẫn viết lại theo đúng bản đang dùng** — file Word kèm bộ cài có đủ mọi xưởng, các bước bật VPN, gán proxy hàng loạt và
  cập nhật bản mới; trang *Hướng dẫn* trong iCast thêm bước *Mạng và trình duyệt* cho tài khoản Muse.

## Có gì mới ở bản 1.7.9 (12/12/2026)

- **VPN riêng cho cửa sổ Muse** — *Tài khoản & kết nối → Muse → Mạng và trình duyệt → VPN*: nạp file WireGuard (`.conf`) của nhà
  cung cấp VPN bạn đang dùng rồi gạt công tắc. Chỉ cửa sổ Muse đi qua VPN, mạng của cả máy không đổi. VPN không nối được thì
  iCast giữ cửa sổ Muse lại, không tự cho ra mạng của máy.
- **Gán proxy cho nhiều tài khoản Muse một lượt** — dán cả danh sách proxy, iCast chia lần lượt cho các tài khoản đã chọn rồi
  kiểm tra IP cả loạt; proxy nào hỏng báo ngay dưới tài khoản đó.
- **Chọn trình duyệt chạy Muse** — Chrome, Edge, Brave, Cốc Cốc hay trình duyệt nhân Chromium khác trên máy, hoặc tải Chromium
  riêng cho iCast (khoảng 215 MB, không cần cài). Mỗi tài khoản chọn riêng được, hồ sơ tách biệt.
- **Google Flow có ô ảnh riêng cho sản phẩm** — ảnh tham chiếu tách thành bốn ô: *Người mẫu*, *Sản phẩm*, *Bối cảnh*,
  *Phong cách*; có ảnh nào thêm ảnh đó.

![Mạng và trình duyệt của tài khoản Muse](anh/mang-trinh-duyet.jpg)

Cách làm từng bước: [HUONG-DAN.md](HUONG-DAN.md#dùng-vpn-proxy-hoặc-trình-duyệt-riêng-cho-tài-khoản-muse-thế-nào).

iCast không cung cấp VPN hay proxy. Dùng chúng để vào dịch vụ chưa mở ở nước mình có thể trái điều khoản của Meta, và Muse vẫn
có thể chặn theo khu vực của tài khoản.

## Có gì mới ở bản 1.7.8 (12/12/2026)

- **Xem ngay bạn đang dùng bản iCast nào** — số phiên bản hiện ngay dưới chữ iCast PRO ở góc trên bên trái, trang nào cũng
  thấy; màn hình Kích hoạt và Chào mừng cũng có. Cần hỗ trợ thì báo kèm số này.

## Có gì mới ở bản 1.7.7 (12/12/2026)

- **Sửa lỗi phụ đề to che gần hết màn hình khi lồng tiếng** — phụ đề tự co theo khung hình video, câu dài tự xuống dòng.
  *Lồng tiếng video* có thêm ô **Cỡ chữ phụ đề**: Nhỏ, Vừa, To — chọn trước khi xuất.
- **Sửa lỗi Muse làm ra video mà iCast báo lỗi, không trả video** — iCast không còn đọc nhầm danh sách việc cũ bên phải trang
  Muse thành câu trả lời, chờ video lâu hơn, và tải lại trang xem kỹ trước khi báo lỗi. Bấm *Thử lại* thì iCast tìm video đã
  làm trên đúng tài khoản đó trước, không có mới gửi yêu cầu mới — đỡ mất lượt.

## Có gì mới ở bản 1.7.6 (09/12/2026)

- **Chọn khung hình ở Đạo diễn AI** — ô *Khung hình*: 9:16 dọc, 16:9 ngang, 1:1 vuông (trước đây video nào cũng ra dọc).
  *Video mẫu* tự chọn khung theo video gốc — Shorts ra dọc, video YouTube thường ra ngang — đổi lại được. Kết quả AI học
  video mẫu được giữ lại khi chuyển sang trang khác rồi quay về.
- **Kênh tự chạy đặt được cảm xúc giọng và tốc độ đọc** — bước *Phong cách & đăng* có thêm *Cảm xúc giọng đọc* (kể cả độ trầm,
  nút «Dùng giọng nữ trầm») và *Tốc độ đọc*: đặt một lần, mọi video của kênh đọc đúng như vậy. *Tạo video hàng loạt* cũng có
  thêm *Tốc độ đọc*. Kênh đã tạo trước đây vẫn đọc bình thường.
- **Sửa lỗi** — kéo *Tốc độ đọc* ở Đạo diễn AI quá +99% thì bấm Tạo video bị báo lỗi; giờ nhận đủ khoảng của thanh kéo, từ -50%
  đến +100%.

## Có gì mới ở bản 1.7.5 (09/12/2026)

- **Học video mẫu — xem video đang hot rồi làm video mới** — *Đạo diễn AI → Video mẫu*: dán link YouTube (video thường hoặc
  Shorts), hoặc tải lên video TikTok, Facebook đã tải về máy. AI chỉ ra cách mở đầu giữ chân, bố cục từng đoạn, nhịp, phong cách,
  vì sao video hút người xem và gợi ý 3 hướng làm mới, rồi viết kịch bản **mới** theo đúng công thức đó. Lời và hình hoàn toàn
  mới, không chép video gốc. Cần khoá Gemini (miễn phí).
- **Chọn cảm xúc, độ trầm, tốc độ đọc ngay lúc tạo video** — *Đạo diễn AI* và *Tạo video hàng loạt* có thêm phần *Cảm xúc giọng
  đọc* (kể cả độ trầm) và tốc độ đọc áp cho cả video; trước đây Đạo diễn AI chỉ chỉnh được tốc độ nghe thử. Ô *Tạo nhanh* ở Tổng
  quan có ô chọn cảm xúc, trong đó có «Trầm ấm · giọng hạ thấp» hợp với Phật pháp.
- **Chế độ gọn cho người mới** — bật *Chế độ gọn* ở góc dưới thanh bên trái: thanh bên chỉ còn các mục chính và các xưởng hợp
  với loại nội dung bạn chọn lúc cài đặt ban đầu. Tắt đi là hiện lại đủ.

## Có gì mới ở bản 1.7.4 (08/12/2026)

- **Sửa lỗi: chọn giọng tiếng Anh mà video vẫn ra tiếng Việt** — video làm bằng thứ tiếng khác giờ luôn được đọc bằng giọng
  đúng thứ tiếng đó, kể cả giọng dự phòng; đổi giọng người kể là cả video đổi theo. *Đạo diễn AI* có thêm ô *Ngôn ngữ video*,
  và iCast nhắc ngay dưới ô chọn giọng khi giọng không hợp với ngôn ngữ của video.
- **Giọng nữ trầm, chỉnh độ trầm cho mọi giọng** — thanh *Độ trầm của giọng* trong phần *Cảm xúc giọng đọc* hạ giọng xuống
  từng nửa cung mà không đổi tốc độ đọc, hợp với *Phật pháp & Đạo lý*. Đang chọn giọng nữ thì bấm **Dùng giọng nữ trầm** là xong.
- **Nhiều kênh YouTube, nhiều email** — *Tài khoản & kết nối → Kênh YouTube*: thêm được nhiều kênh từ nhiều email Google và
  đặt kênh mặc định. Mỗi *Kênh tự chạy* chọn đăng lên kênh nào; video đăng lên YouTube được khai đúng ngôn ngữ của video.

## Có gì mới ở bản 1.7.3 (04/12/2026)

- **Sửa lỗi Windows: «Xuất gói hỗ trợ» chạy lại được** — nút ở *Cài đặt → Dữ liệu và sao lưu* và ở trang báo lỗi bị hỏng trên
  Windows, nay đã xuất được file gửi người hỗ trợ. Thư viện nhạc nền cũng trả đúng đường dẫn trên Windows.

## Có gì mới ở bản 1.7.2 (04/12/2026)

- **Sửa lỗi: lời tiếng Việt không còn bị mất dấu** — khi khoá Gemini miễn phí hết lượt mô hình chính trong ngày, AI dự phòng
  hay viết kịch bản, lời đọc, bảng phân cảnh bằng tiếng Việt không dấu khiến giọng đọc đọc sai. Đã sửa tận gốc.

## Có gì mới ở bản 1.7.1 (04/12/2026)

- **AI Agent làm được các tính năng mới** — ứng dụng AI (Claude, Cursor, Codex, n8n…) nối với iCast qua *Cài đặt → Kết nối
  AI Agent* giờ có 22 lệnh: đọc hội thoại nhiều giọng, lồng tiếng tự động một video sang ngôn ngữ khác (giữ nhạc nền), dựng
  bảng phân cảnh từ một ý tưởng rồi vẽ ảnh và xuất video.
- **Bảng phân cảnh viết đúng tiếng Việt có dấu** — khi máy chủ Gemini bận, AI dự phòng có lúc viết lời không dấu hoặc trả kết
  quả hỏng; iCast giờ tự hỏi lại thay vì để giọng đọc đọc sai.
- **Video từ ảnh: tự dọn ảnh đã tải lên** — xoá video làm từ ảnh của bạn là xoá luôn bản ảnh tải lên (ảnh trong video vẫn còn
  nguyên); ảnh tải lên không dùng cho video nào được dọn khi mở iCast.

## Có gì mới ở bản 1.7.0 (04/12/2026)

- **Bảng phân cảnh kéo thả, nhân vật đồng nhất** — trong *Workflow* có thêm khối **Bối cảnh** và **Đạo cụ / con vật**: nối
  vào cảnh nào thì cảnh đó được vẽ theo đúng ảnh mẫu, nên nhân vật, nơi chốn, đồ vật giống nhau ở mọi cảnh. Nút *AI dựng
  bảng* biến một ý tưởng thành bảng có sẵn nhân vật, bối cảnh, các cảnh và dây nối; *Vẽ ảnh cả bảng* vẽ hết ảnh còn thiếu;
  mỗi cảnh vẽ 1–4 phương án để chọn. Dùng Muse AI hoặc Google Flow bằng tài khoản miễn phí (mỗi ảnh khoảng 1–2 phút).
- **Lồng tiếng tự động: AI nghe, dịch và đọc lại** — tải video lên, chọn ngôn ngữ: AI nghe lời gốc, dịch từng câu đúng mốc
  thời gian (sửa lại từng câu được), đọc bằng giọng bản xứ và gắn phụ đề. Video không lời thì AI xem hình rồi viết lời
  thuyết minh. Có bộ lọc AI tách giọng gốc ra, giữ lại nhạc nền và tiếng động (lần đầu tải bộ lọc 64 MB).
- **Hội thoại nhiều giọng trong Voice Studio** — viết mỗi lượt lời một dòng dạng `Tên: lời nói` — mỗi vai đọc bằng một giọng
  riêng (kể cả giọng biểu cảm và giọng nhân bản), mỗi vai nói một thứ tiếng cũng được. Ra một file có quãng nghỉ giữa các
  lượt và phụ đề ghi tên vai.
- **Làm video từ ảnh của chính bạn** — ô *Tạo nhanh* ở Tổng quan nhận 1–20 ảnh: mỗi ảnh là một cảnh, AI nhìn ảnh để viết lời
  kể, rồi làm thành ảnh chuyển động 3D (miễn phí) hoặc video AI. Dùng đúng ảnh của bạn, không vẽ lại.
- **Kho AI miễn phí** — một trang liệt kê mọi nguồn AI không mất tiền mà iCast dùng được — viết kịch bản, giọng đọc, vẽ ảnh,
  làm video, bài hát: nguồn nào đang dùng, giới hạn ra sao, bấm một nút để đặt làm mặc định hoặc đi tới đúng chỗ thêm tài
  khoản miễn phí.
- **Giọng nhân bản đọc được tiếng Anh** — giọng nhân bản của bạn giờ đọc được cả tiếng Việt lẫn tiếng Anh, và được giữ
  nguyên khi đặt *Ngôn ngữ video* là tiếng Anh.
- **Sáng tác bài hát bằng AI (thử nghiệm)** — ở *Khớp khẩu hình*: gõ ý tưởng, AI viết lời rồi hát thành bài có nhạc đệm, đưa
  thẳng sang làm MV. Chạy trên máy chủ miễn phí của Hugging Face nên không có tài khoản thì chỉ được khoảng 1 bài mỗi ngày;
  thêm tài khoản Hugging Face miễn phí để có nhiều lượt hơn.
- **Sửa lỗi trên Windows** — clip tự quay và ảnh khung đầu kéo vào cảnh của Workflow giờ gắn được đúng.
- **Giọng ✨ Biểu cảm tự hiện khi có khoá Gemini** (từ bản 1.6.1) — đã dán khoá Gemini miễn phí là 30 giọng Gemini biểu cảm (vui, buồn, thì
  thầm, hào hứng…) có ngay trong mọi ô chọn giọng, ở nhóm *Gemini (Google) ✨ Biểu cảm*. Không phải thêm model ở Cài đặt nữa.
- **Chọn ngôn ngữ video: Anh, Nhật, Hàn, Trung…** (từ bản 1.6.1) — ô *Ngôn ngữ video* ở Tạo nhanh, Tạo video hàng loạt và Kênh tự chạy: AI
  viết lời, tiêu đề, phụ đề bằng ngôn ngữ đó, giọng đọc tự đổi sang giọng bản xứ. Ý tưởng vẫn gõ tiếng Việt được. Phụ đề tiếng
  Nhật, Trung, Thái tự xuống dòng gọn trong khung.
- **Kết nối nhiều Trang Facebook** (từ bản 1.6.1) — dán một mã truy cập là iCast thêm mọi Trang bạn quản lý; lúc đăng bài và trong Kênh tự chạy
  chọn Trang nào nhận bài.
- **Nhắc khi nguồn ảnh không giữ được mặt nhân vật** (từ bản 1.6.1) — chọn nhân vật mà AI tạo hình là ảnh miễn phí thì iCast báo ngay, kèm nút
  đổi sang Google Flow hoặc Muse AI để nhân vật giống nhau ở mọi cảnh.
- **Kết nối AI Agent (MCP & API)** (từ bản 1.6.0) — Claude Code, Claude Desktop, Cursor, Codex, VS Code, n8n… gọi thẳng iCast:
  tạo ảnh / video bằng Muse và Google Flow, đọc giọng, lồng tiếng, làm video podcast. Bật ở Cài đặt, bấm Chép rồi dán vào là
  dùng; mỗi khoá có giới hạn video / ảnh mỗi ngày.
- **Muse trả lời bằng chữ thì tự nhắc làm luôn** (từ bản 1.6.0) — khi Muse viết «brief» hay hỏi lại thay vì làm video, iCast
  nhận ra và nhắn «làm luôn» trong cùng cuộc trò chuyện, không còn chờ vài phút rồi báo lỗi.

## iCast làm được gì

### Muse Studio — video & ảnh giữ nguyên nhân vật

20 phong cách, mỗi dòng prompt ra một video; gắn ảnh nhân vật / sản phẩm bằng thẻ `@image1` hoặc tên tự đặt (`@luna`) để giữ đúng
mặt, đúng sản phẩm. **Xưởng Skill** viết kịch bản dài 8–20 phút theo skill bạn nạp, duyệt từng ảnh rồi mới làm video, cuối cùng
dựng phim có lời kể. Nhiều tài khoản Muse chạy song song, hết lượt tự chuyển tài khoản; mỗi tài khoản đặt được proxy và trình duyệt
riêng.

![Muse Studio](anh/muse-studio.jpg)

### Google Flow — ảnh + video hàng loạt bằng tài khoản Google

Ảnh Nano Banana giữ người mẫu, sản phẩm, bối cảnh theo từng ô ảnh tham chiếu riêng, rồi biến ảnh thành clip có tiếng bằng tín dụng của tài khoản
Google. Tải cả lô thành ZIP hoặc chép thẳng vào thư mục trên máy.

![Google Flow](anh/google-flow.jpg)

### Tạo video hàng loạt

Mỗi dòng ý tưởng ra một video hoàn chỉnh (dọc 9:16, ngang 16:9, vuông 1:1): kịch bản, giọng đọc, hình, phụ đề, nhạc. Hàng đợi
chạy nền, video lỗi bấm một nút là làm lại cả loạt.

![Tạo video hàng loạt](anh/hang-loat.jpg)

### Workflow — phim nhân vật kéo thả

Nối các khối Nhân vật · Cảnh · Giọng đọc · Nhạc nền · Phụ đề · Ghép video trên bảng: nhân vật cử động, tự nói thoại, giữ mặt qua
mọi cảnh. Chọn cách quay mỗi cảnh: Google Flow, Muse, Hugging Face (miễn phí) hoặc model trả phí.

![Workflow](anh/workflow.jpg)

**Bảng phân cảnh đồng nhất** (từ bản 1.7.0): thêm khối Bối cảnh, Đạo cụ / con vật rồi nối vào các cảnh — AI vẽ cảnh nào cũng đúng
nhân vật, đúng nơi chốn. Gõ một ý tưởng, bấm *AI dựng bảng* là có cả bảng; bấm *Vẽ ảnh cả bảng* là có đủ ảnh, mỗi cảnh chọn
trong 1–4 phương án.

![Bảng phân cảnh đồng nhất](anh/bang-phan-canh.jpg)

### Và còn nữa

Video bán hàng từ link Shopee / TikTok Shop · Truyện thành video theo chương · Kênh tự chạy (tự nghĩ ý tưởng, tự làm, tự đăng
đúng giờ) · Xưởng tự động · Đạo diễn AI (học cả video mẫu đang hot) · Phật pháp & Đạo lý · Khớp khẩu hình / MV ca sĩ AI · Lồng tiếng video · Sóng nhạc
Podcast · Audio Lab & phụ đề · Giọng đọc 70+ ngôn ngữ · Tạo ảnh AI · Thư viện nhân vật. Chi tiết từng xưởng:
[HUONG-DAN.md](HUONG-DAN.md).

## Cập nhật bản mới

Đang dùng bản nào: mở iCast, xem dòng *Phiên bản* ngay dưới chữ iCast PRO ở góc trên bên trái (từ bản 1.7.8; bản cũ hơn xem ở
*Cài đặt → Giới thiệu & cà phê*).

Tải bộ cài mới ở trên rồi **cài đè** lên bản cũ — bộ cài tự tắt iCast đang chạy. Video, dự án, khoá, tài khoản và key kích hoạt
được giữ nguyên (dữ liệu nằm ở `%LOCALAPPDATA%\iCast\storage`, ngoài thư mục cài đặt). Muốn chắc ăn: trước khi cập nhật vào
*Cài đặt → Dữ liệu & sao lưu → Sao lưu ngay*.

## Gặp lỗi?

- **Mở iCast chờ hơi lâu:** lần đầu (hoặc sau cập nhật) cần vài chục giây để chuẩn bị, các lần sau chỉ vài giây.
- **Cửa sổ iCast không tự mở:** mở Edge hoặc Chrome, vào địa chỉ `http://localhost:3000`.
- **Gỡ cài đặt:** *Settings → Apps* → tìm **iCast Pro** → *Uninstall*. Video và dữ liệu của bạn vẫn được giữ lại.
- **Cần người xem giúp:** *Cài đặt → Dữ liệu & sao lưu → Xuất gói hỗ trợ*, rồi gửi file `.zip` đó cho tác giả (khoá trong đó đã
  được che). Thanh **Nhật ký** ở đáy màn hình ghi mọi việc iCast đang làm — bấm *Sao chép* khi cần báo lỗi.

## Tác giả

**Mr. Điện** — góp ý, báo lỗi, muốn thêm tính năng: nhắn qua [Facebook](https://www.facebook.com/dienmoc86) ·
Kênh [YouTube](https://www.youtube.com/@aiconnhangheo)

Thấy iCast hữu ích thì bấm **Cà phê** ở thanh bên trái trong app để ủng hộ tác giả.

---

Repo này chỉ chứa bộ cài và hướng dẫn, không có mã nguồn. iCast Pro là phần mềm độc lập, không liên kết với Muse, Meta hay
Google; bạn tự chịu trách nhiệm tuân thủ điều khoản của các dịch vụ đó và chỉ dùng ảnh, video mà bạn có quyền sử dụng. Danh sách
thư viện mã nguồn mở và mô hình AI iCast dùng (kèm giấy phép) nằm trong file **THIRD_PARTY_NOTICES.md** trong thư mục cài đặt.
