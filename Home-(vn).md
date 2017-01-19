# Hướng dẫn sử dụng RedmineGanttProject

## Tạo một dự án trên Redmine

Và thêm các đầu việc từ Redmine mà không cần thiết phải thiết lập lịch (ngày bắt đầu, ngày kết thúc, thứ tự...) ngay, như dưới đây:

![](https://github.com/ducyen/RedmineGanttProject/blob/master/docs/IssuesListBefore.png)

## Sửa các thiết lập

Tải chương trình RedmineGanttProject về (tạm thời download/clone từ Repository nhé :hear_no_evil: )
Tham khảo sample kèm theo chương trình có tên BuildAHouse dưới đây:

![](https://github.com/ducyen/RedmineGanttProject/blob/master/docs/BatchFiles.PNG)

Mở file batch BuldAHouse_Common.bat:

![](https://github.com/ducyen/RedmineGanttProject/blob/master/docs/SettingsGeneral.PNG)

Và edit các hạng mục như dưới đây:


| Hạng mục | Ý nghĩa | Giá trị |
| ------------- | ------------- | ----- |
| PATH | Đường dẫn hệ thống | Cần thêm vị trí Java |
| JAVA_FLAGS      | Thông số chương trình | Thêm chỉ định Proxy (nếu cần) |
| API_KEY | Mã User để truy cập Redmine  | Xem hình bên dưới để lấy |
| REDMINE_URL | Địa chỉ Redmine Server | Địa chỉ Redmine Server |
| GANTTPROJ_FILE | Tên file GanttProject | Tên file GanttProject |
| PROJECTS | Các project muốn load | Tên các projects, ngăn cách bởi dấu phẩy |
| START_DATE | Ngày bắt đầu | Nếu issue chưa được chỉ định ngày b.đầu/k.thúc thì đây sẽ là giá trị mặc định |

Cách xác định API_KEY, là mã trong khung đỏ trên hình dưới đây:

![](https://github.com/ducyen/RedmineGanttProject/blob/master/docs/GetAPIKey.PNG)

