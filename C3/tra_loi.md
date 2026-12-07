# Giải thích các hàng trong bảng `cases` (C3)

- **A 09:00 07/12** (`'T2,T4,T6'`): Hàng mẫu vào ban ngày, kiểm tra việc lấy đủ cả việc hạn hôm nay (`T2`) lẫn ngày mai (`T4`, `T6`) và loại bỏ việc đã xong (`T5`).
- **B 03:00 07/12** (`'T2,T4,T6'`): Thời điểm sáng sớm trước 07:00 theo giờ Việt Nam (tương ứng tối 06/12 theo giờ UTC) để bắt lỗi hàm lấy ngày hôm nay theo UTC thay vì giờ máy.
- **C 09:00 31/12** (`'T7'`): Ngày cuối tháng và cuối năm, dùng để bắt lỗi tính ngày mai bằng cách cộng 1 trực tiếp vào số ngày (`2026-12-32`) khiến việc `T7` hạn `2027-01-01` bị bỏ sót.
- **D 09:00 09/12** (`''`): Thời điểm không có việc nào hạn hôm nay hoặc ngày mai, kiểm tra trường hợp kết quả rỗng và đảm bảo việc quá hạn (`T1`) hoặc không có hạn (`T8`, `due: null`) không bị lọt vào.
