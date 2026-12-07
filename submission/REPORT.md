# LAB 21 · Báo cáo (1 trang)

Nhóm: Dương Tuấn Hưng · Máy: Local Windows CPU (CP1) + Google Colab T4 GPU (CP2–CP4) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-DuongTuanHung-2A202603416-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Trên task mẫu `A-0002` (decision 3/4, 1,194 token), mode `decision` chỉ tính loss trên 37 token quyết định cuối (`<tool_call>…</tool_call><|im_end|>`, chiếm 3.1%), trong khi toàn bộ system prompt, tool schema, user turn, các lượt trước và `<tool_response>` đều bị mask (`-100`). Tool result không mang loss (`False`) để model không học tự bịa observation từ môi trường; đồng thời việc tách mỗi quyết định một dòng giữ cho inference prompt là prefix đúng của text train (`prompt_alignment_ok = True`), khắc phục lỗi lệch `<think>\n\n</think>\n\n` ở các lượt giữa (`1/4` lượt khớp khi render cả trajectory).

## 2 · Train
Config: [điền r, α, target modules, lr, epochs] · rows: [số] · thời gian: [số] phút.
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
