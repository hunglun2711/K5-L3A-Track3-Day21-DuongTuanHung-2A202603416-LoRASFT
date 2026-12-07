# Data card · chỉ cho đường tự do

Nhóm đi đường LogiX thì bỏ qua file này. Viết ngắn, mỗi ô 1–3 câu.

## Dữ liệu train
- Nguồn: Sinh tổng hợp từ script `examples/free/make_orders.py` trong repo lab (240 tin nhắn đặt hàng tiếng Việt kèm JSON đầu ra, tách theo `group` lấy 210 dòng train vào `data/custom/train.jsonl`).
- License, quyền dùng: Dữ liệu synthetic 100% tạo từ template và danh sách sản phẩm/tỉnh thành hư cấu của bài lab, không chứa thông tin cá nhân thật nên được phép sử dụng và huấn luyện tự do.
- Số example → số row: 210 → 210 · token p50 / p95: 182 / 203 (max 212) · share được tính loss: 25.1% (9,619 / 38,255 token)
- Đã làm sạch gì, bỏ gì, vì sao: Kiểm tra toàn bộ 210 dòng qua `steps/1_mask_audit.py` và `steps/2_train.py`: mọi dòng đều hợp lệ (`skipped = 0`), độ dài ≤ 212 token (nhỏ hơn `max_length = 1536`) nên không cần cắt bỏ dòng nào.

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: Đo khả năng trích xuất đúng cấu trúc JSON đơn hàng (`san_pham`, `so_luong`, `tinh`, `giao_nhanh`) từ tin nhắn tiếng Việt tự nhiên — đây là bài toán structured extraction thực tế và chấm khách quan bằng parser.
- Nguồn và số item: `data/custom/dev.jsonl` gồm 30 item (đánh giá live 20 item đầu với `--limit 20`, `k = 3`) · scorer: `json` · ngưỡng PASS: 1.0
- Vì sao benchmark là held-out: Tách bằng `steps/1_mask_audit.py --split 0.15` theo `group = tpl{i}-{san_pham}` nên toàn bộ biến thể cùng cặp template–sản phẩm chỉ nằm một phía; kết quả đo overlap exact / near / group = 0 / 0 / 0.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua): Scorer `json` trích đối tượng JSON trong phản hồi và so sánh từng cặp key/value sau chuẩn hóa NFC/casefold: có thể cho qua câu trả lời đúng JSON nhưng kèm văn bản thừa xung quanh (sai yêu cầu "Không giải thích"), và ngược lại có thể chấm sai nếu model trả lời hợp nghĩa nhưng dùng cách viết khác (ví dụ viết tắt tên tỉnh hoặc chuỗi `"true"` thay vì boolean `true`).

## Regression
- Đo thứ gì không được train: Đo bằng tập `LogiX SQL` dev (20 task đầu, prompt `few`-shot giống nhau ở cả `base` và `adapted`) để kiểm tra xem LoRA adapter trích xuất JSON có làm giảm năng lực sinh truy vấn `SELECT` SQLite hay không.
