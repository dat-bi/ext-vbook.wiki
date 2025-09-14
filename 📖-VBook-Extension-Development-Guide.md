# Hướng dẫn phát triển Extension VBook hoàn chỉnh


## 📚 Table of Contents / Mục lục

- [Overview / Tổng quan](#overview--tổng-quan)
- [Getting Started / Bắt đầu](#getting-started--bắt-đầu)
- [Project Structure / Cấu trúc dự án](#project-structure--cấu-trúc-dự-án)
- [Core Configuration / Cấu hình cốt lõi](#core-configuration--cấu-hình-cốt-lõi)
- [HTTP Requests & Responses](#http-requests--responses)
- [Browser Automation](#browser-automation)
- [HTML Parsing](#html-parsing)
- [Core Scripts / Scripts chính](#core-scripts--scripts-chính)
- [Advanced Features / Tính năng nâng cao](#advanced-features--tính-năng-nâng-cao)
- [Special Cases / Trường hợp đặc biệt](#special-cases--trường-hợp-đặc-biệt)
- [Best Practices / Thực hành tốt nhất](#best-practices--thực-hành-tốt-nhất)
- [Troubleshooting / Xử lý sự cố](#troubleshooting--xử-lý-sự-cố)

## Overview / Tổng quan

VBook Extension là hệ thống plugin JavaScript cho phép tích hợp các nguồn truyện online vào ứng dụng VBook. Hướng dẫn này cung cấp tài liệu đầy đủ để phát triển extension từ cơ bản đến nâng cao.

**Key Features / Tính năng chính:**
- 📖 Support multiple content types: novel, comic, chinese_novel
- 🔍 Advanced search and filtering capabilities  
- 🌐 HTTP client with cookie/session management
- 🤖 Browser automation for SPA websites
- 🔐 Built-in encryption and security features
- 💾 LocalStorage and CacheStorage support
- 🌍 Multi-language and translation support

## Getting Started / Bắt đầu

### Prerequisites / Yêu cầu

- JavaScript knowledge
- Understanding of HTML/CSS selectors
- Basic HTTP/AJAX concepts
- VBook app installed for testing

### Quick Start / Bắt đầu nhanh

1. **Create Extension Folder / Tạo thư mục extension**
   ```
   mkdir my-extension
   cd my-extension
   ```

2. **Create Basic Structure / Tạo cấu trúc cơ bản**
   ```
   touch plugin.json
   touch icon.png  
   mkdir src
   touch src/detail.js src/toc.js src/chap.js
   ```

3. **Configure plugin.json / Cấu hình plugin.json**
   ```json
   {
     "metadata": {
       "name": "My Extension",
       "author": "Your Name", 
       "version": 1,
       "source": "https://example.com",
       "regexp": "example\\.com",
       "description": "Extension description",
       "type": "novel"
     },
     "script": {
       "detail": "detail.js",
       "toc": "toc.js", 
       "chap": "chap.js"
     }
   }
   ```

## Project Structure / Cấu trúc dự án

```
extension-name/                              // Thư mục gốc của extension
├── plugin.json          # Metadata và cấu hình (bắt buộc) - Chứa thông tin cấu hình extension
├── icon.png             # Icon 64x64px (bắt buộc) - Biểu tượng hiển thị trong ứng dụng
├── src/                 # Thư mục chứa tất cả script - Các file JavaScript chính
│   ├── config.js       # File cấu hình BASE_URL (khuyên dùng) - Quản lý URL cơ sở
│   ├── home.js         # Script trang chủ (tùy chọn) - Lấy danh sách truyện trang chủ
│   ├── genre.js        # Script danh mục thể loại (tùy chọn) - Xử lý danh mục thể loại
│   ├── search.js       # Script tìm kiếm (tùy chọn) - Tìm kiếm truyện theo từ khóa
│   ├── detail.js       # Script chi tiết truyện (bắt buộc) - Lấy thông tin chi tiết truyện
│   ├── page.js         # Script phân trang mục lục (tùy chọn) - Xử lý phân trang danh sách chương
│   ├── toc.js          # Script mục lục (bắt buộc) - Lấy danh sách các chương
│   ├── chap.js         # Script nội dung chương (bắt buộc) - Lấy nội dung chương
│   ├── gen.js          # Script tổng quát cho home/genre - Xử lý phân loại truyện
│   ├── comment.js      # Script bình luận (tùy chọn) - Lấy bình luận của truyện
│   ├── review.js       # Script đánh giá (tùy chọn) - Lấy đánh giá của truyện
│   ├── similar.js      # Script truyện tương tự (tùy chọn) - Lấy truyện tương tự
│   ├── base64.js       # Thư viện mã hóa Base64 (tùy chọn) - Hỗ trợ mã hóa/giải mã Base64
│   ├── crypto.js       # Thư viện mã hóa AES/CryptoJS (tùy chọn) - Hỗ trợ mã hóa AES
│   └── lzstring.js     # Thư viện nén LZ String (tùy chọn) - Hỗ trợ nén/giải nén dữ liệu
└── README.md           # Tài liệu hướng dẫn - Thông tin sử dụng extension
```

## Core Configuration / Cấu hình cốt lõi

### Plugin.json Structure / Cấu trúc Plugin.json

#### Novel Extension / Extension đọc truyện
```json
{
  "metadata": {                              // Thông tin metadata bắt buộc
    "name": "Tên Extension",                 // Tên hiển thị của extension
    "author": "Tên tác giả",                 // Tên tác giả phát triển
    "version": 1,                            // Số phiên bản (số nguyên)
    "source": "https://website.com",         // URL trang web nguồn
    "regexp": "website\\.com/truyen/\\d+",   // Regex khớp URL truyện
    "description": "Mô tả extension",        // Mô tả ngắn gọn
    "locale": "vi_VN",                      // Ngôn ngữ: vi_VN, zh_CN, en_US, ja_JP
    "language": "javascript",               // Ngôn ngữ script (luôn là javascript)
    "type": "novel",                        // Loại nội dung: novel, comic, chinese_novel
    "tag": "nsfw"                          // Tag đặc biệt: nsfw cho nội dung 18+
  },
  "script": {                               // Danh sách các script
    "home": "home.js",                     // Script trang chủ (tùy chọn)
    "genre": "genre.js",                   // Script thể loại (tùy chọn) 
    "detail": "detail.js",                 // Script chi tiết truyện (bắt buộc)
    "search": "search.js",                 // Script tìm kiếm (tùy chọn)
    "page": "page.js",                     // Script phân trang mục lục (tùy chọn)
    "toc": "toc.js",                       // Script mục lục (bắt buộc)
    "chap": "chap.js"                      // Script nội dung chương (bắt buộc)
  },
  "config": {                               // Cấu hình nâng cao (tùy chọn)
    "thread_num": 1,                        // Số luồng xử lý đồng thời
    "delay": 3000                           // Độ trễ giữa các request (ms)
  }
}
```

#### Translation Extension / Extension dịch thuật
```json
{
  "metadata": {                              // Metadata cho extension dịch thuật
    "name": "Google Translate",              // Tên dịch vụ
    "author": "vBook",                       // Tác giả
    "version": 1,                            // Phiên bản
    "source": "https://translate.google.com", // Dịch vụ dịch thuật
    "description": "Dịch truyện bằng Google Translate", // Mô tả
    "type": "translate"                     // Loại: translate
  },
  "script": {                               // Script dịch thuật
    "translate": "translate.js"             // File xử lý dịch thuật
  }
}
```

#### TTS Extension / Extension Text-to-Speech
```json
{
  "metadata": {                              // Metadata cho Text-to-Speech
    "name": "Google TTS",                   // Tên dịch vụ TTS 
    "author": "vBook",                       // Tác giả
    "version": 1,                            // Phiên bản
    "source": "https://www.google.com",      // Nguồn dịch vụ
    "description": "Nghe truyện bằng Google TTS", // Mô tả chức năng
    "type": "tts"                           // Loại: tts (Text-to-Speech)
  },
  "script": {                               // Script TTS
    "tts": "tts.js"                         // File xử lý TTS
  }
}
```

## HTTP Requests & Responses

### Basic HTTP Operations / Thao tác HTTP cơ bản

```javascript
// GET request đơn giản
let response = fetch(url);                    // Gửi GET request tới URL - Phương thức GET cơ bản

// POST request với headers và body
let response = fetch(url, {                   // Gửi POST request với cấu hình - Phương thức POST có tham số
    method: "POST",                          // Phương thức HTTP - Chỉ định phương thức là POST
    headers: {                               // Các header cần thiết - Thông tin đầu request
        "Content-Type": "application/json",   // Loại nội dung - Định dạng dữ liệu JSON
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36", // User agent - Mô phỏng trình duyệt
        "Referer": "https://website.com",     // Trang giới thiệu - Trang web gửi request
        "X-Requested-With": "XMLHttpRequest"   // Header AJAX - Đánh dấu là AJAX request
    },
    body: JSON.stringify({                   // Dữ liệu gửi đi - Chuyển object thành JSON string
        "keyword": key,                     // Từ khóa tìm kiếm - Biến chứa từ khóa
        "page": page                        // Số trang - Biến chứa số trang hiện tại
    })
});

// Form data POST
let response = fetch(url, {                   // Gửi form data - Phương thức POST cho form
    method: "POST",                          // Phương thức POST - Chỉ định là POST request
    headers: {                               // Header cho form - Đầu request cho form data
        "Content-Type": "application/x-www-form-urlencoded" // Định dạng form encoded
    },
    body: "username=user&password=pass&token=abc123" // Dữ liệu form encoded - Dữ liệu đã mã hóa
});
```

### Response Handling / Xử lý Response

```javascript
let status = response.status;           // Mã trạng thái HTTP (200, 404, 500...) - Kết quả xử lý request
let isSuccess = response.ok;            // true nếu status 200-299 - Kiểm tra thành công
let headers = response.headers;         // Các response headers - Thông tin đầu response

// Lấy cookie từ response (quan trọng cho login)
let setCookie = response.headers["set-cookie"];      // Cookie server đặt - Cookie mới từ server
let cookie = response.request.headers.cookie;        // Cookie đã gửi - Cookie hiện tại của client

// Parse response theo định dạng
let doc = response.html();              // Chuyển thành Document HTML - Tạo DOM object
let doc = response.html("utf-8");       // Với charset cụ thể - Chỉ định bộ ký tự
let doc = response.html("gbk");         // Cho trang tiếng Trung - Bộ ký tự tiếng Trung
let text = response.text();             // Lấy plain text - Văn bản thầy
let text = response.text("utf-8");      // Với charset - Chỉ định bộ ký tự cụ thể
let json = response.json();             // Parse thành JSON object - Chuyển JSON thành object

// Kiểm tra response hợp lệ
if (!response.ok) {
    return Response.error("HTTP Error: " + response.status); // Trả lỗi nếu có lỗi - Xử lý khi request thất bại
}
```

### Alternative HTTP Client / HTTP Client thay thế

```javascript
var request = Http.get(url);            // Tạo GET request - Khởi tạo GET request
var request = Http.post(url);           // Tạo POST request - Khởi tạo POST request

request.headers({                       // Thêm headers - Cấu hình header cho request
    "Content-Type": "application/json",  // Loại nội dung - Định dạng dữ liệu
    "Cookie": "session=abc123;token=xyz"  // Cookie xác thực - Thông tin đăng nhập
});

request.params({                        // Form data cho POST - Dữ liệu form
    "search": keyword,                  // Từ khóa tìm kiếm - Biến chứa từ khóa
    "type": "novel"                     // Loại truyện - Phân loại nội dung
});

request.body("raw string data");        // Dữ liệu thô (raw) - Dữ liệu chuỗi thần

// Execute requests - Thực hiện request
let doc = request.html();               // Thực hiện và parse HTML - Gửi request và lấy HTML
let text = request.string();            // Thực hiện và lấy string - Gửi request và lấy text
let code = request.code();              // Mã trạng thái HTTP - Lấy response code
```

## Browser Automation

### Basic Browser Operations / Thao tác Browser cơ bản

```javascript
var browser = Engine.newBrowser();      // Khởi tạo browser - Tạo trình duyệt ảo

// Thiết lập User Agent
browser.setUserAgent(UserAgent.android()); // Đặt User Agent Android - Mô phỏng điện thoại Android
browser.setUserAgent("Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"); // User Agent tùy chỉnh - Mô phỏng trình duyệt cụ thể

// Mở trang web với timeout
let doc = browser.launch(url, 10000);   // 10 giây timeout - Mở trang và chờ load trong 10s

// Execute JavaScript trên trang
browser.callJs("window.scrollTo(0, document.body.scrollHeight)", 2000); // Scroll xuống cuối trang - Kích hoạt lazy loading
browser.callJs("document.querySelector('#load-more').click()", 1000); // Click nút load thêm - Tải thêm nội dung

// Chờ URL cụ thể load (cho AJAX)
browser.waitUrl(["api.website.com/data"], 5000); // Chờ API response trong 5s - Đợi AJAX request hoàn thành
let urls = browser.urls();              // Lấy tất cả URLs đã request - Danh sách các URL đã gửi

// Lấy HTML và đóng browser
let doc = browser.html();               // Lấy HTML sau khi load - Nội dung trang web
browser.close();                        // QUAN TRỌNG: luôn close browser! - Giải phóng bộ nhớ
```

### Advanced Browser Patterns / Pattern Browser nâng cao

```javascript
// Browser bất đồng bộ
var browser = Engine.newBrowser();
browser.launchAsync(url);               // Launch không đồng bộ
sleep(5000);                           // Chờ JavaScript load
let doc = browser.html();              // Lấy HTML sau khi load
browser.close();

// Xử lý trang phức tạp
var browser = Engine.newBrowser();
browser.setUserAgent(UserAgent.android());
browser.launch(url, 15000);

// Scroll để trigger lazy loading
browser.callJs(`
    window.scrollTo(0, document.body.scrollHeight);
    setTimeout(() => {
        document.querySelector('#load-more')?.click();
    }, 1000);
`, 3000);

// Chờ content load xong
sleep(2000);
let doc = browser.html();
browser.close();
```

## HTML Parsing

### JSoup Selectors / Bộ chọn JSoup

```javascript
// Basic selectors - Bộ chọn cơ bản
doc.select("div");                      // Tất cả thẻ div - Lấy tất cả div elements
doc.select(".classname");               // Theo class - Elements có class cụ thể
doc.select("#id");                      // Theo ID - Element có ID cụ thể
doc.select("tag.class");                // Kết hợp tag và class - Thẻ có class
doc.select("tag#id");                   // Kết hợp tag và ID - Thẻ có ID

// Attribute selectors - Bộ chọn thuộc tính
doc.select("[attr]");                   // Có thuộc tính - Elements có attribute
doc.select("[attr=value]");             // Thuộc tính = giá trị - Exact attribute value
doc.select("[attr*=value]");            // Thuộc tính chứa - Contains attribute value
doc.select("[attr^=value]");            // Thuộc tính bắt đầu - Starts with value
doc.select("[attr$=value]");            // Thuộc tính kết thúc - Ends with value

// Pseudo selectors - Bộ chọn giả
doc.select("li:first-child");           // Con đầu tiên - First child element
doc.select("li:last-child");            // Con cuối cùng - Last child element
doc.select("li:nth-child(2)");          // Con thứ n - Nth child element
doc.select("p:contains(text)");         // Chứa text - Contains specific text

// Hierarchy selectors - Bộ chọn phân cấp
doc.select("parent > child");           // Con trực tiếp - Direct child
doc.select("ancestor descendant");      // Hậu duệ - Any descendant
doc.select("prev + next");              // Anh em tiếp theo - Next sibling
doc.select("prev ~ sibling");           // Anh em sau - Following siblings
```

### Element Operations / Thao tác Element

```javascript
// Text và nội dung
element.text();                         // Lấy text thuần - Plain text content
element.html();                         // Lấy HTML - HTML content including tags
element.attr("attribute");              // Lấy giá trị thuộc tính - Get attribute value

// Navigation / Điều hướng
element.parent();                       // Element cha - Parent element
element.children();                     // Các con - Child elements
element.siblings();                     // Anh em - Sibling elements
element.next();                         // Anh em tiếp theo - Next sibling
element.prev();                         // Anh em trước - Previous sibling

// Modification / Chỉnh sửa
element.remove();                       // Xóa element - Remove from DOM
element.addClass("class");              // Thêm class - Add CSS class
element.removeClass("class");           // Xóa class - Remove CSS class

// Collections / Bộ sưu tập
elements.first();                       // Element đầu tiên - First element
elements.last();                        // Element cuối - Last element
elements.get(index);                    // Element theo index - Element at index
elements.size();                        // Số lượng - Number of elements
```

## Core Scripts / Scripts chính

### HOME.JS - Homepage Script

```javascript
function execute() {
    // Trả về danh sách các tab cho trang khám phá - Tạo danh sách các mục cho trang chủ
    return Response.success([
        {
            title: "Truyện mới",              // Tên hiển thị trên tab - Tên mục hiển thị
            input: "https://website.com/new", // URL đầu vào cho script - Đường dẫn xử lý
            script: "gen.js"                  // Script xử lý danh sách - File JavaScript xử lý
        },
        {
            title: "Truyện hot",               // Tab truyện nổi tiếng - Mục truyện nổi bật
            input: "https://website.com/hot", // URL cho truyện hot - Đường dẫn truyện hot
            script: "gen.js"                  // Script xử lý tương tự - Cùng file xử lý
        },
        {
            title: "Hoàn thành",              // Tab truyện hoàn thành - Mục truyện đã kết thúc
            input: "https://website.com/completed", // URL truyện hoàn thành - Đường dẫn hoàn thành
            script: "gen.js"                  // Script xử lý chung - File xử lý chung
        }
    ]);
}
```

### SEARCH.JS - Search Script

```javascript
function execute(key, page) {
    // NOTE: page phải là string, không phải number - Tham số page luôn là chuỗi
    if (!page) page = "1";                              // Thiết lập trang mặc định - Nếu không có trang thì dùng trang 1
    
    // Encode search key - Mã hóa từ khóa tìm kiếm
    let encodedKey = encodeURIComponent(key);           // Mã hóa từ khóa cho URL - Xử lý ký tự đặc biệt
    
    let url = `https://website.com/search?q=${encodedKey}&page=${page}`; // Tạo URL tìm kiếm - Đường dẫn hoàn chỉnh
    let response = fetch(url);                          // Gửi request tìm kiếm - Thực hiện tìm kiếm
    
    if (!response.ok) return Response.error("Tìm kiếm thất bại"); // Xử lý lỗi request - Kiểm tra lỗi
    
    let doc = response.html();                          // Parse HTML response - Chuyển thành DOM
    const data = [];                                    // Mảng chứa kết quả - Khởi tạo kết quả
    
    doc.select(".search-result .item").forEach(element => { // Lặp qua từng kết quả - Duyệt các item
        let name = element.select(".title").text();      // Tên truyện - Lấy tiêu đề
        let link = element.select("a").attr("href");     // Liên kết - Đường dẫn truyện
        let cover = element.select("img").attr("src");   // Ảnh bìa - Đường dẫn ảnh
        
        // Xử lý URL - chuẩn hóa đường dẫn - Đảm bảo URL chính xác
        if (cover && cover.startsWith("//")) cover = "https:" + cover; // Thêm https cho protocol-relative URL
        if (link && !link.startsWith("http")) link = "https://website.com" + link; // Thêm domain cho relative URL
        
        data.push({                                     // Thêm vào danh sách kết quả - Tạo object truyện
            name: name,                           // Tên truyện (bắt buộc) - Tiêu đề hiển thị
            link: link,                           // URL truyện (bắt buộc) - Đường dẫn chi tiết
            cover: cover,                         // URL ảnh bìa - Ảnh thu nhỏ
            description: element.select(".description").text(), // Mô tả - Nội dung tóm tắt
            host: "https://website.com"           // Domain gốc - Website chính
        });
    });
    
    // Tìm trang tiếp theo - Kiểm tra có trang sau không
    let nextPage = null;                                // Biến chứa trang tiếp theo
    let nextLink = doc.select("a.next").attr("href");   // Tìm liên kết trang sau - Selector cho nút Next
    if (nextLink || data.length > 0) {                  // Nếu có link hoặc có dữ liệu
        nextPage = (parseInt(page) + 1).toString();  // NOTE: next phải là string - Tăng số trang và chuyển thành chuỗi
    }
    
    return Response.success(data, nextPage);            // Trả về kết quả và trang tiếp theo - Response cuối cùng
}
```

### DETAIL.JS - Detail Script

```javascript
function execute(url) {
    // NOTE: App tự động bỏ / cuối URL
    url = url.replace("m.website.com", "www.website.com");
    
    let response = fetch(url);
    if (!response.ok) return Response.error("Không thể tải trang chi tiết");
    
    let doc = response.html();
    
    // Lấy thông tin cơ bản
    let name = doc.select("h1.title, .book-title").text();
    let cover = doc.select(".cover img, .book-cover img").attr("src");
    let author = doc.select(".author, .book-author").text()
                    .replace(/Tác giả:\s*/g, "")
                    .replace(/作者:\s*/g, "");
    let description = doc.select(".description, .book-desc").html();
    let status = doc.select(".status, .book-status").text();
    
    // Xử lý cover URL
    if (cover) {
        if (cover.startsWith("//")) {
            cover = "https:" + cover;
        } else if (cover.startsWith("/")) {
            cover = "https://website.com" + cover;
        } else if (!cover.startsWith("http")) {
            cover = "https://website.com/" + cover;
        }
    }
    
    // Xử lý trạng thái ongoing
    let ongoing = true;
    if (status.includes("Hoàn thành") || status.includes("Completed") || 
        status.includes("完结") || status.includes("End")) {
        ongoing = false;
    }
    
    return Response.success({
        name: name,                           // Tên truyện (bắt buộc)
        cover: cover,                         // URL ảnh bìa
        host: "https://website.com",          // Domain
        author: author,                       // Tác giả
        description: description,             // Mô tả HTML
        ongoing: ongoing,                     // true = đang ra, false = hoàn thành
        
        // Các phần tùy chọn
        genres: [{                           // Thể loại liên quan
            title: "Cùng thể loại",
            input: "https://website.com/genre/action",
            script: "gen.js"
        }],
        suggests: [{                         // Truyện đề xuất
            title: "Truyện liên quan",
            input: `https://website.com/related/${bookId}`,
            script: "gen.js"  
        }],
        comments: [{                         // Comments
            title: "Bình luận",
            input: url,
            script: "comment.js"
        }]
    });
}
```

### TOC.JS - Table of Contents Script

```javascript
function execute(url) {
    // url: từ page.js hoặc giống detail.js nếu không có page.js - Input có thể từ nhiều nguồn
    url = url.replace("m.website.com", "www.website.com"); // Chuyển sang desktop - Đảm bảo URL desktop
    
    if (!response.ok) return Response.error("Không thể tải mục lục"); // Xử lý lỗi - Kiểm tra thất bại
    
    let doc = response.html();                          // Parse HTML response - Tạo DOM object
    const chapters = [];                                // Mảng chứa các chương - Danh sách chương
    
    // Lấy danh sách chương - thử các selector khác nhau - Thử nhiều selector
    let chapterElements = doc.select(".chapter-list a"); // Thử selector đầu tiên - Selector chính
    if (chapterElements.size() === 0) {                 // Nếu không tìm thấy - Fallback selectors
        chapterElements = doc.select("#list a, .volume-chapters a, .chapter-item a"); // Thử các selector khác - Selector dự phòng
    }
    
    chapterElements.forEach(element => {                // Lặp qua từng chương - Duyệt các element
        let name = element.text().trim();               // Tên chương - Loại bỏ khoảng trắng
        let chapterUrl = element.attr("href");           // URL chương - Đường dẫn chương
        
        if (!name || !chapterUrl) return;               // Kiểm tra dữ liệu bắt buộc - Validation
        
        // Xử lý URL - Chuẩn hóa đường dẫn
        if (!chapterUrl.startsWith("http")) {           // URL tương đối - Cần thêm domain
            if (chapterUrl.startsWith("/")) {            // URL bắt đầu bằng / - Root relative
                chapterUrl = "https://website.com" + chapterUrl; // Thêm domain - Tạo absolute URL
            } else {                                    // URL không bắt đầu bằng / - Relative
                chapterUrl = "https://website.com/" + chapterUrl; // Thêm domain và slash - Hoàn thiện URL
            }
        }
        
        chapters.push({                                 // Thêm chương vào danh sách - Tạo object chương
            name: name,                       // Tên chương (bắt buộc) - Tiêu đề chương
            url: chapterUrl,                  // URL chương (bắt buộc) - Đường dẫn đọc
            host: "https://website.com"       // Domain (tùy chọn nếu url đã có domain) - Website gốc
        });
    });
    
    if (chapters.length === 0) {                       // Nếu không có chương nào - Trường hợp lỗi
        return Response.error("Không tìm thấy chương nào"); // Trả lỗi - Thông báo lỗi
    }
    
    return Response.success(chapters);                  // Trả về danh sách chương - Kết quả cuối
}
```

### CHAP.JS - Chapter Content Script

```javascript
function execute(url) {
    url = url.replace("m.website.com", "www.website.com");
    
    let response = fetch(url);
    if (!response.ok) return Response.error("Không thể tải nội dung chương");
    
    let doc = response.html();
    
    // Xóa các phần không cần thiết
    doc.select(".ads, .advertisement, .banner, script, style, .comment").remove();
    doc.select("#ads, #advertisement, .google-ads").remove();
    
    // Lấy nội dung chương - thử các selector khác nhau
    let content = doc.select("#content").html();
    if (!content) content = doc.select(".chapter-content").html();
    if (!content) content = doc.select(".chapter-body").html();
    if (!content) content = doc.select(".content").html();
    if (!content) content = doc.select(".text").html();
    if (!content) content = doc.select(".chapter").html();
    
    if (!content) {
        return Response.error("Không tìm thấy nội dung chương");
    }
    
    // Clean nội dung
    content = content.replace(/&nbsp;/g, " ");
    content = content.replace(/\s+/g, " ");
    content = content.replace(/<script[\s\S]*?<\/script>/gi, "");
    content = content.trim();
    
    return Response.success(content);
}
```

## Advanced Features / Tính năng nâng cao

### User Agent Management

```javascript
// UserAgent cơ bản - Các user agent được định sẵn
browser.setUserAgent(UserAgent.android());     // Android user agent - Mô phỏng điện thoại Android
browser.setUserAgent(UserAgent.system());      // System user agent - Sử dụng user agent hệ thống
browser.setUserAgent(UserAgent.chrome());      // Chrome user agent - Mô phỏng trình duyệt Chrome
browser.setUserAgent(UserAgent.firefox());     // Firefox user agent - Mô phỏng trình duyệt Firefox
browser.setUserAgent(UserAgent.safari());      // Safari user agent - Mô phỏng trình duyệt Safari

// Custom user agent - Tùy chỉnh user agent riêng
browser.setUserAgent("Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"); // User agent tùy chỉnh - Chuỗi được định nghĩa thủ công
```

### LocalStorage & CacheStorage

```javascript
// LocalStorage - Lưu trữ cục bộ
localStorage.setItem("key", "value");           // Lưu dữ liệu - Ghi dữ liệu vào storage
let value = localStorage.getItem("key");        // Lấy dữ liệu - Đọc dữ liệu từ storage

// CacheStorage - Cache nâng cao
cacheStorage.setItem("cache_key", "cached_data"); // Lưu cache - Ghi dữ liệu vào cache
let cachedData = cacheStorage.getItem("cache_key"); // Lấy cache - Đọc dữ liệu từ cache

// Lưu object/array (phải stringify) - Lưu dữ liệu phức tạp
let dataObj = {name: "test", value: 123};        // Tạo object - Dữ liệu cần lưu
localStorage.setItem("data", JSON.stringify(dataObj)); // Chuyển object thành string - Serialize object
let getData = JSON.parse(localStorage.getItem("data") || "{}"); // Lấy và parse lại - Deserialize với fallback
```

### Cookie Handling

```javascript
// Lấy cookie từ response
let response = fetch(url);
let setCookie = response.headers["set-cookie"];        // Cookie server đặt - Cookie mới từ server
let requestCookie = response.request.headers.cookie;   // Cookie đã gửi - Cookie hiện tại của client

// Parse cookie cụ thể
let csrfToken = cookie.match(/_csrfToken(.*?)\;/g)[0].replace("\;", "");
let sessionId = cookie.match(/session_id=([^;]+)/)[1];

// Sử dụng cookie trong request tiếp theo
let response2 = fetch(nextUrl, {
    headers: {
        "Cookie": setCookie
    }
});
```

## Special Cases / Trường hợp đặc biệt

### Authentication & Login

```javascript
function execute(url) {
    // Lấy cookie từ response trước - Thực hiện đăng nhập trước
    let loginResponse = fetch("https://website.com/login", { // Gửi request đăng nhập - Post đến login endpoint
        method: "POST",                          // Phương thức POST - Sử dụng POST cho login
        headers: {                               // Header cho form login - Đầu request
            "Content-Type": "application/x-www-form-urlencoded" // Định dạng form data
        },
        body: "username=user&password=pass"       // Dữ liệu đăng nhập - Thông tin xác thực
    });
    
    let cookie = loginResponse.headers["set-cookie"]; // Lấy cookie từ response - Cookie xác thực
    
    // Sử dụng cookie cho request tiếp theo - Áp dụng cookie vào request chính
    let response = fetch(url, {                  // Request chính với cookie - Sử dụng cookie đã lấy
        headers: {
            "Cookie": cookie                     // Thêm cookie vào header - Xác thực request
        }
    });
    
    // Process response... - Xử lý response như bình thường
}
```

### CSRF Token Handling

```javascript
function execute(url) {
    // Lấy token từ trang chính - Thực hiện pre-request lấy token
    let mainPage = fetch("https://website.com");        // Gửi request lấy trang chính - Request đầu tiên
    let doc = mainPage.html();                          // Parse HTML response - Tạo DOM
    let token = doc.select("input[name='_token']").attr("value"); // Lấy CSRF token - Trích xuất token từ form
    
    // Sử dụng token trong request - Áp dụng token vào API call
    let response = fetch("https://website.com/api", {   // Gửi API request với token - Request chính có token
        method: "POST",                              // Phương thức POST - API endpoint
        headers: {                                   // Header chứa token - Đầu request
            "X-CSRF-TOKEN": token,                   // CSRF token trong header - Bảo mật CSRF
            "Content-Type": "application/json"       // Định dạng JSON - Loại dữ liệu
        },
        body: JSON.stringify({                       // Dữ liệu JSON - Body request
            "action": "search",                      // Hành động - Action type
            "keyword": key                          // Từ khóa tìm kiếm - Search keyword
        })
    });
}
```

### Multi-part Content Loading

```javascript
// CHAP.JS cho trang chia chương lớn thành chương nhỏ:
function execute(url) {
    url = url.replace("m.website.com", "www.website.com");
    
    let fullContent = "";
    let basePart = url.replace("https://website.com", "").replace(".html", "");
    let currentPart = basePart;
    let maxParts = 50; // Giới hạn để tránh vòng lặp vô tận
    let partCount = 0;
    
    while (currentPart && currentPart.includes(basePart.split("/")[1]) && partCount < maxParts) {
        let currentUrl = "https://website.com" + currentPart + ".html";
        let response = fetch(currentUrl);
        
        if (!response.ok) break;
        
        let doc = response.html();
        
        // Lấy nội dung part hiện tại
        let partContent = doc.select("#content, .chapter-content").html();
        if (partContent) {
            fullContent += partContent;
        } else {
            break;
        }
        
        // Tìm link trang tiếp theo
        let nextLink = doc.select("a:contains(下一页), a:contains(Next), a.next").attr("href");
        if (nextLink && !nextLink.includes("#") && nextLink !== currentPart + ".html") {
            currentPart = nextLink.replace(".html", "");
        } else {
            break;
        }
        
        partCount++;
    }
    
    if (fullContent) {
        fullContent = fullContent.replace(/&nbsp;/g, "");
        fullContent = fullContent.replace(/\s+/g, " ");
        return Response.success(fullContent);
    }
    
    return Response.error("Không thể tải nội dung");
}
```

### Complex Script Execution (Wikidich Pattern)

```javascript
function loadChapterPart(html, id, type, pn) {
    let signKey = html.match(/signKey\s*=\s*"(.*?)";/);
    if (signKey) signKey = signKey[1];

    let fuzzySign = html.match(/function fuzzySign[\s\S]*?}/);
    if (fuzzySign) fuzzySign = fuzzySign[0];

    let result = Script.execute(fuzzySign, "fuzzySign", signKey + type + pn + false);
    let signFunc = "function signFunc(r){function o(r,o){return r>>>o|r<<32-o}for(var f,n,t=Math.pow,c=t(2,32),i=\"length\",a=\"\",e=[],u=8*r[i],v=[],g=[],h=g[i],l={},s=2;64>h;s++)if(!l[s]){for(f=0;313>f;f+=s)l[f]=s;v[h]=t(s,.5)*c|0,g[h++]=t(s,1/3)*c|0}for(r+=\"\";r[i]%64-56;)r+=\"\\0\";for(f=0;f<r[i];f++){if((n=r.charCodeAt(f))>>8)return;e[f>>2]|=n<<(3-f)%4*8}for(e[e[i]]=u/c|0,e[e[i]]=u,n=0;n<e[i];){var d=e.slice(n,n+=16),p=v;for(v=v.slice(0,8),f=0;64>f;f++){var w=d[f-15],A=d[f-2],C=v[0],F=v[4],M=v[7]+(o(F,6)^o(F,11)^o(F,25))+(F&v[5]^~F&v[6])+g[f]+(d[f]=16>f?d[f]:d[f-16]+(o(w,7)^o(w,18)^w>>>3)+d[f-7]+(o(A,17)^o(A,19)^A>>>10)|0);(v=[M+((o(C,2)^o(C,13)^o(C,22))+(C&v[1]^C&v[2]^v[1]&v[2]))|0].concat(v))[4]=v[4]+M|0}for(f=0;8>f;f++)v[f]=v[f]+p[f]|0}for(f=0;8>f;f++)for(n=3;n+1;n--){var S=v[f]>>8*n&255;a+=(16>S?0:\"\")+S.toString(16)}return a}";
    let sign = Script.execute(signFunc, "signFunc", result);
    let response = fetch(BASE_URL +"/chapters/part", {
        method: "POST",
        body: {
            id: id,
            type: type,
            pn: pn,
            en: false,
            signKey: signKey,
            sign: sign
        }
    });

    if (response.ok) {
        return response.json().data.content;
    }
    return null;
}
```

## Translation Extensions / Extension dịch thuật

```javascript
// translate.js
function execute(text, fromLang, toLang) {
    if (!text || text.trim() === "") {
        return Response.error("Không có văn bản để dịch");
    }
    
    // Google Translate API
    let url = `https://translate.googleapis.com/translate_a/single?client=gtx&sl=${fromLang}&tl=${toLang}&dt=t&q=${encodeURIComponent(text)}`;
    
    let response = fetch(url);
    if (!response.ok) {
        return Response.error("Lỗi dịch thuật");
    }
    
    let result = response.json();
    let translatedText = "";
    
    if (result && result[0]) {
        for (let i = 0; i < result[0].length; i++) {
            if (result[0][i][0]) {
                translatedText += result[0][i][0];
            }
        }
    }
    
    return Response.success(translatedText);
}
```

## TTS Extensions / Extension Text-to-Speech

```javascript
// tts.js
function execute(text, lang, voice) {
    if (!text || text.trim() === "") {
        return Response.error("Không có văn bản để đọc");
    }
    
    // Google TTS API
    let url = `https://translate.google.com/translate_tts?ie=UTF-8&q=${encodeURIComponent(text)}&tl=${lang}&client=tw-ob`;
    
    return Response.success({
        url: url,
        headers: {
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
        }
    });
}
```

## Best Practices / Thực hành tốt nhất

### 🔒 Security Guidelines
- Always validate input parameters
- Use HTTPS whenever possible
- Handle authentication tokens securely
- Implement proper error handling
- Never expose sensitive data in logs

### ⚡ Performance Optimization
- Cache frequently used data
- Minimize HTTP requests
- Use browser automation only when necessary
- Implement request delays to avoid rate limiting
- Clean up browser instances properly

### 🛠️ Development Tips
- Test extensions in both browser and app
- Use meaningful error messages
- Implement fallback selectors
- Handle edge cases gracefully
- Document complex logic with comments

### 📱 Mobile Considerations
- Test with mobile user agents
- Handle responsive design changes
- Consider touch interactions
- Optimize for slower connections

## Troubleshooting / Xử lý sự cố

### Common Issues / Vấn đề thường gặp

| Problem | Cause | Solution |
|---------|-------|---------|
| Extension not loading | Invalid plugin.json | Validate JSON syntax |
| Empty search results | Wrong selectors | Update CSS selectors |
| Login required | Missing authentication | Implement cookie handling |
| Content not found | Changed website structure | Update selectors and logic |
| App vs Browser differences | URL handling differences | Add trailing slash to URLs |

### Debug Techniques / Kỹ thuật debug

```javascript
// Logging for debugging
Console.log("Debug info: " + JSON.stringify(data));

// Error handling
try {
    let result = someOperation();
    return Response.success(result);
} catch (error) {
    return Response.error("Operation failed: " + error.message);
}

// Selector testing
let elements = doc.select(".selector");
Console.log("Found elements: " + elements.size());
```

## Contributing / Đóng góp

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/new-extension`
3. **Test thoroughly** on both browser and app
4. **Add Vietnamese comments** to all code sections
5. **Submit pull request** with detailed description

## License / Giấy phép

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support / Hỗ trợ

- 📖 [Official Documentation](https://github.com/vbook-dev/docs)
- 💬 [Community Discord](https://discord.gg/vbook)
- 🐛 [Report Issues](https://github.com/vbook-dev/extensions/issues)
- 📧 [Contact Us](mailto:support@vbook.dev)

---

**Happy Coding! / Chúc bạn code vui vẻ! 🚀**
