# BÀI 4 – TRA CỨU DANH BẠ BẰNG B-TREE

## 1. Mục tiêu
Xây dựng chương trình tra cứu số điện thoại trong danh bạ bằng cấu trúc dữ liệu B-Tree.

## 2. Cấu trúc dữ liệu sử dụng
- B-Tree: lưu trữ các số điện thoại.
- Mỗi nút chứa tối đa 20 số điện thoại.
- Sử dụng long long để lưu số điện thoại 12 chữ số.

## 3. Nguyên tắc hoạt động
- Xây dựng B-Tree từ danh sách số điện thoại đầu vào.
- Khi tìm kiếm, bắt đầu từ nút gốc và đi xuống nút con phù hợp.
- Mỗi nút được đọc và kiểm tra tính là 1 bước.
- Nếu tìm thấy số điện thoại, in số bước tìm kiếm.
- Nếu không tìm thấy, in số bước dưới dạng số âm.

## 4. Input
- Dòng 1: Hai số A và B.
- Dòng 2: Số lượng N.
- N dòng tiếp theo: Danh sách số điện thoại.
- Dòng tiếp theo: Số lượng truy vấn Q.
- Q dòng tiếp theo: Các số điện thoại cần tìm.

## 5. Output
- In số bước tìm kiếm cho mỗi truy vấn.
- In số âm nếu không tìm thấy.
- In INVALID nếu số điện thoại không có đúng 12 chữ số.

## 6. Cách chạy chương trình
Biên dịch và chạy file solution.cpp.
Nhập dữ liệu từ bàn phím và xem kết quả trên màn hình.

## 7. Kiểm thử
Các dữ liệu kiểm thử được lưu trong thư mục tests:
- input1.txt: Dữ liệu đầu vào.
- output1.txt: Kết quả đầu ra mong đợi.

## 8. Kết luận
B-Tree giúp tìm kiếm số điện thoại hiệu quả bằng cách chia dữ liệu thành các nút, mỗi nút chứa tối đa 20 số.