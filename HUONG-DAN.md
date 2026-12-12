# Hướng dẫn dùng iCast Pro

[← Về trang tải iCast Pro](README.md) · Cài đặt & kích hoạt trên Windows: xem [README](README.md#cài-đặt-trên-windows) · Mac (chip Apple và chip Intel): [HUONG-DAN-MAC.md](HUONG-DAN-MAC.md)

Viết theo bản **1.7.9** (12/12/2026). Đang dùng bản nào: xem dòng *Phiên bản* dưới chữ iCast PRO ở góc trên bên trái.

Nội dung giống trang **Hướng dẫn** ngay trong iCast (thanh bên trái). Mỗi xưởng có: dùng khi nào, các bước, và mẹo.

## Mục lục

- [Muse Studio](#muse-studio)
- [Google Flow](#google-flow)
- [Tạo clip Veo](#tạo-clip-veo)
- [Tạo video hàng loạt](#tạo-video-hàng-loạt)
- [Video bán hàng](#video-bán-hàng)
- [Workflow](#workflow)
- [Truyện thành video](#truyện-thành-video)
- [Xưởng tự động](#xưởng-tự-động)
- [Đạo diễn AI](#đạo-diễn-ai)
- [Phật pháp & Đạo lý](#phật-pháp--đạo-lý)
- [Khớp khẩu hình](#khớp-khẩu-hình)
- [Lồng tiếng video](#lồng-tiếng-video)
- [Tạo ảnh AI](#tạo-ảnh-ai)
- [Nhân vật](#nhân-vật)
- [Kênh tự chạy](#kênh-tự-chạy)
- [Tài khoản & kết nối](#tài-khoản--kết-nối)
- [Phong cách video](#phong-cách-video)
- [Podcast](#podcast)
- [Audio Lab](#audio-lab)
- [Voice Studio](#voice-studio)
- [Thư viện](#thư-viện)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)

## Muse Studio

**Dùng khi:** Bạn muốn video/ảnh giữ nguyên nhân vật làm thẳng trên tài khoản Muse, hoặc video dài 8–20 phút theo đúng skill bạn đã huấn luyện (ví dụ lịch sử người que).

1. Tạo video & ảnh: chọn 1 trong 20 phong cách, mỗi dòng prompt ra một video; ảnh nhân vật/sản phẩm gắn thẻ @image1, @image2 (hoặc đặt tên ảnh rồi gõ @luna — gõ @ là hiện gợi ý) để giữ đúng mặt, đúng sản phẩm.
2. Xưởng Skill: bấm “Nạp skill” (file .md/.txt/.docx/.zip hoặc dán chữ), nhập chủ đề, chọn độ dài, thêm ảnh nhân vật cần khoá cứng → “Viết kịch bản theo skill”.
3. Bảng cảnh: “Vẽ ảnh” cho các cảnh → xem từng ảnh, Duyệt / Vẽ lại / Sửa prompt / Thay bằng ảnh của bạn. Chỉ ảnh đã duyệt mới được làm video.
4. “Làm video” cho cảnh đã duyệt — video mở đầu đúng bằng ảnh đó. Xong bấm “Dựng phim có lời kể” để iCast đọc giọng, thêm phụ đề, nhạc nền.

> 💡 Có nhiều tài khoản thì đặt “Chạy cùng lúc” 2–3 ở Tài khoản & kết nối: mỗi tài khoản một cửa sổ trình duyệt làm riêng, nhiều video cùng lúc (mỗi tài khoản vẫn làm từng yêu cầu một nên không chèn lệch cảnh). Muốn mỗi tài khoản một IP thì gán proxy ở mục Mạng và trình duyệt cũng tại đó. Muse báo lỗi dịch vụ thì tự thử lại 2 lần. Hết lượt ở mọi tài khoản thì hàng đợi tự tạm dừng, giữ nguyên các mục.

## Google Flow

**Dùng khi:** Bạn có tài khoản Google (Gmail) và muốn làm ảnh, video hàng loạt bằng lượt / tín dụng của chính tài khoản đó — không tốn tiền API, nhiều tài khoản tự xoay vòng như Muse.

1. Bấm nút tài khoản ở góc phải → “Thêm tài khoản (đăng nhập)”: iCast mở một cửa sổ Chrome riêng, bạn đăng nhập Google rồi bấm Kiểm tra. Thêm bao nhiêu tài khoản cũng được.
2. Thêm ảnh tham chiếu vào từng ô riêng: Người mẫu, Sản phẩm, Bối cảnh, Phong cách (có ảnh nào thêm ảnh đó), dán mỗi dòng một prompt hoặc bấm AI gợi ý prompt, chọn tỉ lệ và số ảnh rồi bấm Bắt đầu.
3. Muốn có video: bật “Tạo video từ ảnh” → “Tài khoản Google Flow”, chọn số giây, độ nét — ảnh vừa tạo làm khung mở đầu, Google làm clip có tiếng. Lô cũ thì bấm “Tạo video cả lô”.
4. Tải ZIP cả lô (ảnh + video + prompt Veo 3), hoặc chọn Thư mục lưu để iCast chép thẳng vào máy.

![Google Flow: bốn ô ảnh tham chiếu](anh/google-flow.jpg)

> 💡 Clip 4 giây 720p tốn khoảng 12 tín dụng; video Google làm hỏng được hoàn tín dụng. Ô “Video làm cùng lúc” (2 là vừa) cho mỗi tài khoản làm vài video song song — lô nhanh gấp đôi. Dùng Gmail phụ: Google có thể tạm chặn khi làm quá dồn dập.

## Tạo clip Veo

**Dùng khi:** Bạn chỉ cần biến một danh sách mô tả (kèm ảnh nếu có) thành các clip ngắn — không cần dựng phim, lồng tiếng.

1. Chọn “Làm video bằng”: Tài khoản Google Flow (tín dụng tài khoản Google, tự xoay vòng) hoặc Khoá Gemini API (trả tiền theo clip).
2. Có ảnh thì thêm ảnh: “Khung mở đầu” để video chạy tiếp từ ảnh, hoặc “Giữ chủ thể” (tối đa 3 ảnh) để giữ người mẫu / sản phẩm.
3. Chọn khung dọc / ngang, độ nét, số giây (3–15), dán mỗi dòng một cảnh (tiếng Anh cho kết quả tốt nhất) rồi bấm Tạo.
4. Video hiện dần bên phải; dòng lỗi bấm làm lại riêng, xong tải ZIP hoặc mở thư mục lưu.

> 💡 Hết tín dụng ở mọi tài khoản thì lô tự tạm dừng, giữ nguyên các dòng — thêm tài khoản ở trang Google Flow rồi bấm Chạy tiếp.

## Tạo video hàng loạt

**Dùng khi:** Bạn có sẵn nhiều ý tưởng và muốn ra nhiều video cùng lúc.

1. Gõ mỗi ý tưởng một dòng vào ô Prompt, hoặc bấm “Mẫu prompt” để chọn ý tưởng có sẵn.
2. Chọn phong cách hình, giọng đọc, tốc độ đọc, cảm xúc giọng (kể cả độ trầm), số cảnh, khung hình (dọc 9:16 cho TikTok, Reels) và “AI tạo hình”: miễn phí, Muse AI hoặc API trả phí.
3. Bấm “Tạo & chạy” — mỗi dòng thành một video trong hàng đợi ở giữa màn hình.
4. Bấm vào một video để xem, tải về, tạo lại hoặc làm gói đăng bài.

> 💡 Có video lỗi thì bấm “Tạo lại video lỗi” — chạy lại tất cả trong một lần bấm.

## Video bán hàng

**Dùng khi:** Bạn bán hàng hoặc làm tiếp thị liên kết (Shopee, TikTok Shop) và cần video giới thiệu sản phẩm.

1. Dán link sản phẩm (mỗi dòng một link) rồi bấm lấy thông tin, hoặc thêm sản phẩm thủ công và tải ảnh lên.
2. Chọn mẫu kịch bản: Review, Quay sản phẩm, Người giới thiệu, Đời thường hoặc Cận cảnh.
3. Chọn thời lượng, giọng đọc và số video cho mỗi sản phẩm.
4. Bấm tạo — AI xem ảnh, viết lời quảng cáo, dựng video có phụ đề và lời kêu gọi mua.

> 💡 Shopee đôi khi chặn đọc link tự động. Khi đó cứ tải ảnh sản phẩm lên và gõ tên, giá — kết quả vẫn như vậy.

## Workflow

**Dùng khi:** Bạn muốn làm phim nhân vật thật — nhân vật cử động, diễn, tự nói thoại, giữ nguyên khuôn mặt qua mọi cảnh (kiểu Google Flow).

1. Chọn “Mẫu” → Phim hài 2 nhân vật hoặc Vlog 1 nhân vật, để “Kiểu video” là Phim nhân vật.
2. Nối khối Nhân vật (đã có ảnh trong mục Nhân vật) vào các cảnh có mặt họ — cảnh nào nhắc tên nhân vật thì bấm “Tự nối nhân vật”; mỗi cảnh ghi diễn xuất + một câu thoại + ai nói.
3. Chọn cách quay mỗi cảnh: kéo clip tự quay vào cảnh (miễn phí), hoặc chọn “Model quay phim” ngay trong Cài đặt workflow — Google Flow (tín dụng tài khoản Google), Hugging Face (miễn phí), Muse AI hay model trả phí.
4. Bấm “Chạy” — iCast kiểm tra trước (cảnh thiếu nhân vật, khối chưa nối) rồi ghép phụ đề, nhạc, tiêu đề. Cảnh chưa ưng thì sửa rồi bấm “Tạo lại cảnh này”.

> 💡 Chưa có gì trong tay? Bấm “AI dựng bảng”, gõ một ý tưởng là có cả bảng (nhân vật, bối cảnh, đạo cụ, các cảnh), rồi “Vẽ ảnh cả bảng” để mọi cảnh đúng nhân vật, đúng nơi chốn. Bật “Nối tiếp” cho cảnh sau để phim liền mạch hơn.

## Truyện thành video

**Dùng khi:** Bạn có một truyện dài và muốn chuyển thành loạt video theo từng chương.

1. Tạo dự án mới, tải file truyện lên (Word, PDF, EPUB, TXT…) hoặc dán chữ vào.
2. iCast tự chia chương, tìm nhân vật và vẽ ảnh nhân vật.
3. Mở từng chương, bấm chạy để phân cảnh, đọc giọng, vẽ hình và dựng video.
4. Chưa ưng cảnh nào thì sửa lời hoặc ảnh rồi dựng lại riêng cảnh đó.

> 💡 Mỗi nhân vật trong truyện có thể có giọng đọc riêng — chỉnh trong phần nhân vật của dự án.

## Xưởng tự động

**Dùng khi:** Bạn muốn máy tự nghĩ nội dung và tự làm video, không phải viết gì.

1. Chọn nguồn: “Ý tưởng đang hot” (điều người Việt đang tìm trên YouTube) hoặc một chuyên mục báo.
2. Chọn số video (1–10), số cảnh, phong cách hình và giọng đọc.
3. Bấm “Bắt đầu sản xuất” rồi cứ để đó.
4. Video xong có sẵn gói đăng bài: ảnh bìa có tít và chữ đăng cho TikTok, Reels, Shorts, YouTube.
5. Gói đăng bài tự viết theo ngôn ngữ của video (video tiếng Anh ra chữ tiếng Anh). Muốn tiếng khác thì chọn ở ô “Ngôn ngữ chữ đăng”, dặn thêm AI giọng văn / hashtag, sửa tít trên bìa hoặc bấm khung hình khác làm bìa.

> 💡 Tắt app giữa chừng cũng không sao — mở lại là xưởng làm tiếp.

## Đạo diễn AI

**Dùng khi:** Bạn có một ý tưởng (hoặc một video mẫu đang hot) và muốn xem, sửa kịch bản trước khi dựng.

1. Gõ ý tưởng, chọn một ý tưởng hot, chọn bài báo ở chế độ Tin tức, hoặc dán link video YouTube ở chế độ Video mẫu để AI học cách làm.
2. Chọn khung hình: dọc 9:16 cho TikTok, Reels, Shorts; ngang 16:9 cho YouTube; vuông 1:1. Chế độ Video mẫu tự chọn theo video gốc.
3. Bấm viết kịch bản — AI chia thành các cảnh, mỗi cảnh có lời đọc và mô tả hình.
4. Sửa, thêm, bớt cảnh tuỳ ý rồi chọn giọng đọc, tốc độ đọc và cảm xúc giọng.
5. Bấm tạo video.

> 💡 Chế độ Tin tức giữ đúng nội dung bài báo và ghi nguồn, không bịa thêm. Chế độ Video mẫu chỉ học cách làm, lời và hình là sáng tác mới.

## Phật pháp & Đạo lý

**Dùng khi:** Bạn làm video pháp thoại, kinh, lời dạy với âm thanh thiền và hình ảnh thanh tịnh.

1. Chọn bài mẫu có sẵn hoặc dán nội dung của bạn.
2. Chọn giọng đọc, âm thanh nền, hình nền, kiểu phụ đề và khung hình.
3. Bấm tạo — video có phụ đề chạy theo lời đọc.

> 💡 Giọng trầm, đọc chậm hơn một chút sẽ hợp với nội dung thiền.

## Khớp khẩu hình

**Dùng khi:** Bạn có ảnh một nhân vật và muốn nhân vật đó nói, giảng bài, hoặc hát bài của bạn (tự sáng tác, làm bằng Suno) thành MV.

1. Tải ảnh thấy rõ mặt, nhìn gần thẳng — hoặc chọn nhân vật trong thư viện.
2. Tải file âm thanh (hoặc gõ lời để iCast đọc), chọn kiểu: Nói chuyện, Giảng bài hoặc Hát.
3. Chọn Hát: iCast nghe bài, tìm điệp khúc. Chọn “Cả bài” hoặc “Đoạn hook” 15–45 giây; dán lời gốc để chữ karaoke chuẩn.
4. Chọn công cụ (bài hát: cái có nhãn “Hát tốt”), rồi bấm “Tạo video khớp khẩu hình”.

> 💡 Nhạc dạo không tốn lượt. Đoạn nào chưa ưng: mở video, bấm “Quay lại” ở đúng đoạn đó.

## Lồng tiếng video

**Dùng khi:** Bạn có video sẵn và muốn lồng tiếng sang ngôn ngữ khác, thay giọng gốc bằng giọng AI, hoặc thêm lời thuyết minh cho video không lời.

1. Tải video lên.
2. Chọn cách viết lời: “AI dịch & lồng tiếng” (AI nghe lời gốc rồi dịch từng câu đúng mốc thời gian), “AI xem video, viết lời” (cho video không lời), hoặc “Tự gõ lời”.
3. Xem lại và sửa từng câu, chọn giọng đọc; muốn giữ nhạc nền mà bỏ giọng cũ thì bật “Lọc bớt giọng gốc, giữ nhạc nền”.
4. Bấm “Lồng tiếng và xuất video” — từng câu được đặt đúng chỗ, kèm phụ đề. Phụ đề che hình thì chọn “Cỡ chữ phụ đề” Nhỏ (hoặc To cho dễ đọc), hay tắt “In phụ đề lên video”.

> 💡 Lời càng gọn càng khớp hình; câu quá dài sẽ bị đọc nhanh. Lọc giọng gốc mất thêm khoảng 1–2 lần thời lượng video.

## Tạo ảnh AI

**Dùng khi:** Bạn cần ảnh minh hoạ, ảnh bìa hoặc ảnh nhân vật.

1. Gõ mô tả bằng tiếng Việt, mỗi dòng một ảnh.
2. Chọn phong cách và khung hình (dọc, ngang, vuông).
3. Bấm tạo — ảnh hiện dần bên dưới, tải về hoặc dùng làm ảnh nhân vật.

> 💡 Nhờ AI viết lại mô tả cho chi tiết hơn — ảnh đẹp hơn rõ rệt.

## Nhân vật

**Dùng khi:** Bạn muốn một nhân vật (người dẫn, nhân vật truyện, linh vật) trông giống nhau ở mọi cảnh, mọi video.

1. Tạo nhân vật: đặt tên, tải ảnh chân dung để AI tự mô tả ngoại hình, hoặc tự viết mô tả.
2. Chọn giọng đọc riêng cho nhân vật nếu muốn.
3. Khi tạo video (hàng loạt, Workflow), chọn nhân vật này — iCast giữ nguyên ngoại hình ở mọi cảnh.

> 💡 Mô tả càng cụ thể (tuổi, tóc, trang phục, màu sắc) thì các cảnh càng giống nhau.

## Kênh tự chạy

**Dùng khi:** Bạn muốn có kênh tự chạy: mỗi ngày máy tự nghĩ ý tưởng, tự làm video và tự đăng đúng giờ.

1. Bấm “Tạo kênh”, mô tả chủ đề và khán giả (bấm “AI gợi ý” để xem thử ý tưởng).
2. Chọn nguồn ý tưởng (AI theo chủ đề, đang hot, tin tức, hoặc danh sách prompt của bạn).
3. Đặt số video mỗi ngày, giờ đăng, ngày trong tuần.
4. Ở bước Phong cách & đăng: chọn phong cách, giọng đọc, tốc độ đọc, cảm xúc giọng (muốn giọng nữ trầm thì bấm “Dùng giọng nữ trầm”) và nơi đăng (YouTube/Facebook cần kết nối ở Tài khoản & kết nối), rồi bật kênh.

> 💡 Lịch chỉ chạy khi iCast đang mở — để máy bật, iCast tự làm trước giờ đăng khoảng 1 tiếng.

## Tài khoản & kết nối

**Dùng khi:** Bạn muốn video AI chuyển động thật, ảnh đẹp hơn, chạy nhiều video hơn mỗi ngày, hoặc tự đăng lên YouTube/Facebook.

1. Video AI & ảnh xịn: tạo khoá fal.ai, nạp ít tiền, dán khoá → “Lưu & kiểm tra”, đặt hạn mức chi tiêu.
2. Ảnh nhanh, giữ đúng nhân vật: dán khoá Pollinations (khoảng 130 đ mỗi ảnh) — khỏi chờ 45 giây mỗi ảnh.
3. Hugging Face (miễn phí, không cần thẻ): thêm mã truy cập để quay Phim nhân vật và Khớp khẩu hình.
4. Thêm khoá Gemini từ nhiều tài khoản Google để không bị hết hạn mức miễn phí.
5. Nhiều tài khoản Muse: mục Mạng và trình duyệt để bật VPN (file WireGuard .conf), dán danh sách proxy gán cho cả loạt tài khoản, chọn trình duyệt chạy Muse. Không bắt buộc, để nguyên thì Muse chạy bằng mạng của máy và trình duyệt iCast tự chọn.
6. YouTube: làm theo 5 bước tạo khoá OAuth rồi bấm “Kết nối YouTube”. Facebook: dán một mã truy cập là iCast thêm mọi Trang bạn quản lý, lúc đăng chọn Trang nào cũng được.

> 💡 Đã đặt hạn mức chi tiêu thì không bao giờ tiêu lố: vượt hạn mức, cảnh đó tự dùng bản miễn phí.

## Phong cách video

**Dùng khi:** Bạn muốn video trông chuyên nghiệp như kênh lớn: phụ đề nhảy chữ, tít mở đầu, nhạc nền, chuyển cảnh mượt, logo kênh.

1. Chọn kiểu phụ đề (karaoke, chữ to kiểu TikTok, ô màu…) và màu chữ đang đọc.
2. Chọn cảm xúc nhạc nền hoặc để máy tự chọn theo kịch bản; tải nhạc riêng nếu có.
3. Chọn kiểu chuyển cảnh, độ mạnh chuyển động ảnh; bật logo, thẻ mở đầu / thẻ kết của kênh.
4. Bấm “Xem thử video có tiếng”, ưng thì “Lưu phong cách” — mọi video từ giờ dùng phong cách này.

> 💡 Video đã làm xong vẫn đổi được: ở Tạo video hàng loạt bấm “Dựng lại theo phong cách mới” — giữ nguyên kịch bản, ảnh, giọng, chỉ mất vài chục giây.

## Podcast

**Dùng khi:** Bạn muốn biến file âm thanh (podcast, bài giảng, nhạc) thành video có sóng nhạc chuyển động.

1. Tải file âm thanh lên.
2. Chọn kiểu sóng nhạc, màu, vị trí và ảnh nền.
3. Bấm tạo video. Có thêm công cụ cắt, ghép và đổi khung hình.

> 💡 Khung dọc 9:16 hợp TikTok, Reels; khung ngang 16:9 hợp YouTube.

## Audio Lab

**Dùng khi:** Bạn cần làm sạch âm thanh: lọc tiếng ồn, tách giọng khỏi nhạc, tự hạ nhạc khi có lời, làm phụ đề tự động.

1. Chọn công cụ cần dùng.
2. Tải file âm thanh hoặc video lên.
3. Bấm xử lý, nghe thử rồi tải về.

> 💡 Lọc ồn trước rồi mới làm phụ đề — phụ đề sẽ chính xác hơn.

## Voice Studio

**Dùng khi:** Bạn muốn chuyển văn bản thành giọng nói — tiếng Việt, Anh, Hàn, Nhật, Trung và hơn 70 ngôn ngữ khác — để tải về hoặc gắn vào video.

1. Dán văn bản (tới 50.000 ký tự). Để “Tự nhận” thì iCast nhận ra ngôn ngữ và chọn sẵn giọng bản xứ của tiếng đó.
2. Bấm “Nghe thử” để chọn giọng và tốc độ, rồi bấm “Đọc thành giọng nói”. Văn bản dài được đọc ở nền, có thanh tiến độ.
3. Tải file âm thanh và phụ đề .srt, hoặc gắn bản đọc vào một đoạn video.

> 💡 Giọng bản xứ của Edge là miễn phí. Với tiếng Việt còn có giọng nhân bản của bạn và bảng sửa cách đọc tên riêng, từ viết tắt.

## Thư viện

**Dùng khi:** Bạn muốn tìm lại mọi video, âm thanh đã làm ở mọi xưởng, hoặc xem ổ đĩa còn bao nhiêu chỗ.

1. Xem mọi thành phẩm theo từng xưởng.
2. Bấm vào một mục để xem, tải về hoặc làm gói đăng bài.
3. Vào “Dọn dẹp” để xoá file tạm, file thừa và lấy lại dung lượng.

> 💡 Dọn dẹp chỉ xoá file tạm và file không còn dùng — video thành phẩm vẫn giữ nguyên.

## Câu hỏi thường gặp

### Cho Claude, Cursor, Codex, n8n… dùng iCast thế nào? (Kết nối AI Agent)

Cài đặt, Kết nối AI Agent: bật công tắc, iCast tự tạo khoá riêng. Chọn ứng dụng Claude Code, Claude Desktop, Cursor, Codex, VS Code hoặc n8n, bấm Chép rồi dán đoạn cấu hình. Agent có 22 lệnh: tạo ảnh, video bằng Muse và Google Flow, ảnh thành video, nối tiếp, ghép phim, đọc giọng kể cả giọng nhân bản và hội thoại nhiều giọng, lồng tiếng tự động (AI dịch hoặc AI thuyết minh), video podcast, dựng bảng phân cảnh từ một ý tưởng rồi vẽ ảnh và ra video. Mỗi khoá có giới hạn video và ảnh mỗi ngày, mặc định 30 video 100 ảnh, sửa ngay dưới khoá. Mặc định chỉ chính máy này gọi được; n8n trong Docker hay máy khác thì bật Cho máy khác trong mạng gọi.

### Sao lưu, khôi phục và chuyển iCast sang máy khác thế nào?

Vào Cài đặt, Dữ liệu và sao lưu, bấm Sao lưu ngay. iCast gói video, dự án, khoá và cài đặt thành một file zip trong thư mục Tải về. Tắt Kèm video ảnh âm thanh để có bản gọn. Trong file có khoá của bạn nên đừng gửi cho người khác. Khôi phục hoặc chuyển máy: bấm Khôi phục từ file sao lưu, chọn file zip, rồi tắt và mở lại iCast. Dữ liệu đang có không bị xoá mà được giữ lại ở thư mục riêng. Máy mới cần key kích hoạt riêng. Cần người hỗ trợ: bấm Xuất gói hỗ trợ, gửi file zip gồm nhật ký và thông tin máy, khoá đã được che.

### Làm MV ca sĩ AI từ ảnh và bài hát thế nào? Có miễn phí không?

Vào Khớp khẩu hình, tải ảnh ca sĩ và file bài hát, chọn kiểu nội dung Hát. iCast nghe bài, tìm câu hát và điệp khúc, cắt cảnh đúng nhịp, đổi khung toàn trung cận, chạy chữ karaoke. Chọn Cả bài hoặc Đoạn hook 15 đến 45 giây cho TikTok, Reels. Dán lời gốc, từ Suno thì giữ nguyên Verse, Chorus, để chữ đúng từng chữ. Có file giọng hát tách riêng, Suno Get Stems Vocals, thì tải thêm để môi khớp chuẩn hơn. Miễn phí: thêm tài khoản Hugging Face ở Tài khoản và kết nối, mỗi tài khoản có lượt riêng mỗi ngày. Trả phí: khoá fal.ai cho chất lượng cao hơn. Chỉ đoạn có lời hát mới tính lượt hoặc tiền, nhạc dạo không tốn.

### Làm phim nhân vật (nhân vật cử động, nói thoại) có cách nào miễn phí không?

Có hai cách không tốn tiền API. Cách 1 Google Flow: thêm và đăng nhập tài khoản Google ở trang Google Flow, rồi trong Cài đặt workflow chọn Model quay phim là Google Flow, hoặc bật Dùng Google Flow để quay video AI ở Tài khoản và kết nối. iCast tự quay bằng tín dụng của tài khoản (gói Google AI Pro khoảng 1000 tín dụng mỗi tháng, clip 4 giây khoảng 12 tín dụng), nhân vật tự nói, hết tín dụng tự chuyển tài khoản. Vẫn có thể tự quay trên Flow rồi kéo clip vào cảnh. Cách 2 Hugging Face: vào Tài khoản và kết nối, thêm mã truy cập Hugging Face, bật Dùng Hugging Face để quay Phim nhân vật. Mỗi tài khoản khoảng 4 clip mỗi ngày, chất lượng thấp hơn model trả phí.

### Muốn phim nhân vật đẹp nhất thì dùng gì, tốn bao nhiêu?

Gắn khoá Gemini có bật thanh toán để dùng Gemini Omni Flash, khoảng 0,07 USD mỗi giây ở 720p, một phim 4 cảnh 6 giây khoảng 1,7 USD. Hoặc khoá fal.ai với Kling O3 khoảng 0,11 USD mỗi giây. Nhớ nâng hạn mức chi tiêu mỗi video ở Tài khoản và kết nối.

### Vì sao mỗi ảnh mất khoảng 45 giây? Làm sao cho nhanh hơn?

iCast đang dùng nguồn vẽ ảnh FLUX miễn phí, nguồn này chỉ cho mỗi máy vẽ 1 ảnh mỗi 45 giây, nên video 5 cảnh mất khoảng 4 phút cho phần hình. Muốn nhanh hơn và giữ đúng nhân vật: vào Tài khoản và kết nối, mục Pollinations, tạo khoá sk_ tại enter.pollinations.ai rồi dán vào, kiểm tra khoá không tốn tiền. Ảnh FLUX.2 khoảng 130 đồng mỗi ảnh, trả bằng pollen đã nạp hoặc pollen miễn phí nhận qua nhiệm vụ trên trang Pollinations. Tắt đi thì ảnh quay về nguồn miễn phí. Muốn ảnh đẹp hơn nữa: bật thanh toán cho khoá Google để dùng Gemini Image, hoặc dùng khoá fal.ai.

### Chọn AI tạo hình riêng cho từng mục được không?

Được. Ô AI tạo hình có ở Tạo video hàng loạt, Đạo diễn AI, Xưởng tự động, Kênh tự chạy, Workflow, Video bán hàng khi bật cảnh AI, Tạo ảnh AI, Nhân vật và Phật pháp. Để Theo cài đặt chung thì dùng nguồn mặc định ở Tài khoản và kết nối. Chọn Miễn phí thì chắc chắn không tốn tiền. Chọn Muse AI, Google Flow hoặc một API trả phí thì chỉ lần đó dùng nguồn ấy, không đổi cài đặt chung, và không vượt hạn mức chi tiêu đã đặt. Nguồn còn mờ là chưa kết nối. Riêng Phật pháp mặc định luôn vẽ ảnh miễn phí.

### Vì sao video báo “đã đọc bằng giọng dự phòng”?

Dịch vụ giọng đọc đôi lúc từ chối một đoạn, ví dụ Edge quá tải hoặc Gemini hết lượt miễn phí. Thay vì để video hỏng, iCast đọc lại một lần rồi mới đổi sang giọng cùng giới tính của dịch vụ còn lại, Edge đổi sang Gemini và ngược lại. Việc này áp dụng cho video theo cảnh, Phật pháp, Podcast, Lồng tiếng và Khớp khẩu hình. Muốn đúng giọng đã chọn thì tạo lại sau ít phút. Giọng dự phòng Gemini chỉ dùng được khi máy đã có khoá Gemini.

### Khoá Gemini dùng để làm gì?

Gemini là AI khuyên dùng của iCast: viết kịch bản, xem ảnh và video để chọn ảnh bìa và viết chữ đăng bài, gợi ý ý tưởng hot, chấm điểm video và mở 30 giọng đọc Gemini. Khoá miễn phí lấy tại aistudio.google.com/apikey rồi dán vào Tài khoản và kết nối, mục Khoá Gemini. Thêm khoá từ nhiều tài khoản Google để không bị hết lượt.

### AI chạy trên máy là gì, có nên tải không?

Module AI chạy trên máy (mô hình Qwen3.5 viết không cần mạng) hiện chỉ có ở bản cho máy Mac, bản Windows chưa có. Trên Windows iCast viết kịch bản bằng Gemini miễn phí: thêm vài khoá Gemini hoặc tài khoản Google để không bị hết lượt. Xem khoá chạy tốt không ở Cài đặt, Kiểm tra hệ thống.

### Workflow có những khối nào, chỉnh tham số ở đâu?

Kéo khối từ bảng bên trái vào bảng vẽ. AI biên kịch: gõ ý tưởng, chọn số cảnh và giọng văn, bấm Viết cảnh là các cảnh hiện ra để sửa. Khối tham số cắm vào Ghép video, mỗi loại một cổng màu: Giọng đọc (giọng, tốc độ), Nhạc nền (tâm trạng, bài cụ thể nghe thử được, âm lượng, tự nhỏ khi có lời), Phụ đề (kiểu chữ có ảnh xem trước, vị trí, cỡ, màu), Hình ảnh và chuyển động (phong cách ảnh, 3D), Chuyển cảnh và mở đầu, Thương hiệu kênh (logo, tên kênh, thẻ mở đầu, thẻ kết). Bấm vào khối để chỉnh ở bảng bên phải. Chỉ đổi nhạc, phụ đề, chuyển cảnh, thương hiệu rồi bấm Chạy thì iCast chỉ dựng lại video, không đọc giọng hay vẽ ảnh lại. Ctrl hoặc Cmd Z hoàn tác, C và V sao chép, D nhân bản, nút Sắp xếp tự xếp gọn. Cần bảng vẽ rộng hơn thì bấm Toàn màn hình ở góc trên bảng vẽ, bấm Esc để thoát, hoặc thu gọn danh sách khối bên trái, ẩn cột cài đặt bên phải. Khi thu nhỏ để xem toàn cảnh, mỗi khối hiện tên lớn dễ đọc. Bấm đúp vào một khối để phóng tới khối đó và mở phần cài đặt.

### Muốn tự sửa video như CapCut thì làm sao?

Dùng Trình dựng: ở trang video bấm Sửa trong Trình dựng, ở Thư viện bấm nút Trình dựng trên video, hoặc mở mục Trình dựng ở thanh bên. Video làm theo cảnh mở ra mỗi cảnh một clip, lời đọc đi kèm, phụ đề và tiêu đề sửa được, nhạc nền riêng. Có timeline nhiều lớp, cắt, tách, đổi tốc độ, keyframe, chuyển cảnh, hiệu ứng, chỉnh màu. Muốn xoá logo trên video của bạn: chọn clip, bấm Xoá logo, khoanh vùng logo bằng chuột, chọn Lấp nền hoặc Làm mờ. Lần đầu Trình dựng hỏi một thư mục để lưu dự án. Dựng xong bấm Xuất rồi Gửi về iCast, bản mới hiện trong Thư viện. Cần Chrome hoặc Edge; đang xem bằng Safari thì iCast tự mở bằng Chrome hoặc Edge có trên máy.

### Video bị lỗi thì làm gì?

Mở video đó và bấm Tạo lại. Ở Tạo video hàng loạt có nút Tạo lại video lỗi để chạy lại tất cả video lỗi. Vẫn lỗi thì mở thanh Nhật ký ở đáy màn hình xem lý do và vào Cài đặt Kiểm tra hệ thống.

### Tắt app giữa chừng có mất việc không?

Không mất thành phẩm. Video đã xong vẫn còn nguyên, video đang chờ sẽ tự chạy tiếp khi mở lại. Bước đang chạy dở lúc tắt được đánh dấu lỗi, bấm Tạo lại là xong. Xưởng tự động cũng tự làm tiếp.

### Ổ đĩa sắp đầy, dọn thế nào?

Vào Thư viện, Dọn dẹp. iCast liệt kê file tạm, file tải lên không dùng tới và file thừa kèm dung lượng, bạn chọn rồi xoá. Video thành phẩm không bị đụng tới. Muốn xoá hẳn một video thì xoá ở chính mục đó trong Thư viện.

### Giọng “✨ Biểu cảm” nằm ở đâu?

Giọng biểu cảm là 30 giọng Gemini của Google: đọc vui, buồn, thì thầm, hào hứng theo ô Cảm xúc. Chỉ cần máy đã có khoá Gemini miễn phí ở Tài khoản và kết nối là các giọng này tự hiện trong mọi ô chọn giọng, ở nhóm Gemini (Google) có dấu Biểu cảm, kéo xuống dưới nhóm Edge. Ở ô Cảm xúc có sẵn nút Đổi sang giọng Gemini biểu cảm. Giọng Edge và giọng nhân bản chỉ đổi được nhịp đọc nhanh chậm, không diễn cảm xúc.

### Làm video tiếng Anh, Nhật, Hàn… thế nào?

Ở ô Tạo nhanh trang Tổng quan, Tạo video hàng loạt, Kênh tự chạy và Đạo diễn AI có ô Ngôn ngữ video. Chọn ngôn ngữ ở đó thì AI viết lời, tiêu đề, phụ đề bằng ngôn ngữ ấy và giọng đọc tự đổi sang giọng bản xứ; ý tưởng bạn vẫn gõ tiếng Việt được. Chỉ đổi giọng đọc sang giọng tiếng Anh mà không chọn ngôn ngữ thì lời vẫn là tiếng Việt (giọng đa ngữ đọc được cả tiếng Việt) — iCast nhắc ngay dưới ô giọng, bấm Làm video bằng tiếng Anh để đổi. Gói đăng bài và YouTube cũng ghi đúng ngôn ngữ của video.

### Kết nối nhiều Trang Facebook được không?

Được. Vào Tài khoản và kết nối, mục Facebook: dán một mã truy cập người dùng và để trống ô ID Trang, iCast thêm mọi Trang bạn đang quản lý. Muốn thêm Trang của tài khoản Facebook khác thì bấm Thêm Trang khác và dán mã của tài khoản đó. Một Trang được đặt làm mặc định; lúc đăng bài và trong Kênh tự chạy bạn chọn Trang nào nhận bài.

### Học video kênh đối thủ rồi làm video mới (xào lại) thế nào?

Vào Đạo diễn AI, chọn chế độ Video mẫu. Dán link video YouTube (video thường hoặc Shorts, để công khai) hoặc bấm Tải video lên với video TikTok, Facebook đã tải về máy, ghi thêm bạn muốn học gì rồi bấm Phân tích video. Khoảng 20 đến 60 giây, AI chỉ ra kiểu mở đầu giữ chân, bố cục từng đoạn kèm mốc thời gian, nhịp và phong cách, vì sao video hút người xem, chỗ còn yếu, và gợi ý 3 hướng làm video mới. Chọn một hướng hoặc tự gõ chủ đề, chọn ngôn ngữ video rồi bấm Tạo kịch bản (khung hình tự đặt theo video mẫu: Shorts thì dọc 9:16, video thường thì ngang 16:9, đổi được): AI viết theo đúng công thức đó nhưng lời và hình hoàn toàn mới, không chép nội dung video gốc nên không bị tính là đăng lại. Cần khoá Gemini. AI xem tối đa 20 phút đầu (file tải lên 15 phút); file chỉ dùng để phân tích rồi xoá.

### Nhiều chức năng quá, người mới nên bắt đầu từ đâu?

Bật Chế độ gọn ở góc dưới thanh bên trái: thanh bên chỉ còn các mục chính (Tổng quan, Thư viện, Tài khoản và kết nối, Kho AI miễn phí, Đạo diễn AI, Tạo video hàng loạt, Kênh tự chạy) cùng xưởng hợp với loại nội dung bạn chọn lúc thiết lập lần đầu, ví dụ Phật pháp và Đạo lý. Tắt công tắc là hiện lại đủ các mục. Cách nhanh nhất để ra video đầu tiên: gõ một câu ý tưởng vào ô Tạo nhanh ở trang Tổng quan rồi bấm Tạo video.

### Kết nối nhiều kênh YouTube, nhiều email được không?

Được (từ bản 1.7.4). Vào Tài khoản và kết nối, mục Kênh YouTube, bấm Thêm kênh khác rồi chọn email Google khác trong cửa sổ đăng nhập (hoặc chọn kênh khác của cùng email). Nếu app OAuth còn ở chế độ Thử nghiệm, email đó phải có trong mục Test users. Một kênh được đặt làm mặc định; lúc đăng bài và trong Kênh tự chạy bạn chọn kênh nào nhận bài. Các kênh dùng chung một khoá OAuth thì dùng chung hạn mức đăng mỗi ngày của khoá đó.

### Muốn giọng nữ trầm cho bài giảng Phật pháp, đạo lý?

Chọn một giọng nữ (Hoài My, giọng VieNeu nữ, giọng Gemini nữ…), rồi trong ô Cảm xúc giọng đọc kéo Độ trầm của giọng về -2 (hoặc bấm Dùng giọng nữ trầm). Có ở Phật pháp & Đạo lý, Voice Studio, Lồng tiếng video, Đạo diễn AI, Tạo video hàng loạt, Kênh tự chạy và cài đặt giọng của từng video; ô Tạo nhanh ở Tổng quan có sẵn lựa chọn Trầm ấm, giọng hạ thấp. Hạ quá -3 nghe dễ méo. Muốn thêm cảm xúc thật thì dùng giọng Gemini với cảm xúc Giảng pháp trầm ấm.

### Dùng VPN, proxy hoặc trình duyệt riêng cho tài khoản Muse thế nào?

Từ bản 1.7.9. Vào Tài khoản và kết nối, phần Muse, mục Mạng và trình duyệt có ba ô.

![Mạng và trình duyệt của tài khoản Muse](anh/mang-trinh-duyet.jpg)

- **VPN:** nạp file cấu hình WireGuard đuôi .conf của nhà cung cấp VPN bạn đang dùng rồi gạt công tắc, iCast nối ngay trong phần mềm, chỉ cửa sổ Muse đi qua, mạng của máy không đổi. VPN không nối được thì iCast giữ cửa sổ Muse lại chứ không tự cho ra mạng của máy.
- **Proxy:** dán cả danh sách proxy, mỗi dòng một proxy, iCast chia lần lượt cho các tài khoản đã chọn rồi kiểm tra IP một lượt. Tài khoản có proxy riêng thì dùng proxy riêng, còn lại theo VPN hoặc proxy chung.
- **Trình duyệt:** chọn Chrome, Edge, Brave, Cốc Cốc hay trình duyệt nhân Chromium khác trên máy, hoặc tải Chromium riêng của iCast. Mỗi tài khoản một hồ sơ riêng, không chung cookie với nhau. Đổi trình duyệt thì iCast chép phiên đăng nhập sang.

**Bật VPN từng bước**

1. Vào trang quản lý của nhà cung cấp VPN bạn đang dùng, chọn kiểu WireGuard, chọn nước Muse đã mở rồi tải file cấu hình (đuôi `.conf`).
2. Trong iCast bấm ô **VPN** → **Chọn file .conf** → **Nạp cấu hình**.
3. Gạt công tắc bật VPN. iCast nối, hỏi IP rồi báo nước ra mạng; không ra được thì không bật.

**Gán proxy cho cả loạt tài khoản**

1. Bấm ô **Proxy**, dán nguyên danh sách, mỗi dòng một proxy. Proxy SOCKS5 thì thêm `socks5://` ở đầu dòng.
2. Tích các tài khoản cần gán rồi bấm **Gán cho … tài khoản**.
3. Bấm **Kiểm tra IP**. Proxy nào hỏng báo ngay dưới tài khoản đó.

![Gán proxy cho nhiều tài khoản Muse](anh/proxy-muse.jpg)

Muốn đặt riêng cho một tài khoản: bấm **⋯** trên thẻ của nó, chọn **Mạng và trình duyệt riêng**.

iCast không bán VPN hay proxy. Dùng chúng để vào dịch vụ chưa mở ở nước mình có thể trái điều khoản của Meta, và Muse vẫn có thể chặn theo khu vực của tài khoản. Nên làm thử một video trước khi chạy cả loạt.

### Làm sao để nhân vật giống nhau giữa các cảnh?

Tạo nhân vật trong mục Nhân vật: tải ảnh mẫu lên hoặc bấm Vẽ chân dung, kèm mô tả ngoại hình cụ thể. Khi tạo video, chọn nhân vật đó và chọn AI tạo hình là Google Flow hoặc Muse AI, hai nguồn này nhìn ảnh mẫu nên giữ đúng khuôn mặt, quần áo ở mọi cảnh mà không tốn tiền API. Ảnh miễn phí FLUX không nhìn được ảnh mẫu, chỉ giữ theo lời tả nên mặt có thể đổi; khi đó iCast hiện lời nhắc kèm nút đổi sang nguồn giữ được mặt.

### Bảng phân cảnh kéo thả: làm sao để nhân vật, bối cảnh, đạo cụ giống nhau ở mọi cảnh?

Vào Workflow, bấm AI dựng bảng, gõ một ý tưởng hoặc dán cả câu chuyện, chọn số cảnh. AI tách ra nhân vật, bối cảnh, đạo cụ và từng cảnh rồi nối dây sẵn thành một bảng mới. Bấm Vẽ ảnh cả bảng: AI vẽ chân dung nhân vật, ảnh bối cảnh, đạo cụ, rồi ảnh từng cảnh. Mỗi cảnh nhìn ảnh của các khối đang nối vào nó nên nhân vật và nơi chốn giống nhau ở mọi cảnh. Muốn chọn kỹ hơn: bấm vào một cảnh, chọn 1 đến 4 phương án, bấm AI vẽ ảnh cảnh rồi bấm Dùng ảnh này ở phương án ưng ý. Tự dựng bảng cũng được: kéo khối Bối cảnh, Đạo cụ con vật ở nhóm Giữ đồng nhất vào bảng, tải ảnh của bạn lên hoặc để AI vẽ từ mô tả, rồi kéo dây từ khối đó vào các cảnh cần nó. Cần nguồn ảnh nhìn được ảnh mẫu: Muse AI hoặc Google Flow, đều dùng tài khoản miễn phí. Ảnh miễn phí FLUX không nhìn ảnh mẫu nên chỉ giống theo lời tả. Mỗi ảnh mất khoảng một đến hai phút. Xong bấm Chạy để ra video.

### Lồng tiếng video sang ngôn ngữ khác, hoặc thuyết minh cho video không lời thế nào?

Vào Lồng tiếng video, tải video lên rồi chọn cách viết lời. AI dịch và lồng tiếng: chọn ngôn ngữ đích, AI nghe lời gốc, dịch từng câu đúng mốc thời gian, bạn sửa lại từng câu được rồi bấm Lồng tiếng và xuất video; iCast đọc bằng giọng bản xứ, khớp từng câu vào đúng chỗ và gắn phụ đề. Bật Lọc bớt giọng gốc, giữ nhạc nền để AI tách lời nói cũ ra, chỉ còn nhạc và tiếng động; lần đầu tải bộ lọc 64 MB, bước lọc mất thêm khoảng một đến hai lần thời lượng video, máy yếu thì lâu hơn; nhạc nền có người hát thì phần hát cũng bị lọc. AI xem video, viết lời: dành cho video không có lời, AI nhìn hình rồi viết lời thuyết minh theo ý bạn dặn. Phụ đề tự co theo khung hình video; thấy chữ che hình thì chọn Cỡ chữ phụ đề Nhỏ trước khi xuất, hoặc tắt In phụ đề lên video. Video dịch dài tối đa 40 phút, video thuyết minh tối đa 20 phút. Cần khoá Gemini.

### Đọc hội thoại nhiều người, mỗi người một giọng thế nào?

Voice Studio, chọn Hội thoại nhiều giọng. Viết mỗi lượt lời một dòng dạng Tên: lời nói. iCast tự nhận ra từng vai, ngôn ngữ vai đó nói và gợi ý sẵn giọng bản xứ xen kẽ nữ nam; bạn đổi giọng từng vai được, kể cả giọng biểu cảm Gemini và giọng nhân bản của bạn, bấm nút nghe thử cạnh từng vai. Bấm Đọc hội thoại là ra một file có quãng nghỉ giữa các lượt và phụ đề ghi tên vai. Mỗi vai nói một thứ tiếng khác nhau cũng được, ví dụ hội thoại Việt Anh để học ngoại ngữ.

### Tôi có sẵn ảnh, muốn iCast làm thành video thì làm sao?

Trang Tổng quan, ô Tạo nhanh: bấm Ảnh của bạn hoặc kéo thả 1 đến 20 ảnh vào. Mỗi ảnh là một cảnh theo đúng thứ tự bạn xếp. AI nhìn từng ảnh để viết lời kể bằng ngôn ngữ video đã chọn, bạn gõ thêm ý muốn kể cũng được. Chọn Ảnh chuyển động 3D miễn phí, ảnh có chiều sâu và máy quay lia nhẹ, hoặc Video AI để ảnh cử động thật. iCast dùng đúng ảnh của bạn, không vẽ lại. Cần khoá Gemini để AI nhìn ảnh.

### Giọng nhân bản của tôi đọc tiếng Anh được không?

Được. Giọng nhân bản VieNeu đọc được tiếng Việt và tiếng Anh: nó hiện trong Voice Studio khi chọn tiếng Anh, và được giữ nguyên khi bạn chọn Ngôn ngữ video là tiếng Anh. Tiếng Anh nghe rõ nhưng còn chút chất giọng Việt của người thu mẫu. Các ngôn ngữ khác như Nhật, Hàn, Trung thì giọng nhân bản chưa đọc được, iCast tự đổi sang giọng bản xứ.

### Nhờ AI sáng tác cả bài hát (có người hát) rồi làm MV được không?

Được. Vào Khớp khẩu hình, bấm Sáng tác bài hát bằng AI. Gõ ý tưởng, bấm AI viết lời, sửa tên bài, lời và phong cách nhạc, chọn giọng nữ, nam hoặc song ca và độ dài, rồi bấm Sáng tác bài hát. Bài xong nghe thử ngay, tải MP3, hoặc bấm Làm MV với bài này để đưa thẳng sang làm MV ca sĩ AI. Đây là bản thử nghiệm. Bài hát do mô hình ACE-Step chạy trên máy chủ miễn phí của Hugging Face: không có tài khoản thì chỉ được khoảng một bài mỗi ngày và có lúc phải chờ; thêm tài khoản Hugging Face miễn phí ở Tài khoản và kết nối thì được nhiều lượt hơn. Báo hết lượt thì chờ hôm sau hoặc thêm tài khoản rồi bấm Thử lại.

### iCast dùng được những AI miễn phí nào? Xem và bật ở đâu?

Mở trang Kho AI miễn phí ở menu bên trái. Trang này liệt kê mọi nguồn AI không mất tiền mà iCast hỗ trợ sẵn, chia theo việc: viết kịch bản, giọng đọc, vẽ ảnh, làm video, nhạc và bài hát. Mỗi nguồn ghi rõ dùng làm gì, giới hạn ra sao, đang dùng hay chưa thiết lập. Nguồn ảnh, video đã sẵn sàng thì bấm một nút để đặt làm mặc định; nguồn cần tài khoản thì có nút dẫn tới đúng chỗ thêm. iCast không tự đi tìm và thêm nguồn lạ trên mạng vì nguồn chưa kiểm chứng có thể lấy dữ liệu của bạn hoặc biến mất giữa chừng; nguồn mới đáng tin sẽ có trong bản cập nhật.

### Nút “Dừng” trên thanh trên cùng để làm gì?

Tạm dừng hàng đợi: không nhận việc mới, ví dụ khi cần máy rảnh để làm việc khác hoặc muốn sửa vài video trước khi dựng. Việc đang chạy vẫn làm cho xong. Bấm Chạy tiếp để các video đang chờ được dựng lần lượt. Trạng thái tạm dừng được giữ cả khi tắt mở lại app.

### Thanh “Nhật ký” ở đáy màn hình là gì?

Thanh Nhật ký cho biết máy đang làm gì: bắt đầu, xong từng bước, lỗi. Bấm vào để mở xem đầy đủ, Sao chép để gửi cho người hỗ trợ khi cần. Muốn gửi đầy đủ hơn: Cài đặt, Dữ liệu và sao lưu, Xuất gói hỗ trợ.

---

Góp ý, báo lỗi: nhắn **Mr. Điện** qua [Facebook](https://www.facebook.com/dienmoc86) · Kênh [YouTube](https://www.youtube.com/@aiconnhangheo)
