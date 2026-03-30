# 1. Vị trí module
Trong repo nhóm, module AI được đặt tại:

Capstone-Project/ai-service
# 2. Cách chạy khuyến nghị: Docker
Vào thư mục AI service:

cd ai-service
Build image:

docker build --no-cache -t nawaco-ai-service .
Run container:

docker run --rm -p 8000:8000 nawaco-ai-service
Sau khi chạy, mở:

http://127.0.0.1:8000/docs

http://127.0.0.1:8000/health
# 3. Cách chạy local bằng Python
Nếu không dùng Docker:

cd ai-service

python -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt

python -m uvicorn app.api:app --host 127.0.0.1 --port 8000

Sau đó mở:

http://127.0.0.1:8000/docs

# 4. Cách chạy local trên SpringBoot
Nếu chạy local thì vào đúng thư mục ai-service trước nhé. Sau đó tạo môi trường và chạy API bằng Python:

cd Capstone-Project\ai-service

python -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt

python -m uvicorn app.api:app --host 127.0.0.1 --port 8000


Chạy xong mở:

http://127.0.0.1:8000/docs

http://127.0.0.1:8000/health
Bạn có thể nhắn tự nhiên hơn như này:

Nếu muốn chạy local trước thì nhớ cd vào ai-service đã, rồi tạo .venv và chạy uvicorn. Lúc lên được thì vào /docs với /health để check.

# 5. API để Spring Boot gọi
AI service cung cấp 2 endpoint chính:

GET /health
POST /predict
Kiểm tra service sống

GET http://127.0.0.1:8000/health
Kết quả:

{"status":"ok"}
Gửi ảnh để OCR

POST http://127.0.0.1:8000/predict
Content-Type: multipart/form-data
file=<uploaded image>
Kết quả trả về:

{
  "filename": "test.jpg",
  "results": [
    {
      "box": [258,472,721,583],
      "label": "Current_pointer_reading_region",
      "text": "0008879",
      "yolo_conf": 0.76,
      "ocr_conf": 0.986,
      "heuristic": 0.5,
      "final_conf": 0.837,
      "raw_texts": []
    }
  ]
}

# 6. Cách tích hợp với Spring Boot
Spring Boot chỉ cần:

nhận ảnh từ mobile/web
gửi ảnh đó sang AI service bằng multipart request
nhận JSON kết quả OCR
xử lý/lưu dữ liệu tiếp
Ví dụ cấu hình trong Spring Boot:

ai.service.base-url=http://127.0.0.1:8000
# 7. Lưu ý

Route / không được định nghĩa, nên mở root có thể ra 404 Not Found
Dùng đúng:
/docs
/health
/predict
Lần chạy đầu tiên, PaddleOCR có thể tự tải model nên sẽ chậm hơn
Nếu dùng Docker thì cần Docker Desktop ở trạng thái Engine running