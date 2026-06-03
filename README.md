# Báo Cáo Thực Hành Kiểm Thử Hiệu Năng Website Bằng Apache JMeter

## 1. Thông Tin Bài Làm

- Môn học: Đánh giá và kiểm định chất lượng phần mềm
- Chủ đề: Kiểm thử hiệu năng website bằng Apache JMeter
- Website kiểm thử: https://thuysinhtim.vn/
- Công cụ sử dụng: Apache JMeter 5.6.3
- Hình thức nộp: GitHub repository có test plan, báo cáo README và hình ảnh kết quả
- Repository nộp bài: https://github.com/DevMarkie/JMeter

## 2. Mục Tiêu

Bài thực hành nhằm tìm hiểu cách sử dụng Apache JMeter để xây dựng và chạy kịch bản kiểm thử hiệu năng cho website. Kịch bản kiểm thử được áp dụng cho website `thuysinhtim.vn`, tập trung vào các trang công khai như trang chủ, danh mục sản phẩm, trang kiến thức, trang cửa hàng, trang sản phẩm và trang tìm kiếm.

Mục tiêu cụ thể:

- Tạo Test Plan trong Apache JMeter.
- Cấu hình Thread Group để mô phỏng người dùng ảo.
- Tạo nhiều HTTP Request tương ứng nhiều test case.
- Thêm Response Assertion để kiểm tra status code trả về.
- Chạy kiểm thử bằng non-GUI mode.
- Xuất báo cáo HTML từ JMeter và chụp hình kết quả.
- Đọc các chỉ số hiệu năng như response time, throughput, error rate, percentile.

## 3. Tài Liệu Tham Khảo

- Video bài học: https://www.youtube.com/watch?v=NTyY8wKSvik
- Apache JMeter User Manual: https://jmeter.apache.org/usermanual/index.html
- JMeter Getting Started: https://jmeter.apache.org/usermanual/get-started.html
- JMeter Component Reference: https://jmeter.apache.org/usermanual/component_reference.html

## 4. Giới Thiệu Apache JMeter

Apache JMeter là công cụ mã nguồn mở dùng để kiểm thử tải, đo hiệu năng và kiểm thử chức năng ở mức giao thức. JMeter thường được dùng để kiểm thử website, REST API, SOAP API, database và nhiều loại dịch vụ khác.

Trong bài thực hành này, JMeter được dùng để:

- Gửi request HTTP GET tới nhiều trang trên website.
- Mô phỏng nhiều người dùng truy cập cùng lúc.
- Kiểm tra website có trả về status code `200 OK` hay không.
- Đo thời gian phản hồi của từng trang.
- Tổng hợp kết quả thành bảng thống kê và biểu đồ.

## 5. Sản Phẩm Trong Repository

| Thành phần | Đường dẫn | Mô tả |
| --- | --- | --- |
| Báo cáo chính | `README.md` | Báo cáo đầy đủ bài thực hành |
| Test plan JMeter | `jmeter/thuysinhtim-multiple-pages-test.jmx` | Kịch bản kiểm thử 10 trang công khai |
| Ảnh dashboard | `docs/images/thuysinhtim-jmeter-dashboard.png` | Dashboard tổng quan do JMeter tạo |
| Ảnh response time | `docs/images/thuysinhtim-response-times.png` | Biểu đồ thời gian phản hồi |
| Ảnh throughput | `docs/images/thuysinhtim-throughput.png` | Biểu đồ throughput |

## 6. Cấu Hình Kiểm Thử

| Thông số | Giá trị |
| --- | --- |
| Website | `https://thuysinhtim.vn/` |
| Method | `GET` |
| Number of Threads | 3 users |
| Ramp-up Period | 3 seconds |
| Loop Count | 2 |
| Số test case | 10 |
| Tổng request | 60 |
| Timer giữa các request | 500 ms |
| Assertion | Status code phải bằng `200` |
| Chế độ chạy | Non-GUI mode |
| Thời gian chạy | 03/06/2026 16:51 GMT+07 |

Lệnh chạy kiểm thử:

```bash
jmeter -n -t jmeter/thuysinhtim-multiple-pages-test.jmx -l reports/result.jtl -e -o reports/html-report
```

## 7. Danh Sách Test Case

| Mã | Trang kiểm thử | URL path | Kỳ vọng |
| --- | --- | --- | --- |
| TC01 | Trang chủ | `/` | `200 OK` |
| TC02 | Tất cả sản phẩm | `/collections/all` | `200 OK` |
| TC03 | Danh mục máy lọc, vật liệu lọc | `/may-loc-vat-lieu-loc` | `200 OK` |
| TC04 | Danh mục đèn thủy sinh | `/den-thuy-sinh` | `200 OK` |
| TC05 | Danh mục cây thủy sinh | `/cay-thuy-sinh` | `200 OK` |
| TC06 | Trang kiến thức thủy sinh | `/kien-thuc-thuy-sinh` | `200 OK` |
| TC07 | Hệ thống cửa hàng | `/he-thong-cua-hang` | `200 OK` |
| TC08 | Trang sản phẩm 1 | `/o-cam-hen-gio-smart-aquarium-dieu-khien-bang-wifi` | `200 OK` |
| TC09 | Trang sản phẩm 2 | `/thuc-an-dang-hat-cho-ca-nho-biogran-small-prodac` | `200 OK` |
| TC10 | Trang tìm kiếm | `/search?query=neo` | `200 OK` |

## 8. Kết Quả Tổng Hợp

| Chỉ số | Kết quả |
| --- | ---: |
| Samples | 60 |
| Thành công | 60 |
| Thất bại | 0 |
| Error rate | 0.00% |
| Average response time | 435.88 ms |
| Min response time | 27 ms |
| Max response time | 4012 ms |
| Median response time | 240 ms |
| P90 response time | 798 ms |
| P95 response time | 1386 ms |
| Average latency | 327.03 ms |
| Throughput | 2.83 requests/second |
| Dung lượng nhận | 8,842,657 bytes |

## 9. Kết Quả Theo Từng Test Case

| Test case | Samples | Success | Fail | Avg ms | Min ms | Max ms | P90 ms | Code |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TC01 - Home page | 6 | 6 | 0 | 1246.33 | 126 | 2964 | 2964 | 200 |
| TC02 - All products | 6 | 6 | 0 | 297.83 | 40 | 574 | 574 | 200 |
| TC03 - Filter products category | 6 | 6 | 0 | 385.00 | 50 | 610 | 610 | 200 |
| TC04 - Aquarium light category | 6 | 6 | 0 | 605.00 | 51 | 875 | 875 | 200 |
| TC05 - Aquatic plants category | 6 | 6 | 0 | 172.83 | 35 | 450 | 450 | 200 |
| TC06 - Knowledge page | 6 | 6 | 0 | 64.50 | 27 | 194 | 194 | 200 |
| TC07 - Store system page | 6 | 6 | 0 | 140.67 | 28 | 243 | 243 | 200 |
| TC08 - Product page 1 | 6 | 6 | 0 | 246.17 | 35 | 554 | 554 | 200 |
| TC09 - Product page 2 | 6 | 6 | 0 | 349.33 | 37 | 798 | 798 | 200 |
| TC10 - Search page | 6 | 6 | 0 | 851.17 | 29 | 4012 | 4012 | 200 |

## 10. Hình Ảnh Kết Quả

### 10.1. Dashboard Tổng Quan

![JMeter dashboard](docs/images/thuysinhtim-jmeter-dashboard.png)

### 10.2. Biểu Đồ Thời Gian Phản Hồi

![Response times](docs/images/thuysinhtim-response-times.png)

### 10.3. Biểu Đồ Throughput

![Throughput](docs/images/thuysinhtim-throughput.png)

## 11. Nhận Xét

Website `https://thuysinhtim.vn/` phản hồi thành công trong bài kiểm thử tải nhẹ với 10 test case. Toàn bộ 60 request đều trả về status code `200 OK`, tỉ lệ lỗi là `0.00%`.

Trang có thời gian phản hồi trung bình cao nhất là `TC01 - Home page` với `1246.33 ms`. Request có thời gian phản hồi cao nhất thuộc `TC10 - Search page` với `4012 ms`. Các trang còn lại phản hồi trung bình trong khoảng từ `64.50 ms` đến `605.00 ms`.

Với cấu hình tải nhỏ, kết quả cho thấy website hoạt động ổn định và không phát sinh lỗi HTTP trong quá trình kiểm thử. Tuy nhiên, đây mới là kịch bản kiểm thử cơ bản, chưa tải toàn bộ tài nguyên nhúng như ảnh, CSS hoặc JavaScript, và chưa mô phỏng đầy đủ hành vi người dùng thực tế.

## 12. Kết Luận

Qua bài thực hành, em đã nắm được quy trình cơ bản khi sử dụng Apache JMeter để kiểm thử hiệu năng website: tạo Test Plan, cấu hình Thread Group, tạo HTTP Request, thêm Assertion, chạy test bằng non-GUI mode và đọc báo cáo kết quả.

Bài kiểm thử cho thấy website `thuysinhtim.vn` phản hồi thành công với tải nhẹ, toàn bộ request đều pass. Để đánh giá hiệu năng đầy đủ hơn, có thể mở rộng kịch bản với nhiều mức tải hơn, thời gian chạy dài hơn và các luồng nghiệp vụ thực tế như xem chi tiết sản phẩm, tìm kiếm, thêm sản phẩm vào giỏ hàng trong môi trường được phép.
