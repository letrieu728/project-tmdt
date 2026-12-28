# Hanoi Market Research

Hệ thống hỗ trợ nghiên cứu thị trường và lựa chọn địa bàn kinh doanh tại Hà Nội, xây dựng cho môn Thương mại điện tử - Nhóm 7, giảng viên Bùi Quang Hưng.

Bản trực tuyến: https://project-tmdt-three.vercel.app/

## Giới thiệu

Ứng dụng trình bày dữ liệu của 126 xã, phường trên bản đồ WeMap và hỗ trợ người dùng đi từ quan sát thị trường đến quyết định khảo sát địa bàn. Sáu lớp dữ liệu chính gồm ranh giới thành phố, ranh giới xã, phường, mạng lưới đường và ngõ, điểm tiện ích (POI), dân số theo xã, phường và công ty, tổ chức có tọa độ. Hai lớp bổ sung là trụ sở UBND và tên địa điểm.

Quy mô dữ liệu hiện tại: 126 địa bàn, dân số 8.807.523 người, 21.411 POI, 1.858 công ty, tổ chức và 33.799,7 km đường, ngõ. Dữ liệu không gian được tổng hợp từ OpenStreetMap; ranh giới xã, phường là dữ liệu cộng đồng, không thay thế bản đồ địa chính chính thức.

## Chức năng

Ứng dụng gồm bảy phần làm việc:

1. **Bản đồ** - hiển thị sáu lớp dữ liệu chính và hai lớp bổ sung, tra cứu địa bàn, xem hồ sơ địa bàn và đếm dân số ước tính, POI, công ty trong bán kính 500 m, 1 km, 3 km và 5 km.
2. **Chấm điểm** - xếp hạng 126 địa bàn theo ngành. Điểm tổng hợp kết hợp ba nhóm tiêu chí dân cư, dịch vụ hiện có và khả năng tiếp cận; trọng số thay đổi theo ngành và có mốc thử để kiểm tra độ nhạy của thứ hạng.
3. **So sánh A/B/C** - đặt ba địa bàn cạnh nhau để đối chiếu điểm, dân số, POI, công ty, mạng lưới đường, ngõ và bản đồ vị trí.
4. **Quy mô** - ước tính TAM, SAM, SOM theo giả định do người dùng nhập, đồng thời theo dõi đối thủ và giá.
5. **Mô hình** - khung mô hình kinh doanh tổng quát, kinh tế đơn hàng, điểm hòa vốn và phần thương mại điện tử. Dark store và Nhà thuốc O2O là hai case mẫu, chỉ nạp khi người dùng chọn.
6. **Nghiên cứu sơ cấp** - ghi khảo sát, lưu lượng khách, giá thuê và ghi chú hiện trường. Dữ liệu lưu trong IndexedDB của trình duyệt; khi chưa có bản ghi thật, hệ thống hiển thị n=0.
7. **Hướng dẫn** - nguồn dữ liệu và các số liệu chính của hệ thống.

Ngoài ra, ứng dụng có giao diện tối và sáng, xuất báo cáo, xuất bảng xếp hạng và chức năng Hỏi dữ liệu trả lời dựa trên dữ liệu của 126 địa bàn.

## Phương pháp chấm điểm

Mỗi địa bàn được chấm trên thang 0-100. Ba điểm thành phần dân cư, dịch vụ hiện có và khả năng tiếp cận được chuẩn hóa trên toàn bộ 126 địa bàn, sau đó kết hợp theo trọng số của ngành. Ví dụ, ngành Siêu thị mini dùng trọng số 55/20/25. Mốc thử 45/30/25 dùng để kiểm tra mức ổn định của thứ hạng khi thay đổi trọng số, không thay thế trọng số ngành.

Điểm chấm là căn cứ để ưu tiên khảo sát, không phải kết luận thuê mặt bằng. Quyết định cuối cùng cần kiểm chứng thêm lưu lượng khách, giá thuê, mặt bằng và điều kiện vận hành tại hiện trường.

## Chạy trên máy cá nhân

Yêu cầu Node.js 18 trở lên. Ứng dụng không có thư viện phụ thuộc nên không cần cài đặt thêm.

```bash
npm start
```

Sau đó mở http://localhost:8000 trên trình duyệt.

Nếu cổng 8000 đang được sử dụng, chọn cổng khác:

```powershell
# Windows PowerShell
$env:PORT=8001; npm start
```

```bash
# macOS / Linux
PORT=8001 npm start
```

Sau đó mở http://localhost:8001.

## Cấu hình WeMap

Bản đồ sử dụng WeMap SDK. Yêu cầu bản đồ đi qua proxy phía máy chủ tại `api/wemap-proxy.mjs` để token không xuất hiện trong mã phía trình duyệt. Khi chạy trên máy cá nhân, có thể tạo tệp `.env.local` từ `.env.example` và khai báo token riêng:

```text
WEMAP_TOKEN=<token WeMap>
```

Tệp `.env.local` đã được loại khỏi Git. Khi triển khai, khai báo `WEMAP_TOKEN` trong biến môi trường của nền tảng lưu trữ.

## Cấu trúc dự án

```text
index.html              Giao diện chính, bảy phần làm việc
app.js                  Logic xử lý và hiển thị
app.css                 Định dạng giao diện
api/wemap-proxy.mjs     Proxy WeMap phía máy chủ
assets/vendor/          WeMap GL JS SDK
data/                   Dữ liệu 126 địa bàn, POI, công ty, đường, ngõ
tools/dev-server.mjs    Máy chủ phục vụ khi chạy trên máy cá nhân
```

## Triển khai

Dự án triển khai dạng trang tĩnh, thư mục gốc là thư mục chứa `index.html`, không cần lệnh dựng. Cần giữ `api/wemap-proxy.mjs` để bản đồ WeMap hoạt động qua proxy phía máy chủ.

## Thành viên

Nhóm 7: Tạ Quang Đông, Đỗ Quang Thành, Nguyễn Sỹ Việt, Lê Quốc Triệu, Hoàng Đức Toàn.
