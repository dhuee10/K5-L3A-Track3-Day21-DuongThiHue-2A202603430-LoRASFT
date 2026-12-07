# LAB 21 · Báo cáo (1 trang)

Nhóm: Duong Thi Hue · Máy: Windows CPU, fp32 · Adapter: live smoke do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-DuongThiHue-2A202603430-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter tại `adapters/n21-lora-smoke`; GGUF tại `out/` trên máy làm bài, chưa upload HF/Drive · Công cụ AI đã dùng: GitHub Copilot / Copilot SDK

## 1 · Mask audit
Mask ở chế độ decision chỉ tính loss trên quyết định cuối cùng trong thẻ `<tool_call>…</tool_call><|im_end|>`: 37/1194 token, 3.1%. Prompt, thinking, observation và tool result không mang loss; đặc biệt tool result bị loại vì nó là lời của thế giới chứ không phải câu model cần dự đoán. Prompt inference của lượt cuối khớp prefix của text training.

## 2 · Train
Config: r=16, α=32, target=all-linear, lr=2e-4, epochs=1 · smoke rows: 32 · thời gian: 18.7 phút.
Dataset pipeline đọc 1058 trajectory, lọc còn 782 theo verdict rồi khử trùng còn 727. Do chạy trên CPU nên chỉ chạy smoke 32 row, không chạy epoch đầy đủ; loss log không ghi kết quả vì training completion không bật logging_steps? Training loss cuối báo 0.6817. Không dùng loss giảm để kết luận chất lượng task.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.60 | 6444 |
| adapted | zero | 0.40 | 6373 |
| regression: contract còn lại | base → adapted | 0.20 → 0.20 | |

Kết luận: Với slice 5 task/contract và k=3, adapter smoke không thắng baseline few-shot mạnh nhất của base trên contract tool; pass^k giảm từ 0.60 xuống 0.40. Token mỗi task giải được cải thiện nhẹ từ 6444 xuống 6373. Regression SQL không đổi, 0.20 → 0.20.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.40 |
| n21-f16.gguf | 1198.2 | 0.40 |
| n21-Q8_0.gguf | 639.4 | 0.40 |
| n21-Q4_K_M.gguf | 396.7 | 0.40 |

Export giữ cùng pass^k 0.40 trên 5 task dev; pass@1 lần lượt 0.4667 (HF), 0.5333 (f16), 0.4667 (Q8_0) và 0.4000 (Q4_K_M). Chat template 4168 ký tự được nhúng trong GGUF.

## 5 · Điều chúng tôi chưa chắc
Phép đo dùng CPU Windows, slice 5 task/contract thay vì toàn bộ dev, k=3, một seed và adapter smoke 32 row thay vì full epoch 727 row. Vì vậy kết quả không khẳng định hiệu quả của adapter train đầy đủ. Nơi nộp chưa có link HF/Drive cho adapter và GGUF; cần upload bằng nền tảng ngoài trước khi nộp LMS.
