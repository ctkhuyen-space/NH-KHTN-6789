# Lập Lịch báo giảng tuần

GV: Công Thị Khánh Huyền, THCS Thiên Lộc. Dùng khi cô nhắc "lên lịch báo giảng tuần N".

## Nguồn dữ liệu (thư mục dự án)
- PPCT: `phan-phoi-chuong-trinh/PPCT_KHTNL_KHTNS_2026-2027.xlsx` và `.json` (cột `ten_bao_giang` đã đúng định dạng). Đọc `phan-phoi-chuong-trinh/README.md` để lấy TKB hiện hành và các điểm cần cô xác nhận.
- File mẫu: `lich-bao-giang/Lich_Bao_Giang_2026-2027.xlsx`. Script tham khảo: `giao-an/_scripts/lbg11.py` (copy sheet tuần trước rồi điền).

## Quy trình
1. Xác định tuần N và ngày thứ Hai đến thứ Bảy (HKI tuần 1–18 từ 05/09/2026. HKII tuần 19–35 từ 18/01/2027. Tuần 21 gồm nghỉ Tết. Mỗi HK có 1 tuần ôn tập đệm không đánh số tiết).
2. Tra PPCT: mỗi lớp học tiết PPCT nào trong tuần N. Các lớp cùng khối cùng tiết PPCT.
3. Copy sheet tuần gần nhất thành `TUAN N` (copy cả page setup, header, scale 70%, zoom), xóa nội dung cột C–G và J–N, rồi điền.
4. Bố cục: A2 `Tuần N (Sáng)`, H2 `Tuần N (Chiều)`, F2/M2 `( Từ ngày dd/mm đến ngày dd/mm)`. Sáng A–G, chiều H–N, dòng 5–34, mỗi ngày 5 dòng (tiết 1–5), ô ngày dạng `Hai\n16/11`.
5. Cột: Ngày | Tiết theo TKB | Môn (`KHTN (L)`/`KHTN (S)`) | Lớp | Tiết PPCT (2 chữ số, `07`) | Tên bài | Chuẩn bị, điều chỉnh.
6. Tên bài: `Bài X: Tên bài (tk/n)`, n = tổng tiết của bài. Bài 1 tiết thì bỏ `(tk/n)`. Giữ nguyên tên bài theo PPCT.
7. TKB hiện hành lấy từ README (15 tiết/tuần. Từ Tuần 12 KHTNL 8 giảm còn 1 tiết/tuần nên TKB đổi, hỏi cô nếu chưa có TKB mới).
8. Xuất PDF bằng LibreOffice từng tuần, đặt vừa 1 trang (fit to page), lưu vào `lich-bao-giang/PDF`.
9. Kiểm tra lại: tiết PPCT liên tục với tuần trước, đúng tổng tiết, không trùng tiết/lớp.

## Lưu ý
- Nếu PPCT có điểm mâu thuẫn (xem README) thì nêu rõ cho cô, không tự sửa.
- Báo cô: các ô đã điền, lớp nào cần xác nhận.
