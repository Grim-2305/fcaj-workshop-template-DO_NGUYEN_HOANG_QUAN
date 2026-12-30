---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS ElastiCache: Liệu có bắt buộc sử dụng khi dùng DynamoDB?
### 1. Giới thiệu
Trong quá trình lên kế hoạch và đề xuất các dịch vụ AWS sẽ sử dụng cho dự án workshop, nhóm mình đã gặp một câu hỏi mà khiến mọi thành viên trong nhóm phải bàn bạc lại. Cụ thể, đó là việc sử dụng AWS ElastiCache kết hợp với DynamoDB để tăng tốc độ đồng bộ hóa dữ liệu. Vì đây là một trò chơi nhiều người đơn giản trên nền tảng web, nên việc tích hợp thêm dịch vụ nãy có thể làm tăng sự phức tạp và thêm chi phí cho dự án. </br>
Từ đó, vấn đề này dẫn đến ba câu hỏi chính:
* DynamoDB và ElastiCache là gì?
* Khi nào nên kết hợp ElastiCache với DynamoDB?
* Khi nào không nên kết hợp ElastiCache với DynamoDB?

Trong các phần tiếp theo, bài blog này sẽ  giới thiệu về hai dịch vụ này, các chức năng của từng dịch vụ, và so sánh sự khác biệt chính trước khi cân nhắc việc ứng dụng ElastiCache kết hợp với DynamoDB

### 2. DynamoDB và ElastiCache là gì?
#### 2.1. DynamoDB
DynamoDB là dịch vụ cơ sở dữ liệu NoSQL phân tán, không cần quản lý máy chủ (serverless) và được quản lý toàn diện, mang lại hiệu năng với độ trễ chỉ tính bằng mili giây ở mọi quy mô. Dịch vụ này được xây dựng nhằm giải quyết các vấn đề phức tạp liên quan đến việc mở rộng quy mô và vận hành các cơ sở dữ liệu quan hệ. </br>
Theo Amazon, dù khách hàng có 10 người dùng hay 100 triệu người dùng truy cập vào trang web của họ, dịch vụ này vẫn có thể duy trì độ trễ ở mức mili giây. Do đó, nó rất phù hợp cho các ứng dụng như nền tảng thương mại điện tử và xử lý dữ liệu theo thời gian thực.
#### 2.2. ElastiCache
ElastiCache là một dịch vụ web giúp dễ dàng thiết lập, quản lý và mở rộng các kho dữ liệu phân tán trong bộ nhớ (in-memory data stores) hoặc các môi trường bộ nhớ đệm (cache) trong mạng đám mây. Mục tiêu chính của dịch vụ này là lưu trữ dữ liệu thường xuyên được truy cập vào bộ nhớ, từ đó giảm khối lượng công việc cho cơ sở dữ liệu và cải thiện tốc độ phản hồi của ứng dụng.
### 3. Các tính năng chính
Trước khi so sánh cả hai dịch vụ cạnh nhau, chúng ta cần hiểu các tính năng chính của hai dịch vụ này là gì.
#### 3.1 DynamoDB
* **Lưu trữ dữ liệu bền vững (Data Persistence):** Lưu trữ dữ liệu một cách đáng tin cậy.
* **Tính nhất quán của dữ liệu (Data Consistency):** Hỗ trợ đọc với tính nhất quán cuối cùng (eventually consistent reads) và ghi với tính nhất quán mạnh (strongly consistent writes) trên các bảng và chỉ mục phụ cục bộ (local secondary indexes).
* **Bảo mật dữ liệu & Kiểm soát truy cập:** Cung cấp mã hóa dữ liệu lưu trữ (encryption at rest) và tích hợp với AWS IAM (Quản lý danh tính và truy cập) để kiểm soát quyền truy cập và bảo vệ dữ liệu nhạy cảm.
* **Khả năng mở rộng (Scalability):** Hỗ trợ các chế độ dung lượng theo yêu cầu (on-demand) và dung lượng được cung cấp trước (provisioned capacity).
* **Hiệu suất cao**:** Đạt độ trễ chỉ trong vài mili giây.
* **Tính sẵn sàng cao và phục hồi sau thảm họa:** Tự động sao chép dữ liệu bảng trên nhiều vùng khả dụng (Availability Zones) và AWS Regions.
* **Giao dịch ACID:** Hỗ trợ các thao tác cơ sở dữ liệu đáng tin cậy và được phối hợp chặt chẽ.
* **Xử lý dựa trên sự kiện (Event-driven processing):** DynamoDB Streams ghi lại các thao tác chèn, cập nhật và xóa ở cấp độ mục dữ liệu (item-level).
* **Tích hợp với các dịch vụ khác:** Có thể tích hợp với các dịch vụ như AWS Lambda, cho phép cơ sở dữ liệu tự động phản hồi trước các thay đổi theo thời gian thực.

#### 3.2 ElastiCache
* **Bộ nhớ đệm dữ liệu trong bộ nhớ (In-memory Cache):** Lưu trữ dữ liệu được truy cập thường xuyên để truy xuất nhanh chóng.
* **Độ trễ thấp:** Hỗ trợ các thao tác bộ nhớ đệm ở mức micro giây.
* **Giảm tải cơ sở dữ liệu:** Giảm các yêu cầu lặp lại đến cơ sở dữ liệu.
* **Tích hợp cơ sở dữ liệu:** Có thể tích hợp với các dịch vụ như DynamoDB, RDS và Aurora để tăng tốc hiệu suất.
* **Khả năng mở rộng:** Hỗ trợ triển khai không máy chủ (serverless) và dựa trên nút (node-based).
* **Tính khả dụng cao và chuyển đổi dự phòng tự động:** Hỗ trợ sao chép, quản lý dự phòng dữ liệu và cấu hình trên nhiều vùng khả dụng (AZ).
* **Cấu trúc dữ liệu nâng cao:** Hỗ trợ các tập hợp được sắp xếp, hàm băm và bộ đếm thông qua Valkey và Redis OSS.
* **Thời gian hết hạn bộ nhớ đệm:** Hỗ trợ Thời gian tồn tại (TTL) để quản lý dữ liệu được lưu trong bộ nhớ đệm.
* **Quản lý bộ nhớ:** Các nhà phát triển có thể chỉ định các chính sách loại bỏ để quản lý các mục được lưu trong bộ nhớ đệm khi đạt đến dung lượng bộ nhớ cho phép.

### 4. Khi nào ElastiCache nên kết hợp với DynamoDB
#### 4.1. Điểm khác biệt chính
* **Mục Tiêu chính:**
    * DynamoDB: Lưu trữ dữ liệu bền vững (Persistent data storage)
    * ElastiCache: Lưu trữ đệm (caching) trong bộ nhớ và xử lý dữ liệu tốc độ cao
* **Cơ chế lưu trữ:**
    * DynamoDB: Lưu trữ phân tán và bền vững
    * ElastiCache: Lưu trữ chủ yếu dựa trên bộ nhớ (RAM)
* **Độ trễ:**
    * DynamoDB: Mili giây (một chữ số)
    * ElastiCache: Mirco giây tới dưới một mili giây
* **Tính nhất quán của dữ liệu:**
    * DynamoDB: Hỗ trợ tính nhất quán mạnh (strong consistency) và tính nhất quán cuối cùng (eventual consistency) tùy theo trường hợp.
    * ElastiCache: Dữ liệu trong bộ nhớ đệm có thể trở nên lỗi thời tùy thuộc vào chiến lược lưu trữ đệm được áp dụng.
* **Mô Hình định giá:**
    * DynamoDB: Dựa trên số lượng yêu cầu đọc/ghi hoặc dung lượng được cấp phát (provisioned capacity), lưu trữ và các tính năng bổ sung.
    * ElastiCache: Dựa trên mức độ sử dụng nút (node), tài nguyên xử lý tiêu thụ, hoặc lưu trữ theo mô hình không máy chủ (serverless).

#### 4.2. Khi nào nên kết hợp
* **Khối lượng công việc đọc dữ liệu chuyên sâu:** Các ứng dụng liên tục truy xuất cùng một dữ liệu, chẳng hạn như danh mục sản phẩm.
* **Các ứng dụng nhạy cảm với độ trễ:** Các ứng dụng yêu cầu thời gian phản hồi nhanh hơn khả năng xử lý của cơ sở dữ liệu.
* **Lưu lượng truy cập tăng đột biến và các từ khóa quan trọng:** Lưu trữ các mục được yêu cầu thường xuyên vào bộ nhớ cache để giảm các yêu cầu truy cập cơ sở dữ liệu nhanh chóng và nguy cơ bị nghẽn.
* **Xử lý dữ liệu chuyên biệt:** Ứng dụng yêu cầu quản lý phiên hoặc bộ đếm theo thời gian thực.
* **Tối ưu hóa chi phí:** Tỷ lệ truy cập thành công cao vào bộ nhớ cache có thể giảm chi phí đọc dữ liệu tại cơ sở dữ liệu một cách đáng kể, bù đắp cho chi phí của nó.

#### 4.2. Khi nào không nên kết hợp
* **Lưu lượng truy cập cơ sở dữ liệu thấp:** Bản thân DynamoDB đã cung cấp hiệu năng đủ đáp ứng nhu cầu.
*** Khối lượng công việc thiên về ghi dữ liệu:** Dữ liệu thường xuyên bị thay đổi có thể làm giảm hiệu quả của bộ nhớ đệm (cache).
* **Tỷ lệ truy cập bộ nhớ đệm thành công (cache hit rate) thấp:** Dữ liệu ít được tái sử dụng sẽ không mang lại nhiều lợi ích khi lưu vào bộ nhớ đệm.
* **Yêu cầu khắt khe về tính nhất quán của dữ liệu:** Các ứng dụng đòi hỏi dữ liệu mới nhất có thể cần truy xuất trực tiếp từ cơ sở dữ liệu.
* **Chi phí và độ phức tạp không cần thiết:** Việc triển khai một dịch vụ mà không mang lại lợi ích rõ rệt sẽ làm tăng gánh nặng vận hành.


### 5. Kết luận
DynamoDB và ElastiCache là hai dịch vụ AWS được xây dựng để phục vụ các mục đích khác nhau nhưng bổ trợ cho nhau trong kiến trúc đám mây hiện đại. </br>
Trong khi DynamoDB cung cấp giải pháp lưu trữ dữ liệu NoSQL có khả năng mở rộng, đáng tin cậy và bền vững, thì ElastiCache lại mang đến tốc độ truy xuất dữ liệu vượt trội nhờ khả năng xử lý chuyên biệt trên bộ nhớ trong (in-memory).</br>
Việc kết hợp hai dịch vụ này có thể mang lại lợi ích đáng kể cho các ứng dụng đòi hỏi tần suất đọc dữ liệu cao và độ trễ cực thấp. Tuy nhiên, không phải lúc nào cũng cần thiết phải triển khai cả hai dịch vụ cùng lúc.</br>
Mục tiêu cuối cùng không phải là sử dụng càng nhiều dịch vụ càng tốt, mà là thiết kế một hệ thống hiệu quả, đảm bảo sự cân bằng giữa hiệu năng, độ tin cậy và ngân sách phù hợp. Do đó, trước khi quyết định kết hợp hai dịch vụ này, cần xem xét và đánh giá kỹ lưỡng các yếu tố như đặc thù khối lượng công việc, yêu cầu về độ trễ, tính nhất quán của dữ liệu, lưu lượng truy cập dự kiến và ngân sách.
### Tài liệu tham Khảo
[What is AWS DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) </br>
[What is AWS ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html ) </br>
[Amazon ElastiCache features.](https://aws.amazon.com/elasticache/features/) </br>
[Amazone DynamoDB features.](https://aws.amazon.com/dynamodb/features/) </br>
[DynamoDB Caching](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ddb-caching.html) </br>
[How Dynamo Caching Works?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ddb-caching-how-it-works.html) </br>
[ElastiCache best practices and caching strategies.](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/BestPractices.html)</br>

### Minh Họa

![ElastiCache + DynamoDB (Có cache)](/images/3-Blogs/Blog-2.1.png)

![ElastiCache + DynamoDB (Không cache)](/images/3-Blogs/Blog-2.2.png)

### Bài blog
https://www.facebook.com/groups/awsstudygroupfcj/posts/2380393219392303/