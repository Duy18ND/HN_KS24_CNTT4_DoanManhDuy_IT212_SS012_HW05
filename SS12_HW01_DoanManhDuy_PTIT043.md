# BÀI TẬP 01: Phân tích yêu cầu nghiệp vụ mở tài khoản ngân hàng trực tuyến (eKYC) bằng Prompt (SS12)

## PHẦN 1: CHUỖI PROMPT ĐÃ SỬ DỤNG (TƯƠNG ĐƯƠNG FILE 01)

### Lượt Prompt 1: Thiết lập vai trò & Phân tích hệ thống
```text
[Vai trò] Hãy đóng vai trò là một Senior Business Analyst (BA) có 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số (Digital Banking).
[Bối cảnh] Ngân hàng số ABC Bank đang muốn số hóa hoàn toàn quy trình mở tài khoản và phát hành thẻ thông qua quy trình eKYC (Electronic Know Your Customer). Mục tiêu cốt lõi của dự án là "Zero manual operation" – giảm thiểu tối đa sự can thiệp của giao dịch viên con người.
[Luồng cơ bản] Khách hàng tải app -> Đăng ký thông tin cơ bản (SĐT, Email) -> Chụp ảnh 2 mặt CCCD -> Quét khuôn mặt (Liveness check) -> Hệ thống tự động đối chiếu dữ liệu -> Cấp số tài khoản tự động nếu hợp lệ.
[Nhiệm vụ] Hãy phân tích hệ thống trên và trả về một bản báo cáo nghiệp vụ chi tiết bao gồm các thành phần sau:
1. Actors (Các tác nhân tham gia vào hệ thống).
2. Business Flow (Luồng nghiệp vụ chi tiết từng bước).
3. Functional Requirements (Yêu cầu chức năng của hệ thống).
4. Non-Functional Requirements (Yêu cầu phi chức năng về bảo mật, hiệu năng, v.v.).
5. Assumptions & Business Rules (Giả định và Quy tắc nghiệp vụ khắt khe của ngân hàng).
[Định dạng] Trình bày chuyên nghiệp bằng tiếng Việt, sử dụng danh sách (bullet points) và bảng (nếu cần).
```

### Lượt Prompt 2: Chuyển đổi Artifacts (Sinh User Story & Use Case)
```text
[Nhiệm vụ] Tuyệt vời. Dựa trên bản phân tích nghiệp vụ vừa tạo, hãy tiếp tục thực hiện công việc của một Senior BA bằng cách chuyển đổi các yêu cầu thành các Artifacts tiêu chuẩn của Agile/Scrum. Cụ thể, hãy sinh ra:
1. Danh sách User Story: Định dạng chuẩn `As a [Actor], I want to [Action], So that [Benefit/Value]`. Chia theo các Epic (Đăng ký, eKYC, Cấp tài khoản). Kèm theo Acceptance Criteria (Tiêu chí nghiệm thu) ngắn gọn cho từng story.
2. Danh sách Use Case: Liệt kê các Use Case chính của hệ thống, mã hóa theo UC-01, UC-02... kèm mô tả ngắn gọn.
[Định dạng] Xuất kết quả trong khối code markdown để dễ dàng copy vào công cụ quản lý dự án (như Jira).
```

---

## PHẦN 2: TÀI LIỆU KẾT QUẢ PHÂN TÍCH NGHIỆP VỤ (TƯƠNG ĐƯƠNG FILE 02)

### BÁO CÁO PHÂN TÍCH NGHIỆP VỤ: HỆ THỐNG MỞ TÀI KHOẢN eKYC ABC BANK

#### 1. Actors (Các tác nhân tham gia hệ thống)
*   **Khách hàng (Customer):** Người dùng cuối thực hiện thao tác mở tài khoản trên ứng dụng di động.
*   **Hệ thống eKYC (AI Provider/Third-party):** Hệ thống trí tuệ nhân tạo đảm nhiệm bóc tách OCR, Liveness Check và Face Matching.
*   **Hệ thống Core Banking:** Hệ thống lõi của ngân hàng thực hiện tạo thông tin CIF (Customer Information File) và sinh số tài khoản.
*   **Hệ thống CIC (Tùy chọn):** Trung tâm thông tin tín dụng quốc gia hoặc cơ sở dữ liệu Bộ Công An để kiểm tra chéo tính hợp lệ của CCCD.

#### 2. Business Flow (Luồng nghiệp vụ chi tiết)
1.  **Khởi tạo:** Khách hàng tải App ABC Bank, chọn "Mở tài khoản mới".
2.  **Định danh cơ bản:** Khách hàng nhập Số điện thoại, xác thực qua mã OTP.
3.  **Thu thập tài liệu (OCR):** Khách hàng chụp ảnh mặt trước và mặt sau CCCD có gắn chip. Hệ thống eKYC trích xuất thông tin (Họ tên, Ngày sinh, Số CCCD, Địa chỉ) và kiểm tra dấu hiệu làm giả (Anti-fake).
4.  **Xác thực sinh trắc học (Liveness Check):** Khách hàng quay video khuôn mặt theo chỉ dẫn (quay trái/phải, mỉm cười).
5.  **Đối chiếu (Face Matching):** Hệ thống eKYC so sánh khuôn mặt thực tế với ảnh chân dung trên CCCD.
6.  **Kiểm duyệt nghiệp vụ:** Hệ thống kiểm tra các tiêu chí (Tuổi, Blacklist, Đã có tài khoản chưa).
7.  **Hoàn tất:** Nếu toàn bộ hợp lệ (Zero manual operation), Core Banking tự động tạo CIF, cấp số tài khoản và gửi SMS/Email thông báo. Khách hàng có thể giao dịch ngay lập tức. Nếu có nghi ngờ, chuyển hồ sơ sang trạng thái "Pending" cho Giao dịch viên duyệt tay (ngoại lệ).

#### 3. Functional Requirements (Yêu cầu chức năng)
*   **FR01:** Hệ thống cho phép đăng ký và xác thực SĐT qua OTP (SMS/Voice).
*   **FR02:** Ứng dụng tích hợp Camera SDK để hướng dẫn khách hàng chụp CCCD đúng khung hình, đủ sáng.
*   **FR03:** Tích hợp engine OCR để đọc và tự động điền (Auto-fill) biểu mẫu thông tin khách hàng từ ảnh CCCD.
*   **FR04:** Tích hợp engine Liveness Check để phát hiện các hành vi gian lận sinh trắc học (như dùng mặt nạ, ảnh in, video deepfake).
*   **FR05:** Tích hợp engine Face Matching để tính toán tỷ lệ trùng khớp (Matching Score).
*   **FR06:** Tích hợp API Core Banking để tạo mã khách hàng (CIF) và số tài khoản tự động (Real-time).

#### 4. Non-Functional Requirements (Yêu cầu phi chức năng)
*   **NFR01 - Hiệu năng (Performance):** Quá trình bóc tách OCR không vượt quá 2 giây. Toàn bộ quy trình eKYC từ lúc gửi ảnh đến khi có kết quả đối chiếu không vượt quá 5 giây.
*   **NFR02 - Bảo mật (Security):** Mọi hình ảnh và dữ liệu sinh trắc học phải được mã hóa end-to-end (E2EE) và không lưu trữ trên bộ nhớ đệm thiết bị khách hàng.
*   **NFR03 - Tuân thủ (Compliance):** Tuân thủ nghị định bảo vệ dữ liệu cá nhân (PDPD) và tiêu chuẩn an toàn bảo mật PCI DSS.
*   **NFR04 - Độ sẵn sàng (Availability):** Hệ thống eKYC đảm bảo Uptime 99.9% để hỗ trợ mở tài khoản 24/7.

#### 5. Assumptions & Business Rules (Giả định & Quy tắc nghiệp vụ)
*   **BR01 - Tuổi:** Khách hàng phải đủ 18 tuổi trở lên (tính từ ngày sinh trên CCCD đến ngày hiện tại).
*   **BR02 - Giới hạn định danh:** Một số CCCD và một Số điện thoại chỉ được phép liên kết với một CIF duy nhất.
*   **BR03 - Ngưỡng đối chiếu sinh trắc học:** Tỷ lệ Face Matching phải >= 90%. Nếu tỷ lệ từ 80% đến 89%, hồ sơ bị đẩy vào hàng đợi duyệt tay (Manual Review). Dưới 80% từ chối tự động.
*   **BR04 - Giới hạn thử lại (Retry limit):** Khách hàng chỉ được quét Liveness thất bại tối đa 3 lần/ngày. Quá 3 lần, tài khoản bị tạm khóa eKYC 24h.

---

### DANH SÁCH USER STORY VÀ USE CASE (ARTIFACTS)

#### A. Danh sách Use Case
*   **UC-01:** Xác thực số điện thoại (Verify Phone Number).
*   **UC-02:** Chụp ảnh và trích xuất CCCD (Capture & OCR ID Document).
*   **UC-03:** Quét khuôn mặt sống (Perform Liveness Check).
*   **UC-04:** Đối chiếu thông tin (Identity Matching).
*   **UC-05:** Sinh số tài khoản ngân hàng (Generate Bank Account).
*   **UC-06:** Duyệt tay hồ sơ nghi ngờ (Manual Review - dành cho BO/Giao dịch viên).

#### B. Danh sách User Story

**Epic 1: Đăng ký thông tin định danh**
*   **US-1.1:** *As a* Customer, *I want to* nhập số điện thoại và nhận mã OTP, *So that* tôi có thể xác thực mình là chủ sở hữu của số thuê bao đó.
    *   *Acceptance Criteria:* Mã OTP gồm 6 chữ số, hết hạn sau 60 giây. Khóa sau 5 lần nhập sai.

**Epic 2: Định danh điện tử (eKYC)**
*   **US-2.1:** *As a* Customer, *I want to* hệ thống tự động quét và điền thông tin từ ảnh CCCD, *So that* tôi không phải gõ tay từng trường thông tin dễ gây sai sót.
    *   *Acceptance Criteria:* Chặn các loại ảnh mờ, lóa. Điền đúng >98% các trường: Họ tên, Ngày sinh, Số CCCD, Địa chỉ.
*   **US-2.2:** *As a* Customer, *I want to* thực hiện quay khuôn mặt theo hướng dẫn của app, *So that* ngân hàng có thể xác nhận tôi là người thật đang thao tác.
    *   *Acceptance Criteria:* UI phải có viền oval hướng dẫn, phát hiện chuyển động mắt/miệng (Liveness). Chặn hình ảnh giả mạo.

**Epic 3: Xử lý và Sinh tài khoản**
*   **US-3.1:** *As a* Core Banking System, *I want to* tự động nhận dữ liệu eKYC hợp lệ và mở CIF, *So that* có thể hiện thực hóa mục tiêu "Zero manual operation" của ngân hàng.
    *   *Acceptance Criteria:* Nếu Matching Score >= 90% và tuổi >= 18, tự động gọi API mở tài khoản và trả về Số tài khoản trong vòng < 3s.
*   **US-3.2:** *As a* Customer, *I want to* nhận được tin nhắn SMS và màn hình chúc mừng kèm số tài khoản mới, *So that* tôi biết mình đã mở tài khoản thành công và có thể dùng ngay.

---

## PHẦN 3: ẢNH CHỤP MÀN HÌNH (FILE 03)
*(Sinh viên chú ý: Hãy sử dụng 2 Lượt Prompt ở Phần 1 paste vào ChatGPT / Gemini / Antigravity, sau đó chụp màn hình lại và đính kèm vào file nộp bài cho giảng viên để hoàn thiện yêu cầu File 03).*
