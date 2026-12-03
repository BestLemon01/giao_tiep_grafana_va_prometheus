# KẾT NỐI GRAFANA VỚI PROMETHEUS TRONG DOCKER COMPOSE

## 1. Các bước cấu hình Data Source trên Grafana (`http://localhost:3000`)
1. Đăng nhập tài khoản mặc định `admin` / `admin`.
2. Chọn menu **Connections** -> **Data sources** -> **Add data source**.
3. Chọn **Prometheus**.
4. Tại ô **Prometheus server URL**, nhập: **`http://prometheus:9090`**.
5. Nhấn **Save & test** -> Hiển thị thông báo xanh *"Successfully queried the Prometheus API"*.

## 2. Giải thích bẫy URL: `http://prometheus:9090` vs `http://localhost:9090`
- **Bắt buộc dùng `http://prometheus:9090`**, không dùng `localhost:9090`.
- **Lý do:** Grafana và Prometheus chạy trong 2 Docker container tách biệt trên cùng mạng Docker Compose. Bên trong container Grafana, `localhost` chỉ trỏ về chính container Grafana (nơi không có port 9090), nên nếu nhập `localhost:9090` sẽ bị lỗi `Connection refused`.
- Nhờ Docker Embedded DNS, container Grafana có thể gọi thẳng container Prometheus thông qua **tên service** `prometheus` ở cổng nội bộ `9090`.
