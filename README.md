# Giám sát người ra vào bằng camera mô phỏng

Ứng dụng Go đọc video MP4, phát hiện người trong từng ảnh và lưu lượt ghi nhận để xem trên dashboard. Hai video mẫu nằm trong `videos/`.

## Chạy

Cần Docker Engine và Docker Compose v2. Mở terminal tại thư mục dự án rồi chạy

```bash
docker compose up -d
```

Lần đầu Docker tải image và biên dịch Go, OpenCV. Mô hình nhận diện đã được kèm trong dự án.

- Dashboard tại [http://localhost:3000](http://localhost:3000)
- API tại [http://localhost:8000/docs](http://localhost:8000/docs)
- MinIO Console tại [http://localhost:9001](http://localhost:9001)

Kiểm tra trạng thái và xem nhật ký khi cần

```bash
docker compose ps
docker compose logs --tail=100 server ai-worker video-simulator
```

Dừng ứng dụng bằng `docker compose down`. Lệnh này giữ volume dữ liệu. Tránh dùng `docker compose down -v` nếu cần giữ ảnh và lịch sử.

Compose dùng tên dự án `building-reid-monitor-go` để tách volume khỏi các dự án khác. Dữ liệu của volume mang tên `project-iii_*` vẫn được giữ nguyên và không tự nhập vào ứng dụng này.

## Dashboard

- Danh sách hiển thị mỗi mã đối tượng một lần, có tìm kiếm và chuyển trang.
- Chọn một mã để xem ảnh cắt theo vùng phát hiện của chính mã đó.
- Chọn chuỗi theo camera, chọn từng ảnh hoặc phát lại chuỗi ảnh theo thời gian.
- Xem lớn ảnh đã chọn bằng nút **Xem lớn**. Danh sách tự cập nhật mỗi 15 giây.

Chuỗi phát lại dùng các ảnh đã lưu, không tạo tệp MP4 mới. Hồ sơ hiển thị tối đa 500 ảnh gần nhất. Mã đối tượng được ước lượng bằng đặc trưng màu và vị trí gần đây trong cùng camera. Kết quả có thể nhầm khi đổi góc nhìn, ánh sáng hoặc trang phục. Hệ thống chưa xác định chiều vào hay ra theo cửa và không xác minh danh tính thật.

## Video đầu vào

Đặt MP4 trong thư mục con theo camera

```text
videos/
  camera1/camera1.mp4
  camera2/camera2.mp4
```

Simulator quét định kỳ và phát lặp mỗi video. Tên thư mục là mã camera. Mặc định lấy một ảnh mỗi 2 giây qua `SAMPLE_INTERVAL_SECONDS`. Có thể đổi giá trị trong Compose và chạy lại `docker compose up -d`.

## Kiến trúc

```text
MP4 → video-simulator → MinIO → server → ai-worker
                                  ↓
                              PostgreSQL → dashboard
```

Worker dùng YOLOX-S từ [OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/main/models/object_detection_yolox) để phát hiện người và histogram HSV để tạo đặc trưng màu 96 phần tử. API ghép mã theo độ tương đồng cosine và vị trí gần đây. Ngưỡng so khớp mặc định là `REID_THRESHOLD=0.88`.

Mô hình được nhúng trong worker từ `internal/personmodel/`. SHA-256 là `c5c2d13e59ae883e6af3b45daea64af4833a4951c92d116ec270d9ddbe998063`. Giấy phép Apache 2.0 nằm cùng mô hình.

Compose dùng PostgreSQL 18 và volume tại `/var/lib/postgresql`. Với volume PostgreSQL của bản cũ, phiên bản dữ liệu phải tương thích với PostgreSQL 18. Thực hiện sao lưu và nâng cấp theo hướng dẫn PostgreSQL nếu đang dùng phiên bản khác.

## API

| Phương thức | Đường dẫn | Chức năng |
| --- | --- | --- |
| GET | `/healthz` | Trạng thái API |
| GET | `/api/v1/stats` | Thống kê |
| GET | `/api/v1/cameras` | Camera và ảnh mới nhất |
| GET | `/api/v1/appearances` | Lượt gần nhất, nhận `limit`, `camera_id`, `person_id` |
| GET | `/api/v1/persons` | Danh sách mã người, hỗ trợ `limit`, `offset`, `q` |
| GET | `/api/v1/persons/{person_id}` | Lịch sử một mã người |
| POST | `/api/v1/frames` | Xử lý ảnh đã lưu trong MinIO |
| GET | `/api/v1/media/{key}` | Đọc ảnh từ MinIO |

API và worker có tài liệu tại `/docs` và đặc tả tại `/openapi.json`. Worker lắng nghe cổng 8001 trong mạng Compose.

## Kiểm thử

```bash
go test ./...
go vet ./...
```

Để chạy kiểm thử OpenCV ngoài Docker cần Go 1.25, C++17, pkg-config và OpenCV 4. Kiểm thử PostgreSQL cần biến `TEST_DATABASE_URL` trỏ tới cơ sở dữ liệu thử nghiệm có quyền tạo schema.

```bash
go test -tags opencv ./...
```

Kiểm thử phần nhóm ảnh và cắt ảnh của dashboard bằng `node --test tests/gallery.test.cjs`.
