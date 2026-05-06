# Urban Resilience Hub

## Giới thiệu
Urban Resilience Hub là một dự án phần mềm nguồn mở được phát triển trong khuôn khổ cuộc thi OLP Phần mềm nguồn mở 2025. Dự án tập trung vào việc giải quyết các thách thức về quản lý hạ tầng kỹ thuật và ứng phó khẩn cấp trong bối cảnh Thành phố thông minh tại Việt Nam.

Dự án ứng dụng công nghệ Dữ liệu mở liên kết (Linked Open Data - LOD) để kết nối thông tin từ các hệ thống cảm biến, báo cáo cộng đồng và các kho tri thức toàn cầu, nhằm hỗ trợ ra quyết định nhanh chóng cho nhà quản lý và cung cấp lộ trình an toàn cho người dân trong các tình huống thiên tai hoặc sự cố đô thị.

## Bài toán giải quyết
Các đô thị lớn tại Việt Nam thường xuyên đối mặt với các vấn đề như ngập lụt, hỏa hoạn và ùn tắc giao thông, nhưng dữ liệu hiện nay còn rời rạc và thiếu sự liên kết.

- Nhà quản lý: Thiếu công cụ giám sát hạ tầng kỹ thuật và điều phối cứu trợ dựa trên dữ liệu thời gian thực.
- Người dân: Khó khăn trong việc tiếp cận thông tin cảnh báo sớm và tìm kiếm lộ trình di chuyển an toàn khi có sự cố.

## Giải pháp kỹ thuật và tính năng chính
Dự án được xây dựng dựa trên kiến trúc Dữ liệu mở liên kết (LOD) 3 lớp tuân thủ các tiêu chuẩn quốc tế.

### Tính năng cốt lõi
1. Giám sát thời gian thực (Real-time Monitoring)
   - Thu thập và hiển thị trạng thái các cảm biến ngập lụt, chất lượng không khí (AQI) dựa trên chuẩn SOSA/SSN.

2. Dẫn đường cứu trợ thông minh (Emergency Routing)
   - Tích hợp dịch vụ bản đồ số để tính toán lộ trình di chuyển an toàn, tránh các khu vực đang báo sự cố.

3. Dashboard điều phối
   - Cung cấp giao diện trực quan cho nhà quản lý theo dõi tổng thể hạ tầng đô thị.

4. Báo cáo sự cố cộng đồng (Crowdsourcing)
   - Cho phép người dân gửi báo cáo kèm vị trí và hình ảnh theo thời gian thực.

### Công nghệ sử dụng
- CIM/ETSI NGSI-LD: Tiêu chuẩn API và mô hình chia sẻ dữ liệu chính của hệ thống.
- FIWARE Orion Context Broker: Thành phần cốt lõi để quản lý thông tin ngữ cảnh thời gian thực.
- JSON-LD và RDF: Định dạng trao đổi dữ liệu để đạt mức độ 5 của dữ liệu mở liên kết.
- Ontology SOSA/SSN: Mô hình hóa dữ liệu cảm biến IoT.
- Docker: Đảm bảo khả năng đóng gói và cài đặt từ mã nguồn (Building From Source) dễ dàng.

## Tích hợp Dữ liệu mở liên kết (LOD)
Phần này đóng vai trò quan trọng để dự án đạt cấp độ 5 trong chuẩn dữ liệu mở của Tim Berners-Lee.

- Liên kết Wikidata:
  - Mỗi thực thể địa điểm (bệnh viện, trạm cứu hỏa) được gắn mã định danh URI và liên kết với mã Q-number trên Wikidata (ví dụ: Hà Nội = Q1858).

- Nguồn dữ liệu sử dụng:
  - OpenStreetMap (địa điểm)
  - OpenWeatherMap (thời tiết)
  - OpenAQ (không khí)
  - Các nguồn dữ liệu được tích hợp và chuyển đổi sang chuẩn NGSI-LD.

## Tuân thủ tiêu chuẩn Nguồn mở (PoF)
Dự án cam kết tuân thủ nghiêm ngặt các quy tắc phần mềm nguồn mở quốc tế:

- Giấy phép (License): Apache-2.0 (thuộc nhóm OSI-approved).
- Quản lý mã nguồn: Sử dụng Git với lịch sử commit rõ ràng, minh bạch.
- Quản lý lỗi: Sử dụng hệ thống Bug Tracker và GitHub Issues để ghi nhận và xử lý sự cố.
- Tài liệu: Cung cấp đầy đủ README.md, CHANGELOG.md và hướng dẫn cài đặt chi tiết.

## Quick Start
Phần hướng dẫn dưới đây sẽ được cập nhật các câu lệnh Docker sau khi hoàn thành script.

1. Clone repository:

   ```bash
   git clone [URL_REPO_CUA_BAN]
   ```

2. Di chuyển vào thư mục dự án:

   ```bash
   cd urban-resilience-hub
   ```

3. Khởi chạy bằng Docker Compose:

   ```bash
   docker-compose up -d
   ```

## Thông tin đội thi
- Tên đội: SIU_Slayers
- Thành viên:
  - Nguyễn Việt Anh Khoa - 34802403241 - Backend & Data Architect
  - Võ Huy Sang - 64802403244 - Frontend & PoF Lead


