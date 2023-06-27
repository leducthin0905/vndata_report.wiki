Ở chỉ mục này ta có thể tạo ra các VXLAN có thể gán vào private IP cho máy server khi tạo. Ở đây ta có thể thao tác như tạo ra các lớp mạng hoặc thay đổi gateway cho lớp mạng.
# Tạo mới

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/edf93fea-13cc-4de9-8282-ea09347b0b91)

1. Chọn "New"
2. Đặt tên cho VXLAN 
3. Nếu muốn thay đổi DNS server thì "ON" nút này lên 
4. Nếu muốn tự đặt IP cho mạng VXLAN thì "OFF" nút này (lưu ý chỉ sử dụng IP private)
5. Sau cùng chọn "Create"
# Actions sau khi tạo:

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/e1ff739d-7c81-455d-a01f-216d49e248b8)
 1. Update network: chúng ta có thể thay đổi tên và DNS server cho VXLAN này. Sau khi hoàn thành thay đổi chọn "Update".

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/12685865-3fe0-4ef6-9817-307926be6f1c)

2. Update Gateway IP: ở đây ta có thể thay đổi địa chỉ IP Gateway cho VXLAN. Sau khi hoàn thành chọn "Update"

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/ac92d0ae-19bd-4122-a032-ff0d55c2799b)

3. Delete: Nếu không muốn sử dụng VXLAN này nữa thì ta xóa bằng cách chon "Action" -> "Delete" -> "OK"

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/c43c58fd-46cd-4003-8a90-fe827a98f934)

