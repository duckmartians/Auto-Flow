<h1 align="center">Auto Flow: AI Video &amp; Image Automation Tool</h1>

<p align="center"><b>Tạo ảnh và video AI hàng loạt trên Google Flow - dán danh sách prompt, bấm Bắt đầu, kết quả tự lưu về máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/auto-flow-prompt-automati/lhcmnhdbddgagibbbgppakocflbnknoa"><img alt="Cài từ Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Th%C3%AAm%20v%C3%A0o%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/auto-flow/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/auto-flow/"><img alt="Auto Flow: Tự động hoá video &amp; ảnh AI hàng loạt trên Google Flow" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Tiện ích Chrome tự động hoá Google Flow: tạo hàng loạt video Veo 3.1, Omni Flash và ảnh Nano Banana từ danh sách prompt, có hàng chờ, kho nhân vật và tự tải về.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/auto-flow](https://duckspace.net/auto-flow/)**

---

## Bắt đầu

1. **Cài &amp; mở bảng điều khiển** - Thêm Auto Flow từ Chrome Web Store, bấm biểu tượng trên thanh công cụ (hoặc nút nổi trên trang Flow) - tiện ích mở một cửa sổ điều khiển riêng.
2. **Đăng nhập** - Đăng nhập Google để xác định gói, rồi đăng nhập Google Flow bằng tài khoản của bạn trên thẻ flow.google.com - tiện ích tự nhận phiên và hiện số credit.
3. **Dán prompt &amp; bấm Bắt đầu** - Dán prompt hoặc nhập .txt, chọn model, tỷ lệ khung, bấm Thêm hàng chờ rồi Bắt đầu. Kết quả về Downloads theo từng tác vụ.

[Cài từ Chrome Web Store](https://chromewebstore.google.com/detail/auto-flow-prompt-automati/lhcmnhdbddgagibbbgppakocflbnknoa) · [Xem video hướng dẫn](https://www.youtube.com/watch?v=bypemVBVOHo)

---

## Tính năng

Hai trang tạo - Flow Image và Flow Video - mỗi trang có bảng công việc và hàng chờ riêng, dùng chung kho ảnh và kho nhân vật.

### Flow Image - ảnh hàng loạt

Dán prompt hoặc nhập .txt, mỗi dòng một prompt hoặc tách theo dòng trống cho prompt nhiều dòng. Chọn model Nano Banana (2 Lite, 2.1, Pro), 5 tỷ lệ khung, số hàng chạy đồng thời và thời gian chờ. Bảng công việc hiện ảnh tham chiếu, kết quả, thời gian tạo; bấm ảnh để xem lớn hoặc mở thư mục.

<img alt="Auto Flow: Flow Image - ảnh hàng loạt" src="docs/screenshots/vi/flow-image.webp" width="760">

### Chất lượng, tham chiếu &amp; xoá logo

Đánh dấu 1K, 2K, 4K để tải đúng độ phân giải bạn cần. Tối đa 4 ảnh mỗi prompt và 10 ảnh tham chiếu mỗi dòng; chế độ Dùng cho tất cả hoặc Nối tiếp (dòng sau lấy kết quả dòng trước làm tham chiếu). Có seed, khoá seed và tự xoá logo Gemini trên ảnh trước khi lưu.

<img alt="Auto Flow: Chất lượng, tham chiếu &amp; xoá logo" src="docs/screenshots/vi/image-settings.webp" width="760">

### Flow Video - ba chế độ

Văn bản, Thành phần (video từ ảnh và nhân vật) và Đầu / Cuối. Ảnh đầu, cuối phân bổ tự động: chỉ ảnh đầu, 1 đầu - N cuối, N đầu - 1 cuối, nối tiếp 1:2→2:3, cặp đôi 1:2→3:4. Model Veo 3.1 (Fast, Lite, Lower, Quality) và Omni Flash; tải 720p, 1080p hoặc 4K, theo dõi % tiến độ từng video.

<img alt="Auto Flow: Flow Video - ba chế độ" src="docs/screenshots/vi/flow-video.webp" width="760">

### Thời lượng video ngẫu nhiên

Chọn một thời lượng cố định hoặc Ngẫu nhiên: hoàn toàn ngẫu nhiên (không lặp liền kề), theo công thức (số video mỗi độ dài, có xáo trộn mỗi vòng) hoặc theo thẻ `[4s]`, `{6s}`, `&lt;8s&gt;` ghi ngay trong prompt. Các độ dài có sẵn tuỳ model.

<img alt="Auto Flow: Thời lượng video ngẫu nhiên" src="docs/screenshots/vi/video-duration.webp" width="760">

### Kho ảnh tham chiếu

Kéo thả ảnh vào kho, đặt tên rồi để tiện ích tự gán ảnh vào dòng theo prompt: Theo từ khoá (gõ 3 ký tự đầu là khớp) hoặc Chính xác (đúng nguyên tên). Cột Đánh giá đặt tên và Cách gọi gợi ý nên gõ gì trong prompt; cũng có thể thả ảnh thẳng vào ô của từng dòng.

<img alt="Auto Flow: Kho ảnh tham chiếu" src="docs/screenshots/vi/library.webp" width="760">

### Kho nhân vật

Lưu nhân vật gồm ảnh, tính cách và giọng nói (giọng có sẵn nghe thử miễn phí, hoặc giọng tuỳ chỉnh tạo và nghe thử trên Flow), gọi bằng `@tên` trong prompt ở Flow Image và chế độ Thành phần. Nhân vật không có giọng tuỳ chỉnh được gửi như ảnh tham chiếu thường, nên nhanh và không tốn thêm lượt.

<img alt="Auto Flow: Kho nhân vật" src="docs/screenshots/vi/characters.webp" width="760">

### Hàng chờ nhiều tác vụ

Mỗi lần Thêm hàng chờ tạo một tác vụ với cấu hình riêng; đổi tên, sửa, đặt lại, tạm dừng, tiếp tục hoặc bỏ qua. Chạy lại dòng lỗi, chỉ chạy dòng đã chọn, lọc theo trạng thái, tự thử lại khi lỗi tạm thời. Xuất prompt ra tệp, sửa rồi nhập lại để tạo lại đúng các dòng đã đổi.

<img alt="Auto Flow: Hàng chờ nhiều tác vụ" src="docs/screenshots/vi/queue.webp" width="760">

### Đặt tên tệp &amp; thư mục

Lưu thẳng hoặc mỗi tác vụ một thư mục trong Downloads. Chọn kiểu đặt tên (số thứ tự, prompt, thời gian, ngày, tiền tố) hoặc tự ghép, chỉnh ký tự phân cách, độ dài, xem trước tên tệp. Hậu tố độ phân giải (_2K, _1080p, _4k…) tự thêm vào cuối tên.

<img alt="Auto Flow: Đặt tên tệp &amp; thư mục" src="docs/screenshots/vi/file-naming.webp" width="760">

### Nhật ký &amp; tài khoản Flow

Thanh trên hiện tài khoản Flow, hạng tài khoản và số credit còn lại; báo trước khi chọn 4K mà tài khoản không phải Ultra. Nhật ký ghi từng bước kèm giải thích lỗi dễ hiểu, sao chép hoặc tải TXT. Đóng bảng điều khiển thì lô vẫn chạy trong thẻ Flow; mở lại là phiên làm việc được khôi phục.

<img alt="Auto Flow: Nhật ký &amp; tài khoản Flow" src="docs/screenshots/vi/log.webp" width="760">

---

## Các gói

Gói chỉ trả cho công cụ tự động hoá - vẫn cần tài khoản Google Flow (Gemini Pro / Ultra) của bạn, và lượng tạo phụ thuộc vào tài khoản đó. Không tự gia hạn. Xem giá và thanh toán ngay trong tiện ích.

| Gói | Bao gồm |
|---|---|
| **Basic** | 1 luồng, 5 dòng prompt, 1 tác vụ · 1 ảnh / 1 video mỗi prompt · Video: Văn bản và Đầu / Cuối · Kho nhân vật, tự xoá logo Gemini |
| **Lite** | 10 luồng, không giới hạn prompt, 10 tác vụ · 4 ảnh / 4 video mỗi prompt · Mọi chế độ video và chế độ tham chiếu · Upscale ảnh 2K/4K, video 1080p/4K, tự thử lại lỗi · Chỉ dùng cho tiện ích (không gồm ứng dụng máy tính) |
| **Plus** | Mọi thứ của Lite · Dùng cả [G-Labs Studio](https://duckspace.net/g-labs-studio/) gói Plus: Grok, Meta AI, GPT Image 2, workflow, dựng video |
| **Max** | Mọi thứ của Plus · Hàng chờ không giới hạn, tối đa 1000 luồng · [G-Labs Studio](https://duckspace.net/g-labs-studio/) gói Max, gồm máy chủ MCP &amp; REST API |

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Cần cài sẵn** | Google Chrome |
| **Tài khoản** | Tài khoản Google có quyền dùng Google Flow + đăng nhập Google để xác định gói |
| **Quyền tiện ích** | Lưu trữ, tải xuống, đăng nhập Google; chỉ truy cập flow.google.com, máy chủ bản quyền và googleapis.com (đọc email) |
| **Ngôn ngữ** | 11 ngôn ngữ, gồm Tiếng Việt và English |
| **Phiên bản** | [Xem bản mới nhất trên Chrome Web Store](https://chromewebstore.google.com/detail/auto-flow-prompt-automati/lhcmnhdbddgagibbbgppakocflbnknoa) · Chrome tự cập nhật |

---

## Quyền truy cập và quyền riêng tư

| Quyền | Để làm gì |
|---|---|
| `storage`, `unlimitedStorage` | Lưu prompt, hàng chờ, kết quả, cài đặt và kho ảnh / nhân vật trong trình duyệt. Ảnh trong kho nằm trong tiện ích nên cần bỏ hạn mức 10 MB mặc định. |
| `downloads`, `downloads.open` | Lưu kết quả vào thư mục Downloads và mở tệp khi bạn bấm vào nó trong bảng kết quả. |
| `identity`, `identity.email` | Đăng nhập Google để tải gói của bạn. |
| `alarms` | Kiểm tra bản quyền định kỳ trong nền. |
| `flow.google.com` | Chạy bộ máy tạo ngay trong thẻ Flow bạn đã đăng nhập. |
| `glab.duckmartians.info` | Máy chủ bản quyền. |
| `www.googleapis.com` | Đọc email Google sau khi đăng nhập. |

Auto Flow không chạy mô hình AI nào. Tiện ích gửi prompt lên Google Flow bằng phiên đăng nhập của bạn và không bao giờ thu mật khẩu. Prompt, ảnh, video, hàng chờ và cài đặt nằm trong trình duyệt của bạn và đi thẳng tới Google Flow. Máy chủ bản quyền chỉ nhận email Google, token đăng nhập và một mã cài đặt ngẫu nhiên. Xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

---

## Nơi lưu dữ liệu

| Dữ liệu | Nơi lưu |
|---|---|
| Ảnh | Mặc định `Downloads/AutoFlow/Image`, mỗi tác vụ một thư mục con `Task_<thời điểm>` (hoặc lưu thẳng nếu bạn chọn) |
| Video | Mặc định `Downloads/AutoFlow/Veo`, cũng chia thư mục con theo tác vụ |
| Prompt, hàng chờ, kết quả, cài đặt, kho ảnh và nhân vật | Bộ nhớ của tiện ích trong trình duyệt (`chrome.storage.local`) |

Gỡ tiện ích thì dữ liệu trong trình duyệt bị xoá; các tệp đã tải về Downloads vẫn còn.

---

## Khắc phục sự cố

**Bấm Bắt đầu mà không chạy / báo cần đăng nhập Google để tải dữ liệu** - đăng nhập Google trong tiện ích, hoặc bấm **Làm mới trạng thái** để tải lại giới hạn của gói.

**Không mở được thẻ Google Flow** - mở `https://flow.google.com/` trong cùng trình duyệt, đăng nhập Google, rồi bấm Bắt đầu lại.

**Báo chưa đăng nhập Google Flow** - đăng nhập ở thẻ `flow.google.com`. Tiện ích tự nhận.

**Thẻ Flow không phản hồi** - tải lại (F5) thẻ `flow.google.com` rồi thử lại.

**Bản quyền đang dùng ở thiết bị khác** - mỗi tài khoản chạy trên một thiết bị tại một thời điểm. Đăng nhập lại để dùng tiếp ở đây.

**Đã tích 4K nhưng không chạy** - 4K cần tài khoản Google Flow Ultra. Bỏ tích 4K hoặc đăng nhập Flow bằng tài khoản Ultra.

**Flow trả về 403 hoặc báo gửi quá nhanh** - Flow giới hạn tạm thời. Giảm số luồng, đợi vài phút (hoặc đổi IP bằng VPN / proxy) rồi thử lại.

**Báo hết hạn mức ảnh / video trong ngày** - tài khoản Flow của bạn đã dùng hết hạn mức hôm nay. Giới hạn này đến từ gói Google, không phải từ Auto Flow.

**Chế độ bị khoá và bảng gói mở ra** - tính năng đó không có trong gói hiện tại. Nâng cấp từ huy hiệu gói ở thanh trên.

---

## Câu hỏi thường gặp

**Có dùng miễn phí được không?**<br>
Có - gói Basic: 1 luồng, 5 dòng prompt, 1 ảnh hoặc 1 video mỗi prompt, video ở chế độ Văn bản và Đầu / Cuối (720p). Muốn chạy hàng loạt thì cần Lite, Plus hoặc Max.

**Mua gói có được tạo không giới hạn không?**<br>
Không. Gói chỉ trả cho công cụ tự động hoá. Ảnh và video do tài khoản Google Flow (Gemini Pro / Ultra) của bạn tạo, tiêu credit và hạn mức của tài khoản đó.

**Tiện ích có tự tạo ảnh/video không?**<br>
Không. Auto Flow không chạy mô hình AI nào; nó gửi prompt lên Google Flow bằng phiên đăng nhập của bạn, như khi bạn tự thao tác. Tiện ích không thu mật khẩu.

**Đóng bảng điều khiển thì lô có dừng không?**<br>
Không. Lô chạy ngay trong thẻ Flow nên vẫn tiếp tục; mở lại bảng điều khiển là thấy phiên làm việc được khôi phục. Đừng đóng thẻ Flow khi đang chạy.

**Kết quả lưu ở đâu?**<br>
Trong thư mục Downloads của Chrome - lưu thẳng hoặc mỗi tác vụ một thư mục con, tên tệp theo mẫu bạn chọn. Nếu Chrome hỏi nơi lưu cho từng tệp, hãy tắt tuỳ chọn đó trong cài đặt tải xuống của Chrome.

**Cần gì để tải video 4K?**<br>
Cần gói Lite trở lên và tài khoản Google Flow Ultra. Nếu chọn 4K mà tài khoản không phải Ultra, tiện ích sẽ cảnh báo ngay trên thanh trên.

**Sửa prompt rồi tạo lại có phải nhập lại từ đầu?**<br>
Không. Bấm biểu tượng ở cột Prompt để xuất prompt ra tệp, sửa trong tệp rồi nhập lại: chỉ các dòng đã đổi nội dung mới về trạng thái chờ để tạo lại.

**Khác gì ứng dụng G-Labs Studio?**<br>
Auto Flow chỉ làm việc với Google Flow, một tài khoản. [G-Labs Studio](https://duckspace.net/g-labs-studio/) (gồm trong Plus/Max) thêm Grok, Meta AI, GPT Image 2, workflow, dựng video, MCP &amp; REST API…

**Dữ liệu của tôi đi đâu?**<br>
Prompt, ảnh, video, hàng chờ và cài đặt nằm trong trình duyệt của bạn và đi thẳng tới Google Flow. Máy chủ bản quyền chỉ nhận email Google, token đăng nhập và một mã cài đặt ngẫu nhiên. Xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**Xem giá và thanh toán ở đâu?**<br>
Xem giá và mua ngay trong tiện ích (bấm Nâng cấp ở thanh trên). Gói kích hoạt trên tài khoản bạn đăng nhập; bấm Làm mới trạng thái sau 1-3 phút.

**Một tài khoản dùng mấy máy?**<br>
Một thiết bị tại một thời điểm - đăng nhập ở nơi khác thì phiên cũ tự đăng xuất.

**Hết hạn gói thì sao?**<br>
Gói không tự gia hạn. Hết hạn thì tiện ích về gói Basic; dữ liệu trong trình duyệt vẫn giữ nguyên.

**Có hoàn tiền không?**<br>
Có, trong 24 giờ đầu sau khi thanh toán - hãy dùng gói Basic để kiểm tra trước. Chi tiết ở [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi).

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng

---

## Công cụ khác

- [G-Labs Studio](https://duckspace.net/g-labs-studio/)
- [Auto Vids](https://duckspace.net/auto-vids/)
- [Auto Vibes](https://duckspace.net/auto-vibes/)
- [Auto Pics](https://duckspace.net/auto-pics/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Auto Flow là công cụ độc lập, không liên kết và không được Google tài trợ hoặc xác nhận. Google, Google Flow, Veo, Nano Banana và Gemini là thương hiệu của Google LLC. Bạn tự chịu trách nhiệm tuân thủ điều khoản của Google Flow.</sub>
