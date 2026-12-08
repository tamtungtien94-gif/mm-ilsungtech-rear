MM MATERIAL MANAGEMENT V14.43

Sửa quy tắc nút CF theo vai trò giao/nhận:
- Nhóm xuất hàng chỉ xem trạng thái, không hiển thị CF nhận.
- Chỉ nhóm nhận hàng mới thấy CF nhận khi bản ghi thuộc khu vực nhận (movement = Nhập) và transfer_status = pending.
- IQC xuất sang REAR/RMA không có CF tại IQC.
- IQC nhận hàng từ REAR mới có CF tại IQC.

Cập nhật: thay index.html trên GitHub Pages. Giữ nguyên config.js và dữ liệu Supabase.
Không cần SQL mới. Hãy sao lưu trước khi cập nhật.
Kiểm tra: cú pháp JavaScript và cấu trúc ZIP; chưa kiểm thử giao dịch trực tiếp trên Supabase.


MM MATERIAL MANAGEMENT V14.43
- Chỉ nhóm nhận hàng mới có nút CF nhận trong bảng giao nhận.
- Nhóm xuất hàng chỉ xem trạng thái; khi hoàn tất sẽ thấy người xác nhận, thời gian và số lượng thực nhận.
- Giao dịch trong tab REAR/RMA/IQC được lấy theo khu vực thực tế của bản ghi nhận, không phụ thuộc tên Remark cố định.
- Sửa hiển thị hướng giao nhận và trạng thái để tránh nhầm IQC xuất thành IQC nhận.
- Không thay đổi schema, không chạy SQL; giữ nguyên config.js và dữ liệu Supabase.


MM MATERIAL MANAGEMENT V14.43
- REAR > GIAO DỊCH chỉ hiển thị các phiếu giao nhận có liên quan đến REAR (REAR ↔ IQC, REAR ↔ RMA và các nhóm có liên kết giao nhận).
- Tách phiếu đang chờ CF ở bảng phía trên.
- Các giao dịch đã xác nhận chuyển xuống mục THÔNG TIN GIAO NHẬN ĐÃ XÁC NHẬN.
- Thông tin đã xác nhận gồm mã giao dịch theo hướng, Code, SL giao, hướng giao nhận, SL nhận, người xác nhận và thời gian xác nhận.
- Không xóa dữ liệu, không thay đổi schema Supabase, không yêu cầu chạy SQL.
- Giữ nguyên config.js.


MM MATERIAL MANAGEMENT V14.43
- REAR > GIAO DỊCH tách rõ hai khu vực:
  1) Giao nhận đang chờ: chỉ các phiếu còn pending; chỉ nhóm nhận có nút CF nhận.
  2) Thông tin giao nhận: chỉ các phiếu đã hoàn tất xác nhận.
- Phiếu chỉ chuyển xuống danh sách đã xác nhận khi cả hai bản ghi liên kết không còn pending.
- Danh sách đã xác nhận sắp xếp theo thời gian xác nhận mới nhất.
- Hiển thị SL giao, SL nhận, người xác nhận và thời gian xác nhận.
- Không thay đổi schema Supabase, BOM, tài khoản, phân quyền hoặc config.js.


MM MATERIAL MANAGEMENT V14.43
- REAR giao dịch: chỉ nhóm nhận hàng mới có nút CF nhận; nhóm xuất chỉ thấy trạng thái chờ nhóm nhận xác nhận.
- Sau khi lưu giao dịch liên nhóm, tải ngay các dòng theo transfer_ref thay vì tải toàn bộ stock_transactions, giúp phiếu xuất hiện nhanh hơn và tránh chờ tải toàn bộ lịch sử.
- Các giao dịch thông thường vẫn dùng luồng tải dữ liệu hiện có.
- Không thay đổi schema Supabase, BOM, tài khoản, phân quyền hoặc config.js.


MM MATERIAL MANAGEMENT V14.43
TỐI ƯU TỐC ĐỘ GIAO DỊCH
- Giao dịch chuyển nhóm (REAR ↔ IQC, IQC → RMA): ghi 2 dòng liên kết trong một lệnh INSERT thay vì 2 lần gọi Supabase tuần tự.
- Nhận lại dữ liệu ngay từ phản hồi INSERT và cập nhật giao diện tại chỗ; không tải lại toàn bộ stock_transactions sau khi lưu.
- Giao dịch nhập/xuất thông thường: INSERT/UPDATE trả về dòng vừa thay đổi và cập nhật giao diện tại chỗ.
- Xác nhận nhận hàng: UPDATE trả về các dòng của đúng transfer_ref và cập nhật tại chỗ; không tải lại toàn bộ lịch sử.
- Không thay đổi schema, không xóa dữ liệu, không thay đổi BOM/tài khoản/phân quyền/config.js.
LƯU Ý: Tốc độ còn phụ thuộc mạng, Supabase và RLS. Chưa thể cam kết hết delay 10 giây nếu nguyên nhân nằm ở máy chủ hoặc kết nối.
