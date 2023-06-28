Là mục để tạo các tập rules cho firewall, có thể gán riêng cho từng máy chủ. Firewall này nếu không có tập rule nào thì nó sẽ bị chặn tất cả, nên mặc định là sẽ có một rule cho phép truy cập tất cả. 

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/6ad69346-a43f-4690-a99c-cdd7254107ef)
1. Tạo mới Firewall
2. Đặt tên cho Firewall
3. Descripton: có thể có hoặc không
4. sau khi điền xong chọn "Create"

Sau khi tạo xong:
# Update: Đổi tên

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/c8266d4f-85d8-44f6-b920-452d35e54c98)
1. chọn "Update"
2. Đổi tên mới
3. Chọn "Update"
# Manage Rules
## Tạo mới 
tạo mới firewall: chọn “New” -> nhập tên và description -> “Create”. Sau khi tạo xong ta có thể thao tác với firewall đó như quản lý rules, thay đổi tên, xóa.

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/2939efd5-b1fd-4f57-9976-80ac6af228f2)

`1. Name: ta sẽ chọn loại hình cho phép ví dụ như là http, https, ssh…`

`2. Type: ở đây có 2 loại là inbound và outbound`

`* Inbound: cho phép máy ở ngoài truy cập vào `

`* Outbound: cho phép máy truy cập ra ngoài`

`3. Protocol: ở đây cũng có 2 loại là UDP và TCP`

`* UDP: Có thể cung cấp tốc độ truyền dữ liệu nhanh hơn vì không có overhead của các thủ tục thiết lập và kiểm soát lỗi như trong TCP.`

`* TCP: Đảm bảo tính nhất quán và độ tin cậy, nhưng có thể chậm hơn UDP do thời gian thiết lập kết nối và kiểm soát luồng.`

`4. Min port và max port: ở đây sẽ khoanh vùng các port muốn cho phép: ví dụ port 80 cho giao thức http hay 443 cho giao thức https… `

`5. CIDR: Trong CIDR, một địa chỉ IP mạng được biểu diễn dưới dạng "địa chỉ IP/mask" hoặc "địa chỉ IP/prefix". Mask hoặc prefix là một số nguyên từ 0 đến 32 (đối với IPv4) hoặc từ 0 đến 128 (đối với IPv6). `
* Ví dụ 1: Địa chỉ IP 192.168.1.0/24 có nghĩa là 24 bit đầu tiên của địa chỉ IP là địa chỉ mạng cụ thể, trong khi 8 bit cuối là phần host. 
Tuân theo quy tắc trên và tạo ra các rule phù hợp sau đó chọn “Create”
* Ví dụ 2: đặt vấn đề là chỉ cho phép user truy cập các trang web có chứng chỉ SSL để đảm bảo an toàn.Tuân theo quy tắc ở trên ta có thể tạo ra một rule như dưới đây: 

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/af13b16d-89aa-41e0-8c8d-e307c36704bd)

Sau đó chọn “Create”
Sau đó nếu muốn thêm firewall này cho máy thì ta vào Server - ở máy muốn thêm chọn “detail” - “Firewall” - chọn “Associate” ở  firewall muốn thêm, cuối cùng chọn “Update” là máy đó đã được thêm quy tắc này
## Xóa
Nếu không sử dụng nữa thì chọn "Delete"

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/45006658-c158-4b64-aa8f-739c773545b8)

sau đó chọn "OK"

# Gán rules vào Server
![image](https://github.com/leducthin0905/vndata_report/assets/79565945/62117796-e2bb-49f2-b142-a7ce8fe7e768)

1. chọn Server
2. Chọn Detail

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/a6844878-7414-4028-85f5-c8264bc0281e)

1. Chọn "Firewall"
2. Chọn firewall phù hợp cho máy -> chọn "Associate"
3. Cuối cùng chọn "Update"

## test
