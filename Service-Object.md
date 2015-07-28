# Service Object
## 1. Service Object là gì?
Service Object là nơi thực thi tương tác của người dùng với ứng dụng. Nó chứa tất cả business logic của một model. Tách riêng được logic phức tạp ra khỏi controller, model giữ cho nó đơn giản nhất.
## 2. Sử dụng Service Object
Tất cả các service đều có điểm chung giống nhau là cách sử dụng:
* Chấp nhận dữ liệu đầu vào
* Xử lý dữ liệu
* Trả về kết quả

## 3. Service Object Link::LoadOrCreate của Wanpick
### * Nhận dữ liệu đầu vào
Là 1 url hoặc 1 page
### * Xử lý dữ liệu
Thông qua các hàm from_url!, from_page! và from_wordpress! để xem link này đã tồn tại hay chưa? Nếu đã tồn tại thì trả về chính link đấy. Nếu chưa thì dùng các hàm create_from_page!, create! để tạo ra link mới.
Giải thích các hàm cơ bản:
* from_url! url, html, ua

  Đầu tiên hàm dựa vào url đã có để tìm xem có link nào có url như vậy trong dữ liệu chưa? Bằng cách sử dụng hàm `find_by_url` trong model link. Hàm này sẽ từ url đầu vào mà lấy ra được domain và page_url, là 2 khóa của link. Từ đây sẽ tìm được link (nếu có). Nếu không tìm được link trong model Link thì sẽ chuyển sang thực hiện hàm from_page!
### * Trả về kết quả
Sau khi xử lý xong thì service này sẽ trả về kết quả là link đã tìm thấy hoặc link vừa mới được tạo ra.
## 4. Kết luận
Việc sử dụng Service giúp ta tách riêng các xử lý logic phức tạp ra khỏi controller và model. Không chỉ làm model và controller bớt cồng kềnh mà còn giúp ta quản lý tốt các hàm này 1 cách liền mạch và hệ thống. Giúp việc test, debug, và đọc hiểu logic dễ dàng hơn theo từng service mà không chị chồng chéo sang các chức năng khác.

### Tài liệu tham khảo:
* http://kipalog.com/posts/Service-Object-la-gi--Su-dung-no-nhu-the-nao
* http://mrkris.com/2015/02/09/service-objects-in-ruby-and-rails/