# LAB 21 · Báo cáo (1 trang)

Nhóm: Dương Tuấn Hưng · Máy: Local Windows CPU (Intel Core i5-1135G7) · Adapter: live do nhóm train
Đường: Tự do (bộ trích đơn hàng JSON tiếng Việt `examples/free/orders.jsonl` + regression `LogiX SQL`) · Model: HuggingFaceTB/SmolLM2-135M-Instruct (Apache-2.0)
Repo: K5-L3A-Track3-Day21-DuongTuanHung-2A202603416-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Đang cập nhật link Drive/HF (adapter đã train tại `adapters/free-lora/` và 3 file GGUF tại `out/custom-*.gguf`) · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Trên tập `examples/free/orders.jsonl` (tách theo `group` thành 210 train / 30 dev, overlap `0 / 0 / 0`) với tokenizer `SmolLM2-135M-Instruct` ở mode `last`, loss chỉ tính trên phần JSON trả lời và `<|im_end|>` (`48 / 197` token ở row `ord-0000`, chiếm `25.1%` toàn tập train). Toàn bộ system prompt, tin nhắn người dùng và prefix `<|im_start|>assistant` bị mask (`-100`) để model không học thuộc prompt tĩnh hay tự bịa observation (tool results supervised = `False`).

## 2 · Train
Config: LoRA `r = 16`, `α = 32`, `dropout = 0.05`, `target_modules = all-linear`, `lr = 2e-4`, `1` epoch, `effective_batch = 8`, `4,884,480 / 139,399,488` tham số train (`3.50%`) · rows: `210` (`38,255` token, `25.1%` supervised) · thời gian: `5.3` phút (`318.1` giây, `27` steps).
Loss giảm đều từ `0.7295` (step 5) xuống `0.1362` (step 25, train loss trung bình `0.3483`), nhưng chỉ phản ánh độ khớp trên tập train nhỏ chứ không chứng minh model làm đúng task tổng quát — bước 3 cho thấy điều ngược lại.

## 3 · Base vs adapted trên cùng benchmark item IDs (k = 3, 20 items)

| | prompt | pass^k (pass^1) | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 shots) | 0.05 (0.10) | 5676 |
| adapted | zero | 0.00 (0.03) | 5486 |
| regression: LogiX SQL (20 tasks) | base → adapted (`few`) | 0.00 (0.07) → 0.00 (0.02) | 12460 → 43843 |

Kết luận: LoRA SFT **chưa thắng** baseline `base · few` (`pass^k`: `0.00` vs `0.05`; `pass^1`: `0.03` vs `0.10`; `base · zero` là `0.00`), dù adapted vượt `base · zero` (`0.03` vs `0.00` ở `pass^1`) và giảm prompt từ `523` xuống `136` token/call. Trên contract không train (`LogiX SQL`), `pass^k` giữ ở `0.00` nhưng `pass^1` giảm từ `0.07` xuống `0.02` (và `tok/solved` tăng từ `12,460` lên `43,843`), cho thấy adapter nhỏ bị suy giảm nhẹ khả năng làm tác vụ ngoài phân phối khi chưa đủ capacity/epoch.

## 4 · Export
| file | MB | pass^k | pass^1 |
|---|---|---|---|
| trước export (HF) | — | 0.00 | 0.0333 |
| `custom-f16.gguf` | 270.9 | 0.00 | 0.0333 |
| `custom-Q8_0.gguf` | 144.8 | 0.00 | 0.0333 |
| `custom-Q4_K_M.gguf` | 105.5 | 0.00 | 0.0167 |

Export giữ nguyên `pass^k = 0.00` và `pass^1 = 0.0333` ở `f16` và `Q8_0`, trong khi `Q4_K_M` giảm nhẹ `pass^1` xuống `0.0167` do lượng tử hóa 4-bit (hoặc dao động sampling ở `temperature = 0.7`). Chat template nằm gọn trong GGUF (`template_in_gguf = true`, 368 ký tự) và tất cả các bản chạy trên cùng 20 item IDs (`same_task_ids = true`).
Bonus `--no-template-kwargs` (`results/export_no_kwargs.json`): khi không gửi `enable_thinking=false`, `f16` và `Q8_0` giữ nguyên `pass^1 = 0.0333`, còn `Q4_K_M` đạt `0.0333` (chênh 1 trial ngẫu nhiên) vì template của `SmolLM2-135M-Instruct` không có chế độ thinking như Qwen3 nên cờ này không làm thay đổi prompt render.

## 5 · Điều chúng tôi chưa chắc
Do hết GPU Colab T4 miễn phí (HTTP 503 ở cả hai tài khoản Google) và đường truyền về `Qwen/Qwen3-0.6B` chậm, nhóm chuyển sang Đường tự do với `SmolLM2-135M-Instruct` (135M tham số, chủ yếu tiếng Anh nên tokenizer tách tiếng Việt dài hơn) chạy live trên CPU ở `--limit 20`, `k = 3`, `1` seed, `1` epoch trên `210` dòng — quy mô này chưa đủ để khẳng định adapter có thắng được `few`-shot nếu tăng lên `Qwen3-0.6B` hoặc train nhiều epoch hơn. Ngoài ra, ở mức `pass^1` rất thấp (`0.02–0.10`), chênh lệch vài phần trăm giữa các lần chạy (như `Q4_K_M` giữa có/không `template_kwargs`) chịu ảnh hưởng lớn bởi nhiễu sampling (`temperature = 0.7`).
