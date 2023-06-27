![image](https://github.com/leducthin0905/vndata_report/assets/79565945/2ae745e2-b37d-4114-92dc-f35f5401e302)
* Mục này thì bao gồm các thông tin của các máy chủ được tạo như tên, được đặt tại đâu, hệ điều hành, IP, ngày cập nhật, trạng thái, và các thao tác có thể tác động lên máy chủ. Ở Mục này có thể tạo mới máy chủ, đổi tên, thêm bớt dung lượng lưu trữ, thay đổi cấu hình máy, điều khiển bằng console…
## Tạo mới máy chủ: 
Bước 1: Chọn vào “New” ở  góc trên bên phải

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/24c55db5-6242-490d-a88e-29ac254c1bf0)

Bước 2: Sau đó xuất hiện cửa sổ ở trên, ta có thể cấu hình máy chủ như IP, mã hóa root-disk, hệ điều hành, tên, phiên bản của hệ điều hành, cấu hình máy như vCPU- RAM- SSD, đăng nhập bằng SSH keypair. 
Bước 3: Sau khi xác định cấu hình thì chọn “Create”.
Các thao tác có thể làm sau khi tạo ra máy chủ mới: ở mục “Action”, 
## Detail: 
![image](https://github.com/leducthin0905/vndata_report/assets/79565945/af85152b-56b4-489d-acdc-20a4b01c5000)

Bước 1: Power: chọn “Detail”-> “Power” -> “TURN OFF”, “POWER CYCLE”, “REBOOT SERVER”. Ta có thể tắt máy chủ trực tiếp (turn off server), khởi động lại nguồn điện (power cycle), khởi động lại server (reboot server).

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/413a5cdb-6b0a-4b16-b6ae-c72cc37545d1)

Bước 2: Monitoring: chọn “Detail”-> “Monitoring”. Ở đây có thể giám sát các thông số của CPU, memory, lưu lượng băng thông vào ra, số lượng gói tin vào ra, DISK(tốc độ ổ cứng) và IOPS.

Bước 3: Reset Password: chọn “Detail” -> “Reset Password” nhấn “Reset” thì máy sẽ shutdown và thiết lập mật khẩu mới (mật khẩu mới này được gửi vào mail).

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/30ff5297-ae58-4616-aafb-4005815e7483)

Bước 4: Resize: chọn “Detail” -> “Resize”-> thay đổi số vCPUs và RAM-> “RESIZE”

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/0cd0ba61-641f-4c5e-a5c3-398f161c0657)

nhập “CONFIRM” và chọn “OK”

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/86fa2609-de9a-4c00-b767-cc92195a57da)

Bước 5: History: chọn “Detail” -> “History” lịch sử server.

Bước 6: Change IP: chọn “Detail” -> “Change IP”-> “Update” -> nhập IP mới và chọn “Update” để thay đổi IP của server.

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/39cabd6b-d8fc-4bbe-a2b2-5c2a636e671a)

Bước 7: Destroy: chọn “Detail” -> “Detroy” -> nhập “CONFIRM” -> “OK”. xóa bỏ máy server

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/1b9c7be1-474f-4a71-921b-177fdd99d973)

Bước 8: Firewalls: chọn “Detail” -> “Firewalls” -> set các tệp firewall cần thiết cho máy server.

Ở bước này thì chúng ta sẽ đề cập sau đến phần cài rule cho firewall và cài đặt nó cho máy như thế nào

## Action: ta có thể đổi tên, thêm bớt dung lượng ổ cứng, thêm bớt địa chỉ IP interface, hoặc điều khiển máy bằng console.

![image](https://github.com/leducthin0905/vndata_report/assets/79565945/7eabcd33-fdb5-4a46-8baf-b15b40696913)

Bước 1: Đổi tên Server: chọn “Action” -> “Update Name”-> đổi thành tên muốn đổi và nhấn “Update”.

Bước 2: Attach/ Detach volume: nếu máy chủ được thêm và xóa bằng cách này có thể tùy biến theo ý muốn được. Chọn “Actions”-> “Attach Volume” để mở rộng hoặc “Detach Volume” để rút bớt dung lượng phân vùng -> chọn phân vùng muốn thêm hoặc rút bớt đórồichọn “Attach” hoặc “Detach”.

Bước 3: Attach/ Detach Interface: nếu máy chủ được thêm và xóa các lớp mạng bằng cách này, ta có thể thay đổi IP theo nhu cầu. Chọn “Actions”-> “Attach Interface” để gán thêm hoặc “Detach Interface” để xóa IP -> chọn interface muốn thêm hoặc xóa -> chọn “Attach”hoặc ”Detach”.

Bước 4: Thao tác bằng console: chọn “Actions”-> “Console”-> một trang mới xuất hiện là máy chủ của bạn đã tạo. Đăng nhập bằng tài khoản được gửi về qua mail đăng kí tài khoản. Sau đó ta có thể điều khiển máy đã cài đặt bằng chế độ đồ họa GUI

