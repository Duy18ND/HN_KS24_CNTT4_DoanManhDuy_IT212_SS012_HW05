# BÀI TẬP 05: Refactor và hoàn thiện hệ thống với Clean Code & Design Pattern (SS12)

## PHẦN 1: PROMPT YÊU CẦU CODE REVIEW & REFACTOR (FILE 01)

```text
[Vai trò] Hãy đóng vai trò là một Technical Lead / Code Reviewer chuyên nghiệp mảng Java Spring Boot.
[Bối cảnh] Mã nguồn API mở tài khoản eKYC ở phiên bản đầu tiên (Bài 3) đã chạy được nhưng thiết kế còn rất thô. Service đang ôm đồm quá nhiều việc (vi phạm Single Responsibility), thiếu cơ chế xử lý ngoại lệ tập trung (Global Exception Handling), và hoàn toàn chưa có Logging.
[Nhiệm vụ] Hãy xem xét mã nguồn cũ (được cung cấp bên dưới) và thực hiện các công việc sau:
1. Phân tích Code: Chỉ ra các Code Smell, Technical Debt và các nguyên lý SOLID đang bị vi phạm.
2. Thực hiện Refactor toàn diện:
   - Tách lớp Validation: Đưa logic kiểm tra nghiệp vụ (như check trùng CCCD) ra khỏi `AccountServiceImpl` để tuân thủ nguyên lý SRP.
   - Global Exception Handler: Tạo class `@RestControllerAdvice` để gom toàn bộ lỗi (Validation, Business Logic) về chung một cấu trúc chuẩn `ErrorResponse` DTO.
   - Thêm Logging: Bổ sung `@Slf4j`, ghi log các điểm quan trọng: bắt đầu request, khi xảy ra lỗi, và kết thúc thành công.
3. Báo cáo: Lập một bảng tóm tắt "Mã nguồn trước Refactor vs Sau Refactor đã cải thiện được điều gì?".
[Định dạng] Cung cấp mã nguồn Java đã refactor trong các khối code block. Bảng báo cáo trình bày bằng Markdown Table.

[Mã nguồn cũ cần review]
(Dán nội dung AccountServiceImpl và AccountController từ Bài 3 vào đây)
```

---

## PHẦN 2: MÃ NGUỒN TRƯỚC KHI REFACTOR (FILE 02)

*Lưu ý: Dưới đây là trích đoạn file chính mang nhiều "mùi code" (Code Smell) nhất từ Bài 3.*

```java
// TRƯỚC REFACTOR: AccountServiceImpl.java (Ôm đồm, thiếu log, xử lý ngoại lệ lỏng lẻo)
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {
    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        // Business Validation bị nhét trực tiếp vào Service
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new RuntimeException("CCCD đã tồn tại!"); // Ném lỗi chung chung RuntimeException
        }

        Account account = Account.builder()
                .fullName(request.getFullName())
                .citizenId(request.getCitizenId())
                .accountNumber("88" + (10000000 + new Random().nextInt(90000000))) // Logic sinh số bị hardcode
                .status("PENDING")
                .build();

        Account savedAccount = accountRepository.save(account);
        // Không có bất kỳ dòng log nào để theo dõi
        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getId())
                .status(savedAccount.getStatus())
                .build();
    }
}
```

---

## PHẦN 3: MÃ NGUỒN SAU KHI REFACTOR (FILE 03)

#### 3.1. Cấu trúc trả về lỗi dùng chung (`ErrorResponse.java`)
```java
package com.abcbank.ekyc.dto;

import lombok.Builder;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@Builder
public class ErrorResponse {
    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String message;
    private Object details; // Chứa chi tiết field bị lỗi nếu là lỗi Validation
}
```

#### 3.2. Global Exception Handler (`GlobalExceptionHandler.java`)
```java
package com.abcbank.ekyc.exception;

import com.abcbank.ekyc.dto.ErrorResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;

/**
 * Lớp tập trung xử lý toàn bộ các Exception bị ném ra từ Controller/Service.
 */
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // Xử lý lỗi Business Logic (Trùng CCCD)
    @ExceptionHandler(DuplicateCitizenIdException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(DuplicateCitizenIdException ex) {
        log.warn("Business Exception: {}", ex.getMessage());
        ErrorResponse response = ErrorResponse.builder()
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.CONFLICT.value())
                .error(HttpStatus.CONFLICT.getReasonPhrase())
                .message(ex.getMessage())
                .build();
        return new ResponseEntity<>(response, HttpStatus.CONFLICT);
    }

    // Xử lý lỗi Validation (@Valid từ DTO)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error -> 
            errors.put(error.getField(), error.getDefaultMessage()));

        log.warn("Validation Exception: {}", errors);
        ErrorResponse response = ErrorResponse.builder()
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.BAD_REQUEST.value())
                .error("Validation Failed")
                .message("Dữ liệu đầu vào không hợp lệ")
                .details(errors)
                .build();
        return new ResponseEntity<>(response, HttpStatus.BAD_REQUEST);
    }
}
```

#### 3.3. Lớp tách biệt Logic Validation (`AccountValidator.java`)
```java
package com.abcbank.ekyc.validator;

import com.abcbank.ekyc.exception.DuplicateCitizenIdException;
import com.abcbank.ekyc.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

/**
 * Tách biệt logic kiểm tra nghiệp vụ để đảm bảo nguyên lý Single Responsibility.
 */
@Component
@RequiredArgsConstructor
@Slf4j
public class AccountValidator {
    private final AccountRepository accountRepository;

    public void validateForRegistration(String citizenId) {
        log.debug("Đang kiểm tra trùng lặp cho CCCD: {}", citizenId);
        if (accountRepository.existsByCitizenId(citizenId)) {
            log.error("Kiểm tra thất bại: CCCD {} đã tồn tại.", citizenId);
            throw new DuplicateCitizenIdException("CCCD đã tồn tại trong hệ thống. Không thể đăng ký mới!");
        }
    }
}
```

#### 3.4. Service chính sau khi Refactor (`AccountServiceImpl.java`)
```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import com.abcbank.ekyc.validator.AccountValidator;
import com.abcbank.ekyc.util.AccountNumberGenerator;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;
    private final AccountValidator accountValidator; // Tiêm Validator vào thay vì tự xử lý
    private final AccountNumberGenerator numberGenerator; // Tách logic sinh số TK

    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        log.info("Bắt đầu request mở tài khoản cho SĐT: {}", request.getPhone());

        // 1. Giao phó việc kiểm tra nghiệp vụ cho lớp Validator
        accountValidator.validateForRegistration(request.getCitizenId());

        // 2. Khởi tạo đối tượng
        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(numberGenerator.generate()) 
                .status("PENDING")
                .build();

        // 3. Lưu vào Database
        Account savedAccount = accountRepository.save(account);
        log.info("Lưu tài khoản thành công! Account ID: {}, Trạng thái: {}", savedAccount.getId(), savedAccount.getStatus());

        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }
}
```

---

## PHẦN 4: BÁO CÁO TÓM TẮT QUÁ TRÌNH CẢI TIẾN HỆ THỐNG (IMPROVEMENT SUMMARY)

| Khía Cạnh | Mã nguồn trước Refactor (Technical Debt) | Mã nguồn sau Refactor (Clean Code) | Nguyên lý/Kỹ thuật áp dụng |
| :--- | :--- | :--- | :--- |
| **Trách nhiệm (Responsibility)** | Lớp `AccountServiceImpl` ôm đồm việc kiểm tra trùng CCCD, cấu hình Entity, tự sinh số tài khoản ngẫu nhiên, và lưu DB. | Tách `AccountValidator` riêng. Tách `AccountNumberGenerator` riêng. Lớp Service giờ chỉ đóng vai trò điều phối (Orchestrator). | **S**OLID (Single Responsibility Principle - Nguyên lý Đơn trách nhiệm). |
| **Xử lý ngoại lệ (Exception Handling)** | Ném `RuntimeException` cứng trong Service. Spring Boot trả về mã lỗi 500 kèm chuỗi Stack Trace khổng lồ ra phía Client, rò rỉ cấu trúc DB. | Tạo lớp `GlobalExceptionHandler` (`@RestControllerAdvice`) bắt các ngoại lệ custom. Trả về DTO `ErrorResponse` đồng nhất (chuẩn JSON, có Timestamp, Status). | **Global Exception Handling** (AOP - Aspect Oriented Programming). |
| **Truy vết lỗi (Logging)** | Hoàn toàn không có log. Nếu khách hàng báo lỗi không đăng ký được, dev không biết request chết ở dòng nào. | Áp dụng `@Slf4j`. Sử dụng các cấp độ log chuẩn: `log.info` cho luồng thành công, `log.debug` khi kiểm tra dữ liệu, `log.warn`/`log.error` khi có Exception. | **Standardized Logging** (Giúp giảm thời gian MTTR - Mean Time to Recovery). |
| **Quản lý Mã lỗi HTTP** | Mọi Exception đều dồn về HTTP 500 (Internal Server Error) do hệ thống crash. | Phân định rõ ràng: Trùng CCCD trả về `409 Conflict`. Lỗi điền thiếu Form trả về `400 Bad Request`. | **RESTful API Best Practices**. |
