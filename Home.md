# HƯỚNG DẪN PHÁT TRIỂN EXTENSION VBOOK HOÀN CHỈNH - PHẦN 1
# VBook Extension Complete Development Guide - Part 1

=====================================
# I. CẤU TRÚC TỔNG QUAN VÀ PLUGIN.JSON
=====================================

## Cấu trúc thư mục chuẩn:
```
extension-name/
├── plugin.json          # Metadata và cấu hình (bắt buộc)
├── icon.png             # Icon 64x64px (bắt buộc)
├── src/                 # Thư mục chứa script
│   ├── home.js         # Trang chủ (tùy chọn)
│   ├── genre.js        # Danh mục thể loại (tùy chọn)
│   ├── search.js       # Tìm kiếm (tùy chọn)
│   ├── detail.js       # Chi tiết truyện (bắt buộc)
│   ├── page.js         # Phân trang mục lục (tùy chọn)
│   ├── toc.js          # Mục lục (bắt buộc)
│   ├── chap.js         # Nội dung chương (bắt buộc)
│   └── gen.js          # Script tổng quát cho home/genre
└── README.md           # Tài liệu
```

## Plugin.json cho extension đọc truyện:
```json
{
  "metadata": {
    "name": "Tên Extension",
    "author": "Tên tác giả", 
    "version": 1,
    "source": "https://website.com",
    "regexp": "website\\.com/truyen/\\d+",
    "description": "Mô tả extension",
    "locale": "vi_VN",          // vi_VN, zh_CN, en_US, ja_JP
    "language": "javascript",
    "type": "novel",            // novel, comic, chinese_novel
    "tag": "nsfw"              // Chỉ thêm nếu có nội dung 18+
  },
  "script": {
    "home": "home.js",         // Trang chủ (tùy chọn)
    "genre": "genre.js",       // Thể loại (tùy chọn)
    "detail": "detail.js",     // Chi tiết truyện (bắt buộc)
    "search": "search.js",     // Tìm kiếm (tùy chọn)
    "page": "page.js",         // Phân trang mục lục (tùy chọn)
    "toc": "toc.js",           // Mục lục (bắt buộc)
    "chap": "chap.js"          // Nội dung chương (bắt buộc)
  }
}
```

## Plugin.json cho extension dịch thuật:
```json
{
  "metadata": {
    "name": "Google Translate",
    "author": "vBook",
    "version": 1,
    "source": "https://translate.google.com",
    "description": "Dịch truyện bằng Google Translate",
    "type": "translate"
  },
  "script": {
    "translate": "translate.js"
  }
}
```

## Plugin.json cho extension TTS:
```json
{
  "metadata": {
    "name": "Google TTS",
    "author": "vBook", 
    "version": 1,
    "source": "https://www.google.com",
    "description": "Nghe truyện bằng Google TTS",
    "type": "tts"
  },
  "script": {
    "tts": "tts.js"
  }
}
```

=====================================
# II. HTTP REQUEST VÀ RESPONSE
=====================================

## HTTP Request cơ bản:
```javascript
// GET request đơn giản
let response = fetch(url);

// POST request với headers và body
let response = fetch(url, {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
        "Referer": "https://website.com",
        "X-Requested-With": "XMLHttpRequest"
    },
    body: JSON.stringify({
        "keyword": key,
        "page": page
    })
});

// Form data POST
let response = fetch(url, {
    method: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded"
    },
    body: "username=user&password=pass&token=abc123"
});
```

## Xử lý Response:
```javascript
let status = response.status;           // HTTP status code
let isSuccess = response.ok;            // true nếu status 200-299
let headers = response.headers;         // Response headers

// Lấy cookie từ response (quan trọng cho login)
let setCookie = response.headers["set-cookie"];
let cookie = response.request.headers.cookie;

// Parse response theo định dạng
let doc = response.html();              // HTML Document
let doc = response.html("utf-8");       // Với charset cụ thể
let doc = response.html("gbk");         // Cho trang tiếng Trung
let text = response.text();             // Plain text
let text = response.text("utf-8");      // Với charset
let json = response.json();             // JSON object

// Kiểm tra response hợp lệ
if (!response.ok) {
    return Response.error("HTTP Error: " + response.status);
}
```

## HTTP với Http object (cách khác):
```javascript
var request = Http.get(url);            // Tạo GET request
var request = Http.post(url);           // Tạo POST request

request.headers({                       // Thêm headers
    "Content-Type": "application/json",
    "Cookie": "session=abc123;token=xyz"
});

request.params({                        // Form data cho POST
    "search": keyword,
    "type": "novel"
});

request.body("raw string data");        // Raw body data

// Execute requests
let doc = request.html();               // Execute và parse HTML
let text = request.string();            // Execute và lấy string  
let code = request.code();              // HTTP status code
```

=====================================
# III. BROWSER AUTOMATION
=====================================

## Browser cơ bản:
```javascript
var browser = Engine.newBrowser();      // Khởi tạo browser

// Thiết lập User Agent
browser.setUserAgent(UserAgent.android());
browser.setUserAgent("Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36");

// Mở trang web với timeout
let doc = browser.launch(url, 10000);   // 10 giây timeout

// Execute JavaScript trên trang
browser.callJs("window.scrollTo(0, document.body.scrollHeight)", 2000);
browser.callJs("document.querySelector('#load-more').click()", 1000);

// Chờ URL cụ thể load (cho AJAX)
browser.waitUrl(["api.website.com/data"], 5000);
let urls = browser.urls();              // Lấy tất cả URLs đã request

// Lấy HTML và đóng browser
let doc = browser.html();
browser.close();                        // QUAN TRỌNG: luôn close browser!
```

## Browser bất đồng bộ:
```javascript
var browser = Engine.newBrowser();
browser.launchAsync(url);               // Launch không đồng bộ
sleep(5000);                           // Chờ JavaScript load
let doc = browser.html();              // Lấy HTML sau khi load
browser.close();
```

## Xử lý trang phức tạp:
```javascript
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

=====================================
# IV. HTML PARSING VỚI JSOUP
=====================================

## Selectors cơ bản:
```javascript
// Parse HTML string
let doc = Html.parse(htmlString);

// Clean HTML, chỉ giữ lại các thẻ cần thiết
let cleanHtml = Html.clean(htmlString, ["p", "br", "img", "a", "strong", "em"]);

// Selectors cơ bản
doc.select("div");                      // Tất cả thẻ div
doc.select("#content");                 // ID = content
doc.select(".title");                   // Class = title
doc.select("div.item");                 // div với class item
doc.select("a[href]");                  // Link có href
doc.select("img[src*='.jpg']");         // Image có src chứa .jpg
doc.select("meta[property='og:title']"); // Meta tag cụ thể
```

## Selectors nâng cao:
```javascript
// Hierarchy
doc.select(".container > .item");       // Con trực tiếp
doc.select(".list .chapter");           // Con gián tiếp
doc.select("h1 + p");                  // p ngay sau h1
doc.select("h1 ~ p");                  // p sau h1

// Text-based selectors 
doc.select("a:contains(下一页)");        // Link chứa text "下一页"
doc.select("a:contains(Next)");         // Link chứa "Next"
doc.select("div:has(img)");            // div chứa img
doc.select("p:not(.ad)");              // p không có class ad

// Position selectors
doc.select("li:first-child");          // Con đầu tiên
doc.select("li:last-child");           // Con cuối
doc.select("li:eq(0)");                // Phần tử đầu tiên (index 0)
doc.select("li:lt(3)");                // 3 phần tử đầu
doc.select("li:gt(2)");                // Từ phần tử thứ 4

// Regex selectors
doc.select("a[href~=(?i)\\.(jpg|png)]"); // href kết thúc jpg/png
doc.select("div:matches((?i)chapter)"); // text chứa 'chapter'
```

## Lấy dữ liệu từ elements:
```javascript
let elements = doc.select(".chapter-list a");

// Lấy text và attributes
let firstText = elements.first().text();       // Text đầu tiên
let lastText = elements.last().text();         // Text cuối
let specificText = elements.get(0).text();     // Text theo index
let href = elements.first().attr("href");      // Attribute href
let hasTarget = elements.first().hasAttr("target"); // Kiểm tra attribute

// Lấy HTML
let innerHTML = elements.first().html();       // Inner HTML
let outerHTML = elements.first().outerHtml();  // Outer HTML

// Manipulate DOM
elements.remove();                             // Xóa elements
doc.select("#ads, .advertisement").remove();   // Xóa quảng cáo
```

## Loop qua elements:
```javascript
let chapters = doc.select(".chapter-list a");
const data = [];

// forEach loop (khuyên dùng)
chapters.forEach(element => {
    data.push({
        name: element.text(),
        url: element.attr("href")
    });
});

// For loop truyền thống
for (let i = 0; i < chapters.size(); i++) {
    let element = chapters.get(i);
    data.push({
        name: element.text(),
        url: element.attr("href")
    });
}

// Kiểm tra có elements không
if (chapters.size() === 0) {
    return Response.error("Không tìm thấy chương nào");
}
```

=====================================
# V. STRING VÀ REGEX PROCESSING
=====================================

## URL processing:
```javascript
// Xử lý URL chuẩn
if (url.slice(-1) === "/") {
    url = url.slice(0, -1);               // Bỏ / cuối
}
if (url.slice(-1) !== "/") {
    url = url + "/";                      // Thêm / cuối
}

// NOTE QUAN TRỌNG: App tự động bỏ / ở cuối URL đầu vào
// Nếu test trên máy OK nhưng app lỗi, thêm / vào cuối URL

// Replace domain cho mobile
url = url.replace("m.website.com", "www.website.com");
url = url.replace(/^http:/, "https:");    // Force HTTPS
```

## Regex patterns:
```javascript
// Extract data từ HTML/JavaScript
let scriptData = html.match(/<script.*?type="application\/json">(.*?)<\/script>/);
let jsonData = scriptData ? JSON.parse(scriptData[1]) : null;

// Extract IDs từ URL
let bookId = url.match(/(\d+)/)[1];                    // Số đầu tiên
let bookId = url.match(/book\/(\d+)/)[1];              // Số sau 'book/'
let chapterId = url.match(/chapter-(\d+)/)[1];         // Số sau 'chapter-'

// Regex patterns thông dụng
let titlePattern = /<h1[^>]*>(.*?)<\/h1>/;
let linkPattern = /<a[^>]+href="([^"]*)"[^>]*>(.*?)<\/a>/g;
let imgPattern = /<img[^>]+src="([^"]*)"[^>]*>/;

// Extract multiple matches
let matches = [...html.matchAll(linkPattern)];
matches.forEach(match => {
    let [full, href, text] = match;
    // Process href và text
});
```

## String manipulation:
```javascript
// String checks
if (text.includes("Next Page")) { /* có Next Page */ }
if (url.indexOf("chapter") !== -1) { /* URL chứa chapter */ }

// Split và extract
let lastPart = url.split("/").pop();         // Phần cuối sau /
let parts = url.split(/[\/\s]+/);            // Split theo / hoặc space
let filename = url.split("/").pop().split(".")[0]; // Tên file không extension

// String replace
text = text.replace(/\n/g, "<br>");          // Newline to BR
text = text.replace(/&nbsp;/g, " ");         // Non-breaking space
text = text.replace(/\s+/g, " ");            // Multiple spaces to single
text = text.trim();                          // Trim whitespace

// Clean content
content = content.replace(/&lt;/g, "<");     // Decode HTML entities
content = content.replace(/&gt;/g, ">");
content = content.replace(/&amp;/g, "&");
```

## JSON handling:
```javascript
// Safe JSON parsing
function safeJsonParse(str) {
    try {
        return JSON.parse(str);
    } catch (e) {
        Console.log("JSON parse error: " + e);
        return null;
    }
}

// String to JSON
let obj = JSON.parse(jsonString);

// JSON to string  
let jsonString = JSON.stringify(obj);

// Extract JSON from script tag
let scriptContent = doc.select("script:contains(window.__INITIAL_STATE__)").html();
let jsonMatch = scriptContent.match(/window\.__INITIAL_STATE__\s*=\s*({.*?});/);
if (jsonMatch) {
    let data = JSON.parse(jsonMatch[1]);
}
```
