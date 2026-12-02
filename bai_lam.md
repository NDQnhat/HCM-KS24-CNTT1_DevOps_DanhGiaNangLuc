# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Duy Quang Nhật
Mã sinh viên: N24DTCN119
Lớp: HCM-KS24-CNTT1
Repository: https://github.com/NDQnhat/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [v] 4.1.1 Git  - [v] 4.1.2 Nginx  - [v] 4.1.3 PostgreSQL
- [v] 4.2.1 Dockerfile  - [v] 4.2.2 docker-compose  - [v] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố và nhật ký AI

Các lệnh dưới đây là lệnh kiểm chứng dự kiến; chưa chạy nên chưa ghi kết quả là đạt.

#### 4.3.1. Hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up` báo lỗi ở `junior/docker-compose.yml`; web phụ thuộc service `api` không tồn tại. | Tên service không khớp, cấu hình mount cả thư mục vào đường dẫn file Nginx. | Cho web phụ thuộc `shop`, mount đúng `default.conf`; giữ nguyên tên service. | `docker compose -f junior/docker-compose.yml config` rồi `docker compose -f junior/docker-compose.yml up -d --build`; xem `docker compose -f junior/docker-compose.yml ps`. Chưa chạy. |
| 2 | Truy cập qua web không tới được shop; xem `junior/nginx/default.conf`. | Nginx chuyển tiếp tới cổng `8080`, trong khi shop chạy cổng `9090`. | Đổi upstream thành `shop:9090`; chỉ web mở cổng máy `8085`. | `curl -i http://localhost:8085/api/products` — mong đợi HTTP 200. Chưa chạy. |
| 3 | Shop có thể chạy trước PostgreSQL; healthcheck/DB không đồng nhất. | `depends_on` dạng ngắn chỉ đợi container khởi động, không đợi DB sẵn sàng; tên DB healthcheck không khớp cấu hình `shoplite`. | Thêm healthcheck cho db và shop, đợi `service_healthy`; đồng bộ DB là `shoplite`. Thêm restart policy và giới hạn bộ nhớ shop. | `docker compose -f junior/docker-compose.yml ps`; `curl http://localhost:8085/actuator/health` — mong đợi cả `status` và `db` là `UP`. Chưa chạy. |

#### 4.3.2. Pipeline phát hành

| Hiện tượng | Nguyên nhân | Cách sửa | Kiểm chứng |
|---|---|---|---|
| Workflow cũ chỉ chạy khi publish Release và không đẩy image | Trigger không phải push tag theo yêu cầu, push false, thiếu quyền ghi package và kiểm tra test trước build | Chạy khi push `phat-hanh-*`, test trước job build, bật push, gắn tag phiên bản và `latest`, truyền tên tag vào APP_VERSION | |

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Bạn là trợ lý DevOps, nhiệm vụ của bạn là tìm và sửa lỗi cùng release workflow. Bối cảnh: hệ thống production trong junior/ gồm Nginx mở cổng máy 8085, chuyển tiếp tới shop chạy cổng container 9090, rồi kết nối PostgreSQL; workflow: .github/workflows/release.yml cần chạy test và đẩy image lên GHCR khi push tag `phat-hanh-*`. Giới hạn: không đổi tên service, giữ cổng 9090. Đầu ra: chỉ ra hiện tượng, nguyên nhân, cách sửa và lệnh kiểm chứng | Đồng bộ cấu hình DB/cổng, thêm healthcheck và đợi DB khỏe, sửa Nginx, để test chạy trước khi đẩy image và lấy version từ tag | Giữ: các sửa đổi gọn, đúng yêu cầu |
