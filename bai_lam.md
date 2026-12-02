# Bài làm DevOps – ShopLite

Họ tên: Phạm Công Thành
Mã sinh viên: 101095
Lớp: CNTT1
Repository: https://github.com/phamcongthanhvn2k6/-HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up` báo lỗi `service "web" depends on undefined service "api"` ngay khi phân tích cấu hình. | Trong `junior/docker-compose.yml`, dịch vụ `web` khai báo `depends_on: - api`, nhưng tên dịch vụ ứng dụng thực tế là `shop`. | Sửa `depends_on` của `web` sang `shop` với điều kiện `condition: service_healthy`. | `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config` |
| 2 | Container `web` (Nginx) khởi động thất bại với lỗi mount (`not a directory` / `Is a directory`) trong output `docker compose up` và `docker compose logs web`. | Volume của `web` gắn thư mục `./nginx` vào tệp `/etc/nginx/conf.d/default.conf:ro` thay vì gắn tệp cấu hình. | Đổi volume thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro`. | `docker compose -f junior/docker-compose.yml ps` và `docker compose -f junior/docker-compose.yml logs web` |
| 3 | Container `shop` không kết nối được CSDL, `docker compose logs shop` báo `FATAL: database "shoplite" does not exist`. | Dịch vụ `db` tạo CSDL `POSTGRES_DB: shop`, trong khi `shop` kết nối tới `DB_NAME: shoplite`. | Sửa `POSTGRES_DB` của dịch vụ `db` thành `shoplite` cho khớp với `DB_NAME`. | `curl -s http://localhost:8085/actuator/health` trả `"status":"UP"` và `components.db.status` là `"UP"` |
| 4 | Gọi `http://localhost:8085/api/products` trả về `502 Bad Gateway`; `docker compose logs web` báo `connect() failed (111: Connection refused)` tới `shop:8080`. | Dịch vụ `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`), nhưng `junior/nginx/default.conf` cấu hình `proxy_pass http://shop:8080;`. | Sửa `proxy_pass` trong `junior/nginx/default.conf` thành `http://shop:9090;`. | `curl -i http://localhost:8085/api/products` trả HTTP `200 OK` |
| 5 | Lần khởi động đầu tiên trên volume trống, `shop` khởi động trước khi PostgreSQL sẵn sàng nên gặp lỗi kết nối và bị restart; `docker compose ps` không hiển thị trạng thái `healthy`. | `junior/docker-compose.yml` thiếu `healthcheck` cho `db` và `shop`, và `shop` chỉ dùng `depends_on: - db` (không chờ `service_healthy`). | Thêm `healthcheck` dùng `pg_isready` cho `db`, `wget` gọi `http://localhost:9090/actuator/health` cho `shop`; đặt `depends_on: db: condition: service_healthy` cho `shop`. Bổ sung thêm `restart: unless-stopped` cho cả 3 dịch vụ, chỉ mở cổng trên `web` và giới hạn `mem_limit: 512m` cho `shop`. | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` (kiểm tra `db` và `shop` đều `healthy`, `RestartCount` của `shop` bằng 0) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger (`on`)**: Đang cấu hình `release: types: [published]` nên không chạy khi push tag `phat-hanh-*`. Đã sửa thành `push: tags: ['phat-hanh-*']`.
2. **Thiếu quyền ghi GHCR (`permissions`)**: Chỉ có `contents: read`, dẫn đến lỗi `403 permission_denied` khi đẩy image lên `ghcr.io`. Đã bổ sung `packages: write`.
3. **Thiếu tham số `distribution` ở `actions/setup-java@v4`**: Workflow báo lỗi thiếu input bắt buộc `distribution`. Đã thêm `distribution: temurin` và `gradle/actions/setup-gradle@v4` để cache Gradle.
4. **Lệnh chạy test sai trên Linux**: `run: gradlew test` gây lỗi `gradlew: command not found` (và có thể thiếu quyền thực thi). Đã sửa thành `chmod +x gradlew && ./gradlew test`.
5. **Không đẩy image (`push: false`)**: Bước `docker/build-push-action@v6` đặt `push: false` nên image không được đẩy lên GHCR. Đã đổi thành `push: true`.
6. **Chuẩn hoá tên chủ sở hữu chữ thường & phần nâng cao (4.3.4 c, d)**:
   - Chuyển `github.repository_owner` sang chữ thường trước khi tạo tên image `ghcr.io/<owner>/shoplite-shop:<tag>`.
   - Tách job `test` và cho job `image` dùng `needs: test` để đảm bảo chỉ build và push image khi test xanh.
   - Gắn thêm tag `latest` song song với tag `${{ github.ref_name }}`.
   - Truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` (đã có `ARG APP_VERSION` / `ENV APP_VERSION`) để `GET /api/version` của image phát hành trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán các lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf` khiến hệ thống không lên được hoặc báo 502. | Chỉ ra 4 lỗi cấu hình (`depends_on: api`, mount thư mục `./nginx` vào file `default.conf`, lệch `POSTGRES_DB=shop` với `DB_NAME=shoplite`, `proxy_pass` cổng `8080` thay vì `9090`) và đề xuất thêm `healthcheck` + `condition: service_healthy`. | **Giữ** toàn bộ phần sửa 4 lỗi cấu hình và `healthcheck` vì khớp trực tiếp với cấu hình `SERVER_PORT=9090` và yêu cầu khởi động không lỗi; kiểm chứng cú pháp lại bằng `docker compose --env-file junior/.env.example config`. |
| 2 | Rà soát và sửa các lỗi trong `.github/workflows/release.yml` để build, test và push image lên GHCR khi push tag `phat-hanh-*`, kèm tag `latest` và truyền `APP_VERSION` theo tên tag. | Đề xuất đổi trigger sang `push.tags: ['phat-hanh-*']`, thêm `packages: write`, thêm `distribution: temurin`, sửa `./gradlew test`, bật `push: true`, tách job `test` với `needs: test`, chuyển `owner` sang chữ thường và truyền `build-args: APP_VERSION=${{ github.ref_name }}`. | **Giữ** cấu trúc tách 2 job (`test` -> `image`) và `build-args` vì đáp ứng cả yêu cầu bắt buộc (4.3.2) lẫn nâng cao (4.3.4 c, d) và tận dụng được `ARG APP_VERSION` đã viết sẵn trong `app/Dockerfile`. |
