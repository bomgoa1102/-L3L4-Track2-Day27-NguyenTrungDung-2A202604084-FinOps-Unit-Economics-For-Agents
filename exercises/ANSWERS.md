# Bài làm Ngày 27 · FinOps

- Họ tên: Nguyễn Trung Dũng
- Mã sinh viên: 2A202604084
- Team: T-092
- Email: 26ai.dungnt9@vinuni.edu.vn
- Level: L3L4 · Track 2

Các kết quả dưới đây sử dụng dữ liệu, seed và bảng giá của đề bài; không phải số liệu production.

## Bài 1 · Unit economics

1. Haiku $0.0005/call, Sonnet $0.0100/call: Haiku rẻ hơn 20 lần. Tuy nhiên B tốn $45.40/70 = $0.64857/resolved ticket, so với A $15.20/92 = $0.16522, tức đắt hơn khoảng 3.93 lần. Escalation chiếm $45/$45.40 = 99.12% cost của B.
2. Gọi h là chi phí escalation. A có cost (3.2 + 8h)/92, B có cost (0.4 + 30h)/70. Giải phương trình bằng nhau: 224 + 560h = 36.8 + 2760h, suy ra h = 187.2/2200 = $0.08509. Trên ngưỡng này A có lợi hơn.
3. Requests served và cost/token không phản ánh retry, tool, escalation và tỷ lệ giải quyết thành công. Một model rẻ có thể cần nhiều call và chuyển nhiều ticket sang người, làm tăng cost trên kết quả thực sự.

## Bài 2 · Visibility & attribution

1. Trong tập log prod, acme đứng đầu với $0.1320 (40.8%), lawfirm $0.1160 (35.8%). Nhóm chưa xác định tenant là $0.0270 (8.3%); cần phân bổ lại trước khi kết luận về toàn bộ tháng. Tỷ lệ spend thiếu tag bắt buộc là 5.8%, khác tỷ lệ thiếu tenant vì tenant không thuộc ba tag bắt buộc.
2. Gateway tự gắn user_id từ identity đã xác thực (service account cho tác vụ máy), feature từ endpoint hoặc registry, model từ routing thực tế. Kiểm tra schema, ghi nhận và cảnh báo các request không map được, sửa mapping trước khi tổng hợp; không tự gán nhầm tenant. Chỉ chặn request vi phạm xác thực hoặc không thể xác định metadata bắt buộc sau bước bổ sung, không chặn request hợp lệ chỉ vì client không truyền tag.
3. Bắt đầu bằng showback để các tenant đối soát tag và hiểu chi phí trước khi tính tiền. Rủi ro là không có động lực tài chính trực tiếp để giảm lãng phí; đặt budget, cảnh báo và người chịu trách nhiệm cho từng tenant.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn threshold 0.6: resolution 90.5%, escalation 17.4%, cost $0.00199430/resolved. Sonnet-only đạt 98.3%, cost $0.00818616/resolved. Tiết kiệm 75.64%.
2. Với human_cost_usd=1.5, ngưỡng cascade tối ưu là 1.0 (98.3%, $0.03453646/resolved). Sonnet-only $0.03412716/resolved, còn rẻ hơn cascade tối ưu khoảng 1.2% tính theo baseline. Khi lỗi có chi phí lớn, tăng resolution quan trọng hơn tiết kiệm token; nếu cho phép chọn baseline thì chọn Sonnet-only.
3. Khi human_cost_usd=0, ngưỡng 1.0 đắt hơn baseline: $0.00859547 so với $0.00818616 (cao hơn 5%). Mọi ticket trả cả Haiku lẫn Sonnet mà không tăng resolution. Với human_cost_usd=1.5, tất cả ngưỡng đã quét đều đắt hơn baseline.
4. Cần eval trên dữ liệu production đại diện theo tenant, độ khó, ngôn ngữ; kiểm calibration confidence, lỗi nghiêm trọng, chi phí người xử lý, retry, latency/TTFT p95 và tải đồng thời. Chạy shadow/canary, đặt gate và rollback; không suy rộng kết quả giả lập thành cam kết production.

## Bài 4 · Prompt caching

1. Sonnet: h = (write - 1)/(write - read). TTL 5m: 0.25/1.20 = 20.83%; TTL 1h: 1/1.95 = 51.28%. Chọn 1h khi tái sử dụng prefix sau 5 phút đủ nhiều để giảm cost kỳ vọng so với 5m, không chỉ vượt ngưỡng hòa vốn của chính nó. So sánh hit rate đo được theo TTL và độ ổn định prefix.
2. Order ID khác ở đầu làm cache key của toàn prefix đổi. Mô phỏng 10 request cho 9 hit/1 miss với stable-first, nhưng 2 hit/8 miss với order-first (chỉ hit khi ID lặp). Miss vẫn trả write premium 1.25x hoặc 2x.
3. Output 500 token × $10/MTok = $0.005, chiếm 49.80% cost $0.01004/request sau cache 80%. Đòn bẩy tiếp theo là giảm output dư thừa, giới hạn reasoning và số vòng lặp, kiểm eval để không giảm chất lượng.
4. Thí nghiệm llama.cpp là tùy chọn, chưa chạy; mô phỏng offline không đo TTFT thực tế.

## Bài 5 · Semantic-cache trap

1. Ngưỡng 0.85: 8 hit gồm 7 false và 1 true; false-hit rate 87.5%. Có thể trả trạng thái đơn hoặc thông tin của khách khác, gây sai nghiệp vụ và rủi ro riêng tư. Entity guard còn 1 hit đúng, 0 false hit trên tập này.
2. Ngưỡng 0.95 không có hit nào (0/16), nên mất cả lợi ích caching cho paraphrase; false-hit rate 0 theo quy ước không có hit không chứng minh cache hoạt động tốt.
3. Guard dựa trên từ chứa số bỏ sót phủ định, ngày viết bằng chữ, tên người, địa chỉ, thay đổi ý định, quyền truy cập và trạng thái dữ liệu theo thời gian. Cần kiểm intent, tenant, quyền truy cập, freshness và entity có cấu trúc; không dùng similarity làm điều kiện duy nhất.
4. Embedding thật có thể tăng similarity của paraphrase nhưng cũng có thể làm near-miss gần nhau hơn do cùng ý định. Không thể kết luận nhẹ hay nặng hơn nếu chưa đo phân bố điểm và false-hit rate tại cùng threshold. Chưa chạy thử API Gemini (tùy chọn, không có API key).

## Bài 6 · Log sampling

1. 50,000 log còn 8,538, giảm 5.856 lần (82.924%); giữ đủ 98/98 ERROR. Thấp hơn 10–100x do giữ toàn bộ trace lỗi/cảnh báo/chậm/đắt, cộng phần INFO/DEBUG lấy mẫu. Chi phí giả định 1M log/ngày giảm từ $2.10 xuống khoảng $0.36.
2. Chung bucket giúp lựa chọn ổn định theo trace_id, giữ các log cùng mức nhất quán và DEBUG là tập con của INFO cho trace thường. Tung riêng từng log có thể làm mất ngữ cảnh khi điều tra agent loop.
3. Head sampling quyết định trước khi biết tổng latency, tool/retry cost hay lỗi cuối trace, nên bỏ sót outlier. Tail sampling đợi kết quả hoặc dùng buffer để giữ đầy đủ trace bất thường.
4. Tăng INFO/DEBUG có giới hạn cho feature hoặc tenant đang điều tra, đặt TTL cho thay đổi, quota theo volume và cảnh báo budget; có thể lấy mẫu một tỷ lệ trace thường đầy đủ để xem chuỗi bước. Giữ nguyên ưu tiên trace lỗi.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất ($0.00049/resolved, giảm khoảng 94%) nhưng eval 0.818 < 0.90 và giảm 0.102 so với baseline 0.920, vượt mức cho phép 0.02. Chỉ cascade 0.6 PASS (eval 0.905, p95 latency 3900 ms, TTFT 700 ms, giảm khoảng 76%). Baseline của bài 7 là fixture riêng, không dùng resolution baseline bài 3 thay thế.
2. Scale-to-zero có p95 TTFT 8900 ms > 800 ms, latency 9400 ms > 4000 ms. Giữ một replica nhỏ luôn warm hoặc prewarm theo lịch/traffic, autoscale phần còn lại, benchmark lại cost và hai SLO trước khi ship.
3. Order-first tăng cost khoảng 11% dù eval và latency qua gate. Mục tiêu là giảm cost per resolved chứ không chỉ bật tính năng cache; miss trả write premium khiến cấu hình không đạt mục tiêu.
4. Gắn vào CI sau eval và benchmark, trước khi merge/deploy hoặc đổi router; exit 1 chặn rollout. Chỉ người chịu trách nhiệm chất lượng/SRE cùng owner ngân sách được phê duyệt ngoại lệ có lý do, thời hạn, audit và rollback; không tự động override. Theo dõi lại gate sau canary.
