# Ôn tập Web Service, SOAP, REST, JSON và XML

## 1. Khái niệm Web Service

Web Service là một dịch vụ phần mềm cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng, thường sử dụng HTTP hoặc HTTPS.

Web Service giúp các hệ thống được viết bằng những ngôn ngữ lập trình khác nhau, chạy trên những nền tảng khác nhau vẫn có thể làm việc với nhau.

Ví dụ thực tế:

- Ứng dụng bán hàng gọi Web Service của ngân hàng hoặc ví điện tử để thanh toán đơn hàng.
- Ứng dụng thời tiết gọi Web Service để lấy thông tin nhiệt độ, độ ẩm, dự báo thời tiết.
- Website thương mại điện tử gọi Web Service của đơn vị vận chuyển để tính phí giao hàng.

## 2. Bảng so sánh SOAP và REST

| Tiêu chí | SOAP | REST |
|---|---|---|
| Giao thức truyền tải | Có thể dùng HTTP, SMTP, TCP | Chủ yếu dùng HTTP/HTTPS |
| Định dạng dữ liệu chính | XML | Thường dùng JSON, cũng có thể dùng XML, text, HTML |
| Trạng thái | Có thể stateful hoặc stateless | Thường stateless |
| Tính dễ dàng triển khai | Khó triển khai hơn vì có nhiều chuẩn và quy tắc chặt chẽ | Dễ triển khai hơn, linh hoạt và đơn giản hơn |
| Hiệu năng | Thường nặng hơn do sử dụng XML | Thường nhẹ hơn, đặc biệt khi dùng JSON |
| Mức độ chuẩn hóa | Có chuẩn chặt chẽ, thường dùng WSDL | Không bắt buộc WSDL, dựa trên tài nguyên và các HTTP method |

## 3. Chuyển JSON sang XML

Dữ liệu JSON:

```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

XML tương ứng:

```xml
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>
```

Giải thích:

- Đối tượng `sinhvien` trong JSON được chuyển thành thẻ gốc `<sinhvien>`.
- Các thuộc tính `maso` và `hoten` được chuyển thành các thẻ con.
- Mảng `diem` có 3 giá trị nên được biểu diễn bằng 3 thẻ `<diem>`.

## 4. Ưu điểm của JSON so với XML trong Web Service

JSON có một số ưu điểm so với XML khi truyền tải dữ liệu qua Web Service:

- JSON ngắn gọn hơn XML, ít thẻ mở và thẻ đóng nên dung lượng dữ liệu nhỏ hơn.
- JSON dễ đọc và dễ viết hơn đối với lập trình viên.
- JSON được JavaScript hỗ trợ rất tốt, phù hợp với các ứng dụng web hiện đại.
- JSON thường parse nhanh hơn XML trong nhiều trường hợp.
- JSON phù hợp với REST API vì cấu trúc đơn giản, nhẹ và linh hoạt.

