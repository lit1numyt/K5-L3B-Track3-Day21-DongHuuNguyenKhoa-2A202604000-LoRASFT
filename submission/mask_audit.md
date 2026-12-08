<!-- auto --> (bước 1 tự sinh file này; viết phần nhận xét của bạn ở cuối rồi xoá dòng auto)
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

<!-- 3–5 câu: phần nào bị loại, vì sao tool result không được tính loss, điều gì xảy ra nếu dùng mode "everything". -->
Loss chỉ được tính trên quyết định cuối của model, cụ thể là phần `<tool_call>...</tool_call><|im_end|>`, nên trong ví dụ này chỉ có 37/1194 token (3,1%) được supervised. Các tool result bị loại khỏi loss vì đó là quan sát do môi trường trả về, không phải nội dung model cần học sinh ra; tính loss trên chúng sẽ khuyến khích model tự bịa observation. Prompt inference là prefix của text training nên cách mask này khớp với lúc chạy thật. Nếu dùng mode `everything`, cả context và tool result đều mang loss (1194 token), làm mất ranh giới giữa lời model và lời thế giới.
