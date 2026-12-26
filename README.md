# GitHub Pages — Ba Viễn Cảnh Của Văn Minh

Bản triển khai dành riêng cho [vuthihongthanh2212-byte/Paper](https://github.com/vuthihongthanh2212-byte/Paper).

## Triển khai
1. Giải nén ZIP, mở thư mục chứa các tệp.
2. Tại kho GitHub, chọn upload files (nếu kho rỗng, bấm liên kết uploading an existing file), tải toàn bộ tệp ở cấp gốc, **không tải cả thư mục chứa chúng**; commit vào nhánh main. Nếu tệp .nojekyll bị ẩn trên macOS, nhấn Command + Shift + dấu chấm để hiển thị hoặc tạo tệp .nojekyll rỗng trực tiếp trên GitHub. Trang HTML cũng chạy với Jekyll mặc định.
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /(root) → Save. Nếu nhánh thực tế có tên khác, chọn tên nhánh thực tế.
4. Đợi deployment thành công tại Actions / Settings → Pages. Mở https://vuthihongthanh2212-byte.github.io/Paper/ và https://vuthihongthanh2212-byte.github.io/Paper/BaVienCanh.pdf trong cửa sổ riêng tư; cả hai phải mở không cần đăng nhập.
5. Mở View Page Source trên trang HTML và kiểm tra citation_title, citation_author, citation_publication_date, citation_pdf_url, citation_doi.
6. Đăng ký URL-prefix trong Google Search Console, xác minh quyền sở hữu theo hướng dẫn, gửi https://vuthihongthanh2212-byte.github.io/Paper/sitemap.xml. Search Console không gửi bài lên Google Scholar.
7. Kiểm tra định kỳ tại Google Scholar với tiêu đề chính xác trong dấu ngoặc kép, DOI và tên tác giả.

## Tệp
- index.html: trang bài báo tĩnh, chứa tóm tắt nguyên văn PDF, thông tin Zenodo, English abstract của tác giả, liên kết PDF và metadata Highwire Press.
- BaVienCanh.pdf: PDF gốc, 114607 bytes, 13 trang, MD5 5b4cbc5e9cf7b75d8df7ca3a731c020a, giấy phép CC BY 4.0, không sửa đổi.
- sitemap.xml: URL trang bài báo.
- robots.txt: tệp tham khảo tại đường dẫn dự án; crawler đọc robots.txt ở gốc hostname (không phải /Paper/robots.txt). Do đó tệp này không thay thế việc kiểm tra robots.txt ở gốc hostname.
- citation.bib: trích dẫn với DOI gốc.
- .nojekyll: phục vụ HTML tĩnh trực tiếp.
- README.md: hướng dẫn.

## Lưu ý
Zenodo khai báo resource type Lesson, tác giả Mai The, Duy, DOI 10.5281/zenodo.24718731, ngày 2026-12-01. PDF mang bút danh S.S. DUYMT, có trang bìa và mục Tài liệu tham khảo (tiếng Việt). Không giả định đây là bài tạp chí được phản biện. Metadata HTML bổ sung ngày công bố xác minh được, không tạo DOI mới. Google Scholar quyết định lập chỉ mục; không bảo đảm được xuất hiện. Khi đổi hostname, cần cập nhật các absolute URL trong index.html, sitemap.xml và robots.txt.

Hướng dẫn chính thức:
- https://scholar.google.com/intl/en/scholar/inclusion.html
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
