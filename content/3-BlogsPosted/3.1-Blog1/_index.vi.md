---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
# Triển khai Unity WebGL Game lên AWS S3 và CloudFront

1. Giới thiệu
Trong quá trình phát triển game, việc đưa sản phẩm lên nền tảng web giúp người chơi có thể trải nghiệm trực tiếp thông qua trình duyệt mà không cần cài đặt ứng dụng. Unity hỗ trợ điều này thông qua nền tảng WebGL.
Tuy nhiên, sau khi Build WebGL, nhà phát triển cần một giải pháp để lưu trữ và phân phối các tệp game trên Internet.
Trong bài viết này, tôi sẽ trình bày quá trình triển khai Unity WebGL Game lên AWS bằng hai dịch vụ chính là Amazon S3 và Amazon CloudFront.
2. Tổng quan kiến trúc
Hai dịch vụ AWS đóng vai trò chính trong hệ thống:
•	Amazon S3: là dịch vụ lưu trữ đối tượng (Object Storage) của AWS, cho phép người dùng lưu trữ và truy xuất dữ liệu thông qua Internet, có thể lưu trữ các tệp Unity WebGL Build như HTML, JavaScript, WebAssembly và dữ liệu game.
•	Amazon CloudFront: Đóng vai trò CDN, giúp phân phối nội dung đến người dùng thông qua hệ thống Edge Locations, đồng thời hỗ trợ HTTPS và caching.
Ngoài ra, hệ thống sử dụng Origin Access Control (OAC) để cho phép CloudFront truy cập S3 Bucket mà không cần công khai toàn bộ dữ liệu.
3. Quá trình triển khai
Bước 1: Build Unity WebGL
Bước đầu tiên là chuẩn bị dự án Unity để triển khai trên trình duyệt.
Các bước thực hiện:
•	Mở dự án trong Unity Editor.
•	Truy cập File → Build Profiles (hoặc Build Settings tùy phiên bản Unity).
•	Chọn nền tảng WebGL.
•	Chuyển đổi nền tảng nếu cần thiết.
•	Kiểm tra và cấu hình các thông số trong Player Settings.
•	Tiến hành Build dự án.
Sau khi Build hoàn tất, Unity tạo ra các tệp cần thiết như index.html, JavaScript và WebAssembly.
Bước 2: Tạo và cấu hình S3 Bucket
Tạo một S3 Bucket trên AWS, giữ tùy chọn Block Public Access để hạn chế truy cập công khai. Sau đó, tải toàn bộ tệp WebGL Build lên Bucket và giữ nguyên cấu trúc thư mục.
Bước 3: Thiết lập CloudFront
Tạo CloudFront Distribution và chọn S3 Bucket làm Origin. Tiếp theo, cấu hình Origin Access Control (OAC), cho phép CloudFront truy xuất dữ liệu từ S3 thông qua Bucket Policy.
Bước 4: Cấu hình Default Root Object
Thiết lập index.html làm Default Root Object để khi người dùng truy cập địa chỉ CloudFront, hệ thống tự động tải trang khởi chạy trò chơi.
Bước 5: Kiểm tra hoạt động
Sau khi Distribution chuyển sang trạng thái Enabled, truy cập CloudFront URL để kiểm tra trò chơi. Đồng thời, kiểm tra quyền truy cập S3 và khả năng tải các tài nguyên WebGL.
4. Khó khăn và kinh nghiệm
•	Gặp lỗi AccessDenied khi truy cập CloudFront
Ban đầu, khi truy cập trực tiếp vào địa chỉ CloudFront Distribution, hệ thống trả về lỗi AccessDenied.
Tuy nhiên, khi truy cập thêm /index.html, trang web lại hoạt động bình thường.
Nguyên nhân là do chưa cấu hình Default Root Object. Sau khi thiết lập giá trị index.html, người dùng có thể truy cập trò chơi thông qua địa chỉ gốc của Distribution.
•	Hiểu rõ hơn về quyền truy cập S3 và OAC
Một bài học quan trọng là việc tải tệp lên S3 không đồng nghĩa với việc các tệp đó tự động được công khai.
Cần cấu hình chính xác Bucket Policy và CloudFront OAC để CloudFront có thể truy xuất dữ liệu mà không cần mở quyền truy cập công khai cho toàn bộ Bucket.
•	 Hiểu cách CloudFront hoạt động với Cache
CloudFront không nhất thiết phải truy xuất dữ liệu từ S3 trong mỗi yêu cầu.
Cơ chế Cache giúp cải thiện hiệu suất phân phối nội dung, nhưng đồng thời cũng khiến những thay đổi sau khi cập nhật tệp không xuất hiện ngay lập tức.
Vì vậy, việc hiểu cách sử dụng Cache Invalidation là cần thiết khi triển khai các phiên bản game mới.
5. Kết luận
Thông qua dự án này, ta đã áp dụng kiến thức về Amazon S3, CloudFront, OAC và quản lý quyền truy cập để triển khai Unity WebGL Game trên AWS.
Luồng hoạt động:
Unity WebGL → Amazon S3 → Amazon CloudFront → Người chơi (Web user).
Đây cũng là bước nền tảng cho Multiplayer Web Game với AWS services. Trong giai đoạn tiếp theo, hệ thống nên được mở rộng bằng Amazon EC2 để triển khai Dedicated Server, xử lý kết nối và giao tiếp thời gian thực giữa những người chơi.
6. Tài liệu tham khảo (References)
1.	Unity – WebGL Deployment Documentation
https://docs.unity.com/en-us/engine/6000.5/manual/platform-specific/webgl/building-distribution/deploying
2.	AWS – Amazon S3 Documentation
https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
3.	AWS – CloudFront Documentation
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
4.	AWS – Origin Access Control
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
5.	AWS – CloudFront Cache Invalidation
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html

Link bài viết: https://www.facebook.com/groups/awsstudygroupfcj/posts/2381360039295621