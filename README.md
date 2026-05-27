# Báo Cáo Thực Hành Kiểm Thử API Bằng Postman

## 1. Thông Tin Bài Làm

- Môn học: Đánh giá và kiểm định chất lượng phần mềm
- Chủ đề: Học công cụ kiểm thử Postman
- Công cụ sử dụng: Postman, Newman, Node.js
- API thực hành: JSONPlaceholder REST API
- Hình thức nộp: GitHub repository có `README.md`, Postman collection, environment, báo cáo kết quả và hình ảnh minh hoạ.

## 2. Mục Tiêu

Bài thực hành nhằm tìm hiểu quy trình kiểm thử API bằng Postman, bao gồm gửi request HTTP, quản lý biến môi trường, viết test script, chạy toàn bộ collection và xuất báo cáo kết quả. Ngoài thao tác trên Postman, bài làm sử dụng Newman để chạy collection bằng command line, giúp việc kiểm thử có thể lặp lại và dễ tích hợp vào CI/CD.

## 3. Tài Liệu Tham Khảo

- Video bài học: https://www.youtube.com/watch?v=MFxk5BZulVU
- Postman Learning Center - Variables: https://learning.postman.com/docs/sending-requests/variables/variables/
- Postman Learning Center - Collection Runner: https://learning.postman.com/docs/postman/collection-runs/running-multiple-iterations/
- Postman Learning Center - Newman: https://learning.postman.com/docs/collections/using-newman-cli/installing-running-newman/
- JSONPlaceholder Guide: https://jsonplaceholder.typicode.com/guide/

## 4. Sản Phẩm Trong Repository

| Thành phần | Đường dẫn | Mô tả |
| --- | --- | --- |
| Báo cáo | `README.md` | Tài liệu báo cáo bài thực hành và hình ảnh minh hoạ |
| Postman collection | `postman/jsonplaceholder.postman_collection.json` | Collection gồm các request và test script |
| Postman environment | `postman/jsonplaceholder.postman_environment.json` | Biến môi trường dùng khi chạy collection |
| Kết quả JSON | `reports/newman-results.json` | Kết quả chạy collection bằng Newman |
| Báo cáo HTML | `reports/newman-report.html` | Báo cáo trực quan sau khi chạy collection |
| Hình ảnh minh hoạ | `docs/images/` | Ảnh cấu trúc repo và kết quả thực hiện |

## 5. Chuẩn Bị Môi Trường

Cần cài đặt:

- Postman Desktop App để import và chạy collection bằng giao diện.
- Node.js và npm để chạy Newman từ command line.

Cài đặt thư viện:

```bash
npm install
```

Chạy collection bằng Newman:

```bash
npm run test:postman
```

Chạy collection và xuất báo cáo HTML:

```bash
npm run test:postman:html
```

## 6. Nội Dung Kiểm Thử

Collection sử dụng API công khai JSONPlaceholder để kiểm thử các thao tác REST cơ bản.

| STT | Request | Method | Nội dung kiểm thử |
| --- | --- | --- | --- |
| 1 | `/posts` | GET | Lấy danh sách bài viết, kiểm tra status 200, response là mảng và có dữ liệu |
| 2 | `/posts/{{postId}}` | GET | Lấy chi tiết bài viết theo biến môi trường `postId` |
| 3 | `/posts/{{postId}}/comments` | GET | Lấy danh sách bình luận và kiểm tra đúng `postId` |
| 4 | `/posts` | POST | Tạo bài viết mới, kiểm tra status 201 Created và dữ liệu trả về |
| 5 | `/posts/{{postId}}` | PUT | Cập nhật bài viết và kiểm tra dữ liệu sau khi cập nhật |
| 6 | `/posts/{{postId}}` | DELETE | Xoá bài viết giả lập và kiểm tra request thành công |

## 7. Kỹ Thuật Postman Đã Áp Dụng

- Sử dụng environment variables: `baseUrl`, `userId`, `postId`, `timeoutMs`.
- Sử dụng headers `Accept: application/json` và `Content-Type: application/json`.
- Viết pre-request script để tạo dữ liệu động cho request POST.
- Viết test script bằng `pm.test`, `pm.expect`, `pm.response.to.have.status`.
- Kiểm tra status code, content type, response time, cấu trúc JSON và giá trị field.
- Chạy tự động toàn bộ collection bằng Newman và xuất báo cáo JSON/HTML.

## 8. Kết Quả Thực Hiện

Kết quả chạy collection bằng Newman:

| Nội dung | Kết quả |
| --- | --- |
| Số request đã chạy | 6 |
| Request thất bại | 0 |
| Số assertion | 22 |
| Assertion thất bại | 0 |
| Kết luận | Tất cả test case đều pass |

### 8.1. Cấu Trúc Repository

![Cấu trúc file bài nộp](docs/images/project-structure.png)

### 8.2. Kết Quả Chạy Newman CLI

![Kết quả chạy Newman CLI](docs/images/newman-cli-result-1.png)
![Kết quả chạy Newman CLI](docs/images/newman-cli-result-2.png)
![Kết quả chạy Newman CLI](docs/images/newman-cli-result-3.png)

### 8.3. Báo Cáo HTML Newman

![Báo cáo HTML Newman](docs/images/newman-html-report.png)

## 9. Cách Import Và Chạy Trên Postman

1. Mở Postman.
2. Chọn Import.
3. Import file `postman/jsonplaceholder.postman_collection.json`.
4. Import file `postman/jsonplaceholder.postman_environment.json`.
5. Chọn environment `JSONPlaceholder Demo Environment`.
6. Chạy từng request hoặc chạy toàn bộ collection bằng Collection Runner.

## 10. Kết Luận

Qua bài thực hành, em đã nắm được các thao tác kiểm thử API cơ bản bằng Postman, biết cách tổ chức collection, sử dụng biến môi trường, viết assertion và chạy tự động bằng Newman. Kết quả kiểm thử cho thấy toàn bộ request và assertion đều thực hiện thành công.
Bài thực hành này giúp em hiểu rõ hơn về quy trình kiểm thử API và cách sử dụng công cụ Postman hiệu quả trong việc đảm bảo chất lượng phần mềm.