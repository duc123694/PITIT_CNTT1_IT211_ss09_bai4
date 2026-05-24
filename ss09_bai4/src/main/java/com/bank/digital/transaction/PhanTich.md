- **Mục đích cấu hình khác nhau theo môi trường**
    - **Dev**: ưu tiên quan sát nhanh. In log ra **Console** để dev thấy ngay khi chạy, và cho phép **DEBUG** để dễ dò luồng/biến.
    - **Prod**: ưu tiên **ổn định + truy vết + tiết kiệm tài nguyên**. Log không chỉ để xem trực tiếp mà còn để **lưu trữ dài hạn có kiểm soát** (ghi ra file), tránh làm đầy ổ cứng bằng cơ chế **rotation/cắt & nén**, và chỉ giữ mức quan trọng **INFO** (giảm “rác” log).

- **Vì sao cần rotation**
    - Chạy lâu ngày có thể tạo log vô hạn → đầy ổ.
    - Rolling theo **size (10MB)** và giữ tối đa **30 ngày** đảm bảo log đủ dùng để điều tra mà không gây “ngập” disk.