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

Ở mode `decision`, loss chỉ rơi vào đúng quyết định cuối của dòng: khối `<tool_call>` gọi `assign_vehicle` cùng token `<|im_end|>`, tức 37 / 1194 token (3.1%). Mọi thứ phía trước (system prompt với luật và schema 6 tool, câu của người dùng, các lượt gọi tool trước đó và các `<tool_response>`) chỉ là context: model được nhìn thấy nhưng không bị chấm. Tool result không được tính loss vì đó là lời của thế giới (database trả về), không phải thứ model phải sinh ra; nếu train lên nó, model sẽ học cách tự bịa observation thay vì gọi tool rồi chờ kết quả thật. Với mode `everything`, 1194 / 1194 token mang loss (gấp khoảng 32 lần), nên gradient bị chi phối bởi việc chép lại system prompt và tool result chứ không phải bởi quyết định gọi tool. Prompt lúc inference là prefix của text lúc train (True), còn khi render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng (template Qwen3 xử lý khối `<think>` của các lượt cũ khác đi), nên tách mỗi quyết định thành một dòng là cần thiết.
