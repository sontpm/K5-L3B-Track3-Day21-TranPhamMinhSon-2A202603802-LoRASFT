# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Phạm Minh Sơn (cá nhân) · Máy: GPU RTX 3060 Laptop 6GB (CP1–CP3) / Colab T4 (CP4) · Adapter: live do cá nhân train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-TranPhamMinhSon-2A202603802-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1tK8XzBbYe896axNsNATFcZH8CuxEjM6K?usp=sharing · Công cụ AI đã dùng: Antigravity (Claude, Gemini)

## 1 · Mask audit
Ở dòng mẫu `A-0002` (quyết định 3/4), mode `decision` chỉ tính loss trên `37 / 1194` token (`3.1%`) thuộc `<tool_call>…</tool_call><|im_end|>`. Toàn bộ system prompt, schema tool, các lượt trước và kết quả `<tool_response>` bị loại khỏi loss vì tool result là dữ liệu từ thế giới/database bên ngoài chứ không phải hành động của model (tính loss lên đó sẽ khiến model học bịa observation). Tách mỗi quyết định thành một dòng giúp prompt lúc inference luôn là prefix khớp chính xác với text lúc train (`1/4` lượt khớp nếu render cả trajectory).

## 2 · Train
Config: r=16, α=32, target_modules=all-linear, lr=2e-4, epochs=1.0, effective_batch=8 (batch=2, bf16) · rows: 1040 · thời gian: 22.0 phút.
Train loss giảm đều từ `0.6759` (step 5) xuống `0.0048` ở step 130 (`train_loss` trung bình `0.0626`), cho thấy adapter học rất nhanh cú pháp và bước chọn tool trên tập train (3.08% token được supervise). Tuy nhiên loss giảm chỉ phản ánh độ khớp trên tập train chứ không đảm bảo thực thi đúng toàn bộ episode multi-step trên database thật, nên phải dùng `pass^k` trên tập dev ở bước 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13883 |
| adapted | zero | 0.98 (0.9833) | 3454 |
| regression: contract còn lại | base → adapted | 0.15 → 0.32 (0.3167) | |

Kết luận: LoRA SFT thắng vượt trội prompt tốt nhất của base (`few-shot`) trên contract `tool` (`pass^3` tăng từ `0.27` lên `0.98`, đồng thời giảm `tokens / solved` từ `13883` xuống `3454` vì không cần chèn ví dụ vào prompt và ít lượt lỗi hơn). Adapter không gây regression trên contract `sql` không được train mà còn cải thiện từ `0.15` lên `0.32` (format hợp lệ tăng từ `0.76` lên `1.00`); đổi lại chỉ cần thêm chi phí train 22.0 phút và lưu trọng số adapter riêng cho miền LogiX.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 30 task) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 (0.9333) |

Export sang `n21-f16.gguf` và quantize `n21-Q8_0.gguf` không làm mất điểm (`pass^3 = 1.00` trên cùng 30 dev task), còn `n21-Q4_K_M.gguf` giảm nhẹ xuống `0.93` (`pass^1 = 0.98`, `format = 1.00`) nhưng giảm dung lượng ~67% so với f16. Chat template có nằm sẵn trong GGUF (`template_in_gguf = true`) và đã kiểm chứng khớp task IDs (`same_task_ids = true`, `template_kwargs_sent = true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo mới kiểm tra trên 60 task dev cho mỗi contract (bước 4 export chạy trên slice 30 task với `--limit 30`) với `k = 3`, `temperature = 0.7`, một `seed = 21` và một cấu hình LoRA cố định nên chưa đo phương sai qua nhiều seed. Ngoài ra CP1–CP3 chạy trên RTX 3060 Laptop còn CP4 chạy trên Colab T4, và bộ task LogiX-VN là dữ liệu tổng hợp nội bộ nên chưa kiểm chứng độ tổng quát hoá ngoài miền.
