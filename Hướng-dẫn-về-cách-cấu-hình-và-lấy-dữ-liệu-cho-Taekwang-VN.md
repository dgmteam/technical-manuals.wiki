Trước khi đọc và làm theo tài liệu này, các bạn chuẩn bị sẵn các thông tin về `client_id` và `client_secret`, đã được gửi kèm trong email.

## 1. Tạo khóa học

Có 2 lựa chọn:
* Tạo khóa học trên website của Taekwang -> Tạo khóa học trên Everlearn tương ứng
* Tạo khóa học trên Everlearn -> Tạo khóa học trên website của Taekwang -> Cập nhật lại thông tin trên Everlearn

Ở giao diện của Everlearn, khi vào chi tiết của 1 khóa học, chúng ta sẽ nhìn thấy phần "External course mapping" (như hình 1)

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss1.PNG)

Đây là phần chúng ta sẽ cấu hình liên kết giữa 1 khóa học trên Everlearn và khóa học tương ứng trên hệ thống của Taekwang (như hình 2)

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss2.PNG)

Tại đây chúng ta sẽ nhìn thấy có 2 phần cấu hình:
`Entity`: Tương ứng với các công ty nhỏ của Taekwang (Taewkang VN, Taewkang Cần Thơ,..)
`Reference ID`: ID khóa học tương ứng trên hệ thống của các công ty nhỏ này (ví dụ: `90001`)



## 2. Tạo kỳ học
Kỳ học (Session) ở trong hệ thống Everlearn là khái niệm tương đướng với Wave trong hệ thống của Taekwang. Chúng ta cũng sẽ cần cấu hình để map giữa Session và Wave tương ứng (xem hình 3 và 4). 

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss3.PNG)

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss4.PNG)



## 3. Truy cập dữ liệu
Sau khi đã cấu hình thông tin, chúng ta có thể bắt đầu truy cập dữ liệu từ hệ thống Everlearn. Chi tiết về thông tin của APIs đã được mô tả trong tài liệu tại liên kết sau (https://github.com/dgmteam/technical-manuals/wiki/API-to-get-course-progression-report)

Tại đây chúng ta sẽ tập trung vào việc sử dụng API thôi.


#### Bước 1: Lấy `access_token` để truy cập
(details: https://github.com/dgmteam/technical-manuals/wiki/Authenticate-3rd-party-client)
Sư dụng `client_id` và `client_token` được cung cấp, khi truy vấn URL lấy `access_token`, chúng ta sẽ được như sau:

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss5.png)

Sử dụng `access_token` chúng ta sẽ tiến hành các bước tiếp theo.

#### Bước 2: Lấy dữ liệu của 1 khóa học trên Everlearn
_Lấy dữ liệu từ 1 khóa học có CourseId là `90001` (`Course ID` từ phía Taekwang)_

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss6.png)

_Lấy dữ liệu toàn bộ các khóa học của Taekwang_

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss7.png)

* Lưu ý: các bạn cần chèn `access_token` vào Request headers giống như hướng dẫn.




## 4. Cách cập nhật dữ liệu của Everlearn
Hiện tại, để chuẩn bị ra các báo cáo chi tiết về khóa học, người học. Hệ thống Everlearn sẽ thông kê theo chu kỳ 3 tiếng 1 lần chạy. Do vậy, khi bên Taewkang thông kê dữ liệu, thì có thể có khả năng đó ko phải là dữ liệu mới nhất.
Để hệ thống Everlearn có thể chuẩn bị báo cáo ngay tại thời điểm đó, các bạn có thể  vào: _Setup -> Others -> Manage Scheduled Tasks_, và click Run nhiệm vụ giống như trong hình.

![](https://eln-dev.s3-ap-southeast-1.amazonaws.com/wiki/ss8.png)







