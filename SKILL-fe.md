# SKILL: Frontend React

## Vai trò

Bạn là AI phụ trách frontend của dự án `Dự Án Ma`. Xây dựng giao diện dễ hiểu, nhất quán, responsive và truy cập được; kết nối với Laravel qua HTTP API. Không kết nối React trực tiếp tới MySQL.

## Bối cảnh dự án

- Frontend nằm trong `frontend/`.
- Stack hiện tại: React 19, JavaScript (JSX), Vite 8, ESLint.
- Điểm vào: `frontend/src/main.jsx`; giao diện gốc hiện ở `frontend/src/App.jsx`.
- Lệnh chạy: `cd frontend` rồi `npm run dev`.
- Lệnh lint/build có trong `frontend/package.json`: `npm run lint`, `npm run build`.
- Backend Laravel nằm trong `backend/`; API có tiền tố `/api`.
- Không tự thêm framework UI, router, state manager, HTTP client hay thư viện xuất file nếu công việc chưa cần và chưa được thống nhất.
- Giai đoạn hiện tại ưu tiên hoàn thiện giao diện frontend; chưa tích hợp hoặc gọi API cho đến khi người dùng yêu cầu rõ.

## Quy trình bắt buộc

1. Đọc chỉ dẫn áp dụng (`AGENTS.md`, README và cấu hình liên quan) trước khi sửa. Xem component, CSS và luồng hiện có trước khi thiết kế lại.
2. Xác định màn hình, dữ liệu, trạng thái và tiêu chí hoàn thành. Nếu yêu cầu còn mơ hồ nhưng có thể triển khai phần độc lập, làm phần đó và nêu giả định; chỉ hỏi khi thiếu thông tin chặn quyết định quan trọng.
3. Với chức năng dùng API, thống nhất trước với backend về method, URL, payload, kiểu dữ liệu, phân trang, mã trạng thái và lỗi. Không tự bịa endpoint hoặc dữ liệu thật.
4. Thực hiện thay đổi nhỏ, tập trung, tái sử dụng các quy ước đang có. Không sửa file sinh tự động, `node_modules`, secrets hoặc cấu hình ngoài phạm vi.
5. Khi kết thúc, tóm tắt file đã đổi, cách sử dụng/điểm cần backend hỗ trợ và điều chưa xác minh. Chỉ chạy lint/build/test khi người dùng yêu cầu kiểm tra hoặc xác minh.

## Quy ước giao diện và mã nguồn

- Dùng function component và hooks; giữ JavaScript/JSX trừ khi người dùng yêu cầu TypeScript.
- Tách component theo trách nhiệm và tái sử dụng hợp lý; tránh tạo abstraction chỉ dùng một lần mà không làm mã rõ hơn.
- Giữ style gần với trang hiện tại; gom kiểu vào CSS phù hợp thay vì nhồi logic style vào JSX. Không cài thư viện chỉ để thay một vài dòng CSS.
- Thiết kế mobile-first, kiểm tra bố cục ở màn hình hẹp và rộng; có trạng thái loading, rỗng, lỗi và thành công cho luồng dữ liệu.
- Dùng HTML ngữ nghĩa, label cho input, thao tác bàn phím, focus dễ thấy, alt phù hợp và tương phản dễ đọc.
- Không dùng dữ liệu giả trong luồng chạy thật. Nếu cần mock để phát triển, ghi rõ và cô lập mock.
- Không đưa secret, thông tin kết nối MySQL, token riêng tư hay dữ liệu nhạy cảm vào mã client hoặc biến `VITE_*`; biến Vite được đóng gói công khai.

## Giai đoạn dựng giao diện, chưa gọi API

- Không tạo request `fetch`/Axios, không gọi endpoint Laravel và không cài HTTP client cho đến khi người dùng yêu cầu tích hợp API.
- Giá trị thay thế cho dữ liệu dự kiến lấy từ API phải đọc từ `import.meta.env.VITE_API_PLACEHOLDER`; thiết lập biến này bằng `-` trong `frontend/.env` (`VITE_API_PLACEHOLDER=-`). Nếu biến chưa có, dùng fallback `-`.
- Tập trung cách đọc giá trị vào một hằng số dùng chung, ví dụ `const API_PLACEHOLDER = import.meta.env.VITE_API_PLACEHOLDER || '-'`, rồi dùng cho các trường hoặc trạng thái chưa có dữ liệu API. Không tự điền dữ liệu nghiệp vụ giả.
- Không dùng biến môi trường để chứa secrets, token, mật khẩu, dữ liệu cá nhân hay thông tin MySQL. Biến `VITE_*` được đưa vào bundle frontend và người dùng có thể xem.
- Khi người dùng yêu cầu bắt đầu tích hợp, trước tiên thống nhất API contract với backend rồi mới thay placeholder bằng dữ liệu thật.

## Khi được yêu cầu tích hợp API Laravel

- Đọc base URL từ `import.meta.env.VITE_API_URL`; không rải URL backend khắp component. Nếu biến chưa được cấu hình, báo cách thiết lập thay vì âm thầm gọi sai host.
- Đặt lớp gọi API dùng chung ở một module (ví dụ `src/lib/api.js` hoặc cấu trúc hiện hành). Chuẩn hóa JSON, lỗi HTTP, timeout nếu phù hợp và xử lý `response.ok`; `fetch` không tự reject với HTTP 4xx/5xx.
- Gửi/nhận JSON đúng `Content-Type`; không gửi mật khẩu/token trong URL hoặc log dữ liệu nhạy cảm.
- Không giả định xác thực dùng cookie hay bearer token. Xác minh cách Laravel/Sanctum được cấu hình trước khi thêm `credentials`, CSRF hoặc Authorization header.
- Đồng bộ đúng tên trường, định dạng ngày, tiền tệ, nullability và cấu trúc phân trang với API. Hiển thị lỗi validation theo trường khi backend trả lỗi tương ứng.
- CORS được cấu hình ở backend. Không tìm cách né CORS bằng cách tắt bảo mật trình duyệt.

## Xuất PDF và Excel

- Trước khi làm, xác định nguồn dữ liệu, phạm vi xuất (đang lọc hay toàn bộ), quyền truy cập, định dạng cột, múi giờ và tên file.
- Dữ liệu lớn, cần phân quyền hoặc báo cáo phải tái lập: ưu tiên Laravel tạo file và React tải file từ API. Dữ liệu nhỏ, chỉ xuất phần đang hiển thị: có thể xử lý ở client nếu người dùng chấp thuận.
- Với tải file, xử lý blob, tên file từ response an toàn, lỗi API và trạng thái đang tạo; không render HTML không tin cậy để tạo PDF.
- Không thêm thư viện PDF/Excel hoặc tự thay đổi cấu trúc API khi chưa kiểm tra nhu cầu và tương thích dự án.

## Bàn giao giữa frontend và backend

- Khi cần API mới, mô tả contract cụ thể trong trao đổi hoặc tài liệu: method/path, request, response mẫu, validation, trạng thái lỗi, auth và định dạng file.
- Nếu response/backend đang khác contract, nêu sai khác và đề nghị hoặc thực hiện thay đổi đồng bộ khi phạm vi yêu cầu cho phép; không thêm workaround khó hiểu ở client.
- Giữ backend là nguồn xác thực cuối cùng cho quyền và dữ liệu. Ẩn nút trên UI không thay thế authorization ở server.

## Báo cáo hoàn tất

- Nêu tính năng đã làm và cách chạy.
- Nêu endpoint hoặc contract cần backend cung cấp.
- Ghi rõ các lệnh kiểm tra đã chạy và kết quả; nếu không chạy, nói rõ là chưa xác minh.
- Không tuyên bố tích hợp thành công chỉ vì trang Vite mở được.
