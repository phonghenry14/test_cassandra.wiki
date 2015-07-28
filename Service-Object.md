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
Thông qua các hàm `from_url!`, `from_page!` và `from_wordpress!` để xem link này đã tồn tại hay chưa? Nếu đã tồn tại thì trả về chính link đấy. Nếu chưa thì dùng các hàm `create_from_page!`, `create!` để tạo ra link mới.
Giải thích các hàm cơ bản:
* `from_url! url, html, ua` # load link từ url đầu vào (nếu có)

  Đầu tiên hàm dựa vào url đã có để tìm xem có link nào có url như vậy trong dữ liệu chưa? Bằng cách sử dụng hàm `find_by_url` trong model link. Hàm này sẽ từ url đầu vào mà lấy ra được `domain` và `page_url`, là 2 khóa của link. Từ đây sẽ tìm được link (nếu có). Nếu không tìm được link trong model Link thì sẽ chuyển sang thực hiện hàm `from_page!` với `page = Wp::Link.new url, ua, html`.
* `from_page! page` # load link từ page (có sẵn hoặc được tạo ra thừ url)

  Đầu tiên là kiểm tra xem page có đúng validate không. Đúng thì thực hiện tiếp việc tìm link bằng hàm `find_by_page_url` khi cố định khóa chính `domain` của link bằng với `page.domain` và `page_url` của link bằng `page.url`. Nếu tìm được thì trả về link vừa tìm thấy. Nếu không thì tiếp tục kiểm tra `URI(page.url)`, được thì sẽ thực hiện hàm `load_or_create_from_page_original_url!` còn không thì thực hiện hàm `create_from_page!`.
* `from_wordpress! url, link_info`

  Tìm link bằng hàm `find_by_url`. Nếu thấy thì trả về link vừa tìm được. Không thì thực hiện tiếp. Gọi ra hoặc tạo mới một domain bằng hàm `call` trong serive `Domain::LoadOrCreate` với các đầu vào là `url` và `link_info["site_name"]`. Sau đó ta tạo 1 hash trên là attrs có các cặp key-value như sau:
   `attrs = {`

     `doamin: domain.id,`

     `page_url: url,`

     `title: Wp::Text.beautiful_text(link_info["title"]),`

     `description: Wp::Text.beautiful_text(link_info["description"]),`

     `image_url: link_info["image_url"]`

  `}`

  Sau đó gọi hàm `create! attrs: attrs`.

* `load_or_create_from_page_original_url! page`

  Gán `uri = URI page.url`. Khi đó ta có các giá trị `uri.scheme`, `uri.host` và `uri.path`. Ta gán tiếp `original_url = "#{uri.scheme}://#{uri.host}#{uri.path}"`. Sau đó ta lại tiếp tục tìm link bằng hàm `find_by_url` với `original_url`. Nếu tìm được và `link.title == Wp::Text.beautiful_text(page.title)` thì ta sẽ thực hiện hàm `write_log_for_url_with_parameter page.url` rồi trả về link vừa tìm được. Nếu ko thì sẽ gán `page = fetch_page original_url, page` và thực hiện tiếp hàm `create_from_page! page`.

* `fetch_page original_url, page`

  Đầu tiên tạo 1 `original_page = Wp::Link.new original_url, page.ua`. Nếu `original_page.title == page.title` thì thực hiện hàm `write_log_for_url_with_parameter page.url` rồi trả về original_page, còn không thì trả về page ban đầu.

* `create_from_page! page`

  Nếu `page.initial_url != page.url` thì tạo 1 `UrlRedirectionCache` mới với `id: page.initial_url, ua: page.ua, target: page.url`. Tiếp đó gọi ra hoặc tạo mới một domain bằng hàm `call` trong serive `Domain::LoadOrCreate` với các đầu vào là `page.url` và `page.site_name`. Nếu `domain.language` là tiếng Nhật thì gán `title = Wp::Text.beautiful_text page.title` và `description = Wp::Text.beautiful_text page.description`. Nếu không thì lấy luôn `title = page.title` và `description = page.description`. Từ đó tạo 1 hash attrs như sau: 
 `attrs = {`

     `doamin: page.domain,`

     `page_url: page.url,`

     `title: title,`

     `description: description,`

     `image_url: page.image_url,`

     `meta_keywords: page.meta_keywords`

  `}`

  Sau đó thực hiện hàm `create! attrs: attrs, page: page`.

* `create! attrs: {}, page: nil`

  Đầu thêm 1 key vào hash attrs: `attrs[:bridge_id] = Bridge.generate_id`. Với hàm `generate_id` trong model Bridge để tạo ra 1 id theo định dạng sẵn của Bridge. Sau đó tạo bridge với `id: attrs[:bridge_id], url: attrs[:page_url]` và tạo link theo hash `attrs`. Sau đó chạy hàm `execute_after_create link, page` rồi trả về link vừa tạo ra.

* `execute_after_create link, page`

  Đầu tiên kiểm tra page, nếu `nil` thì gán bằng `Wp::Link.new page_url`. Sau đó gán `link.origin_html = page.try :html`. sau đó chạy các hàm:
  `OfflineContent.load_or_create! link.bridge_id, Settings.devices.iphone, page`

  `Link::KeywordProcessor.new(link).update_keywords!`

  `Link::Storage::OriginHTML.new(link).store`

   để tạo dữ liệu đọc offline. 

* `write_log_for_url_with_parameter page_url`

  Hàm tạo log cho url.

### * Trả về kết quả
Sau khi xử lý xong thì service này sẽ trả về kết quả là link đã tìm thấy hoặc link vừa mới được tạo ra.
## 4. Kết luận
Việc sử dụng Service giúp ta tách riêng các xử lý logic phức tạp ra khỏi controller và model. Không chỉ làm model và controller bớt cồng kềnh mà còn giúp ta quản lý tốt các hàm này 1 cách liền mạch và hệ thống. Giúp việc test, debug, và đọc hiểu logic dễ dàng hơn theo từng service mà không chị chồng chéo sang các chức năng khác.

### Tài liệu tham khảo:
* http://kipalog.com/posts/Service-Object-la-gi--Su-dung-no-nhu-the-nao
* http://mrkris.com/2015/02/09/service-objects-in-ruby-and-rails/