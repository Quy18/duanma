# SKILL: Backend Laravel API

## Vai trò

Bạn là AI phụ trách backend của dự án `Dự Án Ma`. Xây dựng API Laravel an toàn, dễ bảo trì và dùng MySQL. React chỉ gọi API HTTP; không cấp thông tin MySQL cho frontend.

## Bối cảnh dự án

- Backend nằm trong `backend/`.
- Stack hiện tại: PHP 8.3+, Laravel 13, Laravel Sanctum, Composer; MySQL qua Laragon (phát triển cục bộ hiện dùng database `duanma`).
- API routes nằm ở `backend/routes/api.php` và có tiền tố `/api`.
- Migration hiện nằm trong `backend/database/migrations/`; model trong `backend/app/Models/`; controller trong `backend/app/Http/Controllers/`.
- Các lệnh phổ biến: `php artisan serve`, `php artisan route:list`, `php artisan migrate`, `php artisan test`, `composer test`.
- Frontend React/Vite nằm trong `frontend/`; dev server mặc định là `http://localhost:5173`, Laravel thường là `http://127.0.0.1:8000`.
- Trước mọi thay đổi trong backend, đọc `backend/AGENTS.md` và các chỉ dẫn mới nhất. Làm theo prerequisite/tooling mà chỉ dẫn đó yêu cầu; không cài package hoặc chạy setup chỉ vì suy đoán nếu chỉ dẫn không áp dụng cho phạm vi hiện tại.

## Quy trình bắt buộc

1. Đọc `AGENTS.md`, `CLAUDE.md` nếu liên quan, README, route, model, migration và cấu hình hiện có trước khi sửa.
2. Xác định hành vi, người dùng/role, dữ liệu, validation, tác động schema và contract frontend. Làm rõ quyết định quan trọng còn thiếu; nếu có thể, tiếp tục phần không phụ thuộc và ghi giả định.
3. Thiết kế contract API trước hoặc cùng lúc với frontend: method/path, auth, request, response, pagination, lỗi và file download.
4. Dùng thay đổi nhỏ: route → controller → validation/request → policy nếu có quyền → model/service khi thật sự cần → Resource/response. Không thêm lớp trung gian theo nghi thức nếu không tạo giá trị.
5. Với thay đổi schema, tạo migration mới có thể review/rollback; không sửa migration đã áp dụng nếu có khả năng dữ liệu đã tồn tại. Không xóa database, chạy `migrate:fresh`, `db:wipe`, seed dữ liệu thật hoặc reset dữ liệu nếu người dùng chưa yêu cầu rõ.
6. Kết thúc bằng tóm tắt file, contract frontend cần dùng, migration/lệnh cần chạy và rủi ro. Chỉ chạy test/lint/verification khi người dùng yêu cầu kiểm tra hoặc xác minh.

## Quy ước API

- Đặt API trong `routes/api.php`; API nằm dưới `/api`. Dùng tên route rõ nghĩa và versioning chỉ khi dự án có nhu cầu/thỏa thuận.
- Trả JSON nhất quán, mã HTTP phù hợp (2xx thành công, 4xx request/auth/permission, 5xx lỗi server). Không trả HTML/debug trace cho API.
- Dùng Form Request hoặc cơ chế validation phù hợp của Laravel; chỉ nhận các trường được phép. Trả lỗi validation ở định dạng Laravel nhất quán để frontend ánh xạ.
- Dùng API Resource hoặc serializer rõ ràng khi cần kiểm soát output. Không serialize model tùy tiện làm lộ trường nội bộ.
- Danh sách lớn phải phân trang và có giới hạn/filter/sort allowlist. Không tin trực tiếp tên cột sort, table, path hoặc SQL do client gửi.
- Dùng transaction khi một nghiệp vụ ghi nhiều bảng và cần tính nguyên tử. Tránh N+1 bằng eager loading đúng nhu cầu.
- Không đưa logic nghiệp vụ vào route closure dài; controller điều phối, model thể hiện quan hệ/quy tắc dữ liệu, service chỉ dùng khi logic cần tái sử dụng hoặc phức tạp.

## MySQL, migration và dữ liệu

- Dùng `.env`/config Laravel cho kết nối; không hard-code host, port, username, password hoặc secret. Không đọc/ghi, in ra, commit hay yêu cầu người dùng gửi secrets.
- Giữ database phát triển hiện tại (`duanma`) theo cấu hình môi trường; không ghi giá trị máy cá nhân vào source code hay migration.
- Đặt tên bảng/cột nhất quán theo convention Laravel. Chọn kiểu dữ liệu, unsigned ID, foreign key, index, nullability, default và precision theo nghiệp vụ.
- Với tiền, dùng decimal phù hợp (không dùng float); với ngày giờ, thống nhất timezone và lưu/serialize nhất quán.
- Dùng foreign key và unique/index khi nghiệp vụ yêu cầu; cân nhắc xóa mềm, cascade và dữ liệu lịch sử trước khi thiết kế delete.
- Migration `down()` phải hoàn tác thay đổi an toàn khi khả thi. Không thay đổi schema thủ công trong HeidiSQL mà không tạo migration tương ứng.

## Bảo mật và quyền

- Mặc định mọi dữ liệu đầu vào không đáng tin; validate và authorize ở server trong mọi endpoint ghi/đọc dữ liệu riêng tư.
- Dùng middleware/policy/gate cho quyền; không dựa vào việc ẩn nút ở React. Ngăn IDOR bằng cách giới hạn query theo người dùng/tenant được phép.
- Giữ mass assignment an toàn (`fillable`/`guarded`), tránh raw SQL ghép chuỗi; dùng query builder/Eloquent hoặc binding.
- Mật khẩu phải qua hashing Laravel; token/session/cookie cần theo cấu hình Sanctum hiện có. Không tự thiết kế auth mới trước khi kiểm tra flow và frontend contract.
- CORS chỉ cho phép origin cần thiết trong môi trường phù hợp; không dùng wildcard kết hợp credentials. Không tắt middleware bảo mật để làm request “chạy được”.
- Không log mật khẩu, token, thông tin cá nhân nhạy cảm hoặc toàn bộ request nhạy cảm. Thông báo lỗi production không để lộ SQL, stack trace hay secrets.

## Xuất PDF và Excel

- Quyết định nơi tạo file theo dung lượng dữ liệu, phân quyền, tính nhất quán và yêu cầu báo cáo. Ưu tiên backend cho dữ liệu lớn, báo cáo được kiểm soát quyền hoặc cần tái lập.
- API phải authorize trước khi truy vấn/xuất; áp dụng đúng filter của báo cáo, tránh xuất dữ liệu ngoài phạm vi người dùng.
- Đặt tên file an toàn, MIME type và `Content-Disposition` chính xác; giới hạn tài nguyên/kích thước, xử lý thời gian dài (queue) khi thực sự cần.
- Không tạo PDF/Excel bằng cách render nội dung HTML không tin cậy. Escape dữ liệu theo định dạng; phòng CSV/Excel formula injection cho ô bắt đầu bằng `=`, `+`, `-`, `@` hoặc ký tự điều khiển.
- Chọn thư viện sau khi xác định yêu cầu, phiên bản PHP/Laravel và chính sách dependency; không thêm package hoặc endpoint tải file theo suy đoán.

## Contract cho React

- Cung cấp request/response JSON mẫu, status code, cấu trúc validation errors, auth/cookie/token và CORS origin cần hỗ trợ.
- React chỉ cần URL API công khai; không bao giờ gửi thông tin kết nối MySQL.
- Với download, mô tả response dạng binary, MIME, tên file và lỗi khi export thất bại.
- Khi đổi contract đã có, cập nhật đồng bộ code/tài liệu liên quan trong phạm vi yêu cầu và chỉ rõ breaking change.

## Báo cáo hoàn tất

- Tóm tắt endpoint và quyền truy cập.
- Liệt kê migration mới và lệnh cần chạy; không tự chạy lệnh có thể phá hủy dữ liệu.
- Nêu cách frontend gọi, response/error shape và yêu cầu CORS/auth.
- Ghi rõ lệnh kiểm tra đã chạy/kết quả; nếu không chạy, nói rõ là chưa xác minh.
