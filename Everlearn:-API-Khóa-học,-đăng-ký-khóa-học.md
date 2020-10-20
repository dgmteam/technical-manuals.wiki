## 1. API lấy danh sách khóa học được phép truy cập
### Request
>  URL: https://api.everlearn.vn/api/v1/everlearn/external/courses/available

>  Phương thức: GET

>  Tham số:
  - LearnerId:
    + Kiểu dữ liệu: Guid
    + Bắt buộc: không
    + Mô tả: Id của learner cần truy vấn
  - Take:
    + Kiểu dữ liệu: int
    + Bắt buộc: không - Mặc định = 10
    + Mô tả: Số lượng bản ghi muốn lấy
  - Skip:
    + Kiểu dữ liệu: int
    + Bắt buộc: không - Mặc định = 0
    + Mô tả: Số lượng bản ghi sẽ bỏ qua (phân trang)
  - Query: 
    + Kiểu dữ liệu: string
    + Bắt buộc: không
    + Mô tả: keyword dùng để tìm kiếm

  - Sort: 
    + Kiểu dữ liệu: string
    + Bắt buộc: không - Mặc định = -CreatedDate
    + Mô tả: Sắp xếp kết quả truy vấn. Chấp nhận các field: -CreatedDate = CreatedDate DESC, CreatedDate = CreatedDate ASC

### Response
Kết quả trả về gồm 2 giá trị:
  - Count: Tổng số bản ghi - int
  - Items: Danh sách courses trả về, cấu trúc dữ liệu như sau
```
 [{
    id: Guid - Id của course
    title: string - Tiêu đề course
    thumbnailUrl: string - Ảnh của course
    duration: string
    createdDate: DateTime - Thời gian course được tạo
    topicName: string - Tên topic
    industryName: string - Tên industry
    status: int - Trạng thái của course ( 1= Draft, 2 = Published, 3 = Archived)
 }]
```

## 2. API lấy danh sách course đã đăng ký
### Request
>  URL: https://api.everlearn.vn/api/v1/everlearn/external/courses/registrations

>  Phương thức: GET

>  Tham số:
  - LearnerId:
    + Kiểu dữ liệu: Guid
    + Bắt buộc: có
    + Mô tả: Id của learner cần truy vấn
  - Take:
    + Kiểu dữ liệu: int
    + Bắt buộc: không - Mặc định = 10
    + Mô tả: Số lượng bản ghi muốn lấy
  - Skip:
    + Kiểu dữ liệu: int
    + Bắt buộc: không - Mặc định = 0
    + Mô tả: Số lượng bản ghi sẽ bỏ qua (phân trang)
  - Query: 
    + Kiểu dữ liệu: string
    + Bắt buộc: không
    + Mô tả: keyword dùng để tìm kiếm

  - Sort: 
    + Kiểu dữ liệu: string
    + Bắt buộc: không - Mặc định = -CreatedDate
    + Mô tả: Sắp xếp kết quả truy vấn. Chấp nhận các field: -CreatedDate = CreatedDate DESC, CreatedDate = CreatedDate ASC

### Response
Kết quả trả về gồm 2 giá trị:
  - Count: Tổng số bản ghi - int
  - Items: Danh sách courses trả về, cấu trúc dữ liệu như sau
```
 [{
    id: Guid - Id của registration
    courseId: Guid - Id của course
    courseTitle: string - Tiêu đề course
    thumbnailUrl: string - Ảnh của course
    duration: string
    sessionId: Guid - Id của session
    sessionTitle: string - Tên của session
    startDate: DateTime - Ngày bắt đầu kỳ học
    endDate: DateTime - Ngày kết thúc kỳ học
    status: int - Trạng thái đăng ký( 1= Pending, 2 = Validated)
    progressPercent: decimal - % hoàn thành khóa học
    createdDate: DateTime - Thời gian đăng ký 
    topicName: string - Tên topic
    industryName: string - Tên industry
 }]
```
## 3. API đăng ký khóa học
Để bắt đầu 1 khóa học chưa được đăng ký, cần thực hiện đăng ký khóa học trước.

API này tự động lấy đăng ký learner vào session. Trường hợp không có session nào hoặc các session đang có không thỏa mãn thì tự động tạo mới session.

Trường hợp learner đã được đăng ký vào course thì trả về registrationId đã đăng ký trước đó
### Request
>  URL: https://api.everlearn.vn/api/v1/everlearn/external/courses/register

>  Phương thức: POST

>  Tham số:
  - LearnerId:
    + Kiểu dữ liệu: Guid
    + Bắt buộc: có
    + Mô tả: Id của learner cần truy vấn
  - CourseId:
    + Kiểu dữ liệu: Guid
    + Bắt buộc: có
    + Mô tả: Id của khóa học
### Response
Kết quả trả về là Id của bản đăng ký learner vào khóa học, sử dụng id này để truy cập vào màn hình learning, cấu trúc như sau:
```
{
  registrationId: Guid
}
```

Để truy cập vào khóa học này thì dùng tạo link như sau:
```[Domain]/learning/course/{registrationId}```

*Ví dụ: *

https://smecare.everlearn.vn/learning/course/60c81a5f-7430-4729-833c-37a04b00f39c
