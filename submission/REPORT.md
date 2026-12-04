# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên lô tích hợp, Q01 lỗi 32/4.054 và Q02 lỗi 8/2.000 (`HOLD`), Q03 lỗi 9/4.252 và Q04 lỗi 27/4.252 (`QUARANTINE`), Q05 lỗi 162/4.090 (`WARN`), còn Q06 có 60/4.252 lần nhận trễ nhưng đạt 98,6 % ≥ 95 % nên `PASS` kèm `late_receipt_notice` = `WARN`. Vì Q01 và Q02 là `HOLD`, ứng viên ngây thơ bị giữ; sau khi cách ly 107 bản ghi theo `(rule_id, run_id)`, lượt công bố lại đối soát khớp và đưa 1.630 dòng, 358.429.000 VND, 42 nhóm lên Gold (`results/integration.json`). Q05 và Q06 dùng `WARN` vì lặp khóa là hệ quả bình thường của at-least-once và đã được Silver khử: nâng Q05 lên `HOLD` sẽ chặn mọi lô có replay dù số liệu đúng, còn hạ Q01 xuống `WARN` thì số tiền sai sẽ lên Gold. Gold so theo nhóm `(cutoff, ngày, vùng, tiền tệ)` vì chênh lệch giữa các nhóm có thể triệt tiêu nhau ở tổng lô. Ở ca hold, nhóm NORTH 2026-12-03 có Silver 2 dòng / 460.000 VND nhưng ứng viên 3 dòng / 700.000 VND, và `order_diffs` chỉ ra O-1042 có 240.000 VND ở Silver so với 480.000 VND ở ứng viên. Cổng trả `GROUP_MISMATCH` nên con trỏ giữ `gold-prev` (`results/gate.json`).

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Đơn O-00141 seq 2 (`orders:0:816`, `order_events.jsonl#L817`) bị Q01 cách ly với mã `ACCURACY_MISMATCH`: sự kiện ghi 261.500 VND, còn `payments_ledger.csv` ghi `O-00141,2,261000`. Bản ghi này vẫn qua Q04 vì số tiền là số nguyên không âm, `status` = `paid` hợp lệ và `customer_id` có giá trị. Validity chỉ kiểm hình thức (kiểu, miền, NULL), không biết giá trị có khớp thực tế hay không. Sai lệch 500 VND chỉ lộ ra khi ghép với nguồn độc lập theo đúng khóa `(order_id, source_seq)`, và bản ghi thiếu đối chứng cũng bị tính là lỗi. Hệ thật cần sổ thanh toán hoặc file đối soát của cổng thanh toán và ngân hàng cho số tiền, cùng snapshot trạng thái từ hệ thống bán hàng tại cutoff cho Q02.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

`results/ci/results.xml` có 3 testcase, trong đó 2 failure là cố ý. `minor_rename` bị `BREAKING_REQUIRES_MAJOR` vì đổi tên tạo hai thay đổi `BREAKING` (REMOVE `status`, ADD `order_status` bắt buộc) mà chỉ tăng minor; `major_unapproved` lên 2.0.0 nhưng bị `MISSING_CONSUMER_APPROVAL` vì `approvals.json` trên base không có phê duyệt khớp `to_version` và SHA-256 của candidate. `major_approved` đạt `MIGRATION_VERIFIED` với `fixture_check` = `PASS` sau khi qua phê duyệt, migration 1.4.0 → 2.0.0 (alias `status` → `order_status`) và fixture `orders_v2.jsonl`; hai ca bị chặn ghi `SKIPPED` vì cổng dừng trước bước fixture. Đề xuất phát hành 1.5.0 thêm `order_status` ở dạng optional (`COMPATIBLE`, minor), ghi song song hai cột ít nhất 30 ngày, rồi lên 2.0.0 bỏ `status`. Bản 2.0.0 cần phê duyệt gắn đúng SHA-256 candidate của ba consumer bắt buộc `revenue_dashboard`, `cancel_training_set` và `orders_agent`. Dòng RACI theo `contracts/ownership.yaml`: *đổi status → order_status: A = orders_owner; R = orders_steward, platform_custodian; C = privacy_officer và ba consumer trên*.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca deck, `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16`, đọc `bronze.order_events` bản `delta:14` theo manifest Day 19, và cùng ID này nằm trong `_ol_run_id` của `results/lineage/deck/silver.jsonl`. Đường cột là `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Ca deck chỉ quan sát 2/3 cạnh kỳ vọng (Bronze → Silver từ `normalize_orders`, Silver → view từ `serve_orders_agent`), nên truy từ Bronze là `CONFIRMED_IMPACT` còn truy từ `source.orders/status` chỉ là `POSSIBLE_IMPACT` (`results/lineage/deck/impact.json`). Kết luận được là view chắc chắn phụ thuộc `after.status` ở Bronze, nhưng chưa có bằng chứng cột nguồn chảy vào Bronze. Muốn xác nhận cần cặp START/COMPLETE của job `ingest_orders` mang column lineage `source.orders/status` → `bronze.order_events/after.status`. Ca full có sự kiện đó (run `9b7f7fdf-d7fc-4ad5-8d52-652cb5c1ad15`), độ phủ lên 3/3 và cả đường thành `CONFIRMED_IMPACT` (`results/lineage/full/impact.json`).

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` (`agent_north`, vùng NORTH) được `ALLOW_REGION`, chạy 1 truy vấn và nhận O-1042 với email che `n***@orders.invalid` và ghi chú có `[PHONE]`; `req-03` cùng principal xin vùng SOUTH bị `REGION_DENIED`, 0 dòng, 0 lượt SQL (`results/audit.jsonl`, `results/access.json`). Detector đạt 78 TP, 0 FP, 0 FN trên tập công khai (`results/pii.json`, `errors` rỗng) nhưng chỉ nhận EMAIL, PHONE và CCCD, nên họ tên hay địa chỉ viết trong ghi chú sẽ bị bỏ sót. Khi đó nhãn hợp đồng bảo vệ: bốn cột `restricted` (`full_name`, `email`, `phone`, `national_id`) không có trong projection của view, email chỉ ra ở dạng che, cột chưa gắn nhãn mặc định `restricted`. Họ tên, số điện thoại và số định danh là dữ liệu cá nhân cơ bản theo NĐ 356/2025 Điều 3 khoản 1, 7; email và `customer_id` liên kết được với người cụ thể theo khoản 11 và Luật 91/2025 Điều 2 khoản 1. View đã thu hẹp cột, che email và lọc vùng theo registry, nhưng chưa phải khử nhận dạng theo Luật 91 Điều 2 khoản 11 vì mã đơn vẫn nối được với hồ sơ. Đề xuất giữ quarantine 30 ngày để đối soát và phát lại, xóa sớm hơn khi hết mục đích (Luật 91 Điều 3 khoản 4, Điều 14 khoản 1, 3; NĐ 356 Điều 9 khoản 2 điểm b–c), chờ pháp chế xác nhận.
