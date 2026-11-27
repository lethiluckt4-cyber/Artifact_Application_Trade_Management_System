# Nhật ký thay đổi — Mockup TMS

Mỗi lần đẩy lên repo ghi lại ở đây: phiên bản artifact, ngày và những gì đã đổi.
File phần mềm: `index.html` (một file duy nhất, mở bằng trình duyệt).

---

## 27/11/2026 — bản 263 → 272 (so với lần đẩy 14/11 là bản 262)

### Báo cáo kho
- **Sổ chi tiết vật tư hàng hóa** (bản 263): thêm đủ cột, gom 3 nhóm
  - Nhập: SL · Đơn giá nhập · Trị giá nhập
  - Xuất: SL · Đơn giá vốn · Đơn giá bán · Trị giá xuất (theo giá vốn)
  - Tồn: SL · Trị giá tồn · Đơn giá tồn (trị giá tồn ÷ SL tồn)
  - Dòng Tồn đầu kỳ có đủ SL, trị giá, đơn giá; dòng Cộng tổng SL và trị giá nhập/xuất; ĐVT quy đổi chia SL, nhân đơn giá theo hệ số.
  - Đã đối chiếu: SL và trị giá tồn cuối khớp báo cáo Tổng hợp tồn kho.
- **Báo cáo mới "Phân tích tồn kho theo lần mua"** (bản 264 → 268), ở Kho › Báo cáo và Báo cáo tổng hợp:
  - Luôn tính tại **thời điểm hiện tại** (hôm nay), không chọn tháng/kỳ.
  - Lấy ngược từ **lần mua gần nhất đến xa nhất** cho đủ số tồn; hết phiếu nhập thì lấy **tồn đầu kỳ chuyển sang** (đúng SL, giá đã nhập đầu kỳ).
  - Mỗi dòng = 1 lần mua, có đủ Mã hàng, Tên hàng, ĐVT, Tồn hiện tại (lọc theo mã vẫn thấy số liệu).
  - Cột: Ngày nhập · Phiếu nhập · Nhà cung cấp · SL lần mua · SL còn tồn · Đơn giá nhập · Trị giá tồn · Đơn giá BQ trên sổ · **Chênh lệch so với ĐG BQ trên sổ** (đơn giá nhập − đơn giá BQ, theo 1 đơn vị).
  - Đã bỏ cột Số ngày tồn.

### Bán hàng
- **Cột Lợi nhuận** ở danh sách hóa đơn (tab Bán hàng), sau cột Tổng tiền (bản 269): tiền hàng (đã trừ giảm giá) − giá vốn bình quân lúc bán; lãi xanh, lỗ đỏ; nháp / đã hủy hiện "—". Khớp Sổ chi tiết bán hàng.
- **Cột Giá vốn trong màn hóa đơn bán**, sau cột Đơn giá (bản 270): giá vốn bình quân tại ngày bán theo ĐVT đang chọn; chữ đỏ khi bán dưới giá vốn; giá tạm tính màu cam có *.
- **Xem nhanh hóa đơn giống mẫu in** (bản 271):
  - Thêm SĐT, Địa chỉ khách; bảng hàng có STT.
  - Thêm cột **Đơn giá vốn** và **Lợi nhuận** cho từng mặt hàng.
  - Khối tổng như bản in: Tổng tiền hàng · Giảm giá · Nợ cũ · Khách đã trả · Số nợ còn lại.

### Tiền
- **Phiếu thu/chi — ô Đối tượng** (bản 272): luôn liệt kê tất cả Khách hàng và Nhà cung cấp, chia 2 nhóm, hiện "Mã — Tên", tìm theo mã / tên / SĐT (gõ không dấu được). Mở từ màn công nợ thì chọn sẵn nhưng vẫn đổi được.

### Ghi chú
- Nút Xuất Excel trong các báo cáo vẫn là mô phỏng; đã có file Excel mẫu (Sổ chi tiết vật tư, Tồn kho theo lần mua) gửi riêng trong chat, chưa gắn vào nút.

---

## 14/11/2026 — bản 262
- Lần đẩy đầu tiên của mockup lên repo (`index.html`).
- Gồm các thay đổi đến 08/11: tông màu mặc định Xanh lá đậm (menu nhạt 1 nấc, nền trang nhạt 30%), hoa trang trí ở cột menu (tắt được), số phiếu / chữ bấm xem chi tiết in đậm xanh đậm, bảng chọn giao diện (9 bộ màu, màu chữ menu, màu tiêu đề bảng), menu Bán hàng / Mua hàng mở thẳng tab chính.
