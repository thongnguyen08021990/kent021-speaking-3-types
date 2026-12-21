# KENT021 Speaking Studio — 3 dạng bài để chấm duyệt

Repo này tổng hợp **3 dạng bài** trong app **KENT021** (Speaking Studio) để chấm duyệt nội dung học thuật:

| Dạng bài | Số bài | Phân bố level | Thư mục |
|---|---:|---|---|
| Read Aloud | 96 | A2: 28 · B1: 37 · B2: 31 | [read-aloud/](read-aloud/README.md) |
| Describe a photo | 96 | A2: 32 · B1: 36 · B2: 28 | [describe-photo/](describe-photo/README.md) |
| Answer questions using provided information | 72 | A2: 6 · B1: 31 · B2: 35 | [info-qa/](info-qa/README.md) |
| **Tổng** | **264** | | |

## Cấu trúc

- Mỗi dạng bài có một `README.md` làm mục lục (mã bài, level, topic, tiêu đề) và thư mục `tasks/` chứa **một file Markdown cho mỗi bài**: prompt gốc, phần dạy kèm (teaching pack), đáp án kỳ vọng và giải thích (với Info QA), ảnh (với Describe a photo, trong `describe-photo/photos/`).
- `data.json` trong từng thư mục là dữ liệu gốc dạng máy đọc của đúng các bài đó (catalog + teaching pack đã gộp).
- `raw/catalog-3-types.json`: catalog gốc của 264 bài. `raw/theory.json`: phần lý thuyết đi kèm trong app.

## Trạng thái nội dung

- Toàn bộ 264 bài đang ở trạng thái **draft**, chưa được duyệt học thuật (`academicApproved: false` trong cấu hình app). Đây là bản để chấm duyệt, không phải bản phát hành.
- Nguồn: source app KENT021 trên máy chủ nội bộ KENT (`student/apps/kent021/speaking/`), trích xuất ngày 21/12/2026. Dữ liệu lấy từ `generated/studio-data.js`, `generated/approved-ui-v56-data.js`, `generated/infoqa-v71-view-data.js` — đúng các file app đang nạp khi học viên mở bài.
- Hai dạng còn lại của Speaking Studio (Short questions, Long turn) **không** nằm trong repo này.

## Gợi ý chấm

Mỗi bài nên được xét ít nhất ở các điểm sau, ghi theo mã bài (vd `ra-001`, `dp-expand-01-restaurant-kitchen`, `iq-001`):

1. **Đúng:** tiếng Anh chính xác, tự nhiên; đáp án kỳ vọng khớp dữ kiện trong bảng/ảnh; không có khẳng định sai về ảnh.
2. **Hợp level:** độ khó ngôn ngữ và yêu cầu nhiệm vụ có khớp level ghi trên bài (A2/B1/B2) không.
3. **Dạy được:** phần dạy kèm (cụm từ, ngữ pháp trong ngữ cảnh, câu mẫu, gợi ý quan sát) có bám đúng prompt/ảnh/bảng của bài đó không, hay lệch sang nội dung khác.
4. **Không học thuộc:** câu mẫu có để lộ đáp án nguyên văn khiến học viên chỉ chép lại không.
5. **Nhất quán:** timing, transfer prompt và hướng dẫn có mâu thuẫn với prompt chính không.

Kết quả chấm ghi thành file Markdown hoặc issue theo từng dạng bài, mỗi lỗi một dòng: mã bài — vị trí — lỗi — đề xuất sửa.
