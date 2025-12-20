# **Khai báo service mới**

Yêu cầu đầu tiên: phải chạy postgres và kong gateway

Sau khi kong gateway đã chạy ổn định, khai báo từng service một với yêu cầu như sau:

```http
POST http://localhost:8001/services/

{
  "name": "tên-service",
  "protocol": "http",
  "host": "tên-service",
  "port": cổng_đã_khai_báo_trong_Dockerfile
}
```

Nếu kết quả ra **201 Created** là ok

Lưu ý, giá trị của port phải là **số nguyên**

---

# **Khai báo route**

Khai báo với cú pháp như sau:

```http
POST http://localhost:8001/services/tên_service-service/routes

{
  "name": "tên_service-route",
  "paths": ["/tên_service"],
  "strip_path": true
}
```

Nếu kết quả ra **201 Created** là ok