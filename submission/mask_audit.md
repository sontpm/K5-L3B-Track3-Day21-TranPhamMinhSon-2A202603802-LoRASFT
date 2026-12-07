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

Ở bước 3/4 của task `A-0002`, mode `decision` chỉ tính loss trên 37/1194 token (3.1%) là khối quyết định cuối `<tool_call>…</tool_call><|im_end|>`, còn toàn bộ system prompt, định nghĩa tool, lịch sử trước đó và các `<tool_response>` đều được mask (`-100`). Kết quả trả về từ tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là phản hồi từ môi trường (database/thế giới bên ngoài), không phải đầu ra do model quyết định; train lên phần này sẽ dạy model tự bịa observation. Việc tách mỗi quyết định thành một dòng riêng cũng đảm bảo prompt lúc inference luôn là prefix khớp hoàn toàn với phần context khi train (`prompt_alignment_ok = True`), trong khi render cả trajectory chỉ đúng prefix ở 1/4 lượt. Nếu dùng mode `everything` (1194/1194 token, 100% mang loss), model sẽ bị ép học thuộc cả system prompt, user query và kết quả tool giả lập, gây nhiễu tín hiệu học quyết định gọi tool.
