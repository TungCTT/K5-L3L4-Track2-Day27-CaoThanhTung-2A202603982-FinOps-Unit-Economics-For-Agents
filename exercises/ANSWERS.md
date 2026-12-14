# Bài làm Ngày 27 · FinOps

Họ tên: Cao Thanh Tùng
Mã sinh viên: 2A202603982

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Với 1 call (`3,000` input + `400` output): A (Sonnet) tốn `$0.0100/call`, B (Haiku) tốn `$0.0005/call` — B **rẻ hơn 20 lần per call**. Tuy nhiên per resolved ticket: A là `$0.1652/resolved ticket` (`$15.20 / 92`), B là `$0.6486/resolved ticket` (`$45.40 / 70`) — B **đắt hơn ~3.93 lần per resolved ticket**. Term chiếm phần lớn cost của B là **chi phí human escalation**: `30 × $1.50 = $45.00` trên tổng `$45.40` (chiếm **99.1%** tổng cost của B).
2. Gọi `h` là chi phí escalation/ticket. Ta có:
   - Cấu hình A: `(3.02 + 8h) / 92`
   - Cấu hình B: `(0.40 + 30h) / 70`
   - Giải phương trình bằng nhau: `h = (3.02/92 - 0.40/70) / (30/70 - 8/92) ≈ $0.0851/ticket` (khoảng **8.5 cent/ticket**). Khi escalation rẻ hơn mức này thì B mới rẻ hơn A; ở mọi mức thực tế (vài USD trở lên), A luôn kinh tế hơn.
3. Đo theo "requests served" hay "per token" bỏ qua số vòng lặp (retry/tool calls) và tỉ lệ thành công cuối cùng: một agent rẻ hơn per call/per token nhưng cần nhiều call hơn hoặc hay thất bại đẩy sang người xử lý sẽ làm **cost per resolved ticket** (chi phí thực trên mỗi đơn vị giá trị kinh doanh) đội lên gấp nhiều lần.

## Bài 2 · Visibility & attribution

1. Theo báo cáo prod, tenant tốn nhất là **`acme`** với **`$0.1320`** (**`40.8%`** tổng spend `$0.3237`), tiếp theo là `lawfirm` (`$0.1160`, `35.8%`) và `startup_x` (`$0.0487`, `15.1%`). Tuy nhiên phần **`(untagged)`** chiếm **`$0.0270` (`8.3%`)** (và riêng `5.8%` spend prod thiếu tag bắt buộc `user_id`/`feature`): vì không quy được chủ sở hữu cho `req-012` (`team_id: null`, không có tag `tenant`), nếu toàn bộ `$0.0270` đó thuộc `lawfirm` thì tổng của `lawfirm` sẽ lên `$0.1430` — vượt `acme` để thành tenant tốn nhất.
2. Áp dụng **default/derived tagging tại gateway theo API key / JWT** kết hợp **warn + grace period trước khi hard-reject**: mọi request đi qua gateway phải mang token xác thực gắn sẵn `tenant` và `user_id` từ danh tính caller (gateway tự điền nếu header thiếu), còn `feature` được kiểm tra bằng allowlist ở staging và chuyển sang chặn ở prod cho các route mới. Cách này đưa `untagged_share` về `0%` mà không làm rớt request hợp lệ của client cũ khi rollout.
3. Nên bắt đầu bằng **showback** (hiển thị minh bạch chi phí theo tenant/feature mà chưa trừ tiền trực tiếp). Lý do: dữ liệu hiện vẫn còn `8.3%` untagged và các đội cần thời gian chuẩn hoá tag, kiểm tra chéo với giá trị mang lại trước khi chốt hoá đơn. **Rủi ro của showback:** vì không đánh thẳng vào ngân sách của từng team, các team có thể chậm sửa tag thiếu hoặc thiếu động lực tối ưu prompt/model ("free-rider problem").

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate **90%**, ngưỡng được chọn là **`0.6`**: `resolution_rate = 90.5%`, `escalation_rate = 17.4%`, `cost_per_resolved = $0.00199`. So với gọi thẳng Sonnet (`98.3%`, `$0.00819/resolved`), cascade ở ngưỡng `0.6` tiết kiệm được **`75.64%`** (`~75.7%`) cost per resolved ticket.
2. Khi chạy lại với `human_cost_usd = 1.5`, ngưỡng tối ưu nhảy lên **`1.0`** (`resolution_rate = 98.3%`, `escalation_rate = 100.0%`, `cost_per_resolved = $0.03454`). Vì mỗi ticket sai chịu phạt `$1.50` — đắt gấp hàng trăm lần chi phí một lần gọi Sonnet (`~$0.008`) — nên bất kỳ ngưỡng nào làm rơi `resolution_rate` dù chỉ vài phần trăm đều khiến `cost_per_resolved` tăng vọt (`th=0.6` lên `$0.15945/resolved`). Thực tế ở mức `human_cost_usd = 1.5` thì **gọi thẳng Sonnet (`large_only`, `$0.03413/resolved`)** còn rẻ hơn cả `cascade th=1.0` vì tránh được chi phí gọi Haiku thừa.
3. Ở ngưỡng **`1.0`** (với `human_cost_usd = 0`), cascade có `cost_per_resolved = $0.00860`, đắt hơn baseline Sonnet (`$0.00819`). Lý do: tại ngưỡng `1.0`, `100%` ticket đều không đạt confidence và bị escalate sang Sonnet, nên hệ thống phải **trả tiền cho cả Haiku lẫn Sonnet** trên mọi ticket trong khi resolution rate vẫn chỉ bằng Sonnet (`98.3%`).
4. Cần kiểm thêm: (a) **Calibration của `small_confidence`** trên traffic thật (tránh Haiku tự tin sai hoặc quá khắt khe); (b) **Phân bố độ khó/độ dài token thực tế** và độ trễ nối đuôi (khi escalate phải chạy 2 lần tuần tự làm tăng p95 latency/TTFT); (c) **Drift theo thời gian** và A/B test / shadow eval trên dữ liệu production thật trước khi bật rộng rãi.

## Bài 4 · Prompt caching

1. Điểm hoà vốn (chỉ xét phần prefix, trên Sonnet 5.5):
   - **TTL 5 phút** (`write = 1.25×`, `read = 0.05×`): `(1.25 - 1) / (1.25 - 0.05) = 0.25 / 1.20 ≈` **`20.8%`**.
   - **TTL 1 giờ** (`write = 2.0×`, `read = 0.05×`): `(2.0 - 1) / (2.0 - 0.05) = 1 / 1.95 ≈` **`51.3%`**.
   - Nên trả thêm cho **TTL 1 giờ** khi khoảng cách giữa các request dùng chung prefix dài hơn 5 phút nhưng vẫn dưới 1 giờ (ví dụ agent CSKH hoặc batch/session lưu lượng vừa phải có thời gian nghỉ > 5 phút giữa các lượt) và hit rate thực tế vượt xa `51.3%` để phần tiết kiệm đọc bù đắp được chi phí write `2×`.
2. Prefix cache chỉ khớp **liên tiếp từ đầu prompt**. Khi đặt `order_id` lên đầu, ngay token đầu tiên đã khác nhau giữa các đơn hàng nên prefix chung bằng `0` (`shared_prefix_tokens = 0`), khiến mô phỏng `10` request chỉ đạt **`2 hit / 8 miss`** (thay vì **`9 hit / 1 miss`** khi đặt prefix ổn định lên trước). Mỗi lần miss vẫn phải ghi lại toàn bộ `8,000` token prefix vào cache và chịu **write premium (`1.25×` hoặc `2.0×`)**, làm tổng chi phí đắt hơn cả khi không bật cache.
3. Sau khi cache hit 80% trên Sonnet (`$0.01004/req`), phần output (`500` tokens @ `$10/MTok = $0.00500/req`) chiếm **`49.8%`** (~50%) tổng cost của request. Đòn bẩy tiếp theo là **giảm chi phí output**: rút gọn độ dài trả lời (`max_tokens`, prompt yêu cầu ngắn gọn/structured output), cascade/routing cho câu dễ sang model có giá output rẻ hơn (Haiku `$0.50/MTok`), hoặc dùng Batch API (`-50%`) cho workload không cần real-time.
4. (Tuỳ chọn) Chưa thực hiện thí nghiệm phần cứng với `llama.cpp` trong môi trường offline này. Về mặt lý thuyết, đặt prefix ổn định lên đầu giúp `llama.cpp` tái sử dụng KV cache của prompt prefix nên giảm mạnh số token cần prefill và cải thiện rõ rệt TTFT so với đặt `order_id` lên đầu.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng **`0.85`** (ngưỡng mặc định trong `semantic_cache.py`), có `8` hits gồm `1` true hit và **`7` false hits**, tức **`false-hit rate = 88%`** (`7/8 = 87.5%`). Hậu quả thực tế cho khách hàng: **trả nhầm thông tin nhạy cảm hoặc sai lệch nghiệp vụ** — ví dụ hỏi trạng thái/huỷ đơn `#48291` lại nhận kết quả của đơn `#48213` (nguy cơ lộ thông tin đơn người khác), hỏi SĐT này lại trả đơn của SĐT khác, hoặc báo sai mức ưu đãi (`SALE20` vs `SALE50`).
2. Tăng ngưỡng lên **`0.95`** không phải lời giải tốt vì làm **hit rate tụt về `0` (`0 hits`)**: toàn bộ `8` cặp paraphrase hợp lệ đều có cosine similarity chỉ từ `0.509` đến `0.924`, nên tăng ngưỡng cao quá sẽ giết luôn các câu hỏi trùng ý hợp lệ, khiến cache mất tác dụng tiết kiệm chi phí.
3. `entity_guard` hiện chỉ trích xuất token có chứa chữ số, nên sẽ bỏ sót các khác biệt ngữ nghĩa không có số như: **từ phủ định/khẳng định** ("có" vs "không", "được" vs "không được"), **ngày tháng/thời gian viết bằng chữ** ("hôm nay" vs "ngày mai", "thứ bảy" vs "chủ nhật"), **tên riêng / mã chữ thuần không có số** (tên sản phẩm, tên tỉnh thành, mã coupon chỉ gồm chữ như `FREESHIP`), hoặc **ngữ cảnh user/tenant** (câu hỏi giống hệt nhau nhưng áp dụng cho hạng thành viên/chính sách khác nhau).
4. (Tuỳ chọn — phân tích, không chạy API key) Với embedding ngữ nghĩa thật (như Gemini), điểm của các cặp paraphrase sẽ tăng cao hơn rõ rệt so với trigram, giúp nâng ngưỡng an toàn lên mà vẫn giữ được hit cho paraphrase. Tuy nhiên, **bẫy near-miss vẫn nghiêm trọng (thậm chí khó nhận ra hơn nếu chỉ nhìn ngưỡng cao)** vì các cặp near-miss có cấu trúc và ngữ nghĩa câu gần như đồng nhất, chỉ khác một vài ký tự ở mã định danh nên embedding vẫn cho similarity rất cao (> 0.90–0.95); do đó bắt buộc phải có **entity/slot guard & tenant scoping** trước khi đọc cache.

## Bài 6 · Log sampling

1. Mức giảm volume đo được là **`5.9x`** (`50,000` logs → giữ **`8,538`** logs; vẫn giữ được **`98/98` ERROR logs**), kéo chi phí log (ở quy mô `1M log/ngày`, `4 KB/log`) từ **`$2.10/ngày`** xuống **`$0.36/ngày`**. Mức giảm `5.9x` thấp hơn con số `10–100x` trên slide vì tập dữ liệu giả lập có tỉ lệ trace giữ 100% khá cao (~`2%` ERROR + `5%` WARN + `3%` latency > 10s + `1%` cost > `$1`, tổng cộng khoảng ~10–11% số trace bị giữ trọn bộ 10 log), cộng thêm `10%` INFO ở các trace bình thường.
2. Dùng chung một `bucket(trace_id)` cho mọi log trong cùng một trace giúp **giữ hoặc bỏ toàn bộ câu chuyện (end-to-end trace) một cách nhất quán**. Nếu tung đồng xu riêng từng dòng log, khi debug một request sẽ bị thiếu bước đầu/giữa/cuối (orphan logs), không thể lần lại chuỗi gọi tool và lý do agent ra quyết định.
3. Luật `latency > 10s` và `cost > $1` chỉ biết được **sau khi trace kết thúc**, nên **head sampling** (quyết định giữ/bỏ ngay ở bước log đầu tiên khi request mới vào) sẽ **bỏ sót phần lớn các trace bình thường lúc đầu nhưng phát sinh vòng lặp dài, timeout chậm hoặc chi phí bất thường ở các bước sau**.
4. Có thể giữ **`100%` hoặc `10%` log tổng hợp ở mức tóm tắt nhẹ** (1 summary event/trace chứa latency, cost, model, tool count) để nhìn pattern tổng quan, đồng thời **áp dụng sampling phân tầng theo route/tenant** (giảm `INFO` xuống `1–2%` ở các endpoint ổn định và tăng tạm thời hoặc kích hoạt dynamic sampling theo feature flag khi cần điều tra một endpoint cụ thể).

## Bài 7 · Cut-validation gate

1. Ứng viên rẻ nhất là **`100% Haiku 5.5`** (`$0.00049/resolved`, giảm **94%** cost so với baseline `$0.00819`). Nó vẫn bị loại vì thất bại cả 2 kiểm tra chất lượng: **`eval_below_min`** (`0.818 < 0.90`) và **`eval_regression`** (giảm `0.102 > 0.02` so với baseline `0.920`).
2. `self-hosted, scale-to-zero ban đêm` giữ nguyên `eval_score = 0.920` và giảm `17%` cost, nhưng FAIL cả **`latency_p95`** (`9400 ms > 4000 ms`) lẫn **`ttft_p95`** (`8900 ms > 800 ms`) do cold start vào ban đêm. Cách giữ phần lớn khoản tiết kiệm mà vẫn qua SLO TTFT: **giữ tối thiểu 1 replica ấm (warm standby) hoặc dùng scheduled pre-warming** trước khung giờ có traffic, kết hợp **fallback/spillover sang API cloud** (ví dụ Haiku/Sonnet) cho các request đầu tiên trong lúc container self-hosted đang khởi động lại thay vì bắt người dùng chờ cold start 9 giây.
3. Nếu cost không giảm (như `bật prompt cache nhưng đặt order ID lên đầu prompt`, cost tăng **+11%** lên `$0.0091`) mà gate vẫn cho PASS thì tổ chức sẽ ship một thay đổi vừa **đội chi phí** vừa mang thêm độ phức tạp vận hành/rủi ro mà không đem lại bất kỳ lợi ích FinOps nào. Gate phải kiểm `no_savings` để đảm bảo mọi đợt tối ưu thực sự tạo ra tiết kiệm ròng.
4. Gắn script này thành **bước chặn bắt buộc trong CI/CD** trước khi merge/deploy thay đổi prompt, cấu hình router/cascade hoặc hạ tầng model (và trước khi rollout feature flag sang production). Quyền override chỉ nên thuộc về **Tech Lead / SRE & FinOps Owner phê duyệt chung kèm lý do rõ ràng và thời hạn rollback** (ví dụ trường hợp khẩn cấp cắt burn rate khi sự cố), không cho phép cá nhân tự bypass thường xuyên.
