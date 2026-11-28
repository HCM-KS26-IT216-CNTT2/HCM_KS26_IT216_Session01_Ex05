Bước 1: Chỉ ra 3 điểm hạn chế của sơ đồ cũ.
```text
- Không kiểm tra trạng thái đơn hàng 
- Thiếu nút quay lại/lối thoát 
- Nhánh báo lỗi bị cụt
```

Bước 2: Vẽ lại User Flow hoàn chỉnh trên FigJam.
Đặt hình thoi kiểm tra trạng thái đơn: Tài xế đã lấy hàng chưa? (Nếu Rồi $\rightarrow$ khóa thao tác, gợi ý gọi hỗ trợ).
Ở màn hình Nhập địa chỉ mới, thêm nhánh quay lại (Hủy thao tác $\rightarrow$ giữ nguyên địa chỉ cũ).
Kiểm tra Khoảng cách $\le 5$ km?: Nhánh Không có mũi tên quay lại ô nhập địa chỉ; Nhánh Có dẫn tới bước Cập nhật địa chỉ $\rightarrow$ Cập nhật thành công.
Dùng đúng 4 ký hiệu chuẩn và có nhãn rõ ràng trên mọi mũi tên rẽ nhánh.


Bước 3: Viết thông báo lỗi thân thiện khi địa chỉ mới cách 7,2 km.
Áp dụng Heuristic #9: Nêu rõ khoảng cách thực tế (7,2 km), giải thích vượt quá bán kính phục vụ (5 km) và gợi ý hành động chọn lại ($\le 80$ ký tự, ghi số ký tự đã đếm).
```text
- Địa chỉ cách quán 7,2 km, vượt vùng giao 5 km. Vui lòng chọn địa chỉ gần hơn.