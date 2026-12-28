# Auto Flow: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/auto-flow](https://duckspace.net/auto-flow/)

---

## Lần chạy đầu tiên

1. **Bấm biểu tượng Auto Flow trên thanh công cụ** (hoặc nút nổi trên trang Flow). Tiện ích mở một cửa sổ điều khiển riêng.
2. **Đăng nhập với Google** trong tiện ích để tải gói của bạn. Huy hiệu ở thanh trên hiện gói đang dùng.
3. **Đăng nhập Google Flow** ở thẻ `flow.google.com` mà tiện ích mở ra. Thanh trên hiện trạng thái đăng nhập Flow, số credit còn lại và hạn của token.
4. **Chọn Flow Ảnh hoặc Flow Video**, rồi chọn mô hình, tỷ lệ khung và số ảnh hoặc video mỗi prompt.
5. **Dán prompt hoặc nhập tệp `.txt`**: mỗi dòng một prompt, hoặc tách prompt nhiều dòng bằng một dòng trống.
6. **Bấm Bắt đầu.** Kết quả lưu vào thư mục Downloads, mỗi tác vụ một thư mục con. Bấm vào kết quả trong bảng để mở tệp.

Giữ thẻ Flow mở khi đang chạy. Bạn có thể đóng cửa sổ điều khiển: lô vẫn chạy tiếp và phiên làm việc được khôi phục khi mở lại.

---

## Đăng nhập và chọn gói

Auto Flow cần hai lần đăng nhập: đăng nhập Google trong tiện ích để tải gói, và đăng nhập Google Flow bằng tài khoản Google của bạn. Ảnh và video do *chính tài khoản Flow của bạn* tạo, theo credit và hạn mức của tài khoản đó. Gói chỉ trả cho công cụ tự động hoá, không có nghĩa là tạo không giới hạn, và không tự gia hạn.

| | **Basic** | **Lite** | **Plus** | **Max** |
|---|---|---|---|---|
| Số luồng | 1 | 10 | 10 | tới 1000 |
| Số dòng prompt | 5 | Không giới hạn | Không giới hạn | Không giới hạn |
| Tác vụ trong hàng chờ | 1 | 10 | 10 | Không giới hạn |
| Ảnh / video mỗi prompt | 1 | 4 | 4 | 4 |
| Chế độ video | Văn bản + Khung đầu/cuối | Tất cả | Tất cả | Tất cả |
| Chế độ tham chiếu | Chỉ thêm tay | Tất cả | Tất cả | Tất cả |
| Nâng cấp ảnh 2K/4K, video 1080p/4K | Không | Có | Có | Có |
| Tự thử lại khi lỗi | Không | Có | Có | Có |
| Kho nhân vật, xoá dấu Gemini | Có | Có | Có | Có |
| Ứng dụng máy tính G-Labs Studio | Không | Không | Plus | Max (gồm Webhook API) |

- **Cách mua:** trong tiện ích, bấm huy hiệu gói ở thanh trên rồi chọn **Nâng cấp**. Xem giá và thanh toán ngay tại đó. Gói kích hoạt trên tài khoản Google bạn đăng nhập; bấm **Làm mới trạng thái** sau 1-3 phút.
- Nâng Plus lên Max giữa kỳ chỉ tính phần chênh theo số ngày còn lại.
- **Mỗi lúc một thiết bị:** đăng nhập ở thiết bị khác thì phiên cũ bị đăng xuất.
- Video 4K cần gói Lite trở lên **và** tài khoản Google Flow Ultra.
- Hoàn tiền trong 24 giờ sau khi thanh toán, xem [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi). Hãy thử gói Basic miễn phí trước.

---

## Các trang

### 🖼 Flow Ảnh

Tạo ảnh hàng loạt trên Google Flow. Chọn mô hình, tỷ lệ khung và tối đa 4 ảnh mỗi prompt; có seed và khoá seed. Gắn ảnh tham chiếu theo từng dòng hoặc từ kho, gọi nhân vật bằng `@tên`, và tích các độ phân giải cần tải (1K / 2K / 4K).

### 🎬 Flow Video

Tạo video Veo hàng loạt theo ba chế độ: **Văn bản → Video**, **Thành phần** (video từ ảnh tham chiếu và nhân vật) và **Khung đầu / cuối**. Ảnh đầu và cuối có thể tự chia: 1 đầu - N cuối, N đầu - 1 cuối, nối chuỗi 1:2 → 2:3, hoặc theo cặp 1:2 → 3:4. Với mô hình Omni Flash, mỗi dòng còn nhận một video tham chiếu (hoặc một video cho mọi dòng). Chọn thời lượng cố định hoặc ngẫu nhiên và độ phân giải tải về (720p / 1080p / 4K).

### 📋 Quản lý hàng chờ

Liệt kê các tác vụ để đổi tên, sửa cấu hình, tạm dừng, chạy tiếp, dừng hoặc bỏ qua. Basic giữ 1 tác vụ, Lite và Plus 10, Max không giới hạn.
