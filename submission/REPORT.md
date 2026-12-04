# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên lô tích hợp (4.262 envelope, 2.000 đơn), số đơn vị lỗi lần lượt là Q01 32/4.054 (`HOLD`), Q02 8/2.000 (`HOLD`), Q03 9/4.252 (`QUARANTINE`), Q04 27/4.252 (`QUARANTINE`), Q05 162/4.090 (`WARN`). Q06 có 60/4.252 lần nhận trễ, tỷ lệ đạt 98,6 % ≥ 95 % nên outcome là `PASS`, nhưng `late_receipt_notice` vẫn ghi `WARN`. Vì Q01 và Q02 là `HOLD`, `intake_action` = `HOLD` và ứng viên ngây thơ bị giữ (`naive_decision` = `HOLD`). Sau khi cách ly 107 bản ghi theo `(rule_id, run_id)`, lượt công bố lại đối soát khớp và đưa 1.630 dòng, 358.429.000 VND, 42 nhóm lên Gold (`results/integration.json`). Q05 và Q06 có severity `WARN` thay vì `HOLD`: lặp khóa là hệ quả bình thường của giao nhận at-least-once và đã được Silver khử, nên nếu nâng Q05 lên `HOLD` thì lô nào có replay cũng bị chặn dù số liệu đúng. Gold so theo nhóm `(cutoff, ngày, vùng, tiền tệ)` vì chênh lệch giữa các nhóm có thể triệt tiêu nhau ở tổng lô. Ở ca hold, nhóm NORTH 2026-12-03 có Silver 2 dòng / 460.000 VND còn ứng viên có 3 dòng / 700.000 VND, và `order_diffs` chỉ ra O-1042 có 240.000 VND ở Silver nhưng 480.000 VND ở ứng viên. Con trỏ vì thế giữ `gold-prev` (`results/gate.json`).

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Đơn O-00141, seq 2 (`ingest_id` = `orders:0:816`, `raw_ref` = `order_events.jsonl#L817`) bị Q01 cách ly với mã `ACCURACY_MISMATCH`. Sự kiện ghi `amount_vnd` = 261.500, còn `payments_ledger.csv` ghi `O-00141,2,261000`. Bản ghi này vẫn qua Q04: số tiền là số nguyên không âm, `status` = `paid` thuộc miền hợp lệ, `customer_id` có giá trị. Validity chỉ kiểm hình thức (kiểu, miền, NULL), không biết giá trị có đúng với thực tế hay không. Một số tiền "đẹp" nhưng sai 500 VND chỉ lộ ra khi ghép với nguồn độc lập theo đúng khóa `(order_id, source_seq)`. Hệ thật cần sổ thanh toán hoặc file đối soát của cổng thanh toán và ngân hàng cho số tiền, và snapshot trạng thái từ hệ thống bán hàng tại cutoff cho Q02.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit (`results/ci/results.xml`) có 3 testcase, trong đó 2 failure là cố ý. Ca `minor_rename` bị `BREAKING_REQUIRES_MAJOR`: đổi tên tạo hai thay đổi `BREAKING` (REMOVE `status`, ADD `order_status` bắt buộc) nhưng version chỉ tăng minor. Ca `major_unapproved` lên 2.0.0 nhưng bị `MISSING_CONSUMER_APPROVAL`, vì registry `approvals.json` trên base không có phê duyệt nào khớp `to_version` và SHA-256 của candidate. Ca `major_approved` đạt `MIGRATION_VERIFIED` với `fixture_check` = `PASS` sau khi kiểm lần lượt phê duyệt, migration 1.4.0 → 2.0.0 (alias `status` → `order_status`) và fixture `orders_v2.jsonl`. Ở hai ca bị chặn, fixture được ghi `SKIPPED` vì cổng dừng trước bước đó. Đề xuất: phát hành 1.5.0 thêm `order_status` ở dạng optional (`COMPATIBLE`, minor) và ghi song song hai cột trong ít nhất 30 ngày (một chu kỳ báo cáo tháng), rồi phát hành 2.0.0 bỏ `status` khi đủ phê duyệt của ba consumer bắt buộc: `revenue_dashboard`, `cancel_training_set`, `orders_agent`. Dòng RACI theo `contracts/ownership.yaml`: *Đổi status → order_status: A = orders_owner; R = orders_steward, platform_custodian; C = privacy_officer, revenue_dashboard, cancel_training_set, orders_agent*.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca deck, `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16` (START và COMPLETE), đọc `bronze.order_events` phiên bản `delta:14` theo manifest Day 19. Cũng ID này nằm trong `_ol_run_id` của `results/lineage/deck/silver.jsonl`. Đường cột là `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Ca deck chỉ quan sát được 2/3 cạnh kỳ vọng, gồm Bronze → Silver từ `normalize_orders` và Silver → view từ `serve_orders_agent`. Vì vậy truy từ Bronze là `CONFIRMED_IMPACT`, còn truy từ `source.orders/status` chỉ là `POSSIBLE_IMPACT` (`results/lineage/deck/impact.json`). Kết luận được là view chắc chắn phụ thuộc `after.status` ở Bronze, nhưng chưa có bằng chứng rằng cột nguồn chảy vào Bronze. Ca full bổ sung cặp START/COMPLETE của job `ingest_orders` (run `9b7f7fdf-d7fc-4ad5-8d52-652cb5c1ad15`) có column lineage `source.orders/status` → `bronze.order_events/after.status`, nhờ đó độ phủ lên 3/3 và toàn đường thành `CONFIRMED_IMPACT` (`results/lineage/full/impact.json`).

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` (`agent_north`, read `orders_agent`, vùng NORTH) được `ALLOW_REGION`, chạy đúng 1 truy vấn và nhận 1 dòng O-1042 với `masked_email` = `n***@orders.invalid` và ghi chú "Gọi [PHONE] trước khi giao." Ngược lại, `req-03` cùng principal nhưng xin vùng SOUTH thì bị `REGION_DENIED`, với 0 dòng và 0 lượt SQL (`results/audit.jsonl`, `results/access.json`). Trên tập công khai, detector đạt 78 TP, 0 FP, 0 FN (`results/pii.json`, `errors` = []). Dù vậy nó chỉ nhận ba mẫu EMAIL/PHONE/CCCD, nên họ tên hay địa chỉ viết trong ghi chú sẽ bị bỏ sót. Khi đó nhãn hợp đồng mới là lớp bảo vệ: `full_name`, `email`, `phone`, `national_id` là `restricted` và không nằm trong projection của view (email chỉ ra ở dạng che), cột chưa gắn nhãn mặc định `restricted`. Họ tên, số điện thoại và số định danh là dữ liệu cá nhân cơ bản theo NĐ 356/2025 Điều 3 khoản 1, 7, còn email và `customer_id` liên kết được với người cụ thể theo khoản 11 và Luật 91/2025 Điều 2 khoản 1. View đã thu hẹp cột, che email và lọc vùng theo registry, nhưng chưa phải khử nhận dạng theo Luật 91 Điều 2 khoản 11 vì mã đơn vẫn nối được với hồ sơ. Đề xuất giữ quarantine 30 ngày để đối soát và phát lại, xóa sớm hơn khi hết mục đích, theo Luật 91 Điều 3 khoản 4 và Điều 14 khoản 1, 3 cùng NĐ 356 Điều 9 khoản 2 điểm b–c. Thời hạn này cần pháp chế xác nhận trước khi áp dụng thật.
