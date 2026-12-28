# Hanoi Market Lab - đặc tả dựng lại web (bản live v5, 28/12/2026)

Gói này để dựng web mới tương đương bản live v5. Code gốc trong `code-live-v5.zip`
(SHA-256 `1d04f7ddb334afeb4cb4189ae429947962f01a62c3d6aa4ed8d02579838f8f88`,
69 file, không `.env.local`, không secret; `.env.example` chỉ là mẫu trống).
SHA-256 từng file trong zip ở `SHA256-TUNG-FILE.txt`. Không sửa/deploy bản live
khi dựng; bản mới chạy local/riêng cho tới khi Triệu duyệt.

Live hiện tại: https://hanoi-market-research.vercel.app và
https://hanoi-market-lab.vercel.app (cùng một bản). Tên hiển thị:
**Hanoi Market Lab v2.0**. Không đăng nhập/tài khoản/phân vai/thông báo.

## 1. Kiến trúc file

| File | Vai trò |
|---|---|
| `index.html` (~808 KB) | Toàn bộ DOM 16 panel tab, script điều hướng `showTab` + `TAB_ALIAS`, chấm điểm `scoreArea`, case phân tích chuyên sâu, xuất báo cáo `exportFullReport`, IndexedDB, Hỏi dữ liệu |
| `assets/core.js` (~1,26 MB) | Lõi dùng chung: store một nguồn (`HMRCore.store`: ngành, địa bàn chọn, trọng số), dịch VI/EN, Insight, hồ sơ 126, A/B/C, đối thủ, TAM/SAM/SOM, mô hình/BMC/hòa vốn, khảo sát, bằng chứng, báo cáo |
| `assets/map-controller.js` (~91 KB) | MapController duy nhất: nạp dữ liệu, 6 lớp + lớp phụ, Go, bán kính, popup, định tuyến trực tiếp, ghim |
| `assets/lab.js` + `assets/lab.css` | Giao diện Lab: header/dropdown, dashboard 3 cột, panel lớp gọn, hồ sơ phải, fullscreen, badge lớp, shortlist |
| `assets/topnav.js` + `assets/topnav.css` | Thanh điều hướng trên, nhóm menu, strip "Tiếp theo" |
| `assets/report-form.js` | Form/modal xuất báo cáo, mẫu báo cáo ngắn kết luận trước |
| `assets/theme.css`, `assets/i18n.js` | Theme nền; i18n là stub, từ điển thật nằm trong core.js |
| `assets/vendor/wemap-gl.js/css` | WeMap GL JS SDK đóng gói sẵn |
| `api/wemap-proxy.mjs` | Edge proxy Vercel: giấu token WeMap ở biến môi trường máy chủ `WEMAP_TOKEN`, allowlist host WeMap, rate limit; thiếu token thì chuyển tiếp sang proxy của project chính |
| `netlify/functions/wemap-proxy.mjs`, `netlify.toml`, `vercel.json` | Cấu hình deploy thay thế |
| `tools/dev-server.mjs`, `package.json`, `.vscode/`, `MO-WEB-LOCAL.bat`, `mo-web-local.sh`, `README-LOCAL.md` | Chạy local: `node tools/dev-server.mjs` (cổng 8123), token đọc từ `.env.local` riêng của người chạy, không đóng gói |
| `README.md`, `BANG-*.md`, `RA-SOAT-DU-LIEU-28-12.md`, `regression-peer-28-12/` | Tài liệu gốc, bảng tự kiểm, rà soát dữ liệu, ảnh regression |

Nguyên tắc lõi một nguồn, không vá chồng: một MapController, một registry lớp,
một hàng đợi lệnh bản đồ, một popup, một bộ số canonical 126, một ngành đang
chọn, một địa bàn đang chọn, một bán kính, một mô hình chấm điểm, một nhãn kỳ
2026, một hệ dịch, một nguồn Insight, một hàm định tuyến `routeDirect()`.

## 2. Dữ liệu (toàn bộ trong `data/processed/` của zip)

Số canonical chốt, mọi nơi phải khớp: **126 xã/phường; dân số 8.807.523**
(nhãn kỳ hiển thị 2026); diện tích 3.359,84 km²; **POI 21.411** (12 nhóm);
**công ty/tổ chức 1.858** (phủ 110/126); địa điểm kinh doanh 7.956;
đường trục chính 3.020,1 km + đường phố 26.284,6 km + ngõ 4.495,0 km
= **33.799,7 km**; UBND có địa chỉ 126/126, tọa độ 74/126;
doanh nghiệp đang hoạt động cuối 2025: **164.783** (sơ bộ Tổng điều tra kinh tế
2026, chỉ là mốc quy mô; 422.212 đăng ký lũy kế chỉ bối cảnh);
Overture địa điểm kinh doanh quan sát được confidence ≥0,60: **140.487**
(≥0,80: 53.547, phủ 126/126) - không phải sổ đăng ký, không cộng vào 1.858.

| File dữ liệu | Nội dung | Dòng/đặc điểm |
|---|---|---|
| `ward-canonical.json` | Số canonical từng xã/phường: dân, mật độ, diện tích, POI, công ty, đường, bounds, tâm | 126 đơn vị, nguồn sự thật cho mọi bảng/panel |
| `summary.json` | Tổng toàn thành phố, nhóm POI, mốc doanh nghiệp, Overture | Đọc mục totals/enterprise_benchmark/overture |
| `hanoi-city-boundary.geojson` | Lớp 1: ranh giới thành phố | Polygon |
| `hanoi-126-boundaries.geojson` | Lớp 2: ranh giới 126 xã/phường | 126 polygon |
| (mật độ dân số) | Lớp 3: choropleth từ `ward-canonical.json` | Không file riêng |
| `poi-clean.csv` | Lớp 4: POI | 21.411 dòng, 12 nhóm: Giao thông 4.672, Ăn uống 3.497, Mua sắm 2.860, Giáo dục 2.440, Bán lẻ thiết yếu 1.432, Di tích/văn hóa 1.242, Tài chính 1.141, Giải trí 1.135, Dịch vụ 903, Lưu trú 827, Hành chính 718, Y tế 544 |
| `companies.csv` | Lớp 5: công ty/tổ chức có tọa độ | 1.858 dòng (doanh nghiệp xác định 259, cơ quan nhà nước/đảng 455, ngoại giao 97, giáo dục 131, hiệp hội 39, khác 877) |
| `roads-main-lite.geojson.gz` | Lớp 6a: trục chính | Nạp lười |
| `roads-street-lite.geojson.gz` | Lớp 6b: đường phố | Hiện từ zoom ≥11 |
| `roads-alley-lite.geojson.gz` | Lớp 6c: ngõ/lối nhỏ | Hiện từ zoom ≥12 |
| `business-locations.csv` | Địa điểm kinh doanh (lớp phụ/phân tích) | 7.956 dòng |
| `business-premises-overture-hanoi.csv.gz` | Overture Places 2026-12-16.0 lọc trong 126 polygon | 140.487 dòng dữ liệu |
| `overture-places-sample.csv`, `overture-summary.json`, `overture-category-summary.csv` | Mẫu/tổng hợp Overture | 6.000 dòng mẫu, 177 nhóm ngành |
| `poi-by-ward-group.json` | POI theo xã/phường × nhóm (điểm cùng ngành) | Cho Insight/hồ sơ/đối thủ |
| `ward-summary.csv`, `boundary-coverage.csv` | Bảng tóm tắt 126, độ phủ ranh giới | 126 dòng mỗi file |
| `rent-snapshot-2026-12-24.csv` | 25 tin chào thuê mặt bằng khử trùng, kiểm 24/12/2026 | Trung vị 277 nghìn đ/m²/tháng, tứ phân vị 250-307,7; giá chào, không phải giá chốt |

Giới hạn phải ghi trên web: ranh giới OSM/Geofabrik không phải GIS chính thức;
lớp công ty không phải sổ đăng ký, gồm cơ quan/trường/ngoại giao; điểm cùng
ngành là điểm nhận diện được trong lớp POI, không phải toàn bộ cơ sở;
khảo sát sơ cấp thật **n=0** (mục tiêu/công cụ/mẫu minh họa không phải bằng chứng).

Ví dụ kiểm chứng: Hà Đông 185.205 dân / 425 POI / 40 công ty; Hoàn Kiếm
105.301 / 1.827 / 83; Hai Bà Trưng 87.801 / 920 / 89; Vật Lại 58.579 / 116 / 9;
Cửa Nam 52.751 / 512 / 95. Điểm nhận diện theo ngành: cà phê 1.246, siêu thị
mini 1.517, nhà hàng 2.070, nhà thuốc 126, thời trang 767, điện tử 200,
dịch vụ 903, giáo dục 2.440, văn phòng 1.858.

## 3. Điều hướng và header

Header kem/xanh đậm/cam, logo + "Hanoi Market Lab v2.0". Menu nhóm dropdown:
**Địa bàn** (Tổng quan & Bản đồ, Phân cụm địa bàn, Hồ sơ 126 xã/phường),
**Quyết định** (Insight, Chấm điểm địa bàn, So sánh A/B/C),
**Thị trường** (Đối thủ và giá, Quy mô thị trường, Mô hình kinh doanh),
**Nghiên cứu sơ cấp** (mục con khảo sát/thực địa/bằng chứng/dữ liệu),
**Hướng dẫn** bấm thẳng mở tab, không dropdown. Dropdown neo đúng mép trái nút
bấm, kẹp trong viewport. Bên phải: chọn ngành (hiện đủ tên, vd "Quán cà phê"),
nút **Xuất báo cáo**, badge **WeMap n/6 lớp** đếm lớp đang bật thật, nút VI/EN.
Không ô tìm kiếm xã/phường trên thanh trên.

11 tab chính người dùng thấy: Tổng quan & Bản đồ, Phân cụm địa bàn,
Hồ sơ 126 xã/phường, Insight, Chấm điểm địa bàn, So sánh A/B/C, Đối thủ và giá,
Quy mô thị trường, Mô hình kinh doanh, Nghiên cứu sơ cấp, Hướng dẫn.
16 panel DOM (`tab-overview/insight/scoring/compare/fieldwork/survey/market/
ecommerce/guide/data/evidence/secondary/decision/competitor/business/geo`);
panel phụ (decision/evidence/secondary/ecommerce/fieldwork/data) là đích alias:
`showTab` mở tab chủ rồi cuộn tới đúng panel con, không cuộn đầu tab.
Strip "Tiếp theo" hiện mọi tab, 16 nút, gọi thẳng `window.showTab`.
Đã kiểm click thật: menu 11/11, strip 16/16, BMC 15/15, data-goto 9/9 đúng đích;
nút "Kiểm tra độ nhạy và hòa vốn" tới panel Quyết định, không rơi So sánh A/B/C.
Mọi nút bấm được, phản hồi tại chỗ, tự bật lớp liên quan; không nút trùng
(tìm kiếm/xuất báo cáo/mô hình mỗi thứ một chỗ).

10 ngành: Tổng quan/tùy chỉnh, Quán cà phê, Siêu thị mini, Nhà hàng, Nhà thuốc,
Thời trang, Điện tử, Dịch vụ, Giáo dục, Văn phòng. Đổi ngành cập nhật một nguồn:
Insight, hồ sơ 126, A/B/C, đối thủ, Scatter, chấm điểm, bằng chứng theo ngành.

## 4. Từng tab: chức năng và nút

### Tổng quan & Bản đồ (`tab-overview`)
Bố cục 3 cột cố định, cùng chiều cao, panel cuộn trong: trái panel lớp, giữa
WeMap, phải hồ sơ địa bàn. Panel trái luôn hiện, không cần bấm mở: 6 lớp chính
tên ngắn + công tắc + thanh độ đậm (Ranh giới TP, 126 Xã/Phường, Mật độ dân số,
POI 21.411, Công ty 1.858, Đường/Ngõ), mỗi lớp đúng 1 slider; hàng bán kính
500 m / 1 km / 3 km / 5 km; lớp phụ (nhãn tên, đường phố, ngõ, UBND 74/126,
Overture, ô lọc, chú thích, giải thích dài) gập vào "Lớp bổ sung".
Thấy đủ 6 lớp không cuộn ở desktop. Tắt lớp thì badge giảm và trọng số hiệu
dụng tính lại (mục 5). Chú giải chữ đậm trên nền sáng, tương phản đạt mọi tab.
Panel phải: ô dropdown tìm kiếm 126 xã/phường (gõ lọc có/không dấu, phím mũi
tên/Enter/Esc, chọn là tự Đi tới), nút **Đi tới xã/phường**, hồ sơ đồng bộ theo
địa bàn chọn (tên, huy hiệu Đạt ≥70 / Khá ≥55 / Cần kiểm chứng thêm, radar,
dân/mật độ/POI/công ty, nhận định), shortlist đọc đúng A/B/C đang chọn.
Nút: Đi tới xã/phường; 500 m/1 km/3 km/5 km; Tải lại bản đồ (chỉ một nút);
Thêm vào danh sách rút gọn; Đưa vào so sánh A/B/C; Thêm làm điểm dừng thực địa;
Xuất CSV danh sách rút gọn; Xem chi tiết điểm này; Mở kiểm tra quyết định.
Go kiểm chứng trước khi chốt hồ sơ (camera/biên/bán kính đúng mới đổi panel,
sai thì rollback), Go liên tiếp nhiều địa bàn không reload, trạng thái tại chỗ
không bị ghi đè. Click bản đồ: ưu tiên UBND > công ty > POI > Overture > cụm >
polygon; popup một cái duy nhất, chữ không cụt.
Fullscreen: chỉ khung bản đồ phóng, icon vuông nhỏ trong suốt 28×28 dưới nút
Định tuyến, không chữ/badge cạnh nút, không đè Định tuyến; trong fullscreen có
panel 6 lớp bên trái, dropdown tìm kiếm + Đi tới bên phải, tọa độ góc dưới phải,
không cắt mép; thoát bằng icon/Esc, giữ trạng thái lớp/địa bàn, map resize.
Định tuyến: panel A/B trên bản đồ, chuột phải đặt A/B/định tuyến/xóa, tick đồng
ý trước khi gửi tọa độ, một hàm `routeDirect()` gọi route API qua proxy, vẽ
tuyến + km/phút, lỗi hiện tại chỗ. Ví dụ Hoàn Kiếm → Hà Đông ~11,1 km, ~12 phút.
Quét bán kính: vòng tròn đỏ viền trắng rõ, nhãn bán kính; đếm POI/công ty/địa
điểm kinh doanh trong vòng và dân ước tính trong vòng (mục 5).

### Phân cụm địa bàn (trong `tab-geo`)
4 cụm theo mật độ, ngưỡng 2.500 dân/km²: Lõi đô thị mật độ cao 19,
Đô thị thương mại - dân cư 18, Dân cư đang đô thị hóa 28, Ngoại vi diện tích
lớn 61 (tổng 126). Lưới 126 bấm được, tra cứu tên cũ - tên mới sau sáp nhập,
vùng phục vụ/bán kính, trạng thái nguồn hành chính, nút Mở Bản đồ WeMap.
Chữ đã rút gọn, giữ ngưỡng/số/nguồn/giới hạn.

### Hồ sơ 126 xã/phường (trong `tab-geo`/`tab-ecommerce`)
Bảng đúng 126 dòng: tìm kiếm, lọc loại, sắp xếp, cột dân/mật độ/POI/công ty/
điểm ngành + dân/điểm ngành theo ngành đang chọn (tính đồng bộ mọi lần vẽ,
126/126 có số), nút Tải CSV 126 xã/phường. Bảng "Bằng chứng công khai theo
ngành" lọc theo ngành thật, cột giá trị có số + đơn vị (cà phê 5/9 dòng,
siêu thị mini/nhà hàng 3, nhà thuốc 4, điện tử 3, còn lại 2 dòng bối cảnh +
ghi rõ chưa có bằng chứng riêng ngành), mỗi dòng giữ nguồn/kỳ/giới hạn.

### Insight (`tab-insight`, chỉ ở Quyết định, không trùng Tổng quan)
Sinh theo ngành + địa bàn + case đang chọn: tiêu đề, góc nhìn, điểm cùng ngành,
địa bàn cạnh tranh dẫn đầu, KPI, thẻ insight, kết luận kiểm chứng (không phải
quyết định thuê mặt bằng), n=0 trung thực. Nút: Xem chấm điểm địa bàn,
So sánh A/B/C, Về bản đồ. Số phải chuẩn, đổi ngành/địa bàn là đổi nội dung.

### Chấm điểm địa bàn (`tab-scoring`)
3 slider trọng số Dân số/Dịch vụ/Tiếp cận hiện % + ví dụ cách đọc; preset
35/40/25 và 45/30/25; trọng số ngành Siêu thị mini 55/20/25 cho case/slide.
Xếp hạng 126 điểm 0-100, thiếu dữ liệu không tính 0. Nút: Thêm 3 dòng mẫu minh
họa để thử chấm điểm (ghi rõ mẫu), Xuất bảng xếp hạng CSV.
Scatter Matrix 2×2 ngay dưới xếp hạng, phủ hết chiều ngang, chiều cao gọn
(viewBox 1200×400): 126 điểm, trục có số 0/25/50/75/100%, nhãn 4 góc phần tư
ngoài vùng vẽ (Lõi Omnichannel, Q-Commerce/Dark Store, Hub/B2B,
Ngoại thành/Gom tuyến), chia theo trung vị thật, jitter xác định, không chồng/
cắt nhãn; trục Y theo ngành (điểm ngành/1.000 dân; tổng quan POI/1.000 dân);
đổi ngành/trọng số/lớp/chế độ Tụ tập hút khách - Cạnh tranh bão hòa thì vẽ lại;
bấm điểm (hoặc Tab+Enter) chọn địa bàn, về Tổng quan, Go tới nơi, giữ ngữ cảnh
chip "Từ Scatter" + nút quay lại + focus điểm, Go lỗi thì trở lại Scatter.

### So sánh A/B/C (`tab-compare`)
3 ô chọn A/B/C, radar, bảng so sánh, nhận định, shortlist ở Tổng quan đọc cùng
state. Nút: Đưa A/B/C vào điểm dừng thực địa; Thêm A/B/C vào rút gọn;
"+ Thêm vào So sánh" ở nơi khác dùng delegation, bấm là tới So sánh.
Case Dark store: A/B/C Hai Bà Trưng/Vật Lại/Cửa Nam, điểm Siêu thị mini
43,6 / 30,8 / 34,5 khớp xếp hạng và slide; ngoài case mặc định không đổi.

### Đối thủ và giá (`tab-competitor`)
Thẻ địa bàn chọn, bật/tắt tụ tập - cạnh tranh, top địa bàn điểm cùng ngành,
Scatter, chọn 3 điểm đầu tiên, bảng giá đối thủ nhập tay. Nút: Mở trên bản đồ
(Go thật, hồ sơ đồng bộ), Quay lại Scatter.

### Quy mô thị trường (`tab-market`)
TAM/SAM/SOM: định nghĩa ngắn + công thức + ví dụ; ô nhập chi tiêu/người/tháng,
SAM %, SOM % để trống chờ nhập, không điền sẵn số không căn cứ.
TAM = dân số × chi tiêu × 12; SAM = TAM × SAM%; SOM = SAM × SOM%.
Ví dụ case: 8.807.523 × 300.000đ, SAM 20%, SOM 2% → TAM 31,71 nghìn tỷ,
SAM 6,34 nghìn tỷ, SOM 126,83 tỷ/năm (giả định mẫu, ghi rõ).
Giá đối thủ nhập tay: Thêm dòng giá, Nạp 4 dòng giá mẫu minh họa, Xuất bảng giá
CSV, Xóa hết bảng giá. Xu hướng: Thêm điểm từng kỳ, Nạp chuỗi mẫu minh họa
(2023=100, 2024=118, 2025=139, 2026=164, ghi rõ mẫu), Xuất chuỗi CSV,
Xóa hết điểm; biểu đồ đường nhãn kỳ cuối không cắt.

### Mô hình kinh doanh (`tab-business`)
9 khối BMC bấm điều hướng từng khối tới tab liên quan (15/15 đúng đích).
Kinh tế đơn hàng + hòa vốn: 11 ô nhập để trống chờ nhập, không tự nạp preset,
không khôi phục số cũ từ localStorage; thiếu số thì "Chưa nhập", không hiện 0
hay kết quả giả. Dropdown preset (Dark store giao 30 phút / Nhà thuốc O2O /
Ngành đang chọn) + nút **Nạp preset** mới nạp số, ghi rõ giả định minh họa
không phải số thị trường/chuẩn; nút Xóa số mẫu, nhập tay.
Dark store mẫu: đơn 250.000đ, 180 đơn/ngày, biên 25%, thuê 25 triệu,
nhân sự 45 triệu, giao 8.000đ/đơn, phí kênh 5%, CAC 5.000đ, vốn 800 triệu →
đóng góp 34.170đ/đơn, hòa vốn 69 đơn/ngày, lãi 114,5 triệu/tháng,
biên an toàn 62,1%, hoàn vốn 7,0 tháng. Nhà thuốc O2O mẫu: đơn 220.000đ,
70 đơn/ngày, biên 28%, thuê 20 triệu, nhân sự 40 triệu, giao 6.000đ/đơn.
Hàng tóm tắt 8 ô (cơ cấu kênh, COD/thanh toán số, đơn/tháng, doanh thu giữ lại,
CAC, đóng góp sau CAC, SOM gốc, SOM sau hoàn hàng) tính lại ngay từ ô nhập
(listener ủy quyền cho ô động), chưa nhập hiện "Chưa nhập".
Cơ cấu doanh thu - chi phí/tháng, kịch bản thấp/trung bình/cao, rủi ro và
ngưỡng bác bỏ, ước lượng thuê theo tứ phân vị 250-307,7 nghìn đ/m²/tháng
(thiếu số thì ghi chưa nhập, không 0,0). Nút: Nạp preset; Xóa số mẫu, nhập tay;
Tải tóm tắt mô hình (.md); Kiểm tra độ nhạy và hòa vốn → panel Quyết định;
Xem đối thủ cùng ngành; Kiểm tra bằng chứng; Xem giới hạn dữ liệu;
Lên điểm thực địa; Đổi địa bàn ở Tổng quan. Không nút xuất báo cáo trùng ở đáy.

### Nghiên cứu sơ cấp (nhóm menu; `tab-survey`, `tab-fieldwork`, `tab-evidence`, `tab-secondary`, `tab-data`, `tab-ecommerce`)
Khảo sát khách hàng: Thêm phản hồi, Nạp 12 phản hồi mẫu minh họa (ghi rõ mẫu),
Xuất phản hồi CSV, Xóa hết phản hồi; tổng hợp + phân khúc tuổi; n thật = 0.
Ghim vị trí chính xác: bản đồ WeMap nhỏ trong khối (380 px desktop/320 px
mobile, nạp lười một instance, lỗi có thử lại), kéo/bấm ghim cập nhật lat/lng,
DD/DMS/UTM 48N/WGS84/GeoJSON, nudge 5/10/25 m bốn hướng, Lấy tọa độ địa bàn
đang chọn, Lấy vị trí thiết bị (xin phép), Sao chép tọa độ, Xem ghim trên
WeMap, Thêm ghim làm điểm dừng. Ước lượng lưu lượng ghi rõ không phải đo thật.
Điểm dừng thực địa: thứ tự đi, Định tuyến thật bằng WeMap (tick đồng ý),
Sao chép bản tổng hợp thực địa, Xuất phiếu thực địa JSON.
Bằng chứng công khai: mặt bằng tham chiếu, khuyến mãi đối thủ theo khung giờ,
rủi ro ngập/logistics, khoảng trống sơ cấp, gói nguồn + ước lượng khoảng tin
cậy; nút tải CSV từng bảng, Tính ước lượng có khoảng.
Dữ liệu thứ cấp có nguồn: chuỗi tiện lợi NielsenIQ 2026, chất lượng/độ phủ,
Tải CSV dữ liệu thứ cấp. Phạm vi thứ cấp giữ riêng, không trộn: Gen Z Hà Nội
n=910; đặt đồ ăn n=350 (2021)/n=280 nội thành; PwC Việt Nam n=517;
ý định thương mại điện tử n=266.
Quyết định thương mại điện tử: cơ cấu kênh %, fulfillment/giao hàng, phễu đơn
đọc AOV/CAC/biên/hoàn hàng từ Mô hình (một nguồn), rủi ro khuyến nghị;
nút Điền ví dụ minh họa, Nhập giá đối thủ.
Xuất dữ liệu & báo cáo: Nhập CSV đã dán (xem trước, không ghi đè lặng),
Tải file CSV mẫu, Xuất địa bàn CSV, Xuất toàn bộ phiên JSON,
Tạo báo cáo để in/lưu PDF, Xóa mọi dòng mẫu, Lưu vào trình duyệt,
Sao lưu cơ sở dữ liệu JSON, Nạp lại dữ liệu mẫu/đặt lại, Xóa dữ liệu module.
Khối lưu trữ gọn, nhãn "Lưu trữ dữ liệu trên trình duyệt", không banner lỗi kỹ thuật.

### Quyết định & độ tin cậy (`tab-decision`, panel alias)
Độ phủ dữ liệu theo xã/phường, độ nhạy trọng số ±10 và đảo hạng (mốc thử
45/30/25 ghi rõ "mốc thử để so, không phải trọng số ngành"), kinh tế đơn hàng
và hòa vốn, chuỗi thời gian công khai, điều kiện bác bỏ + biên bản quyết định.
Nút: Đổi trọng số ở Chấm điểm; Chạy độ nhạy ±10; Mở kinh tế đơn hàng;
Tải biên bản quyết định (.md); In biên bản; Xem nguồn và giới hạn;
Định tuyến A → B; Xóa tuyến; Đặt làm điểm A/B.

### Hướng dẫn (`tab-guide`)
Gọn 6 bước người dùng cần: 1 Chọn ngành, 2 Xem bản đồ/Go/bán kính,
3 Chấm điểm/Scatter, 4 So sánh A/B/C, 5 Quy mô và mô hình hòa vốn,
6 Xuất báo cáo. Nội dung nội bộ/nguồn-giới hạn chi tiết/nhập CSV gập xuống dưới,
chức năng giữ nguyên.

## 5. Cách tính

- **Điểm địa bàn 0-100** (`scoreArea`): chuẩn hóa min-max từng thành phần trên
  126 đơn vị rồi nhân trọng số. Dân số: dân số + mật độ. Dịch vụ: POI + công ty
  (tắt một lớp thì tính trên phần còn bật, tắt cả hai thì bỏ thành phần).
  Tiếp cận: km đường/ngõ. Tắt Mật độ dân số thì bỏ thành phần Dân số; tắt
  Đường/Ngõ thì bỏ Tiếp cận; trọng số còn lại chuẩn hóa về 100% và hiện
  "Trọng số hiệu dụng theo lớp đang bật" dưới slider. Hai lớp ranh giới chỉ đổi
  badge, không vào điểm. Đổi lớp/trọng số/ngành chấm lại xếp hạng/shortlist/A-B-C
  và phát sự kiện cho Scatter/báo cáo. Ví dụ: 35/40/25 tắt mật độ dân số →
  Dân số 0% · Dịch vụ 62% · Tiếp cận 38%.
- **Chỉ số bản sắc** cho huy hiệu hồ sơ: Hoàn Kiếm 86,7; Ba Đình 80,2; Nghĩa Đô 77,0.
- **Dân trong bán kính**: nội suy giao diện tích vòng tròn với từng xã/phường
  bằng lưới 90×90, điểm trong polygon, mật độ đơn vị chứa điểm, gồm xã/phường
  kề bị vòng cắt; ghi rõ dân ước tính trong vòng. Kiểm chứng Hai Bà Trưng:
  1 km 1.053 POI/121 công ty/108.874 dân; 3 km 5.361/529/907.858;
  5 km 8.235/768/1.753.722. Số tăng đơn điệu theo bán kính.
- **Lưu lượng ước tính** (người/giờ): `2√mật độ + 8√(POI/km²) + 0,5×km đường/km²`
  nhân hệ số ngành, khoảng 0,6-1,5 lần; ghi rõ ước lượng, không phải đo.
- **TAM/SAM/SOM**: mục Quy mô ở trên.
- **Hòa vốn**: đóng góp/đơn = AOV×biên gộp - phí kênh - phí thanh toán -
  giao hàng - CAC - hoàn hàng; hòa vốn đơn/ngày = (thuê + nhân sự + cố định
  khác)/30/đóng góp, làm tròn lên; lãi tháng, biên an toàn, hoàn vốn từ cùng
  bộ số nhập. Thiếu bất kỳ số nào thì chưa tính, không thay preset.
- **Độ nhạy**: chạy lại xếp hạng với trọng số lệch ±10 và mốc thử 45/30/25,
  báo đảo hạng; không đổi trọng số ngành đang chọn.

## 6. Case phân tích chuyên sâu (ẩn)

Mở bằng **Ctrl+Shift+K** (Windows) / **Cmd+Shift+K** (Mac), bắt phím ở cấp
window bất kể focus/ô nhập (key/code/keyCode 75), hiện hộp chọn giữa trên:
**Dark store 30 phút** / **Nhà thuốc O2O**. Bấm lại phím tắt để đóng/ẩn.
Không chữ "case mẫu/demo" trên giao diện thường, không danh sách bước,
thanh bước cố định đáy mọi tab: Bước n/10 + nhãn CHỈ XEM (xanh nhạt) /
CẦN BẤM (vàng) / CẦN NHẬP (cam) / CẦN BẤM/NHẬP, nút Tiếp → / ← Quay lại,
phím mũi tên; đóng không reload, ẩn trigger lại; bước cuối xuất báo cáo.
"Nút Mở trên bản đồ" trong case Go thật tới Tổng quan.

Dark store: mở 3 dark store tạp hóa giao 30 phút, chọn 3 điểm kiểm chứng trước
khi thuê; ngành Siêu thị mini, trọng số 55/20/25, A/B/C Hai Bà Trưng/Vật Lại/
Cửa Nam điểm 43,6/30,8/34,5, điểm siêu thị mini nhận diện 48/1/16.
10 bước: 1 CHỈ XEM bài toán; 2 CẦN BẤM chọn Siêu thị mini, xem Insight;
3 CẦN BẤM bật/tắt 6 lớp; 4 CẦN BẤM chọn xã/phường + Đi tới, xem hồ sơ/phân
cụm/bảng 126; 5 CẦN BẤM/NHẬP bán kính mẫu 1 km, đổi 500 m/1/3/5 km;
6 CẦN NHẬP trọng số; 7 CHỈ XEM Scatter, bấm điểm nhảy bản đồ;
8 CẦN BẤM A/B/C chọn sẵn, xem bảng/radar/đối thủ; 9 CẦN NHẬP chi tiêu 300.000,
SAM 20, SOM 2, giá đối thủ mẫu, chuỗi xu hướng mẫu, vẽ biểu đồ;
10 CẦN NHẬP mô hình mẫu (preset Dark store), xem hòa vốn 69 đơn/ngày, xuất báo cáo.
Bối cảnh case có nguồn: chỉ số thương mại điện tử Hà Nội 74,7 cao nhất nước,
hơn 17.600 website/ứng dụng, bán lẻ trực tuyến ~13%, gần 55% dân mua trực
tuyến (Báo Công Thương/Sở Công Thương/VECOM); quick commerce Việt Nam 2025
0,81 tỷ USD, tạp hóa 52,61%, giao 11-30 phút 57,45% (Mordor Intelligence);
giao đồ ăn trực tuyến 2025 2,1 tỷ USD +19% (Momentum Works qua VCCI);
164.783 doanh nghiệp hoạt động cuối 2025. TAM/SAM/SOM và hòa vốn case là giả
định mẫu ghi rõ, không phải kết luận thuê mặt bằng.

Nhà thuốc O2O: 3 điểm chuỗi nhà thuốc quầy + đặt trước trực tuyến + giao nhà;
trọng tâm Đống Đa, so Đống Đa/Ba Đình/Hà Đông. Bối cảnh: dược Việt Nam 2025
ước 7,5-8 tỷ USD, tăng 6-8%/năm; dược trực tuyến ~130 triệu USD; hơn 95.000
điểm bán lẻ; chuỗi hiện đại dưới 10% thị phần, độ phủ ~16%; Hà Nội ~10.000 cơ
sở dược tư nhân, ~1,44 triệu người cao tuổi (16,3%). Chi tiêu/SAM/SOM là giả định case.

## 7. Xuất báo cáo

Chỉ nút **Xuất báo cáo** trên header (bước cuối case có nút riêng trong luồng).
Bấm mở modal trước: sửa tiêu đề/phụ đề/kết luận, xem mục sẽ xuất, Hủy hoặc
Tải báo cáo. Báo cáo HTML ngắn, kết luận trước, 4 số lớn vừa, bảng 3 địa bàn
kèm thanh dân số, hộp kết quả tối đa 4 dòng/mục, giả định, rủi ro, quyết định
tiếp theo; A4 in được; luôn tiếng Việt kể cả giao diện EN.
Chưa thao tác gì: xuất `bao-cao-market-research-ha-noi-rong.html` ghi rõ chưa có
dữ liệu thao tác, không KPI/địa bàn thừa. Có thao tác: ghi nhận ngành, địa bàn/
Go, lớp bản đồ, bán kính, trọng số, A/B/C, đối thủ/giá, TAM/SAM/SOM, xu hướng,
BMC/mô hình, case; báo cáo chỉ gồm "Thao tác đã ghi nhận" + kết quả hữu ích
đang hiện của mục đã chạm (Insight, hồ sơ/bán kính/lớp, xếp hạng/Scatter, A/B/C,
đối thủ, TAM/xu hướng, BMC/hòa vốn), mục chưa chạm loại ra. Thiếu giả định
TAM/SAM/SOM thì ghi chưa nhập/mẫu, không bịa số.

## 8. Hỏi dữ liệu

Khối Hỏi dữ liệu trả lời tại chỗ từ dữ liệu local canonical (không gọi mô hình
ngoài): nhận diện ý định câu hỏi (dân số, POI, công ty, ngành, địa bàn, bán
kính, thuê mặt bằng, doanh nghiệp, Overture...), trả số kèm phạm vi và trích
nguồn theo ý định, không gắn ngày chung chung; không khớp thì báo không tìm
thấy xã/phường/ngành/đối thủ khớp và gợi ý cách hỏi. Số trả lời phải cùng bộ
canonical mục 2, không trộn phạm vi.

## 9. Đa ngôn ngữ VI/EN

Mặc định VI lần đầu (`hmr-lang-v3` trong localStorage). Nút VI/EN đổi toàn bộ
web: menu, tab, nút, trạng thái động, placeholder, aria, popup, optgroup, chân
trang, case, Insight, strip, modal xuất báo cáo, Hướng dẫn; dịch nguyên tử
không nhấp nháy, nút giữ bề rộng (Export report/Coffee shops). Tên riêng/địa
danh/địa chỉ UBND/thương hiệu giữ nguyên; logo giữ "Hanoi Market Lab v2.0";
báo cáo xuất vẫn tiếng Việt. Một hệ dịch duy nhất trong core.js
(`translate/translateTree/translateAttrs`), render động dịch qua
`HMRCore.translate`; không để topnav ghi đè tiếng Việt sau khi dịch.

## 10. Lưu trữ trình duyệt (IndexedDB + localStorage)

IndexedDB `hmr-plus-db` v3: stores areas 126, settings 1, shortlist 3,
sources 3; ghi/đọc/xóa thăm dò đạt, không banner lỗi. Sao lưu/nạp JSON và xóa
dữ liệu module ở tab Xuất dữ liệu. localStorage giữ ngôn ngữ, ngành, địa bàn,
trọng số, A/B/C, phản hồi khảo sát, bảng giá, chuỗi xu hướng, điểm dừng, thao
tác báo cáo; không khôi phục số mô hình mẫu cũ không nguồn. Không lưu token/
secret phía client; token WeMap chỉ ở biến môi trường máy chủ qua proxy.

## 11. Luồng trình bày chuẩn (regression khi dựng xong)

Mở trang thấy tile WeMap thật (không trắng nhãn), panel 6 lớp đủ không cuộn,
badge 6/6; tắt/bật lớp badge và trọng số hiệu dụng đổi; dropdown chọn Hà Đông
Go hiện 185.205 dân; Go liên tiếp Hà Đông → Vật Lại 58.579 → Hai Bà Trưng
87.801 → Cửa Nam 52.751 không reload; bán kính 500 m/1/3/5 km số tăng;
fullscreen đủ lớp + tìm kiếm/Go không cắt; menu 11/11, strip 16/16 đúng đích;
Insight đổi theo ngành; chấm điểm + Scatter bấm về bản đồ giữ ngữ cảnh;
A/B/C + shortlist đồng bộ; đối thủ Mở trên bản đồ; Quy mô nhập TAM/SAM/SOM;
Mô hình preset dropdown + hòa vốn; Ctrl+Shift+K chạy case 10 bước;
Xuất báo cáo mở modal, rỗng khi chưa thao tác; VI/EN đổi hết; IndexedDB không
banner. Bằng chứng chấm: click thật + ảnh desktop thật + SHA, không chỉ grep/CSS.
