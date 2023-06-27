Mục này có thể tạo ra các IP private và IP public để gán thêm cho máy chủ. Nếu khi tạo máy chủ mà chưa tạo IP public cho máy chủ thì ta có thể tạo ở đây và gán cho máy chủ đó. Mục đích gán IP public cho máy là cho nó có thể giao tiếp được với internet. 
# Tạo Public/Private IP:
Bước 1: ta chọn “New” -> Private/Public IP 
Bước 2: nếu chọn Private thì có thể thay đổi thành IP tự chọn sau đó chọn “Create”. Còn nếu chọn IP "Public" thì sẽ được nhà cung cấp dịch vụ tự cấp.

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/22197c45-7045-458e-b8ff-0b48ee8535dc)

1. Network: ở đây ta đang chọn VXLAN của ntlong, ta có thể chọn các VXLAN khác. Tùy theo nhu cầu sử dụng, nếu 2 máy cùng sử dụng 1 VXLAN thì nó có thể giao tiếp trực tiếp với nhau.
2. Bạn có thể tự đặt IP bằng cách "OFF" nút Generate IP Address.
3. Sau khi hoàn thành các bước chọn "Create" để tạo.

# Actions

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/650ba4d1-e2c3-43d3-9d1b-efc4aef011dd)

1. Update Allow IP Address: chọn các IP được phép qua cổng này 

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/65ce2362-c7cf-48cb-939b-55527de913e2)

nhập IP cho phép qua cổng / CIDR. Sau đó chọn "Add" -> "Update"
2. Update Port Security: 

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/a7e033ea-04bd-40ca-87e7-03c6944f15d9)

bật lên để thay đổi các chính sách về bảo mật cổng.
3. Delete: Nếu không sử dụng IP đó nữa ta có thể xóa bằng cách chọn "Action" -> "Delete" -> "OK"

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/5c746573-2a3d-4216-8915-c0aef59f0bd2)

# Sau khi tạo xong: ta có thể gán IP Private/ Public đó cho máy mình muốn

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/ee1302b1-936b-41f0-9800-369f02dbb076)

## Gán IP Private

1. Chọn Server
2. Ở máy muốn thay đổi địa chỉ IP Private chọn "Actions" 
3. Sau đó chọn "Attach Interface" 
4. Chọn "VXLAN". Nếu chưa tạo thêm IP Private thì không thể chọn VXLAN. 
5. Chọn interface 
6. Sau khi hoàn thành các bước, cuối cùng chọn "Attach" để gán 

## Gán IP Public 
1. Chọn Server
2. Ở máy muốn thay đổi địa chỉ IP Private chọn "Actions" 
3. Sau đó chọn "Attach Interface" 
4. Chọn "Public". Nếu chưa tạo thêm IP Public thì không thể chọn 
5. Chọn interface 
6. Sau khi hoàn thành các bước, cuối cùng chọn "Attach" để gán 