# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Văn Hải Quân (cá nhân) · Máy: Vast AI RTX 4090 24 GB cho train, đánh giá và export; Mac M4 (MPS) cho mask audit · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenVanHaiQuan-2A202603994-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://huggingface.co/hquan21/lab21-qwen3-0.6b-logix-lora (adapter ở thư mục gốc, GGUF Q4_K_M ở `gguf/n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): lập kế hoạch, chạy script, dựng bảng từ `results/`

## 1 · Mask audit
Ở mode `decision`, chỉ quyết định cuối của dòng (khối `<tool_call>…</tool_call><|im_end|>`) được tính loss: 37 / 1194 token (3.1%). System prompt, câu người dùng, các lượt gọi tool trước và mọi `<tool_response>` chỉ là context. Tool result là lời của database, không phải của model; train lên nó thì model học cách tự bịa observation. Nếu dùng mode `everything`, cả 1194 token đều mang loss.

## 2 · Train
Config: r=16, α=32, target all-linear (10,092,544 tham số train được, 1.67%), lr 2e-4, cosine, 1 epoch, effective batch 8, bf16, seed 21 · rows: 1040 (1,058 trajectory → 782 PASS → 727 sau khử trùng → 1040 quyết định; dev task không vào train, script đã `assert`) · thời gian: 3.3 phút.
Loss giảm từ 0.675 (step 5) xuống 0.005 (step 130). Loss gần 0 chỉ cho thấy model chép lại được các quyết định đã thấy, không nói gì về task dev chưa thấy, nên kết luận dựa vào bảng ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 dev task tool-call và 60 dev task SQL. Base và adapted chạy trên cùng task IDs, temperature 0.7.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.25 | 14243 |
| adapted | zero | 0.97 | 3449 |
| regression: contract còn lại | base → adapted | 0.17 → 0.15 | |

Base zero-shot chỉ đạt 0.07, nên few-shot (0.25) là baseline mạnh nhất. Regression đo trên SQL với cùng prompt few-shot, chỉ khác adapter (Δ = −0.0167).

Kết luận: trên contract tool-call, adapter LoRA thắng rõ prompt tốt nhất của base (pass^3 0.97 so với 0.25). Adapter cũng tốn ít token hơn khoảng 4 lần cho mỗi lượt giải được, vì prompt zero-shot ngắn hơn (1054 so với 1917 token/call) và ít lượt hỏng hơn. Đổi lại, SQL (contract không train) giảm 0.17 → 0.15, tức 1 trên 60 task. Mức này nhỏ so với nhiễu của k=3, nhưng format SQL lại tăng (0.72 → 0.96 theo `summary.md`) trong khi pass^1 giữ gần như nguyên (0.30 → 0.29). Adapter không làm hỏng SQL rõ rệt, nhưng cũng không giúp gì.

## 4 · Export
Chạy lại trên 20 dev task tool đầu tiên, k = 3, so với điểm HF của đúng 20 task đó.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.95 |

Export không làm mất điểm: f16 và Q8_0 đạt 1.00, Q4_K_M bằng đúng điểm HF (0.95). Chênh lệch giữa các file là 1 task trên 20, nằm trong nhiễu sampling. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và llama-server dùng nó qua `--jinja`.

## 5 · Điều chúng tôi chưa chắc
- Mỗi contract chỉ có 60 dev task, k = 3, một seed train (21), sampling ở temperature 0.7. Khác biệt cỡ 1–2 task (≈ 0.02–0.03) là nhiễu, không phải kết luận.
- Export chỉ chạy lại 20 task (`--limit 20`), không phải đủ 60.
- Máy khác nhau: mask audit chạy trên Mac (MPS), còn train, đánh giá và export chạy trên RTX 4090 (bf16). Điểm trên T4 (fp16) có thể lệch một chút.
- Ở bước export, bản llama.cpp CUDA b12977 tải về thiếu `libcudart.so.12` / `libcublas.so.12` và ban đầu âm thầm chạy bằng CPU. Tôi đã cài thư viện CUDA 12 (gói pip `nvidia-*-cu12`) rồi chạy lại. Chỉ tốc độ thay đổi, không có số nào bị ảnh hưởng.
- Kết luận chỉ đúng cho LogiX, nơi dev task cùng phân phối với train. Chưa đo trên dữ liệu thật.

## 6 · Bonus

Mọi run bonus dùng cùng 60 dev task, k = 3, cùng prompt như §3. Kết quả nằm trong `results/bonus-*/` (bước 3 và 4 luôn ghi đè `results/`, nên kết quả bonus được chuyển vào thư mục con để giữ nguyên số của §3–§4).

**a · Export không gửi `enable_thinking=false` (`--no-template-kwargs`)**, `results/bonus-notk/export.json`, 20 task:

| file | pass^k (có kwarg) | pass^k (không kwarg) | format (không kwarg) |
|---|---|---|---|
| n21-f16.gguf | 1.00 | 0.25 | 0.89 |
| n21-Q4_K_M.gguf | 0.95 | 0.30 | 0.88 |

Khi không gửi kwarg, template Qwen3 trong GGUF bật chế độ thinking. Model sinh trung bình 136 token mỗi lượt thay vì 33 (f16), và lỗi phổ biến nhất là "không có câu trả lời cuối" (33 lượt). Adapter được train trên text có khối `<think></think>` rỗng, nên phải gửi đúng kwarg lúc serve thì mới khớp. Cùng một file GGUF mà điểm thay đổi theo tham số request, nên tham số đó là một phần của contract.

**b · Train cả hai contract (`--contracts tool sql`)**, `results/bonus-both/compare.json`, 1407 row:

| adapter | tool pass^k | SQL pass^k (few) |
|---|---|---|
| base (prompt tốt nhất) | 0.25 | 0.17 |
| chỉ tool (§3) | 0.97 | 0.15 |
| tool + SQL | 0.83 | 0.75 |

Khi train cả hai contract, trường `regression` (0.17 → 0.75) không còn đo regression nữa, vì SQL giờ là contract đã train nên đó là mức tăng trong miền. Muốn biết adapter có làm hỏng thứ gì khác, cần một task thứ ba chưa bao giờ được train, ví dụ một benchmark ngoài qua `--regress <benchmark>`. Run này không có task như vậy. Tool pass^k giảm từ 0.97 xuống 0.83: cùng 10M tham số giờ phải học hai contract, và cùng 1 epoch thì phần dành cho tool ít đi.

**c · Chỉ attention (`--target q_proj,v_proj`) ở số tham số tương đương**, `results/bonus-qv/compare.json`:

| target | r / α | tham số train | tool pass^k | tokens / solved | SQL Δ |
|---|---|---|---|---|---|
| all-linear | 16 / 32 | 10,092,544 | 0.97 | 3449 | −0.0167 |
| q_proj, v_proj | 64 / 128 | 9,175,040 | 0.93 | 3465 | +0.0166 |

Với số tham số gần bằng nhau (q,v ít hơn khoảng 9%), all-linear cao hơn 0.03, tức 2 task trên 60. Chiều này khớp với "LoRA Without Regret": LoRA chỉ trên attention thua LoRA trên mọi lớp linear kể cả khi cùng số tham số, vì MLP mang phần lớn dung lượng. Nhưng chênh 2 task với k = 3 và một seed là quá nhỏ để khẳng định. Contract tool này dễ (cả hai đều > 0.9), nên chưa phân biệt được hai cách đặt adapter.
