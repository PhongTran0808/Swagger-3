<img width="1837" height="613" alt="image" src="https://github.com/user-attachments/assets/ab1f8a5c-ba03-4bb9-9a0f-f79e69b9d3ed" />



Spring Boot 3.1.5 tối giản nhằm minh họa cách cấu hình và sử dụng tài liệu API tự động với Swagger 3 (sử dụng thư viện SpringDoc OpenAPI).


Khía cạnh,Chi tiết
Công nghệ chính,Java 17
Framework,Spring Boot 3.1.5 (Spring Framework 6)
Quản lý Dependency,Maven (pom.xml)
Mục đích,Cấu hình tài liệu API (Swagger UI) tự động.
Cổng mặc định,8082

================= Cấu hình Swagger 3 (SpringDoc) ==================



1. Dependencies (pom.xml)
Thêm dependency của SpringDoc OpenAPI vào file pom.xml.

XML

<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.0.2</version> 
</dependency>


2. Cấu hình Cổng (application.properties)
Đặt cổng chạy theo yêu cầu:

Properties
server.port=8082


3. Cấu trúc Code
Main Class: Lớp chính (SwaggerSpringBootApplication.java) không cần bất kỳ annotation Swagger nào (@EnableSwagger2) do SpringDoc tự động nhận diện.

Controller: Cần có ít nhất một @RestController để Swagger tạo tài liệu.



Hướng dẫn Khởi chạy
Điều kiện Tiên quyết
Java Development Kit (JDK) 17 trở lên.



Mở dự án bằng IntelliJ IDEA hoặc IDE tương tự.

Tải Dependency: Đảm bảo Maven đã tải tất cả thư viện (Reimport Maven Projects).

Chạy Ứng dụng: Chạy lớp SwaggerSpringBootApplication.java (Run -> Run 'SwaggerSpringBootApplication').

Kiểm tra Kết quả (Swagger UI)
Sau khi ứng dụng khởi động thành công trên cổng 8082, có thể truy cập tài liệu API tự động bằng các đường dẫn.
