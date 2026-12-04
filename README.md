[![Giải cờ đam make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

[![Hạng của tiny-checkers](https://make.fun/badge/tiny-checkers-01-run-20261201/trantuongvan/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

[![Phần thưởng của tiny-checkers](https://make.fun/badge/tiny-checkers-01-run-20261201/trantuongvan/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

[Trang giải trên make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Cờ đam Anh cho make.fun

Engine chơi cờ đam Anh trên 32 ô tối của bàn 8 × 8. Khi có thể ăn quân, bên đi phải ăn và phải nhảy tiếp nếu cùng quân đó còn nước ăn. Riêng khi một quân thường nhảy tới hàng cuối, nó được phong vua và kết thúc lượt ngay tại đó.

## Chạy một lượt thử

Dùng Python 3.13 với thư viện chuẩn. Khởi động máy chủ môi trường của make.fun, đặt biến môi trường `MAKEFUN_ENV_URL` thành địa chỉ máy chủ, rồi chạy lệnh sau trong thư mục chứa `main.py`.

```sh
python3 -P -s main.py
```

Engine nhận thế cờ qua `/game` và gửi nước đã chọn qua `/move`. Một nước đi ghi liền các ô quân cờ lần lượt đứng trên đó. Chẳng hạn, `a3c5e7` là hai lần nhảy trong cùng một lượt. Engine tự chuyển sang ván kế tiếp cho đến khi máy chủ báo hết lượt thử.

## Cách chọn nước

Nếu chỉ có một nước hợp lệ, engine đi ngay. Khi có nhiều lựa chọn, nó tìm sâu dần bằng alpha-beta và dùng bảng chuyển vị để tái sử dụng kết quả của những thế đã xét. Ở biên tìm kiếm, engine xét tiếp các nước ăn bắt buộc trước khi đánh giá thế cờ. Mỗi nước dùng tối đa 12.000 node, tính chung cho mọi độ sâu, nên tốc độ máy không quyết định nước đi.
