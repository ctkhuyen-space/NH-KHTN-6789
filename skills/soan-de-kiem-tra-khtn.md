# Soạn đề kiểm tra KHTN

GV: Công Thị Khánh Huyền, THCS Thiên Lộc. Dùng khi cô nhắc "soạn đề", "tạo đề kiểm tra", "ra đề" KHTN cho các khối 6, 7, 8, 9.

## Căn cứ pháp lý
- Công văn 7991/BGDĐT-GDTrH ngày 17/12/2024 của Bộ GDĐT (hướng dẫn kiểm tra định kì cấp THCS).
- Chương trình GDPT 2018, bộ sách Kết nối tri thức với cuộc sống.

## Quy trình 5 chặng (theo Phụ lục CV 7991)
1. **Ma trận** (Phụ lục 1): phân bổ câu hỏi theo chủ đề/nội dung, dạng câu (nhiều lựa chọn, đúng–sai, trả lời ngắn, tự luận) và mức độ nhận thức (Biết, Hiểu, Vận dụng). Tỉ lệ điểm theo mức độ bám sát yêu cầu của giáo viên.
2. **Bản đặc tả** (Phụ lục 2): yêu cầu cần đạt ở từng mức độ cho mỗi nội dung kiến thức, theo văn phong chương trình KHTN 2018.
3. **Đề thi**: soạn đầy đủ các câu khớp ma trận và đặc tả. Mỗi chặng AI soạn, giáo viên xem lại và sửa trước khi chuyển chặng sau.
4. **Đáp án và hướng dẫn chấm**: đáp án từng câu, thang điểm chi tiết cho câu tự luận.
5. **Lời giải chi tiết**: AI giải độc lập rồi đối chiếu với đáp án. Nếu lệch thì đánh dấu để giáo viên kiểm tra.

## Cấu trúc đề mặc định (KHTN 8)
- Nhiều lựa chọn: 12 câu (3 điểm). Mỗi câu 4 phương án, chỉ 1 đúng.
- Đúng–Sai: 2 câu (2 điểm). Mỗi câu có đoạn dẫn + 4 ý a, b, c, d.
- Trả lời ngắn: 4 câu (2 điểm). Đáp án là số hoặc cụm từ ngắn.
- Tự luận: 3 câu (3 điểm). Trình bày lời giải đầy đủ.
- Tổng: 21 câu, 10 điểm, thời gian 90 phút.

## Yêu cầu chất lượng
- Kiến thức chính xác tuyệt đối, logic khoa học chặt chẽ, số liệu và phép tính đúng.
- Phù hợp học sinh cấp 2, mức độ nâng cao dần.
- Không dùng LaTeX. Viết công thức bằng ký tự Unicode (H₂O, CO₂, m/s², kg/m³, Δ, ρ, ×, →, °C).
- Số liệu thực tế đúng (khối lượng riêng, nguyên tử khối, áp suất khí quyển…). Dùng nguyên tử khối làm tròn như SGK.

## Nội dung mở rộng bắt buộc
- **Thực tiễn** (tối thiểu 3 câu): tình huống đời sống, sản xuất, môi trường.
- **Xu hướng khoa học kĩ thuật** (tối thiểu 2 câu): pin và xe điện, vật liệu mới, năng lượng sạch, tái chế, kĩ thuật số. Phục vụ hướng nghiệp. Chỉ dùng thông tin ổn định, chắc chắn đúng.
- **Quốc tế** (tối thiểu 2 câu): tư duy suy luận theo tinh thần TIMSS, PISA, IJSO ở mức lớp 8. Tự soạn câu mới, không sao chép đề có sẵn.

## Ngân hàng đề
- Hỗ trợ tải lên ngân hàng câu hỏi của giáo viên (Word .docx, PDF có chữ, .txt, .md, .csv).
- Hai chế độ: "Tham khảo dạng bài, soạn câu mới" hoặc "Ưu tiên chọn và chỉnh sửa câu từ ngân hàng".
- Mọi câu lấy hoặc sửa từ ngân hàng phải được kiểm tra lại kiến thức và đáp án.

## Xuất file
- Xuất Word (.docx) cho từng phần hoặc cả bộ đề.
- Ma trận và đặc tả: landscape. Đề, đáp án, lời giải: portrait.
- Font: Times New Roman, bảng có viền, header đầy đủ (cơ quan chủ quản, trường, năm học).

## Công cụ
- Bản web chạy độc lập: `de-thi-khtn/soan-de-khtn8.html` (dùng API Gemini miễn phí hoặc Claude API).
- Bản chạy trên Claude artifact: `de-thi-khtn/soan-de-khtn8-claude-artifact.html`.

## Lưu ý
- Câu xu hướng dựa trên hiểu biết của AI, không tra cứu tin mới. Giáo viên nên kiểm chứng số liệu mới trước khi dùng.
- Đề do AI soạn cần đối chiếu kiến thức, số liệu và đáp án (nhất là câu tính toán Lý, Hóa) trước khi dùng chính thức.
