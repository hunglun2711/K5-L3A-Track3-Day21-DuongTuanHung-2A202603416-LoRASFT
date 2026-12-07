# Mask audit · đường tự do · examples/free/orders.jsonl · row ord-0000

## Phần được tính loss (48 / 197 token)

```text
{"san_pham": "giày chạy", "so_luong": 4, "tinh": "Hải Phòng", "giao_nhanh": false}<|im_end|>
```

## Phần chỉ là context (trích)

```text
<|im_start|>system
Trích đđơơn hàng từừ tin nhắắn thành đđúng mộột JSON: {"san_pham": str, "so_luong": int, "tinh": str, "giao_nhanh": bool}. Không giảải thích.<|im_end|>
<|im_start|>user
cho e đđặặt bốốn cái giày chạạy nha, đđịịa chỉỉ Hảải Phòng. giao thưườờng là đđưượợc<|im_end|>
<|im_start|>assistant


```

| Kiểm tra | Kết quả |
|---|---|
| examples → rows | 210 → 210 (mask last) |
| tokens per row (p50 / p95 / max) | 182 / 203 / 212 |
| supervised share of all tokens | 25.1% |
| rows skipped | 0 |
| this row: supervised tokens | 48 / 197 |
| tool results supervised? | False |
| benchmark | 30 items · scorer json |
| overlap train ↔ bench (exact / near / same group) | 0 / 0 / 0 |

## Nhận xét của bạn

Dữ liệu được sinh tổng hợp từ `examples/free/make_orders.py` (240 tin nhắn đặt hàng tiếng Việt kèm JSON đầu ra, không chứa dữ liệu thật) và được tách theo `group` (`tpl{i}-{san_pham}`) thành 210 dòng train và 30 item dev. Với tokenizer của `HuggingFaceTB/SmolLM2-135M-Instruct` ở mode `last`, loss chỉ rơi vào phần JSON trả lời của assistant kèm token kết thúc `<|im_end|>` (`48 / 197` token ở row `ord-0000`, trung bình `25.1%` trên toàn bộ 210 dòng train). Toàn bộ system prompt, tin nhắn người dùng và phần prefix `<|im_start|>assistant\n` đều được gán `-100` để model chỉ học sinh cấu trúc JSON đích thay vì học thuộc prompt tĩnh hay tự bịa observation (tool results cũng không mang loss, `False`). Nhờ tách theo `group`, tập benchmark 30 item đạt `overlap exact / near / same group = 0 / 0 / 0`, đảm bảo đánh giá held-out thật.
