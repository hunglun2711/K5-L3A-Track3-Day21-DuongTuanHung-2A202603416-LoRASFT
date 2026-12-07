# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ quyết định cuối cùng của dòng (`<tool_call>…</tool_call><|im_end|>`, gồm 37 / 1194 token, chiếm 3.1%) được tính loss; toàn bộ system prompt, schema tool, câu hỏi người dùng, các lượt assistant trước đó và các khối `<tool_response>` đều bị loại (`-100`). Kết quả trả về từ tool (`tool_results_supervised = False`) không bao giờ mang loss vì đó là phản hồi của môi trường/CSDL SQLite chứ không phải đầu ra của model; nếu tính loss lên phần này, model sẽ học cách tự bịa observation thay vì chờ kết quả tool thật. Nếu dùng mode `everything` (1194 / 1194 token), model vừa lãng phí capacity để học thuộc prompt tĩnh vừa học tự sinh `<tool_response>`, còn với `all-assistant` (106 token) thì các lượt ở giữa bị lệch prefix vì template Qwen3 chỉ chèn `<think>\n\n</think>\n\n` ở lượt assistant cuối cùng (`1/4` lượt khớp prefix khi render cả trajectory). Việc tách mỗi quyết định thành một dòng riêng đảm bảo prompt lúc inference luôn là prefix chính xác của text lúc train (`prompt_alignment_ok = True`), tránh sai lệch giữa train và eval.
