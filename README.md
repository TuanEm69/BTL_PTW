# I. lý thuyết: 
## 1. Docker là gì?
**Docker** là một nền tảng mã nguồn mở cho phép lập trình viên đóng gói ứng dụng và tất cả các thành phần phụ thuộc của nó (như mã nguồn, thư viện, môi trường runtime, cấu hình hệ thống...) vào trong một đơn vị duy nhất gọi là **Container**.
Để dễ hiểu, có thể so sánh Docker với mô hình ảo hóa truyền thống:
* **Mô hình truyền thống (Virtual Machine - VM):** Giống như việc thuê một căn hộ nguyên căn. Mỗi căn hộ phải xây dựng nền móng riêng, hệ thống điện nước độc lập (Hệ điều hành ảo hóa riêng - Guest OS), rất nặng nề và tốn tài nguyên phần cứng.
* **Mô hình Docker (Container):** Giống như việc thuê một phòng trong khu chung cư. Tất cả các phòng đều dùng chung nền móng, chung hệ thống thang máy, bảo vệ (Dùng chung nhân hệ điều hành của máy chủ - Host OS Kernel). Mỗi phòng vẫn hoàn toàn biệt lập, an toàn nhưng cực kỳ nhẹ và khởi động chỉ trong vài giây.
### Các thành phần cốt lõi của Docker:
* **Docker Image:** Giống như một "bản thiết kế" hoặc đĩa cài đặt đóng băng của ứng dụng. Nó chứa code, runtime, thư viện hệ thống và có tính chất bất biến (Read-only).
* **Docker Container:** Là một "thể hiện" (Instance) đang chạy thực tế từ Docker Image. Bạn có thể khởi tạo, dừng, xóa container dễ dàng.
* **Dockerfile:** Một tệp văn bản chứa tập hợp các câu lệnh tuần tự để tự động xây dựng (build) nên một Docker Image từ mã nguồn thuần.
## 2. Các từ khóa trong `docker-compose.yml`
`docker-compose` là công cụ giúp quản lý, định nghĩa và vận hành hệ thống gồm nhiều container (Multi-container) cùng lúc chỉ bằng một file cấu hình duy nhất theo định dạng YAML.
Dưới đây là các từ khóa phổ biến được phân loại theo từng nhóm đối tượng cụ thể:
### A. Từ khóa cấp cao nhất (Root Level Keywords)
| Từ khóa | Ý nghĩa | Ví dụ minh họa |
| :--- | :--- | :--- |
| **`version`** | Định nghĩa phiên bản cấu hình của Docker Compose sử dụng (Hiện tại thường dùng bản `3` hoặc bỏ qua ở các bản mới). | `version: '3.8'` |
| **`services`** | Khu vực bắt buộc, dùng để định nghĩa danh sách các container (ứng dụng thành phần) sẽ được khởi chạy. | `services:` *(Theo sau là các service)* |
| **`networks`** | Định nghĩa mạng ảo biệt lập riêng để các service có thể kết nối và giao tiếp nội bộ với nhau. | `networks:` *(Theo sau là tên mạng)* |
| **`volumes`** | Định nghĩa không gian lưu trữ dữ liệu bền vững (không bị mất đi ngay cả khi container bị xóa hoàn toàn). | `volumes:` *(Theo sau là tên ổ đĩa ảo)* |
### B. Từ khóa mô tả một Service (Container)
Nằm thụt lề bên trong mục `services:`, dùng để cấu hình chi tiết cho từng container cụ thể:
* **`image`**: Chỉ định Docker Image được dùng để tạo container (Tải từ Docker Hub hoặc lấy ở local).
* **`build`**: Chỉ định đường dẫn tới thư mục chứa `Dockerfile` để Docker tự động build ra image trực tiếp thay vì tải bản dựng sẵn.
* **`ports`**: Ánh xạ (mapping) cổng từ Máy thật (Host) vào cổng của Container theo cấu hình `Cổng_Máy_Thật:Cổng_Container`.
* **`environment`**: Thiết lập các biến môi trường bên trong container (Ví dụ: thông số kết nối, mật khẩu database, chế độ chạy app).
* **`depends_on`**: Thiết lập thứ tự khởi chạy. Container này phải đợi container khác (như cơ sở dữ liệu) trạng thái sẵn sàng thì mới khởi động.
* **`volumes`**: Gắn vùng lưu trữ (đã định nghĩa ở root) hoặc liên kết trực tiếp một thư mục máy thật vào một đường dẫn bên trong container.
* **`networks`**: Chỉ định container này tham gia vào mạng ảo nào để giao tiếp với các service khác chung mạng.
* **`restart`**: Chính sách tự động khởi động lại container nếu nó bị lỗi đột ngột hoặc máy chủ bị sập (`always`, `unless-stopped`).
### C. Ví dụ minh họa tổng hợp file `docker-compose.yml`
Dưới đây là một file hoàn chỉnh mô tả một hệ thống gồm ứng dụng Web (Node.js/Python) kết nối tới cơ sở dữ liệu MySQL, cấu hình đầy đủ Network và Volume:
```yaml
version: '3.8'

services:
  # 1. Định nghĩa Service cho ứng dụng Web
  web_app:
    build: ./my-app-folder        # Build image từ Dockerfile trong thư mục ./my-app-folder
    ports:
      - "8080:3000"               # Người dùng truy cập cổng 8080 máy thật sẽ dẫn vào cổng 3000 của container
    environment:
      - NODE_ENV=production
      - DB_HOST=db_server         # Gọi tên service 'db_server' làm máy chủ database nhờ mạng chung
    depends_on:
      - db_server                 # Chờ database khởi động xong thì web_app mới chạy
    networks:
      - backend_network           # Tham gia vào mạng nội bộ
```
  # 2. Định nghĩa Service cho cơ sở dữ liệu
```yaml
  db_server:
    image: mysql:8.0              # Tải trực tiếp image MySQL bản 8.0 từ Docker Hub
    restart: always               # Tự động chạy lại nếu bị crash
    environment:
      MYSQL_ROOT_PASSWORD: my_secret_password
      MYSQL_DATABASE: app_db
    volumes:
      - db_data:/var/lib/mysql    # Gắn volume 'db_data' vào nơi chứa data của MySQL để giữ lại dữ liệu
    networks:
      - backend_network           # Tham gia vào mạng nội bộ
```
# 3. Định nghĩa Vùng lưu trữ dữ liệu bền vững độc lập
```yaml
volumes:
  db_data:                        # Khởi tạo vùng lưu trữ tên db_data

# 4. Định nghĩa Mạng kết nối độc lập
networks:
  backend_network:                # Tạo mạng ảo giúp các container cô lập hoàn toàn với bên ngoài
    driver: bridge
```

# II. Thực hành:
Bước 1: Tạo thư mục chứa dự án:
<img width="766" height="94" alt="image" src="https://github.com/user-attachments/assets/36fb8b47-0ee1-4c9f-a9cb-94fa228675a7" />

Bước 2: Cấu hình file docker-compose.yml để pull các dịch vụ:
<img width="1119" height="570" alt="image" src="https://github.com/user-attachments/assets/468a1312-bf26-4474-a0c0-4ac1ee111d15" />

BƯỚC 3: CẤU HÌNH THÀNH PHẦN FLASK API:
1. Tạo file flask_api/Dockerfile
<img width="1096" height="277" alt="image" src="https://github.com/user-attachments/assets/131d537c-0af4-4908-8e73-32c9ad47acbc" />
2. Tạo file flask_api/app.py
   <img width="1104" height="620" alt="image" src="https://github.com/user-attachments/assets/bacbcaf8-9679-4af7-935f-7d4fe873a505" />

BƯỚC 4: CẤU HÌNH GIAO DIỆN WEB NGINX:
1. Tạo file web_frontend/index.html
```Bash
nano web_frontend/index.html
```
<img width="1108" height="627" alt="image" src="https://github.com/user-attachments/assets/79c79e7a-aa92-4d29-8a59-1895b39b3d84" />
2. Tạo file web_frontend/style.css
```Bash
nano web_frontend/style.css
```
3. Tạo file web_frontend/script.js
```Bash
nano web_frontend/script.js
```
<img width="1019" height="458" alt="image" src="https://github.com/user-attachments/assets/a1c88b89-2abb-4970-b108-064bd8c6912e" />
BƯỚC 5: KHỞI CHẠY VÀ KÍCH HOẠT DATABASE
```Bash
docker compose up -d
```
<img width="1090" height="380" alt="image" src="https://github.com/user-attachments/assets/6de332f9-b11e-401c-b6bb-118f56f17b47" />

BƯỚC 6: Tạo bảng dữ liệu bên trong database MariaDB mà không cần dùng giao diện web:
```Bash
docker exec -i mariadb_service mysql -uroot -prootpassword weather_db << 'EOF'
CREATE TABLE IF NOT EXISTS current_weather (
    id INT AUTO_INCREMENT PRIMARY KEY,
    station_name VARCHAR(100) DEFAULT 'Hanoi Station',
    temperature FLOAT NOT NULL,
    wind_speed FLOAT NOT NULL,
    relative_humidity FLOAT NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

INSERT INTO current_weather (id, temperature, wind_speed, relative_humidity) 
VALUES (1, 25.0, 12.5, 80.0) 
ON DUPLICATE KEY UPDATE temperature=25.0;
EOF
```
Bước 7: Cấu hình InfluxDB:
- Sử dụng lệnh tạo database trên terminal:
```Bash
docker exec -it influxdb_service influx -execute "CREATE DATABASE weather_history"
```
Bước 8: Cấu hình Grafana:
1. HOÀN THÀNH LIÊN KẾT GRAFANA VỚI INFLUXDB
  <img width="1886" height="899" alt="image" src="https://github.com/user-attachments/assets/9d0381cb-7e5c-4093-aeaa-5ae131495c80" />
<img width="1609" height="869" alt="image" src="https://github.com/user-attachments/assets/978a84ae-09a8-499a-beeb-2cdac2ac81b7" />
2. VẼ BIỂU ĐỒ TRÊN GRAFANA & LẤY LINK IFRAME
<img width="1619" height="941" alt="image" src="https://github.com/user-attachments/assets/fd90377d-1a11-4ae5-b20d-3a8f6ceac3b8" />
<img width="1074" height="429" alt="image" src="https://github.com/user-attachments/assets/24d4d7d8-d147-4227-b4cf-137b6e183083" />
3. Thay đường link iframe vào index để nginx hiển thị được biểu đồ:
   <img width="1100" height="616" alt="image" src="https://github.com/user-attachments/assets/8308533b-a500-4597-b9cf-7059c147cd7a" />
4. Kiểm tra biểu đồ trên web ( do chưa cấu hình nodered để lấy dữ liệu nên biểu đồ đang nodata)
   <img width="1911" height="757" alt="image" src="https://github.com/user-attachments/assets/36c07300-40bf-437d-a088-556ac777584f" />

Bước 9: Cấu hình nodered lấy dữ liệu lưu vào mariadb, influxdb và kết nối tới bot tele:


<img width="1277" height="524" alt="image" src="https://github.com/user-attachments/assets/cbfff9a6-592a-4230-9ae6-900414d2d31c" />


- Kết quả:
  <img width="1897" height="984" alt="image" src="https://github.com/user-attachments/assets/fdfcac91-b487-4755-b7ac-5b295f0e62de" />
<img width="1227" height="915" alt="image" src="https://github.com/user-attachments/assets/0ab52863-1456-4bba-a340-123f4bbb57fe" />

- thực hành áp dụng: APP MONITOR + ALERT DATA REALTIME
    sử dụng docker compose có nhiều serivce 
    và các thành phần cần thiết để tạo thành ứng dụng:
     + nodered liên tục lấy dữ liệu từ nguồn nào đó (chứng khoán, thời tiết, giá vàng,...)
       nguồn thực tế, số liệu luôn động sau thời gian ngắn
     + nodered lưu trữ dữ liệu vào 2 database: mariadb để lưu giá trị tức thời
       lưu lịch sử vào influxdb
     + sử dụng grafana để trực quan hoá dữ liệu: vẽ biểu đồ
     + sử dụng nginx để làm webserver

    Bước 10: Backup:
  1. xuất tất cả các container ra file nén.
<img width="800" height="341" alt="image" src="https://github.com/user-attachments/assets/555ddc86-636f-445a-acca-0fd2fa5f5670" />


    2. xoá mọi container đang chạy
    <img width="1098" height="474" alt="image" src="https://github.com/user-attachments/assets/7020ed35-5f20-4792-878b-5104405b2b17" />

     3. load lại các container  từ file nén để khôi phục các container đã xoá
        <img width="796" height="274" alt="image" src="https://github.com/user-attachments/assets/47763d1b-6468-4e95-bb95-99b21d07892a" />
        <img width="1109" height="622" alt="image" src="https://github.com/user-attachments/assets/f9745a7c-5649-4fd5-a1ad-82f5aca46086" />
      <img width="1102" height="380" alt="image" src="https://github.com/user-attachments/assets/227ee1e0-e4ae-4240-a360-51d234442286" />

