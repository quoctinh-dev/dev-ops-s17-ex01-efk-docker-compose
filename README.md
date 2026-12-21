# dev-ops-s17-ex01-efk-docker-compose

## 1. Mục tiêu bài tập
Khắc phục lỗi Kibana không thể kết nối tới Elasticsearch trong môi trường Docker Compose và kiểm tra giao diện Kibana hoạt động ổn định tại cổng `5601`.

## 2. Nguyên nhân lỗi và cách xử lý
- **Nguyên nhân:** Elasticsearch lắng nghe giao tiếp HTTP/REST API ở cổng **9200**, trong khi cổng **9300** là transport port phục vụ giao tiếp nội bộ giữa các node. Cấu hình ban đầu dùng `ELASTICSEARCH_HOSTS=http://elasticsearch:9300` khiến Kibana kết nối sai cổng HTTP và báo lỗi `Elasticsearch is unreachable`.
- **Cách xử lý:** Sửa biến môi trường của `kibana` thành `ELASTICSEARCH_HOSTS=http://elasticsearch:9200`, cấu hình `depends_on` chờ `elasticsearch` sẵn sàng và ánh xạ cổng `5601:5601` để truy cập giao diện Kibana từ máy host.

## 3. Hướng dẫn chạy và kiểm tra
Khởi chạy các service bằng Docker Compose:
```bash
docker compose up -d
```

Kiểm tra trạng thái container:
```bash
docker compose ps
```

Kiểm tra nhanh Elasticsearch và Kibana:
- Elasticsearch: `http://localhost:9200`
- Kibana: `http://localhost:5601`

Dừng và dọn dẹp tài nguyên khi cần:
```bash
docker compose down -v
```

