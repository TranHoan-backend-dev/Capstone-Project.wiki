# 1. Vị trí module
Trong repo nhóm, module AI được đặt tại:

be/apps/ai-service
# 2. Mục đích
Module AI này cung cấp API để:

kiểm tra trạng thái service
nhận ảnh đồng hồ nước
xử lý YOLO + PaddleOCR
trả về kết quả OCR cho backend Spring Boot
# 3. Cách chạy khuyến nghị: Docker
Khuyến nghị dùng Docker để tránh lỗi môi trường Python giữa các máy.

Bước 1: vào thư mục module

cd Capstone-Project\ai-service

Bước 2: build image

docker build --no-cache -t nawaco-ai-service .

Bước 3: chạy container

docker run --rm -p 8000:8000 nawaco-ai-service

Bước 4: kiểm tra

Mở các đường dẫn sau trên trình duyệt:


http://127.0.0.1:8000/docs

http://127.0.0.1:8000/health

# 4. Cách chạy local bằng Python
Chỉ dùng cách này khi máy đã có Python 3.10.

Bước 1: vào thư mục module
cd Capstone-Project\ai-service
Bước 2: tạo virtual environment bằng Python 3.10
Nếu máy có nhiều phiên bản Python, ưu tiên dùng:

py -3.10 -m venv .venv
Nếu máy chỉ có sẵn Python 3.10 mặc định thì có thể dùng:

python -m venv .venv
Bước 3: kích hoạt môi trường
.venv\Scripts\activate

Bước 4: cài dependency

python -m pip install --upgrade pip setuptools wheel

pip install -r requirements.txt
Bước 5: chạy API
python -m uvicorn app.api:app --host 127.0.0.1 --port 8000
Bước 6: kiểm tra
Mở:

http://127.0.0.1:8000/docs
http://127.0.0.1:8000/health
# 5. API để Spring Boot gọi
## 5.1 Kiểm tra service
GET /health
Ví dụ:

GET http://127.0.0.1:8000/health
Kết quả:

{
  "status": "ok"
}
## 5.2 Gửi ảnh để OCR
POST /predict
Content-Type: multipart/form-data
file=<image>
Ví dụ:

POST http://127.0.0.1:8000/predict
Kết quả trả về:

{
  "filename": "test.jpg",
  "results": [
    {
      "box": [258, 472, 721, 583],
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
Spring Boot không chạy trực tiếp module Python này.
Spring Boot chỉ cần gọi HTTP API sang AI service.

Luồng tích hợp:

Spring Boot nhận ảnh từ mobile/web
Spring Boot gửi ảnh sang AI service bằng multipart request
AI service xử lý và trả JSON kết quả
Spring Boot xử lý/lưu dữ liệu tiếp
Ví dụ cấu hình:

ai.service.base-url=http://127.0.0.1:8000
# 7. Lưu ý quan trọng
Khuyến nghị dùng Docker để chạy module AI.
Nếu chạy local bằng Python, nên dùng Python 3.10.
Nếu dùng Python 3.12/3.13 có thể bị lỗi cài dependency, đặc biệt ở numpy.
Lần chạy đầu tiên, PaddleOCR có thể tự tải model nên sẽ chậm hơn bình thường.
Nếu dùng Docker thì Docker Desktop phải ở trạng thái Engine running.
Các endpoint chính:
/docs
/health
/predict
# 8. Troubleshooting
Lỗi cài dependency bằng pip
Nguyên nhân thường là do dùng sai phiên bản Python.

Cách xử lý:

dùng Python 3.10
hoặc chạy bằng Docker
Lỗi không chạy được uvicorn
Nguyên nhân:

dependency chưa cài xong
Cách xử lý:

python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
Lỗi Docker không chạy
Kiểm tra:

Docker Desktop đã mở chưa
trạng thái có phải Engine running không

# Chạy trên VPS:
python3.10 -m venv .venv <br/>
python3.10 -m pip install --upgrade pip setuptools wheel <br/>
python3.10 -m pip install -r requirements.txt <br/>
python3.10 -m uvicorn app.api:app --host 127.0.0.1 --port 8001 --reload