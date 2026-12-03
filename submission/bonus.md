# Bài tập về nhà 2 · Xếp hạng pool theo độ sáng

So sánh trên cùng pool với ngân sách 27, trần 4 khung mỗi phiên, 30% lượt khám phá và seed 0. Chính sách thử thay điểm bất định từ mô hình bằng 1 − V/255, với V là độ sáng trung bình của khung.

- K theo bất định: 27 khung, 13 phiên (3 tối), 1 khung M0 không đề xuất người, tối đa 4 khung/phiên.
- K theo độ sáng: 27 khung, 12 phiên (7 tối), 14 khung M0 không đề xuất người, tối đa 4 khung/phiên.

Độ phủ phiên tối đổi +4 phiên. Điểm độ sáng cho mọi khung cơ hội vào hàng xếp hạng dù M0 chưa phát hiện người. Nó cũng có thể ưu tiên khung rất tối nhưng ít thông tin về người. Phép so sánh này đo độ phủ của hàng chờ và không đánh giá thay đổi recall.
