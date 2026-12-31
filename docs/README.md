<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1231.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612316-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612316-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612316-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Nhà thuốc (`HospitalPrinter.exe` — In phiếu KCB):** **Quản lý in toa** → **In phiếu KCB** (`FrmInPhieuKCB`) → nút riêng **`Thu phí / In PT`** (góc trên bên trái cụm nút chức năng) hoặc dòng menu phụ **`Mở Thu phí nhà thuốc (In PT / HĐĐT)`** trong nút **`In toa thuốc + Mẫu BHYT ▼`**.
  - **Nhà thuốc (`HospitalPrinter.exe` — Xuất bán lẻ):** **Xuất bán lẻ** (`FrmXKXuatBL`) → nút riêng **`Mở Thu phí / In PT & HĐĐT`** (đặt gọn tại ô `qrStatus` ẩn khi bật `V_BanLe_MoVienPhiKhiIn > 0`).
  - **Màn hình đích (`FrmCPhiBenhNhan` — Thu phí nhà thuốc):** Mở ở chế độ **`ViewOrReprint`** (`Status.Xem`), tự khóa đúng `1/1` bệnh nhân, tự chọn đúng phiếu thu nhà thuốc (`nhathuoc = 1`, ưu tiên khớp chính xác `ExistingSoCtVp` ở bán lẻ, không nhầm phiếu viện phí `nhathuoc = 0`), sáng sẵn 1-click **`In`**, link **`phieuthutuin`**, **`Lập hóa đơn điện tử`**, **`Lập và In hóa đơn điện tử`**, **`Xem QR`**, **`Thuốc NT`**, **`Xóa`**.
- **Mục đích nghiệp vụ (`YEUCAU#1167#issuecomment-75458` · `PA 2` · `PR #933`):**
  1. Cho phép nhân viên nhà thuốc mở lại màn hình **Thu phí nhà thuốc** trực tiếp từ `HospitalPrinter.exe` sau khi đã thu tiền và đóng form, để in lại phiếu thu có **mã tra cứu HĐĐT** (như `PF6XP37WCU`) hoặc lập HĐĐT mà không phải mở `Fees.exe` độc lập.
  2. **An toàn tuyệt đối chế độ xem/in lại (`ViewOrReprint`):** Không bao giờ tự gọi `btnThuocNT` hay `btnLuu` (kể cả Mode `2` và kể cả khi BN còn toa chưa thu — chỉ hiển thị chú thích nhẹ trên banner), không tự bật popup QR trên máy 1 màn hình, giữ nguyên `100%` nút **`Lập hóa đơn`** cũ (`btnLapHD` / `ctrlbtn.btnWord` → `XFrmVPNhaThuoc`) và hành vi nút **`In`** (`btnIn` / `btnInan`).
  3. **Mặc định ẩn an toàn:** Ẩn hoàn toàn (`Visible = false`) cả nút lẫn dòng menu khi `V_BanLe_MoVienPhiKhiIn = 0` (Mode `0`) hoặc chạy chế độ **Khoa Dược**; **`Fees.exe` độc lập** giữ nguyên `100%` SQL và thao tác tìm kiếm tự do.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (không tạo/sửa bảng, cột, index hay tham số mới — tái dùng `V_BanLe_MoVienPhiKhiIn` sẵn có; tương thích PostgreSQL `9.4+`).
- **Bảng phiên bản tương thích (DAG 6 repo):**

| Tầng | Module | Tập tin | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.XForms` | `OTH.XForms.dll` | `1.26.1231.2` | **`1.26.1231.3`** |
| 2 | `HosFees` | `HosFees.dll` | `3.26.1231.1` | **`3.26.1231.2`** |
| 3 | `Fees` | `Fees.exe` | `3.26.1231.2` | **`3.26.1231.3`** |
| 4 | `HosPrinter.BangKe` | `HosPrinter.BangKe.dll` | `3.26.1230.1` | **`3.26.1231.0`** |
| 5 | `HosPrinter` | `HosPrinter.dll` | `3.26.1231.1` | **`3.26.1231.2`** |
| 6 | `Printer` | `HospitalPrinter.exe` | `3.26.1231.5` | **`3.26.1231.6`** |

- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer] Đóng gói phát hành đồng bộ `HospitalPrinter.exe v.3.26.1231.6` cùng trọn chuỗi DAG (`OTH.XForms.dll v.1.26.1231.3` → `HosFees.dll v.3.26.1231.2` → `HosPrinter.BangKe.dll v.3.26.1231.0` → `HosPrinter.dll v.3.26.1231.2`): thêm nút riêng `Thu phí / In PT` & dòng menu phụ `Mở Thu phí nhà thuốc (In PT / HĐĐT)` trên `FrmInPhieuKCB`, thêm nút `Mở Thu phí / In PT & HĐĐT` trên `FrmXKXuatBL`, mở `FrmCPhiBenhNhan` an toàn chế độ `ViewOrReprint` (`Status.Xem`, tự chọn đúng phiếu thu `nhathuoc = 1`, `0` auto-save, `0` auto-popup QR), giữ nguyên `btnLapHD`/`ctrlbtn.btnWord` (`XFrmVPNhaThuoc`), ẩn hoàn toàn ở Mode `0` / Khoa Dược (`PA 2` · `YEUCAU#1167#issuecomment-75458`).
- 🐛: Khắc phục bất tiện không thể mở lại màn hình Thu phí nhà thuốc từ Printer sau khi đã lập phiếu thu và đóng form (để in lại phiếu thu có mã tra cứu HĐĐT hoặc lập HĐĐT); chặn triệt để nguy cơ tự lưu trùng ở Mode `2` và auto-popup QR khi mở ở chế độ `ViewOrReprint`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/933
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`). Kiểm chứng `EXPLAIN (ANALYZE, BUFFERS)` đạt `0 Seq Scan` (`pshdxn_idx3` `1.062 ms`, `idx_thuchi_mabn_makb` `0.251 ms`, `psdangky_idx1` `0.053 ms`/`0.042 ms`); live SQL trace xác nhận `0` truy vấn `current.thuchi` khi cuộn/chuyển dòng lưới (`0` N+1).
- 📕: Đã review độc lập chỉ-đọc (`0 P0 / 0 P1`), MSBuild Release `6/6` project `0` lỗi, Unit Tests `15/15 PASS`, kiểm chứng E2E WinForms `6` kịch bản trên `tmp_repro_yc1167_reopen_407` (`eInvoiceMode="block"`, `0% PII`, `11/11` ảnh S3 `HTTP 200`):

![Đối chiếu TRƯỚC / SAU sửa — Nút Thu phí / In PT & mở lại đúng phiếu thu NB7.00007/12 (YEUCAU#1167 PA 2)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311418-1556_compare_before_after_yc1167_407.png)

![Case 1 (TRƯỚC sửa v.3.26.1231.4): FrmInPhieuKCB không có nút mở lại Thu phí nhà thuốc khi đã thu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1544_case1_before_frminphieukcb.png)

![Case 2A (SAU sửa Mode 1): Nút Thu phí / In PT tại (20,12) & dòng menu Mở Thu phí nhà thuốc (In PT / HĐĐT)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1545_case2_after_frminphieukcb.png)

![Case 2B (SAU sửa Mode 1): FrmCPhiBenhNhan khóa 1/1 BN, tự chọn đúng NB7.00007/12 (nhathuoc=1), 0 auto-QR popup](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1547_case2_after_frmcphibenhnhan.png)

![Case 3A (SAU sửa FrmXKXuatBL): Nút Mở Thu phí / In PT & HĐĐT đặt gọn tại vị trí qrStatus ẩn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1550_case3_after_frmxkxuatbl.png)

![Case 3B (SAU sửa FrmXKXuatBL): Mở lại focus đúng phiếu thu bán lẻ NB7.00003/12 qua ExistingSoCtVp](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1549_case3_after_xbl_frmcphibenhnhan.png)

![Case 4 (Biên Mode 2 đã thu): Mở lại an toàn ở Status.Xem, COUNT(thuchi) không đổi, 0 auto-save, 0 auto-QR popup](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1551_case4_mode2_reopen.png)

![Case 5A (Biên hỗn hợp Mode 2): Đã có PT + còn toa mới chưa thu — giữ Status.Xem, banner nhắc nhẹ, Thuốc NT sáng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612311419-1552_case5_mixed_view_banner.png)

![Case 5B (Biên hỗn hợp sau thu thêm): Bấm Thuốc NT → Lưu → đóng form đồng bộ dathu=1 trên FrmInPhieuKCB](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612311419-1553_case5_mixed_after_collect.png)

![Case 6A (Hồi quy Mode 0): Ẩn hoàn toàn nút Thu phí / In PT & dòng menu mới, giữ nguyên btnLapHD](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612311419-1554_case6a_mode0_frminphieukcb.png)

![Case 6C (Hồi quy Fees.exe độc lập): Mở tự do nhiều BN, giữ nguyên 100% SQL và hành vi gốc](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612311419-1555_case6c_fees_standalone.png)

## [v.3.26.1231.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612315-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612315-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612315-NasDHSolutions.json)</sup></sup></sub>
- ✨: HospitalPrinter (in phiếu, bảng kê): phát hành cùng `DH.ChuKySo.dll` 24.26.1231.0 - khung chữ ký Viettel MySign trên phiếu hiện theo cấu hình của đơn vị: ảnh chữ ký nhân viên (bên trái, bên phải hoặc phía trên), người ký, chức danh, ngày ký, viền, dấu tích.
- 🐛: Ký PDF 1 người bằng Viettel MySign không kèm metadata nay ghi đúng mã nhân viên của người ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột.
- 📕: Cần `DH.ChuKySo.dll` 24.26.1231.0 và dịch vụ ký số Go 1.26.1231.2 trở lên. Cấu hình tại HospitalAdmin, chưa cấu hình thì khung ký giữ như cũ. Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md))
  - ![Ô chữ ký mẫu theo 4 lựa chọn](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-o-chu-ky-mau.png)
  - ![Chữ ký trên PDF - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-pdf-da-ky.png)

## [v.3.26.1231.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612314-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612314-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612314-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Vị trí trên phần mềm (UI HIS):** `HospitalPrinter.exe` → **Quản lý in toa** → **Hóa đơn điện tử** (`XFrmVPNhaThuoc`) → nút **`Lập hóa đơn điện tử`**.
- **Mục đích (`LOI#1167` · PA 2 Zero-DDL):** Đóng gói phát hành `HospitalPrinter.exe` đồng bộ toàn chuỗi DAG (`OTH.Adapter.dll v.1.26.1231.1` → `OTH.XForms.v.1.1.dll v.1.26.1231.0` → `OTH.XForms.dll v.1.26.1231.1` → `HosPrinter.dll v.3.26.1231.1`). Khắc phục triệt để lỗi lập hóa đơn điện tử nhà thuốc VNPT bị gom thành 1 dòng theo lý do thu khi cấu hình **`Chi tiết hàng hóa với VAT chung`** (`UseDetailByCommonVat`, `CommonVat <= 0`) hoặc **`VAT nhập trên danh mục thuốc`** (`UseDetailByVatDmthuoc`, đơn có ≥1 thuốc `vatnhap <= 0`).
- **Mặc định bật/tắt & yêu cầu CSDL:** Tự động áp dụng theo cấu hình `current.coderun` (`code = 'hddt_allhisoption'`) sẵn có của đơn vị. **`Zero-DDL 100%`** (PostgreSQL `9.4+`).
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan
---
### Phần 2 — Chi tiết thay đổi
- ✨: `[OTH.Adapter]` Tách pure helper `ApiHddt.TinhTienChiTietSanPhamVnpt` bảo toàn bất biến `Total + VATAmount == Math.Round(thanhtien, numSole)` khi lập hóa đơn điện tử nhà thuốc VNPT.
- 🐛: `[OTH.Adapter]` Sửa lỗi `ApiVnpt.Convert.cs` gán nhầm `thanhtien_thue = thanhtien` khi `vatnhap <= 0` làm nhân đôi `Amount` và kích hoạt fallback gom 1 dòng; bỏ rào cứng `thuchi.nhathuoc != 1` để các phiếu `UseNoDetail`/`NoUseHoahao` có `VATRate > 0` tính đúng `VATAmount`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1167
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`), `EXPLAIN (ANALYZE, BUFFERS)` `0.341 ms`, `0` Seq Scan.
- 📕: Thực hiện theo mô tả [SỬA LỖI LẬP HÓA ĐƠN ĐIỆN TỬ NHÀ THUỐC VNPT KHÔNG THEO CẤU HÌNH CHI TIẾT HÀNG HÓA (PA 2 ZERO-DDL)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-sua-loi-lap-hddt-nha-thuoc-vnpt-chi-tiet-hang-hoa.md). Đã kiểm thử E2E thực địa qua MCP `dh-his-bridge` (`0% PII`, `synchddt = 0`, `sobl_hddt IS NULL`):
![LOI#1167 — Đối chiếu Trước / Sau sửa trên HospitalPrinter.exe (XFrmVPNhaThuoc)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1167/202612310109-398_debug-image-printer-xfrmvpnhathuoc-before-after-compare.png)
![LOI#1167 — Kiểm chứng biên UseDetailByVatDmthuoc và Đồng bộ cuối ngày trên Fees.exe (Vnpt/XFrmSync)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1167/202612310109-399_debug-image-fees-printer-case3-vatdmthuoc-xfrmsync.png)

## Printer.v.3.26.1231.2

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (Item #391 · PA 1 · PR #915)

- **Vị trí trên phần mềm (UI HIS):**
  - **Thiết kế & in mọi mẫu EMR có chữ ký bệnh nhân (`<<BNSIGN>>`):** **Tình hình phẫu thuật** → **Giấy cam kết PTTT TT32** (`treat_giay_camket_pt`) và toàn bộ các mẫu có `<<BNSIGN>>` / `<<PATIENTSIGN>>` / `<<VTSIGN>>` / `<<BNNAME>>` / `<<BNTIME>>` trên các phân hệ dùng chung `XtraRPT.dll`, `DH.SignEvolis.dll`, `DH.XML4750.dll`.
- **Mục đích nghiệp vụ:**
  1. **Chuẩn hóa 3 parameter chữ ký bệnh nhân ẩn đồng nhất với `Printer` (Zero-DDL, mọi mẫu có `<<BNSIGN>>`):**
     - `pTenNguoiKyBenhNhan` — Tên người ký (bệnh nhân / thân nhân)
     - `pNgayKyBenhNhan` — Ngày ký của bệnh nhân (`Ngày dd tháng MM năm yyyy`, để trống `""` khi chưa ký trên phiếu EMR — không chèn dấu chấm)
     - `pNgayGioKyBenhNhan` — Ngày giờ ký của bệnh nhân (`dd/MM/yyyy HH:mm:ss`, để trống `""` khi chưa ký)
     - Tự động xuất hiện trong **Field List → Parameters** ngay lần mở Report Designer đầu tiên (kể cả mẫu cũ lưu trong DB chưa khai báo), không ghi đè parameter đã tồn tại, không làm rác báo cáo thống kê thuần túy.
     - **Bảo toàn 100% `[Parameters.loaiqh]`** (lấy từ `current.psdangky.loaiqh`, không bị ghi đè bởi `tennguoiky`).
  2. **Bổ sung marker `<<BNTIME>>` / `<<BNTIME:report>>` / `<<BNTIME:<key>>>`:** Tự lấy font/cỡ chữ/căn lề/màu giống `<<BNNAME>>`, giữ nguyên tiền tố/hậu tố xung quanh (VD: `Ký lúc: <<BNTIME>>`), tự xóa thành `""` khi chưa ký để không lọt chữ marker ra bản in/PDF.
  3. **Khai báo sẵn 3 parameter trên mẫu mặc định Giấy cam kết PTTT TT32** (`xtraGiay_CamKet_PhauThuat`) và **gửi trường JSON tùy chọn `"tennguoiky"`** cho luồng **Ký sau qua QR** (`DH.SignEvolis` → `POST /api/his/phien` & `POST /api/his/phien/{id}/kysau`, tương thích ngược 100% server `dh-benhnhan-ky-go` cũ).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Lưu ý triển khai:** Nếu đơn vị muốn bật lưu `tennguoiky` cho luồng **Ký sau qua QR** trên web/tablet, cần triển khai đồng bộ bản nâng cấp dịch vụ `dh-benhnhan-ky-go` trên server khách hàng.
- **Bảng phiên bản tương thích (DAG 8 repo — Item #391 · PR #915):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 (DLL) | `DH.SignEvolis.dll` | `1.26.1224.0` | `1.26.1231.0` |
  | 1 (DLL) | `XtraRPT.dll` | `3.26.1230.3` | `3.26.1231.0` |
  | 1 (DLL) | `DH.XML4750.dll` | `1.26.1230.0` | `1.26.1231.0` |
  | 2 (EXE) | `Prescription.exe` (`Prescription`) | `3.26.1230.10` | `3.26.1231.0` |
  | 2 (EXE) | `Treatment.exe` (`Treatment`) | `4.26.1230.7` | `4.26.1231.0` |
  | 2 (EXE) | `Diagnose.exe` (`Diagnose`) | `3.26.1230.5` | `3.26.1231.0` |
  | 2 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1231.1` | `3.26.1231.2` |
  | 2 (EXE) | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` | `3.26.1231.0` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- 📦: `[Printer v.3.26.1231.2 | Item #391 | PR #915]` Phát hành đồng bộ EXE tiêu thụ `XtraRPT.dll v.3.26.1231.0`, `DH.SignEvolis.dll v.1.26.1231.0` và `DH.XML4750.dll v.1.26.1231.0` (không sửa mã nguồn C# của EXE).
- 🐛: Qua independent read-only review đã vá triệt để 3 P1: (1) không ghi `pTenNguoiKyBenhNhan` / `pNgayKyBenhNhan` / `pNgayGioKyBenhNhan` vào static `Xtra.htPara` (tránh rò rỉ chéo giữa 2 BN & xung đột kiểu `DateTime`), (2) chọn slot đã ký cho parameter cấp báo cáo trong multi-slot `<<BNSIGN>>`, (3) bảo vệ Phiếu 01/KBCB (`preserveExistingDates`) không ghi đè `"Ngày ..... tháng ..... năm ......"` hoặc timestamp của `Printer`; đồng thời ưu tiên `soleKey` trước `sqlAny` và tách `hasModifiedPdf` khỏi `hasEmbedded`.
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/915
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · tương thích ngược `tennguoiky`, `ptennguoiky`, `<<BNNAME...>>` và `Printer` (Phiếu 01/KBCB).
- 📕: Build Release 0 lỗi + Unit tests `95/95 PASS` + E2E thực địa `dh-his-bridge v3.31.8` (`0% PII`, `6/6` ảnh S3 `HTTP 200`):

![Ca 1 — Report Designer Giấy cam kết PTTT TT32 tự hiện sẵn 3 parameter mới](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612301959-743_capture_e2e-item391-tt32_1798660746917.png)

![Ca 4 — Chưa ký: không lọt chữ <<BNTIME>> hay <<BNNAME>>, giữ nguyên tiền tố Ký lúc:](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302001-746_capture_e2e-item391-tt32_1798660859452.png)

![FormSign — Ký lần đầu với chuỗi quan hệ tùy chỉnh Người thân test (Con)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-747_capture_e2e-item391-tt32_1798660923939.png)

![Ca 2 — Ký lần đầu: nét ký + <<BNNAME>> + Ký lúc: <<BNTIME>> + 3 parameter + loaiqh giữ nguyên](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-748_capture_e2e-item391-tt32_1798660947306.png)

![Đối chiếu side-by-side Ca 4 (Chưa ký) vs Ca 2 (Ký lần đầu)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302012-752_item391_compare_ca4_vs_ca2.png)

![Ca 3 — Hồi quy HospitalPrinter.exe Phiếu 01/KBCB (0% PII, giữ nguyên layout)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302013-753_item391_ca3_phieu01_regression_redacted.png)

---

## [v.3.26.1231.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612312-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (Item #391 · PA 1 · PR #915)

- **Vị trí trên phần mềm (UI HIS):**
  - **Thiết kế & in mọi mẫu EMR có chữ ký bệnh nhân (`<<BNSIGN>>`):** **Tình hình phẫu thuật** → **Giấy cam kết PTTT TT32** (`treat_giay_camket_pt`) và toàn bộ các mẫu có `<<BNSIGN>>` / `<<PATIENTSIGN>>` / `<<VTSIGN>>` / `<<BNNAME>>` / `<<BNTIME>>` trên các phân hệ dùng chung `XtraRPT.dll`, `DH.SignEvolis.dll`, `DH.XML4750.dll`.
- **Mục đích nghiệp vụ:**
  1. **Chuẩn hóa 3 parameter chữ ký bệnh nhân ẩn đồng nhất với `Printer` (Zero-DDL, mọi mẫu có `<<BNSIGN>>`):**
     - `pTenNguoiKyBenhNhan` — Tên người ký (bệnh nhân / thân nhân)
     - `pNgayKyBenhNhan` — Ngày ký của bệnh nhân (`Ngày dd tháng MM năm yyyy`, để trống `""` khi chưa ký trên phiếu EMR — không chèn dấu chấm)
     - `pNgayGioKyBenhNhan` — Ngày giờ ký của bệnh nhân (`dd/MM/yyyy HH:mm:ss`, để trống `""` khi chưa ký)
     - Tự động xuất hiện trong **Field List → Parameters** ngay lần mở Report Designer đầu tiên (kể cả mẫu cũ lưu trong DB chưa khai báo), không ghi đè parameter đã tồn tại, không làm rác báo cáo thống kê thuần túy.
     - **Bảo toàn 100% `[Parameters.loaiqh]`** (lấy từ `current.psdangky.loaiqh`, không bị ghi đè bởi `tennguoiky`).
  2. **Bổ sung marker `<<BNTIME>>` / `<<BNTIME:report>>` / `<<BNTIME:<key>>>`:** Tự lấy font/cỡ chữ/căn lề/màu giống `<<BNNAME>>`, giữ nguyên tiền tố/hậu tố xung quanh (VD: `Ký lúc: <<BNTIME>>`), tự xóa thành `""` khi chưa ký để không lọt chữ marker ra bản in/PDF.
  3. **Khai báo sẵn 3 parameter trên mẫu mặc định Giấy cam kết PTTT TT32** (`xtraGiay_CamKet_PhauThuat`) và **gửi trường JSON tùy chọn `"tennguoiky"`** cho luồng **Ký sau qua QR** (`DH.SignEvolis` → `POST /api/his/phien` & `POST /api/his/phien/{id}/kysau`, tương thích ngược 100% server `dh-benhnhan-ky-go` cũ).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Lưu ý triển khai:** Nếu đơn vị muốn bật lưu `tennguoiky` cho luồng **Ký sau qua QR** trên web/tablet, cần triển khai đồng bộ bản nâng cấp dịch vụ `dh-benhnhan-ky-go` trên server khách hàng.
- **Bảng phiên bản tương thích (DAG 8 repo — Item #391 · PR #915):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 (DLL) | `DH.SignEvolis.dll` | `1.26.1224.0` | `1.26.1231.0` |
  | 1 (DLL) | `XtraRPT.dll` | `3.26.1230.3` | `3.26.1231.0` |
  | 1 (DLL) | `DH.XML4750.dll` | `1.26.1230.0` | `1.26.1231.0` |
  | 2 (EXE) | `Prescription.exe` (`Prescription`) | `3.26.1230.10` | `3.26.1231.0` |
  | 2 (EXE) | `Treatment.exe` (`Treatment`) | `4.26.1230.7` | `4.26.1231.0` |
  | 2 (EXE) | `Diagnose.exe` (`Diagnose`) | `3.26.1230.5` | `3.26.1231.0` |
  | 2 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1231.1` | `3.26.1231.2` |
  | 2 (EXE) | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` | `3.26.1231.0` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- 📦: `[Printer v.3.26.1231.2 | Item #391 | PR #915]` Phát hành đồng bộ EXE tiêu thụ `XtraRPT.dll v.3.26.1231.0`, `DH.SignEvolis.dll v.1.26.1231.0` và `DH.XML4750.dll v.1.26.1231.0` (không sửa mã nguồn C# của EXE).
- 🐛: Qua independent read-only review đã vá triệt để 3 P1: (1) không ghi `pTenNguoiKyBenhNhan` / `pNgayKyBenhNhan` / `pNgayGioKyBenhNhan` vào static `Xtra.htPara` (tránh rò rỉ chéo giữa 2 BN & xung đột kiểu `DateTime`), (2) chọn slot đã ký cho parameter cấp báo cáo trong multi-slot `<<BNSIGN>>`, (3) bảo vệ Phiếu 01/KBCB (`preserveExistingDates`) không ghi đè `"Ngày ..... tháng ..... năm ......"` hoặc timestamp của `Printer`; đồng thời ưu tiên `soleKey` trước `sqlAny` và tách `hasModifiedPdf` khỏi `hasEmbedded`.
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/915
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · tương thích ngược `tennguoiky`, `ptennguoiky`, `<<BNNAME...>>` và `Printer` (Phiếu 01/KBCB).
- 📕: Build Release 0 lỗi + Unit tests `95/95 PASS` + E2E thực địa `dh-his-bridge v3.31.8` (`0% PII`, `6/6` ảnh S3 `HTTP 200`):

![Ca 1 — Report Designer Giấy cam kết PTTT TT32 tự hiện sẵn 3 parameter mới](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612301959-743_capture_e2e-item391-tt32_1798660746917.png)

![Ca 4 — Chưa ký: không lọt chữ <<BNTIME>> hay <<BNNAME>>, giữ nguyên tiền tố Ký lúc:](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302001-746_capture_e2e-item391-tt32_1798660859452.png)

![FormSign — Ký lần đầu với chuỗi quan hệ tùy chỉnh Người thân test (Con)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-747_capture_e2e-item391-tt32_1798660923939.png)

![Ca 2 — Ký lần đầu: nét ký + <<BNNAME>> + Ký lúc: <<BNTIME>> + 3 parameter + loaiqh giữ nguyên](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-748_capture_e2e-item391-tt32_1798660947306.png)

![Đối chiếu side-by-side Ca 4 (Chưa ký) vs Ca 2 (Ký lần đầu)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302012-752_item391_compare_ca4_vs_ca2.png)

![Ca 3 — Hồi quy HospitalPrinter.exe Phiếu 01/KBCB (0% PII, giữ nguyên layout)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302013-753_item391_ca3_phieu01_regression_redacted.png)

## [v.3.26.1231.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612311-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Nhà thuốc (`HospitalPrinter.exe`):** **Quản lý in toa** → **In phiếu KCB** (`FrmInPhieuKCB`) → chọn **Bệnh án Ng.Trú** (`rdoBANT`) hoặc **KCB ngoại trú** (kể cả BANT theo ngày `bant=1` lệch ngày toa, toa xuất viện `toaxv=1`) → bấm **In toa thuốc + Mẫu BHYT** (`btnIn`); hoặc **Xuất bán lẻ** (`FrmXKXuatBL`) → bấm **In** (`btnInan`). Khi bật tùy chọn **`V_BanLe_MoVienPhiKhiIn`** (`1`: Mở & lập chưa lưu, `2`: Tự lập, lưu & hiện VietQR), hệ thống mở thẳng màn hình **Thu phí nhà thuốc [Khóa đúng 1 bệnh nhân]** (`FrmCPhiBenhNhan`).
  - **Viện phí độc lập (`Fees.exe`):** **Thu phí ngoại trú / Nhà thuốc** (`FrmCPhiBenhNhan`) giữ nguyên 100% SQL và hành vi tìm kiếm/chuyển bệnh nhân như trước (không khóa).
- **Mục đích nghiệp vụ:**
  1. **Khắc phục lỗi không tìm thấy bệnh nhân Bệnh án ngoại trú (BANT) khi mở Viện phí nhà thuốc từ Printer (`#74787`):** Trước đây khi chọn **Bệnh án Ng.Trú** (`rdoBANT`), Printer truyền mã bệnh án (`maba`) vào `MaKB`, trong khi 4 hàm lọc/chọn dòng trên `FrmCPhiBenhNhan` chỉ so sánh `makb` khiến lưới rỗng `0/0` và báo lỗi *"Không tìm thấy bệnh nhân/phiếu"*. Bản cập nhật khớp đồng thời cả `makb` và `maba`, tự chọn đúng nhóm đối tượng (`BHYT, Trẻ em` / `Thu phí`) + `Tất cả`, ưu tiên dòng chưa thu (`dathu = 0`) và tự nạp đầy đủ thuốc nhà thuốc chưa thu.
  2. **Tối ưu hiệu năng lọc đúng 1 bệnh nhân ăn index Zero-DDL:** Đẩy bộ lọc 1 BN (`SinglePatientFilterMaBN`, `SinglePatientFilterMaKB`, `SinglePatientFilterIsBanLe`) trực tiếp xuống `GetDsBenhNhan` (`HosFees.DataAccess`), tách riêng nhánh bán lẻ (`xbl`: `0.166 ms / 14 buffers`) và nhánh `xbb` (`0.969 ms / 60 buffers`, `0 Seq Scan` — giảm ~60 lần thời gian và ~424 lần buffers so với `Seq Scan on psdangky` cũ `58.483 ms / 25,457 buffers`), đồng thời cứu triệt để các ca BANT theo ngày (`bant = 1`) có ngày toa thuốc lệch ngày khám (`ngayhd != kb.ngaykcb`) và ca vắt tháng/giao thừa `31/12 → 01/01`.
  3. **Khắc phục truy vấn kiểm tra `madvhd` cho BANT trên `FrmInPhieuKCB`:** Mở rộng điều kiện `WHERE (makb={1} OR maba={1}) AND mabn={2} AND COALESCE(madvhd,'') <> '' LIMIT 1` tại cả nhánh mở Viện phí và chốt chặn `nhathuoc.kiemtradathu = 1`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (không tạo/sửa bảng, cột, index hay function; tương thích PostgreSQL `9.4+`).
- **Bảng phiên bản tương thích (DAG 6 repo):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :--- | :--- |
  | 1 (DAL) | `HosFees.DataAccess.dll` | `3.26.1224.1` | `3.26.1231.0` |
  | 2 (BLL) | `HosFees.BusinessLogic.dll` | `3.26.1222.0` | `3.26.1231.0` |
  | 3 (UI) | `HosFees.dll` | `3.26.1230.0` | `3.26.1231.0` |
  | 4 (EXE) | `Fees.exe` (`Fees`) | `3.26.1230.2` | `3.26.1231.0` |
  | 5 (UI) | `HosPrinter.dll` | `3.26.1230.2` | `3.26.1231.0` |
  | 6 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.7` | `3.26.1231.1` |
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167

---

### Phần 2 — Chi tiết thay đổi

- ✨: `[HosFees.DataAccess]` Bổ sung 3 thuộc tính tách biệt `SinglePatientFilterMaBN`, `SinglePatientFilterMaKB`, `SinglePatientFilterIsBanLe` trên entity `CPhiBenhNhan` (không tái dùng `dsBenhNhan.MaBA` hay `bChiTiet`); tối ưu `GetDsBenhNhan` (nhánh `NgoaiTru && VPNhaThuoc && !bChiTiet`): nhánh `xbl` chạy riêng `filterBanLe` kèm `ct.makh = :sp_makb` (ăn `chungtu_idx_fees` + `pshdxn_idx3`), nhánh `xbb` bỏ `filterBanLe` và lọc trực tiếp `dk.mabn = :sp_mabn AND (dk.makb = :sp_makb OR dk.maba/nt.maba = :sp_makb)` trên cả Branch 1 & Branch 2 (`0 Seq Scan`, bỏ lọc ngày/tháng trên nhánh định danh 1 BN để cứu ca `bant=1` lệch ngày `ngayhd != kb.ngaykcb` và giao thừa `31/12 → 01/01`). Khi `SinglePatientFilterMaBN` rỗng (`Fees.exe` độc lập), giữ nguyên 100% SQL cũ.
- 🐛: `[HosFees]` Cập nhật đồng bộ 4 hàm trong `FrmCPhiBenhNhan.NhaThuocBridge.cs` (`IsLockedPatientMatch`, `IsCurrentBenhNhanGridRowLockedMatch`, `PruneDsBenhNhanToLockedPatient`, `SelectTargetBenhNhanRow`) khớp cả `makb` và `maba` (đọc an toàn từ `DataRowView` fallback `GridEXRow.Cells`, ưu tiên dòng `dathu == 0` khi nhiều lượt trùng `maba`), đồng thời gán/reset sạch 3 cờ `SinglePatientFilter*` ở `ExecuteNhaThuocOpenRequest`, `ResetNhaThuocCachedState`, `ClearSinglePatientLockForCacheReset` và `finally` của `loadDSBenhNhan` (bảo toàn 100% Warm Cache `xbl → BANT → xbb` & `Fees.exe` độc lập).
- 🐛: `[HosPrinter]` Sửa 2 câu truy vấn kiểm tra `madvhd` tại `FrmInPhieuKCB.cs:703,760` sang `WHERE (makb={1} OR maba={1}) AND mabn={2} AND COALESCE(madvhd,'') <> '' LIMIT 1` để hỗ trợ chính xác BANT/toaxv=1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/914
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`). `EXPLAIN (ANALYZE, BUFFERS)` đa DB (`binh_vienydhdt_2026n_new` PG 11.5: `0.969 ms / 60 buf` cho `xbb`, `0.166 ms / 14 buf` cho `xbl`; `binh_bvq12` PG 11.19 11 GB: `4.353 ms / 0 Seq Scan`; `duc_so10_script` PG 9.4.26: PASS 100%).
- 📕: Kiểm thử E2E WinForms trên DB clone cách ly `tmp_repro_yc1167_bant_74787` (`eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `10/10` ảnh S3 `HTTP 200`):

![Đối chiếu TRƯỚC / SAU sửa BANT mở Viện phí nhà thuốc từ Printer (YEUCAU#1167 PA 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612301958-1542_e2e-yc1167-pa2-00-compare-before-after.png)

![Case 1 (TRƯỚC sửa v.3.26.1230.2): BANT 2026005379/N2026152108 lưới rỗng 0/0 và cảnh báo Không tìm thấy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301938-1526_e2e-yc1167-pa2-01-before-bant-not-found.png)

![Case 2A (SAU sửa — Mode 1): Tự khớp 1/1 dòng BANT BHYT + nạp đủ AC07+AC10 = 75,792 đ, dừng chờ Lưu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301945-1527_e2e-yc1167-pa2-02-after-mode1-ready.png)

![Case 2A (SAU sửa — Mode 1 đã Lưu + VietQR): Số CT NC3.00001/12 = 75,792 đ, makb=2612006870, 0 -TEMP](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301947-1531_e2e-yc1167-pa2-03-after-mode1-saved-qr.png)

![Case 2B (SAU sửa — Mode 2): 1 chạm tự mở → nạp → Lưu NC3.00002/12 → ShowQR polling 2.5s](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301949-1536_e2e-yc1167-pa2-04-after-mode2-autosave-qr.png)

![Case 3 (Warm Cache 1/3 — Bán lẻ xbl): BLNB7.00001/1226 ăn index chungtu_idx_fees + pshdxn_idx3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301952-1538_e2e-yc1167-pa2-05a-xbl.png)

![Case 3 (Warm Cache 2/3 — BANT Thu phí): 2026005126/N2026151830 sạch state xbl, tự khớp 1/1 dòng Thu phí](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301954-1539_e2e-yc1167-pa2-05b-bant-thuphi.png)

![Case 3 (Biên — BANT bant=1 lệch ngày toa 20 ngày): 2026001220 ngayhd=01/12 != ngayvv=21/12 nạp đủ 11/11 thuốc](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301955-1540_e2e-yc1167-pa2-06-bant1-date-mismatch.png)

![Case 3 (Warm Cache 3/3 — Ngoại trú thường xbb): 2026005427/2612006960 sạch state Warm Cache, khóa đúng 1/1 BN](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301957-1541_e2e-yc1167-pa2-05c-xbb-ngoaitru.png)

![Case 3F (Hồi quy — Fees.exe độc lập): Không khóa lưới, giữ nguyên 100% SQL và tìm kiếm bình thường](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301952-1537_e2e-yc1167-pa2-07-fees-standalone-unlocked.png)

## [v.3.26.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612310-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Nhà thuốc (`HospitalPrinter.exe`):** **Quản lý in toa** → **In phiếu KCB** (`FrmInPhieuKCB`) → chọn **Bệnh án Ng.Trú** (`rdoBANT`) hoặc **KCB ngoại trú** (kể cả BANT theo ngày `bant=1` lệch ngày toa, toa xuất viện `toaxv=1`) → bấm **In toa thuốc + Mẫu BHYT** (`btnIn`); hoặc **Xuất bán lẻ** (`FrmXKXuatBL`) → bấm **In** (`btnInan`). Khi bật tùy chọn **`V_BanLe_MoVienPhiKhiIn`** (`1`: Mở & lập chưa lưu, `2`: Tự lập, lưu & hiện VietQR), hệ thống mở thẳng màn hình **Thu phí nhà thuốc [Khóa đúng 1 bệnh nhân]** (`FrmCPhiBenhNhan`).
  - **Viện phí độc lập (`Fees.exe`):** **Thu phí ngoại trú / Nhà thuốc** (`FrmCPhiBenhNhan`) giữ nguyên 100% SQL và hành vi tìm kiếm/chuyển bệnh nhân như trước (không khóa).
- **Mục đích nghiệp vụ:**
  1. **Khắc phục lỗi không tìm thấy bệnh nhân Bệnh án ngoại trú (BANT) khi mở Viện phí nhà thuốc từ Printer (`#74787`):** Trước đây khi chọn **Bệnh án Ng.Trú** (`rdoBANT`), Printer truyền mã bệnh án (`maba`) vào `MaKB`, trong khi 4 hàm lọc/chọn dòng trên `FrmCPhiBenhNhan` chỉ so sánh `makb` khiến lưới rỗng `0/0` và báo lỗi *"Không tìm thấy bệnh nhân/phiếu"*. Bản cập nhật khớp đồng thời cả `makb` và `maba`, tự chọn đúng nhóm đối tượng (`BHYT, Trẻ em` / `Thu phí`) + `Tất cả`, ưu tiên dòng chưa thu (`dathu = 0`) và tự nạp đầy đủ thuốc nhà thuốc chưa thu.
  2. **Tối ưu hiệu năng lọc đúng 1 bệnh nhân ăn index Zero-DDL:** Đẩy bộ lọc 1 BN (`SinglePatientFilterMaBN`, `SinglePatientFilterMaKB`, `SinglePatientFilterIsBanLe`) trực tiếp xuống `GetDsBenhNhan` (`HosFees.DataAccess`), tách riêng nhánh bán lẻ (`xbl`: `0.166 ms / 14 buffers`) và nhánh `xbb` (`0.969 ms / 60 buffers`, `0 Seq Scan` — giảm ~60 lần thời gian và ~424 lần buffers so với `Seq Scan on psdangky` cũ `58.483 ms / 25,457 buffers`), đồng thời cứu triệt để các ca BANT theo ngày (`bant = 1`) có ngày toa thuốc lệch ngày khám (`ngayhd != kb.ngaykcb`) và ca vắt tháng/giao thừa `31/12 → 01/01`.
  3. **Khắc phục truy vấn kiểm tra `madvhd` cho BANT trên `FrmInPhieuKCB`:** Mở rộng điều kiện `WHERE (makb={1} OR maba={1}) AND mabn={2} AND COALESCE(madvhd,'') <> '' LIMIT 1` tại cả nhánh mở Viện phí và chốt chặn `nhathuoc.kiemtradathu = 1`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (không tạo/sửa bảng, cột, index hay function; tương thích PostgreSQL `9.4+`).
- **Bảng phiên bản tương thích (DAG 6 repo):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :--- | :--- |
  | 1 (DAL) | `HosFees.DataAccess.dll` | `3.26.1224.1` | `3.26.1231.0` |
  | 2 (BLL) | `HosFees.BusinessLogic.dll` | `3.26.1222.0` | `3.26.1231.0` |
  | 3 (UI) | `HosFees.dll` | `3.26.1230.0` | `3.26.1231.0` |
  | 4 (EXE) | `Fees.exe` (`Fees`) | `3.26.1230.2` | `3.26.1231.0` |
  | 5 (UI) | `HosPrinter.dll` | `3.26.1230.2` | `3.26.1231.0` |
  | 6 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.7` | `3.26.1231.0` |
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167

---

### Phần 2 — Chi tiết thay đổi

- ✨: `[HosFees.DataAccess]` Bổ sung 3 thuộc tính tách biệt `SinglePatientFilterMaBN`, `SinglePatientFilterMaKB`, `SinglePatientFilterIsBanLe` trên entity `CPhiBenhNhan` (không tái dùng `dsBenhNhan.MaBA` hay `bChiTiet`); tối ưu `GetDsBenhNhan` (nhánh `NgoaiTru && VPNhaThuoc && !bChiTiet`): nhánh `xbl` chạy riêng `filterBanLe` kèm `ct.makh = :sp_makb` (ăn `chungtu_idx_fees` + `pshdxn_idx3`), nhánh `xbb` bỏ `filterBanLe` và lọc trực tiếp `dk.mabn = :sp_mabn AND (dk.makb = :sp_makb OR dk.maba/nt.maba = :sp_makb)` trên cả Branch 1 & Branch 2 (`0 Seq Scan`, bỏ lọc ngày/tháng trên nhánh định danh 1 BN để cứu ca `bant=1` lệch ngày `ngayhd != kb.ngaykcb` và giao thừa `31/12 → 01/01`). Khi `SinglePatientFilterMaBN` rỗng (`Fees.exe` độc lập), giữ nguyên 100% SQL cũ.
- 🐛: `[HosFees]` Cập nhật đồng bộ 4 hàm trong `FrmCPhiBenhNhan.NhaThuocBridge.cs` (`IsLockedPatientMatch`, `IsCurrentBenhNhanGridRowLockedMatch`, `PruneDsBenhNhanToLockedPatient`, `SelectTargetBenhNhanRow`) khớp cả `makb` và `maba` (đọc an toàn từ `DataRowView` fallback `GridEXRow.Cells`, ưu tiên dòng `dathu == 0` khi nhiều lượt trùng `maba`), đồng thời gán/reset sạch 3 cờ `SinglePatientFilter*` ở `ExecuteNhaThuocOpenRequest`, `ResetNhaThuocCachedState`, `ClearSinglePatientLockForCacheReset` và `finally` của `loadDSBenhNhan` (bảo toàn 100% Warm Cache `xbl → BANT → xbb` & `Fees.exe` độc lập).
- 🐛: `[HosPrinter]` Sửa 2 câu truy vấn kiểm tra `madvhd` tại `FrmInPhieuKCB.cs:703,760` sang `WHERE (makb={1} OR maba={1}) AND mabn={2} AND COALESCE(madvhd,'') <> '' LIMIT 1` để hỗ trợ chính xác BANT/toaxv=1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/914
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`). `EXPLAIN (ANALYZE, BUFFERS)` đa DB (`binh_vienydhdt_2026n_new` PG 11.5: `0.969 ms / 60 buf` cho `xbb`, `0.166 ms / 14 buf` cho `xbl`; `binh_bvq12` PG 11.19 11 GB: `4.353 ms / 0 Seq Scan`; `duc_so10_script` PG 9.4.26: PASS 100%).
- 📕: Kiểm thử E2E WinForms trên DB clone cách ly `tmp_repro_yc1167_bant_74787` (`eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `10/10` ảnh S3 `HTTP 200`):

![Đối chiếu TRƯỚC / SAU sửa BANT mở Viện phí nhà thuốc từ Printer (YEUCAU#1167 PA 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612301958-1542_e2e-yc1167-pa2-00-compare-before-after.png)

![Case 1 (TRƯỚC sửa v.3.26.1230.2): BANT 2026005379/N2026152108 lưới rỗng 0/0 và cảnh báo Không tìm thấy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301938-1526_e2e-yc1167-pa2-01-before-bant-not-found.png)

![Case 2A (SAU sửa — Mode 1): Tự khớp 1/1 dòng BANT BHYT + nạp đủ AC07+AC10 = 75,792 đ, dừng chờ Lưu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301945-1527_e2e-yc1167-pa2-02-after-mode1-ready.png)

![Case 2A (SAU sửa — Mode 1 đã Lưu + VietQR): Số CT NC3.00001/12 = 75,792 đ, makb=2612006870, 0 -TEMP](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301947-1531_e2e-yc1167-pa2-03-after-mode1-saved-qr.png)

![Case 2B (SAU sửa — Mode 2): 1 chạm tự mở → nạp → Lưu NC3.00002/12 → ShowQR polling 2.5s](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301949-1536_e2e-yc1167-pa2-04-after-mode2-autosave-qr.png)

![Case 3 (Warm Cache 1/3 — Bán lẻ xbl): BLNB7.00001/1226 ăn index chungtu_idx_fees + pshdxn_idx3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301952-1538_e2e-yc1167-pa2-05a-xbl.png)

![Case 3 (Warm Cache 2/3 — BANT Thu phí): 2026005126/N2026151830 sạch state xbl, tự khớp 1/1 dòng Thu phí](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301954-1539_e2e-yc1167-pa2-05b-bant-thuphi.png)

![Case 3 (Biên — BANT bant=1 lệch ngày toa 20 ngày): 2026001220 ngayhd=01/12 != ngayvv=21/12 nạp đủ 11/11 thuốc](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301955-1540_e2e-yc1167-pa2-06-bant1-date-mismatch.png)

![Case 3 (Warm Cache 3/3 — Ngoại trú thường xbb): 2026005427/2612006960 sạch state Warm Cache, khóa đúng 1/1 BN](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301957-1541_e2e-yc1167-pa2-05c-xbb-ngoaitru.png)

![Case 3F (Hồi quy — Fees.exe độc lập): Không khóa lưới, giữ nguyên 100% SQL và tìm kiếm bình thường](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612301952-1537_e2e-yc1167-pa2-07-fees-standalone-unlocked.png)

## [v.3.26.1230.7]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612307-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612307-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612307-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Khám bệnh / Bệnh án ngoại trú (Hồ sơ EMR):** `Prescription.exe` → **Khám bệnh** (`FrmKhamBenh`) → Tab **Bệnh án ngày (Hồ sơ EMR)** → `Chung (20)` → **Phiếu khám bệnh vào viện** (`Prescription_BANTChung`) → Tab **Trang in / Ký số** (và toàn bộ các phân hệ in/ký số dùng chung thư viện lõi `XtraRPT.dll`: `HospitalPrinter.exe`, `Treatment.exe`, `Diagnose.exe`, `DH.Laboratory.exe`).
- **Mục đích nghiệp vụ:**
  1. **Hết báo động giả xung đột mẫu đa vai trò (`<<SIGN:1:044>>`):** Khi mẫu in hợp lệ có sẵn ô ký phục vụ người ký hiện tại (khớp trực tiếp `manv` hoặc ô động `[Parameters.*]` / `[Field]` / `DataBindings` hoặc ô tĩnh `<<SIGN>>` / `<<SIGN:n>>`), hệ thống không còn báo xung đột giả với các ô cố định vai trò khác (như ô Giám đốc `<<SIGN:1:044>>` đặt cạnh ô động Bác sĩ `<<SIGN:1:[Parameters.manv_bacsi]>>`). Vẫn bảo toàn 100% cảnh báo thật (`TOLAPTRINH#244`) khi mẫu *chỉ* có marker hardcode khác người ký, và giữ nguyên chốt chặn cứng marker đánh giá rỗng `<<SIGN:n:>>` (`PR #901`).
  2. **Ẩn modal cảnh báo khi mới mở tab xem trước nhúng:** Không bật hộp thoại cảnh báo chặn ngang lúc người dùng mới chuyển tab **Trang in / Ký số** (`EmbeddedMode`); chỉ kiểm tra và cảnh báo xung đột thật đúng thời điểm người dùng bấm **Ký số** (chống lặp 2 lần ở chế độ non-embedded, không chặn cứng luồng ký 3 tầng DH-EMR).
  3. **Hiển thị sắc nét `[‹‹SIGN:1:044››]` trên hộp thoại cảnh báo:** Chuẩn hóa chuỗi hiển thị bằng `EscapeXMsgBoxText` tương thích DevExpress v17.1 `XFrmMsgBox` (`AllowHtmlString=true`, `UseMnemonic=true`), hết lỗi hiện `[lt;lt;SIGN:1:044gt;gt;]`.
- **Yêu cầu CSDL & mẫu in:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột, index hay hàm SQL) · **`0%` sửa `.repx`**.
- **Lưu ý triển khai cho đơn vị `77154`:** Đơn vị xác nhận lại nghiệp vụ mẫu **Phiếu khám bệnh vào viện** (`Prescription_BANTChung`) có cần Giám đốc (`044`) ký cùng Bác sĩ không và kiểm tra tham số **`EMR_KY_THEO_QUY_TRINH`** trên dịch vụ ký số (khi đặt `false`, dịch vụ ký số tự ký cả CTS Giám đốc `044` nếu cả 2 tài khoản đều có CTS hoạt động).
- **Bảng phiên bản tương thích (DAG 6 repo):**
  | Tầng | Module | Phiên bản |
  | :---: | :--- | :--- |
  | DLL | `XtraRPT.dll` | `3.26.1230.3` |
  | EXE | `Prescription.exe` (`Prescription`) | `3.26.1230.8` |
  | EXE | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.7` |
  | EXE | `Treatment.exe` (`Treatment`) | `4.26.1230.7` |
  | EXE | `Diagnose.exe` (`Diagnose`) | `3.26.1230.4` |
  | EXE | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- ✨: Nâng cấp `PrintSignSignerResolver.FindConflictingHardcodedSignMarkers` (`XtraRPT/PrintSign/PrintSignSignerResolver.cs`) hỗ trợ quét đủ `XRLabel` / `XRTableCell` / `XRSubreport` (bỏ qua control ẩn tĩnh `Visible=false`), `DataBindings` / `ExpressionBindings`, phân tích chuẩn `:Chức danh`, unwrap `{{manv}}`, bỏ qua `<<SIGN:QR>>` và không để marker rỗng `<<SIGN:1:>>` che lấp xung đột thật; bổ sung overload `(XtraReport, IEnumerable<string>)` & `BuildHardcodedConflictWarningMessage` (giữ nguyên chữ ký public `(XtraReport, string)` tương thích ngược ABI 100%).
- 🐛: Điều chỉnh `Xtra._ShowPdfSignVerificationForm` (`XtraRPT/ClsXtraRPT.SignVerification.cs`) không bật modal `XMsgBox.Warn` khi nạp xem trước nhúng (`option.EmbeddedMode` / `IsPreviewTabSwitch`), chuyển kiểm tra xung đột thật sang thời điểm bấm **Ký số** (`thucHienKySoAction` / trước `CallSignAPI`) với cờ `hasWarnedHardcodedConflict` chống lặp 2 lần, chuẩn hóa `taikhoan → manv` cho `dicSignManv` qua `GetManvByTaikhoanlv`, và chọn top-level owner form an toàn cho form nhúng.
- 🐛: Chuẩn hóa escape chuỗi cảnh báo trên `XFrmMsgBox` bằng `EscapeXMsgBoxText` (`<` → `‹`, `>` → `›`, `&` → `&&`) tại `BuildHardcodedConflictWarningMessage` và 3 vị trí chặn marker rỗng trong `XtraRPT/ClsXtraRPT.chukyso.cs` giúp hiển thị sắc nét `[‹‹SIGN:1:044››]` trên DevExpress v17.1.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/312
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/911
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · `0%` sửa `.repx` · bảo toàn kiến trúc 3 tầng DH-EMR (không ghi đè `vt.MaNv`, không chặn cứng cục bộ sau khi đóng cảnh báo).
- 📕: Kiểm thử Release DLL `10/10 PASS` + E2E WinForms thực địa `0% PII` (4 ảnh S3 `HTTP 200`):

![Mẫu thật 77154 — Chuyển tab Trang in / Ký số (0 popup cảnh báo giả)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1521_item387_e2e_a_preview_0popup_v2.png)

![Mẫu thật 77154 — Bấm Ký số (0 popup xung đột giả, đi thẳng CallSignAPI)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1522_item387_e2e_a_click_kyso_no_conflict.png)

![Giả lập TOLAPTRINH#244 (chỉ 1 ô hardcode 044) — Tab Trang in / Ký số (0 modal lúc xem trước)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1523_item387_e2e_b_preview_0popup_clean.png)

![Giả lập TOLAPTRINH#244 — Bấm Ký số (hiển thị sắc nét cảnh báo [‹‹SIGN:1:044››])](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301247-item387_e2e_b2_clean.png)

## [v.3.26.1230.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612306-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612306-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612306-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Cấu hình bật/tắt Option:** `DHG.Hospital Printer` (`HospitalPrinter.exe`) hoặc `HospitalAdmin.exe` → **Hệ thống → Tùy chọn sử dụng module Printer** (`XFrmOptionPrinter`) → Tab **Cấu hình chung** → Nhóm **Bảng kê → Kê toa tổng hợp: Lọc Nhân viên thu & Menu in mẫu tự thiết kế động (YEUCAU#1170)** (có link mở thẳng bài Wiki hướng dẫn ngay bên dưới Option, bấm được cả ở chế độ Xem).
  - **Màn hình nghiệp vụ:** `DHG.Hospital Printer` → **Bảng kê → Kê toa tổng hợp** (`FrmTKXuatKhamBenh`, Tab 1: *Theo hóa đơn*, *Theo sản phẩm*, *Theo sản phẩm chi tiết*).
- **Mục đích nghiệp vụ (`YEUCAU#1170` · `PR #910`):**
  1. **Option bật/tắt an toàn — Mặc định TẮT (`0`):** Key JSON `V_KeToaTongHop_LocNVThuVaMauInDong` trong `current.coderun` (`code = 'printer_option'`). Khi TẮT (mặc định), giữ nguyên **100%** giao diện & mẫu in Crystal hiện tại.
  2. **Bộ lọc Nhân viên thu dùng `LEFT JOIN LATERAL` + Lọc `Chưa lập phiếu thu` + Dấu hiệu nhận biết:** Không làm mất thuốc/hóa đơn chưa thu tiền hay lệch tổng tiền; bảo toàn trọn nhóm BANT (join theo `tc.soct = a.soctvp AND tc.mabn = a.mabn AND coalesce(tc.xoa, 0) = 0`, tuyệt đối không join `tc.makb = a.makh`); dropdown đa chọn chỉ nạp tài khoản phát sinh phiếu thu thực tế trong kỳ (`< 15 ms`), kèm mục **`Chưa lập phiếu thu`** (`__CHUA_LAP_PT__`), không bị khóa ở radio `Chưa in`; tô nền vàng nhạt & hiện cột `NV thu`, `Tên NV thu`, `Số PT`, `SL/TT chưa lập PT`, `Trạng thái PT` (`Đã lập PT` / `Thiếu PT` / `Chưa lập PT`) trên cả 3 tab lưới; bỏ dead join `x` & lọc ngày SARGable giúp tốc độ `Cả tháng` giảm từ `2,479 ms` xuống **`172.99 ms`** (**14.3× nhanh hơn**).
  3. **Đa mẫu in tự thiết kế động (`XtraRPT`):** Tái dùng `ReportDynamicMenuHelper` + `FrmCauHinhMauIn` (`0` thay đổi `XtraRPT.dll`) gắn vào mũi tên **`In ▾`** với 3 `baseReportKey` tách biệt (`Printer_BK_KeToaTongHop_SP`, `Printer_BK_KeToaTongHop_HD`, `Printer_BK_KeToaTongHop_SPCT`). Click trực tiếp nút **`In`** vẫn mở Crystal cũ; `In ▾` hỗ trợ thêm không giới hạn mẫu tùy chỉnh, đổi tên menu, mở End-User Designer (sửa tiêu đề, bỏ cột `0`, căn lề, chữ ký), WYSIWYG 100% theo dòng đang lọc trên lưới, 0% trắng trang lần mở đầu.
- **Cách bật nhanh cho bệnh viện có nhu cầu:**
  1. Cập nhật đồng bộ đủ 4 module theo bảng phiên bản bên dưới.
  2. Vào **Hệ thống → Tùy chọn sử dụng module Printer** → Tab **Cấu hình chung** → bấm **Chỉnh** → chọn **`Bật lọc Nhân viên thu và menu In mẫu tự thiết kế động (Kê toa tổng hợp)`** → bấm **Lưu**.
  3. Mở lại **Bảng kê → Kê toa tổng hợp**, dùng bộ lọc **Chọn NV thu** và bấm mũi tên **`In ▾ → Cấu hình / Thêm mẫu in tự thiết kế...`** (tài khoản quản trị) để thêm/nhập nhanh các file `.repx` đính kèm bên dưới.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — tương thích PostgreSQL `9.4+`, không thêm bảng, cột, index hay chạy script nâng cấp.
- **Tài liệu hướng dẫn (Wiki):** [Hướng dẫn lọc NV thu & cấu hình mẫu in động Kê toa tổng hợp (YEUCAU#1170)](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Ke-toa-tong-hop-NV-thu-Mau-in-dong-YEUCAU-1170)
- **Bảng phiên bản DLL/EXE tương thích (DAG 4 repo — `YEUCAU#1170` · `PR #910`):**

| Tầng | Module | Tập tin | Phiên bản cũ (GH) | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.Entity` | `OTH.Entity.dll` | `1.26.1230.2` | **`1.26.1230.3`** |
| 2 | `OTH.XForms.v.1.0` | `OTH.XForms.v.1.0.dll` | `1.26.1230.2` | **`1.26.1230.3`** |
| 3 | `HosPrinter.BangKe` | `HosPrinter.BangKe.dll` | `3.26.1230.0` | **`3.26.1230.1`** |
| 4 | `Printer` | `HospitalPrinter.exe` | `3.26.1230.5` | **`3.26.1230.6`** |

- **Danh sách đầy đủ 5 file mẫu `.repx` sẵn sàng triển khai nhanh (S3 `0% PII`, đã kiểm tra `LoadLayoutFromXml` & `HTTP 200`):**
  *(Cách nhập nhanh cho triển khai: mở `Kê toa tổng hợp` → chọn đúng Tab tương ứng → bấm **`In ▾ → Cấu hình / Thêm mẫu in tự thiết kế...`** → tạo/chọn mẫu → bấm **`Thiết kế mẫu`** → trên thanh công cụ Designer chọn **`Load from file`** → chọn file `.repx` vừa tải → bấm **`Save`**.)*

| STT | Tên file `.repx` | `baseReportKey` / Tab áp dụng | Mô tả mẫu in | Dung lượng | Link tải S3 (`HTTP 200`) |
| :-: | :--- | :--- | :--- | --: | :--- |
| 1 | `XRptTKXuatKhamBenhSP_MacDinh.repx` | `Printer_BK_KeToaTongHop_SP` (*Theo sản phẩm*) | Mẫu chuẩn A4 ngang đầy đủ 17 cột (BHYT, TE, MP, Thu phí, Cộng, TT Chưa PT, Trạng thái PT) | `24,553 B` | [Tải XRptTKXuatKhamBenhSP_MacDinh.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSP_MacDinh.repx) |
| 2 | `XRptTKXuatKhamBenhHD_MacDinh.repx` | `Printer_BK_KeToaTongHop_HD` (*Theo hóa đơn*) | Mẫu chuẩn A4 ngang theo hóa đơn (gồm nhóm Xuất + Loại toa, NV in, NV thu, Trạng thái PT) | `18,029 B` | [Tải XRptTKXuatKhamBenhHD_MacDinh.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhHD_MacDinh.repx) |
| 3 | `XRptTKXuatKhamBenhSPCT_MacDinh.repx` | `Printer_BK_KeToaTongHop_SPCT` (*Theo SP chi tiết*) | Mẫu chuẩn A4 ngang giữ trọn chi tiết Số HĐ, Ngày HĐ, Mã BN/KH, Tiền HĐ, Số PT, NV thu, Trạng thái PT | `17,877 B` | [Tải XRptTKXuatKhamBenhSPCT_MacDinh.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSPCT_MacDinh.repx) |
| 4 | `XRptTKXuatKhamBenhSP_A4BoCot0.repx` | `Printer_BK_KeToaTongHop_SP` (*Theo sản phẩm — tùy chỉnh Nhà thuốc*) | Mẫu A4 Nhà thuốc gọn 11 cột đã sửa tiêu đề & **xóa 6 cột `0`** (`SL/TT BHYT`, `SL/TT TE`, `SL/TT MP`), giữ đủ `Thu phí`, `Cộng`, `TT Chưa PT`, `Trạng thái PT` (khớp video E2E) | `17,565 B` | [Tải XRptTKXuatKhamBenhSP_A4BoCot0.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSP_A4BoCot0.repx) |
| 5 | `XRptTKXuatKhamBenhSP_DoiSoatNVThu.repx` | `Printer_BK_KeToaTongHop_SP` (*Theo sản phẩm — tùy chỉnh Đối soát NV thu*) | Mẫu mở rộng đối soát theo NV thu tạo từ mẫu chuẩn Theo sản phẩm (khớp mẫu thứ 2 trong video E2E, giữ đủ cột `TT Chưa PT` & `Trạng thái PT`) | `24,553 B` | [Tải XRptTKXuatKhamBenhSP_DoiSoatNVThu.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSP_DoiSoatNVThu.repx) |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [YEUCAU#1170 | PR #910 | Printer] Đóng gói phát hành HospitalPrinter.exe đồng bộ chuỗi 3 DLL mới (OTH.Entity v1.26.1230.3, OTH.XForms.v.1.0 v1.26.1230.3, HosPrinter.BangKe v3.26.1230.1): bật/tắt Option an toàn mặc định TẮT (0) + hyperlink Wiki ngay cạnh Option, bộ lọc Nhân viên thu LEFT JOIN + Chưa lập phiếu thu + đánh dấu vàng nhạt trên cả 3 tab Kê toa tổng hợp, và menu đa mẫu in tự thiết kế động XtraRPT (kèm bộ 5 file .repx triển khai nhanh).
- 🐛: [YEUCAU#1170 | PR #910 | Printer] Bảo toàn 100% giao diện & mẫu in Crystal khi Option TẮT (0), tối ưu tốc độ Kê toa tổng hợp Cả tháng từ 2,479 ms xuống 172.99 ms (Zero-DDL, PG 9.4+), bảo toàn trọn 59 dòng BANT và giữ nguyên BuildXblDaInCondition (YEUCAU#1162).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1170
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`, không tạo/sửa bảng, cột, index; dùng sẵn `current.coderun['printer_option']` và `current.xtrareports`). `EXPLAIN (ANALYZE, BUFFERS)` trên `db_vienydhdt_122026:5433` (PG `11.5`, `mabvbh=79426`): `SP_XuatKhamBenh` Cả tháng `12/2026` kho `13` đạt **`172.99 ms`** (giảm 14.3× từ `2,479 ms`), lọc `NV thu = admin` `87.32 ms`, lọc `Chưa lập phiếu thu` `75.40 ms`; `HD_XuatKhamBenh` 1 ngày `14.04 ms` (`Index Scan pshdxn_idx2` + `Index Only Scan thuchi_idx_fees`), Cả tháng `110.56 ms`; `GetDsNhanVienThu` `11.15 ms`; cross-check PG `9.4.26` (`192.168.50.79:5436`) đạt `42 ms`, `0` lỗi cú pháp/`42703`/`42P01`.
- 📕: E2E WinForms MCP (`dh-his-bridge`) PASS toàn bộ Case 1, 2a–2f, 3 (`uiThreadExceptionCount = 0`), review độc lập chỉ-đọc đã vá dứt điểm toàn bộ `2 P1` + `4 P2`, `0% PII`, toàn bộ **1 video MP4 + 21/21 ảnh S3 + 5/5 file `.repx` đã xác thực `HTTP 200`**:
  - 🎬 **Video E2E có overlay (`yc1170_e2e_demo.mp4` · 2.58 MB):** [Xem/Tải video E2E](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1170/202612301119-yc1170_e2e_demo.mp4)
  - 📄 **Bộ 5 file `.repx` S3 triển khai nhanh:**
    - [XRptTKXuatKhamBenhSP_MacDinh.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSP_MacDinh.repx)
    - [XRptTKXuatKhamBenhHD_MacDinh.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhHD_MacDinh.repx)
    - [XRptTKXuatKhamBenhSPCT_MacDinh.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSPCT_MacDinh.repx)
    - [XRptTKXuatKhamBenhSP_A4BoCot0.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSP_A4BoCot0.repx)
    - [XRptTKXuatKhamBenhSP_DoiSoatNVThu.repx](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301204-XRptTKXuatKhamBenhSP_DoiSoatNVThu.repx)
  - 🖼️ **21/21 ảnh kiểm chứng E2E (`0% PII`):**
    1. ![Case 1 — Option TẮT + Hyperlink Wiki](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301106-1491_yc1170_case1_option_off.png)
    2. ![Case 1 — Kê toa tổng hợp khi Option TẮT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301107-1492_yc1170_case1_kttonghop_off.png)
    3. ![Case 2 — Bật Option trên XFrmOptionPrinter](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301108-1494_yc1170_case2_option_on.png)
    4. ![Case 2a — Option BẬT LEFT JOIN Tab Theo hóa đơn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301108-1495_yc1170_case2a_hd_all.png)
    5. ![Case 2a — Option BẬT LEFT JOIN Tab Theo sản phẩm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301108-1496_yc1170_case2a_sp_all.png)
    6. ![Case 2a — Option BẬT LEFT JOIN Tab Theo SP chi tiết](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301108-1497_yc1170_case2a_spct_all.png)
    7. ![Case 2b — Lọc Chưa lập phiếu thu (3 HĐ vàng nhạt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301109-1499_yc1170_case2b_chua_lap_pt_expanded.png)
    8. ![Case 2c — Lọc NV thu = admin (348 HĐ)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301109-1500_yc1170_case2c_hd_admin.png)
    9. ![Case 2d — Kết hợp NV in = vdtrong AND NV thu = admin (250 HĐ)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301111-1501_capture_qa-yc1170-03_1798629081926.png)
    10. ![Case 2e — Preview lần đầu mẫu mặc định Theo sản phẩm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301111-1502_yc1170_case2e_default_sp_preview.png)
    11. ![Case 2e — FrmCauHinhMauIn thêm 2 mẫu tùy chỉnh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301112-1503_capture_qa-yc1170-03_1798629144472.png)
    12. ![Case 2e — XRDesignForm sửa tiêu đề và bỏ 6 cột 0](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301115-1504_yc1170_case2e_xr_designer_edited.png)
    13. ![Case 2e — Dropdown In hiện đủ 2 mẫu động sau khi mở lại form](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301116-1505_yc1170_case2e_dropdown_2mau.png)
    14. ![Case 2e — Preview Mẫu A4 Nhà thuốc bỏ cột 0](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301117-1506_yc1170_case2e_custom_sp_preview.png)
    15. ![Case 2e — Preview mẫu động Tab Theo SP chi tiết](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301120-1511_yc1170_case2e_spct_preview.png)
    16. ![Case 2e — Preview mẫu động Tab Theo hóa đơn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301136-1517_yc1170_case2e_hd_preview_v2.png)
    17. ![Case 2e — FrmCauHinhMauIn sau khi xóa mẫu phụ](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301118-1509_capture_qa-yc1170-03_1798629498023.png)
    18. ![Case 2f — WYSIWYG lọc Mshh AC11 in đúng 2 dòng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301117-1507_yc1170_case2f_wysiwyg.png)
    19. ![Case 3 — BANT Cả tháng + NV thu admin](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301121-1514_capture_qa-yc1170-03_1798629711124.png)
    20. ![Case 3 — Chưa in + NV thu admin](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301122-1515_capture_qa-yc1170-03_1798629733151.png)
    21. ![Case 3 — Kho 14 Kho Dược BHYT (Đã lập PT / Thiếu PT / Chưa lập PT)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1170/202612301123-1516_capture_qa-yc1170-03_1798629823365.png)

## [v.3.26.1230.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612305-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612305-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612305-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **In phiếu KCB / Bảng kê chi phí 01/KBCB & Mở khóa chứng từ:** `HospitalPrinter.exe` → **In phiếu KCB** (`FrmInPhieuKCB` — menu in lại / ký số / **Mở khóa chứng từ** / **Hủy ký số Phiếu 01**), **Khám bệnh** / **Điều trị** / **CLS** dùng chung thư viện `XtraRPT.dll`, `DH.ChuKySo.dll`, `OTH.dll`, `OTH.XForms.dll`, `HosPrinter.dll`.
  - **Giấy ra viện Bệnh án ngoại trú (BANT):** `Prescription.exe` → **Khám bệnh / Bệnh án ngoại trú** (`FrmTKBANTChung`, `FrmTKBANTPHCN`, `FrmTKBANTRHM`, `FrmTKBANTYHCT`) → **In Giấy ra viện / Ký số**.
  - **Thiết kế & kiểm tra mẫu báo cáo:** **Report Designer** (`OTH.dll` — preset `Prescription_GiayRaVien` và công cụ kiểm tra mẫu `DesignerTemplateValidator`).
- **Phạm vi phát hành này (`Printer v.3.26.1230.5`):** Phát hành `HospitalPrinter.exe` đồng bộ toàn chuỗi DLL mới (`DH.ChuKySo 24.26.1230.1`, `XtraRPT 3.26.1230.2`, `OTH 1.26.1230.0`, `OTH.XForms 1.26.1230.2`, `HosPrinter 3.26.1230.2`) phục vụ `PR #900` (`TOLAPTRINH#309`) & `PR #901` (`TOLAPTRINH#308`).
- **Mục đích nghiệp vụ:**
  1. **Tự chữa lệch trạng thái in lại thông minh & đồng bộ hủy ký số (`PR #900` / `TOLAPTRINH#309`):** Khi phiếu đã bị hủy/thu hồi/từ chối trên Web EMR (`trang_thai ∈ {3, 4, 5}` hoặc `da_huy = true`), hệ thống không còn mở nhầm PDF `[ĐÃ HỦY KÝ]`, không bung popup *"chưa có mã đối chiếu nội dung"* cho phiếu cũ, tự động cập nhật `current.uuid_state.state = 5`, xóa cache và chuyển thẳng sang ký mới; khi mất mạng/HTTP `5xx`/timeout tuyệt đối không ghi nhầm `state = 5`; xử lý idempotent khi đua trạng thái `HUYKY` trả `SAI_TRANG_THAI (4/5)` hoặc `KHONG_TIM_THAY`; đồng bộ mở khóa UUID v5 & hủy trạng thái UUID v7 trên Phiếu 01 (`HuyKySoPhieu01TatCa`).
  2. **Chuẩn hóa người ký Giấy ra viện BANT & chặn marker rỗng (`PR #901` / `TOLAPTRINH#308`):** Quy đổi bắt buộc `taikhoan → manv` trên 4 form BANT (`Chung`, `PHCN`, `RHM`, `YHCT`) và `ClsDhEmrOutpatientHelper`; truyền đủ `Parameters.manv_truongkhoa`, `Parameters.manv_giamdoc` và `DataSet("GiayRaVienBANT")` đồng nhất; không nhồi bác sĩ điều trị vào slot `<<SIGN>>` của Giấy ra viện; chặn rõ ràng marker động evaluate rỗng (`<<SIGN:1:>>`, `<<SIGN:2:>>`) bằng `XMsgBox.Warn` và **escape HTML** (`WebUtility.HtmlEncode`) để thông báo hiển thị nguyên văn `<<SIGN:178>>` thay vì `[ >]`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột, index hay hàm SQL.
- **Hành vi mặc định an toàn cho 3 nhóm khách hàng:**
  - **Nhóm 1 — Đang tắt ký số / tắt `SmartReprint` / nút mặc định `In toa thuốc + Mẫu BHYT ▼` (`Enabled = false`):** Giữ nguyên 100% luồng cũ, `0` thay đổi hành vi, `0` phát sinh thao tác thêm.
  - **Nhóm 2 — Đang bật ký số / `SmartReprint` / Phiếu 01 & mẫu Giấy ra viện cũ (`77154`):** Tự động chữa lệch trạng thái `3/4/5` an toàn khi Gateway xác nhận rõ; mẫu cũ `[TruongKhoa.manv_truongkhoa]` / `[NguoiDaiDien.manv_nguoidaidien]` tự nhận đúng `manv` và họ tên từ `DataSet("GiayRaVienBANT")`.
  - **Nhóm 3 — Đang bật ký theo quy trình nhiều cấp (`EMR_KY_THEO_QUY_TRINH`) / mẫu chuẩn mới:** Preset `Prescription_GiayRaVien` dùng `<<SIGN:1:[Parameters.manv_truongkhoa]>>` + `<<SIGN:2:[Parameters.manv_giamdoc]>>`, truyền đúng `manv` chuẩn theo thứ tự `1 → 2` và cảnh báo `TRAP_11` / `TRAP_12` trên mẫu lỗi.
- **Bảng phiên bản tương thích (DAG 10 repo — phát hành chung 1 bản `XtraRPT.dll`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | DLL 1 | `DH.ChuKySo.dll` | `24.26.1230.1` |
  | DLL 2 | `XtraRPT.dll` | `3.26.1230.2` |
  | DLL 3 | `OTH.dll` | `1.26.1230.0` |
  | DLL 3 | `OTH.XForms.dll` | `1.26.1230.2` |
  | DLL 4 | `HosPrinter.dll` | `3.26.1230.2` |
  | EXE | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.5` |
  | EXE | `Prescription.exe` (`Prescription`) | `3.26.1230.4` |
  | EXE | `Treatment.exe` (`Treatment`) | `4.26.1230.3` |
  | EXE | `Diagnose.exe` (`Diagnose`) | `3.26.1230.3` |
  | EXE | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.0` |
- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [TOLAPTRINH#309 | PR #900] Bổ sung `XemTaiLieuResult`, `XemTaiLieuChiTiet(..., layTep)` và `LayPdfDaKyConHieuLuc(...)` trong `DH.ChuKySo/CallAPI.cs` (giữ nguyên chữ ký cũ `XemTaiLieu`/`LayPdfDaKy` đảm bảo tương thích nhị phân); tự chữa lệch trạng thái `3/4/5` trong `UnifiedPrintSignCoordinator.cs` (không ghi nhầm `state = 5` khi HTTP `5xx`/timeout); xử lý idempotent `KHONG_TIM_THAY`/`SAI_TRANG_THAI (4/5)` và quyền `moKhoaKhacEkip` trong `ClsXtraRPT.SignVerification.cs`; đồng bộ hủy UUID v7 trong `OTH.XForms/HosPrinter/callForm.cs` và `HosPrinter/Classes/MoKhoaHuyKySoHelper.cs`.
- 🐛: [TOLAPTRINH#308 | PR #901] Chuẩn hóa quy đổi `taikhoan → manv`, truyền đủ `Parameters.manv_truongkhoa`/`manv_giamdoc` và `DataSet("GiayRaVienBANT")` trên 4 form `FrmTKBANTChung`/`PHCN`/`RHM`/`YHCT` và `ClsDhEmrOutpatientHelper.cs`; chặn marker động evaluate rỗng `<<SIGN:n:>>` bằng `XMsgBox.Warn` trong `ClsXtraRPT.SignBrickExtractor.cs`/`ClsXtraRPT.chukyso.cs`; cập nhật preset & validator (`TRAP_11`/`TRAP_12`) trong `OTH/ClsXtraRPT/DesignerTools/`; escape HTML (`WebUtility.HtmlEncode`) cho marker `<<SIGN:...>>` trong `XFrmMsgBox` (`c2621226d`) để `<<SIGN:178>>` hiển thị nguyên văn thay vì `[ >]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/308
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/309
- 📗: Zero-DDL 100% — tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột hay SQL nâng cấp; tái sử dụng `current.uuid_state` và `current.dmcts` hiện hữu.
- 📕: E2E ký số thật `0% PII`, `15/15` ảnh S3 `HTTP 200` (bucket `ohau27.08` & `votranh415`), `outboundGuard` 100% host test `192.168.50.88:5441` (`0` traffic CA/HĐĐT prod):
  - **PR #900 / TOLAPTRINH#309 (8 ảnh):**
  - ![SC3 legacy rec==null OK](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-988_sc3_legacy_rec_null_ok_clean.png)
  - ![SC4 mokhoact before](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-989_sc4_mokhoact_before.png)
  - ![SC4 resigned after unlock](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-991_sc4_resigned_after_unlock_clean.png)
  - ![SC5 mokhoa confirm popup](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-992_sc5_mokhoa_confirm_popup_clean.png)
  - ![SC5 resigned after race](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-993_sc5_resigned_after_race_clean.png)
  - ![SC6 PDF real signatures v2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-996_sc6_pdf_real_signatures_v2_clean.png)
  - ![Item 378 printer regression v1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612300740-capture_item378-printer_1798616091941.png)
  - ![Item 378 printer regression v2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300740-capture_item378-printer-v2_1798616389464.png)
  - **PR #901 / TOLAPTRINH#308 (7 ảnh):**
  - ![Item 374 real S1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300851-732_capture_item374-real_1798620641794.png)
  - ![Item 374 real S2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300856-734_capture_item374-real_1798620998816.png)
  - ![Item 374 r2fresh S3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300822-730_capture_item374-r2fresh_1798618951129.png)
  - ![Item 374 real S4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300858-735_capture_item374-real_1798621115306.png)
  - ![Item 374 pre 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612300751-capture_item374-pre_1798617080098.png)
  - ![Item 374 pre 2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300752-capture_item374-pre_1798617113582.png)
  - ![Item 374 77154 bound synthetic](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300751-giayravien_77154_bound_synthetic.png)

## [v.3.26.1230.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612304-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612304-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612304-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (LOI#1166)
- **Vị trí trên phần mềm (UI HIS):**
  - `DHG.Hospital Printer` (`HospitalPrinter.exe`) → **Hệ thống → Cấu hình phiếu 01 theo QĐ6556** (`XFrmBK6556Option`).
  - Dùng chung với `Prescription.exe` (*Cấu hình hệ thống → Phiếu 01 QĐ 6556*) và `Treatment.exe` (*Hệ thống → Cấu hình phiếu 01 theo QĐ6556*).
- **Mục đích:** Cập nhật đồng bộ thư viện `OTH.XForms.v.1.0.dll` khắc phục lỗi chưa lưu / tự nhảy lại tùy chọn **Tách chi phí BHYT và ngoài BHYT trên 2 trang in** khi người dùng chọn **Chi phí thuộc BHYT và ngoài BHYT trên cùng 1 trang in** (`vTrangInTheoChiphiBHYT = 0`) cùng **Lấy giá bệnh viện thực tế** (`LayGiaBV = 1`), và tự nạp lại dữ liệu mới nhất từ PostgreSQL khi mở lại form sau lúc đóng bằng `[X]`.
- **Yêu cầu CSDL & dịch vụ:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, không thay đổi cấu trúc bảng/cột/index, giữ nguyên JSON `current.coderun` khóa `printer_bk6556_option`).
- **Thứ tự phát hành (DAG):** `OTH.XForms.v.1.0.dll` → `HospitalPrinter.exe`, `Prescription.exe`, `Treatment.exe`.
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Printer | `LOI#1166`] Dồn nhật ký cập nhật thư viện dùng chung `OTH.XForms.v.1.0.dll` (`XFrmBK6556Option`) hỗ trợ lưu & đồng bộ chính xác tùy chọn `LayGiaBV` và `vTrangInTheoChiphiBHYT` (bằng cả chuột và `Alt+L`, đóng bằng nút **Đóng** lẫn `[X]`).
- 🐛: Khắc phục lỗi khi chọn *Chi phí thuộc BHYT và ngoài BHYT trên cùng 1 trang in* (`CungTrangIn = 0`) và nhấn Lưu/mở lại bị tự nhảy về *Tách chi phí BHYT và ngoài BHYT trên 2 trang in* (`KhacTrangIn = 1`), đồng thời khôi phục đúng `Enabled` khi bấm **Bỏ qua** sau lúc chọn `LayGiaBH`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1166
- 📗: Zero-DDL 100% (`EXPLAIN ANALYZE` bảng `current.coderun` trên 4 CSDL / PG `9.4.26`, `11.5`, `11.19`: `0.018–0.178 ms`, SQL trace: đúng `1 UPDATE` + `1 SELECT`, `0` lỗi PG). Thực hiện theo mô tả [Mo-ta-loi-1166-luu-option-trang-in-phieu-01bv.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-loi-1166-luu-option-trang-in-phieu-01bv.md)
- 📕: Review độc lập chỉ-đọc lần #1 & #2 đạt **PASS (`0 P0 / 0 P1 / 0 P2`)**; kiểm thử E2E đa CSDL qua MCP `dh-his-bridge v3.31.6` trên 2 DB bệnh viện (`79426` PG `11.5` & `92006` PG `11.19`, `0% PII`, `blockSigning = true`, `eInvoiceMode = "block"`) đạt đủ Case 1–3, đồng bộ 3 phân hệ (`Printer`, `Prescription`, `Treatment`) và **in Bảng kê `01/KBCB` (QĐ 697/6556)** thực tế (gộp 1 trang `1.764.640 đ` vs tách 2 trang `1.464.640 đ` + `PHIẾU THU PHÍ 300.000 đ`):
  - **Đối chiếu TRƯỚC / SAU trên `HospitalPrinter.exe`:** ![Before/After Printer XFrmBK6556Option](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1166/202612300358-375_debug-image-printer-xfrmbk6556option-before-after-loi1166.png)
  - **Kiểm chứng SAU sửa & đồng bộ `[X]` trên `Prescription.exe`:** ![After Prescription XFrmBK6556Option](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1166/202612300358-debug-image-prescription-xfrmbk6556option-after-clean.png)
  - **Kiểm chứng phân hệ thứ 3 `Treatment.exe` (đồng bộ `CungTrangIn=0` & khóa mờ `LayGiaBH=0`):** ![Treatment Sync and Lock](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1166/202612300639-387_debug-image-treatment-xfrmbk6556option-sync-lock-loi1166.png)
  - **Kiểm chứng in Bảng kê `01/KBCB` (QĐ 697/6556): Gộp 1 trang vs Tách 2 trang (0% PII):** ![Bang ke 01/KBCB Merged vs Split](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1166/202612300639-386_debug-image-bangke01kbcb-cungtrangin-vs-khactrangin-loi1166.png)
  - **Kiểm chứng DB #2 (BVĐK KV Cái Răng `92006`, PG `11.19`):** ![DB2 Cai Rang PG 11.19](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1166/202612300646-392_debug-image-db2-cairang-pg1119-printer-prescription-sync-loi1166.png)

<<<<<<< HEAD

## [v.3.26.1230.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612303-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612303-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612303-NasDHSolutions.json)</sup></sup></sub>
### [TOLAPTRINH#295] Phát hành B4 `HospitalPrinter.exe` đồng bộ ký số EMR 3 tầng (`XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1`)
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Rebuild phát hành **`HospitalPrinter.exe`** đồng bộ trọn bộ DLL ký số EMR 3 tầng Phần 1/2 (`XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1`): bỏ hẳn `vai_tro` và fallback `"Cấp N"` (`#73504`), gỡ chặn cục bộ CTS ở client, zero-password `Action="XEM"`, tương thích `dh-chukyso-go >= fcdaf621`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`).
---
### Phần 2 — Chi tiết thay đổi
- ✨: Đồng bộ B4 `HospitalPrinter.exe` liên kết `XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1` (`PR #891`, không sửa mã nguồn C# của `Printer`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/295
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng build Release 10/10 DAG và E2E 2 chế độ (`0% PII`, `0% QR`):
  - ![E2E EMR_KY_THEO_QUY_TRINH=true (DA_TRINH_KY)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612290809-367_capture_e2e-295-pkpn-r2_1798531725841.png)
  - ![E2E EMR_KY_THEO_QUY_TRINH=false (DA_KY_DU EasyCA sandbox)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612290813-369_capture_e2e-295-pkpn-r2_1798532011261.png)

## [v.3.26.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612302-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (YEUCAU#1168 · PR #890)

- **Mục đích:** Nâng cấp bộ sinh chuỗi VietQR VietinBank (`OTH.PAY.ViettinBank.QRCode.dll v.1.26.1230.0` tích hợp vào `Fees.exe v.3.26.1230.1` và `HospitalPrinter.exe v.3.26.1230.2`) hỗ trợ truyền động tên bệnh nhân (`{{Hoten}}` / `{{tenbn}}`, `{{Mabn}}`, `{{Makb}}`, `{{Maba}}`, `{{IdKhambenh}}` / `{{sobl}}`...) vào nội dung thanh toán trường `62.08`, tự bỏ dấu tiếng Việt chuẩn ASCII (gồm `đ`/`Đ`), tự cắt độ dài an toàn và tự tính lại độ dài TLV `62.08` / `62` + CRC-16/CCITT-FALSE.
- **Biến chạy thử an toàn (MẶC ĐỊNH TẮT — không ảnh hưởng khách hàng khác):**
  - Đặt bên trong node `VietQRVietinbank` (và/hoặc `VietQRVietinbankNhaThuoc`) của cấu hình JSON `current.coderun` (`code = 'qrcode_qrListener'`):
    - **`"EnableDynamicTag62"`** (`bool`, mặc định **`false`** khi không khai báo / `null` / không hợp lệ): khi `false`, giữ nguyên **100% byte-for-byte** hành vi cũ cho toàn bộ khách hàng.
    - **`"MaxLength6208"`** (`int` tùy chọn, mặc định **`25`**, tự clamp an toàn trong `[1, 95]`): giới hạn độ dài tối đa của nội dung trường `62.08` (bao phủ `99,8%` bệnh nhân mẫu Viện YDHDT).
  - **Chống rò key cấu hình vào QR:** Cả nhánh `false` và `true` đều chỉ xuất các thẻ EMVCo 2 chữ số `^\d{2}$`, bảo đảm `EnableDynamicTag62` / `MaxLength6208` không bao giờ lọt vào chuỗi QR.
- **Hướng dẫn bật chạy thử cho Viện YDHDT (`79426`):**
  - Trong `current.coderun` (`code = 'qrcode_qrListener'`), bổ sung vào node `VietQRVietinbank` (và `VietQRVietinbankNhaThuoc` nếu dùng nhà thuốc): `"EnableDynamicTag62": true`, `"MaxLength6208": 25`, và đổi `"62": { "08": "{{Hoten}}" }` (hoặc `"62": "0824{{Hoten}}"`).
  - **Lưu ý quan trọng khi triển khai:** Bắt buộc **cập nhật đồng bộ tệp `qrListener.js.option.json`** trên máy chủ dịch vụ `dhqr79426` tại bệnh viện để tránh bị ghi đè lại `current.coderun` khi khởi động lại dịch vụ QR; **không cài** dịch vụ `dhqr79426` trùng tại văn phòng công ty.
  - **Xác nhận thực địa trước khi mở rộng:** Nhờ quét thử mã QR bằng **VCB Digibank / VietinBank iPay** (dừng ở màn hình xác nhận, không chuyển tiền) và xác nhận với đầu mối VietinBank xem tài khoản định danh của Viện YDHDT có ràng buộc riêng với trường `62.08` hay không.
- **Yêu cầu CSDL & dịch vụ:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, `0` thay đổi bảng/cột/index) và **`0` câu SQL mới** (đọc trực tiếp từ object `OTH.Entity.HosFees.QRPay` trên RAM).
- **Bảng phiên bản tương thích (DAG 3 repo — `YEUCAU#1168 · PR #890`):**

| Thứ tự DAG | Module / Repo | Tập tin đầu ra | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.PAY.ViettinBank.QRCode` | `OTH.PAY.ViettinBank.QRCode.dll` | `1.26.0813.4` | `1.26.1230.0` |
| 2 | `Fees` | `Fees.exe` | `3.26.1230.0` | `3.26.1230.1` |
| 3 | `Printer` | `HospitalPrinter.exe` | `3.26.1230.1` | `3.26.1230.2` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer `v.3.26.1230.2` | `PR #890` (`e783ee89cb`)] Bổ sung biến chạy thử an toàn `EnableDynamicTag62` (mặc định `false`, cô lập tại `IsDynamicTag62Enabled(JObject)`) và `MaxLength6208` (mặc định `25`, clamp `[1, 95]`) trong `OTH.PAY.ViettinBank.QRCode/GenQR.ByVietQR.cs`; parse JSON sang `JToken` trước khi replace placeholder (`{{amount}}`, `{{billNumber}}`, toàn bộ thuộc tính scalar của `QRPay` + alias `{{tenbn}}`, `{{sobl}}`), chuẩn hóa tag `62` dạng Object & String (bỏ dấu tiếng Việt gồm `đ`/`Đ`, UPPERCASE, giữ `[A-Z0-9 ./_-]`, fallback `"CHUYEN TIEN NHANH QUA QR"` không sinh `0800`, giữ nguyên byte-for-byte sub-TLV tĩnh hợp lệ, giới hạn tổng tag `62 <= 99`), lọc khóa root `^\d{2}$` chống rò key cấu hình và bỏ qua root tag `"63"` dư trước khi tính CRC-16/CCITT-FALSE trên ASCII thuần.
- 🐛: [OTH.PAY.ViettinBank.QRCode] Khắc phục lỗi lệch độ dài sub-TLV `0824` khi đổi nội dung trường `62` (vd `"0824THANH TOAN VIEN PHI"` tự sửa thành `62230819THANH TOAN VIEN PHI`), tránh vỡ JSON khi tên BN chứa `"` / `\`, tránh lỗi `ClsExtensionMethods.replaceForce` trả rỗng khi `input == pattern`, và vá các edge case từ review độc lập (Int64 overflow cho `MaxLength6208`, trùng tag `63`, JSON non-object, unpaired UTF-16 surrogate).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1168
- 📗: Zero-DDL 100%, `0` câu SQL mới, không đụng `FrmXKXuatBL.cs` / `FrmInPhieuKCB.cs` / `HosFees` / `Printer` / `dh-javascript-sources`; giữ nguyên 100% chữ ký public method `ByVietQR.genQRDataByQrListenerOption` (binary compatibility tuyệt đối).
- 📕: Kiểm thử tự động đạt **12/12 Unit Test** (đủ 9/9 case yêu cầu, `TC-01` khớp 100% byte-for-byte với DLL `main`), review độc lập chỉ-đọc `0 P0` (đã vá `2/2 P1` + `5/7 P2`), E2E WinForms thực địa trên `Fees.exe` (`FrmCPhiBenhNhan`, DB clone cô lập `tmp_repro_yc1168_vietqr_62`, `UrlStoreBillInfo=""`, VA giả lập `9999999`, `block_external`, `eInvoiceMode=block`, `allowedExternalCount=0`) & giải mã ZXing trực tiếp ảnh `PHIẾU THU` PDF (TRƯỚC: `62280824CHUYEN TIEN NHANH QUA QR` CRC `8DD0` PASS → SAU: `62230819TEST NGUYEN THI DAO` CRC `F692` PASS, `0` key rò · **3/3 ảnh S3 `HTTP 200`, `0% PII`, `0% secret`**):
  1. ![Đối chiếu Trước/Sau PHIẾU THU & QR VietQR Tag 62.08 (ZXing decode + CRC-16 PASS)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1168/202612292221-1397_yc1168_before_after_vietqr_62_compare.png)
  2. ![FrmCPhiBenhNhan lượt TRƯỚC (EnableDynamicTag62=false, maskPii + sanitizeTitleBar)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1168/202612292221-1393_yc1168_before_frmcphibenhnhan.png)
  3. ![FrmCPhiBenhNhan lượt SAU (EnableDynamicTag62=true, 62.08={{Hoten}}, maskPii + sanitizeTitleBar)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1168/202612292221-1395_yc1168_after_frmcphibenhnhan.png)

## [v.3.26.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612301-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (YEUCAU#1167 · PR #888)

- **Vị trí trên phần mềm (UI HIS):**
  - `DHG.Hospital Printer` (`HospitalPrinter.exe`) → **Hệ thống → Cấu hình tham số** (`XFrmOptionPrinter`) → tab **Dành cho nhà thuốc** → mục **Mở form Viện phí khi nhấn In tại Nhà thuốc** (có nút link Wiki mở hướng dẫn trực tiếp).
  - Áp dụng tại màn hình **Xuất bán lẻ** (`FrmXKXuatBL` — nút **In**) và **In phiếu KCB** (`FrmInPhieuKCB` — toa bác sĩ `xbb` chưa thu tiền).
  - `DHG.Hospital Fees` (`Fees.exe`) → **Thu phí ngoại trú / nhà thuốc** (`FrmCPhiBenhNhan`) và toàn bộ báo cáo thu tiền / đối soát (`FrmBangKeBL` Tab 1–4, `FrmBKThuChi`, `XFrmExchanges`).
- **Mục đích & 3 mức tùy chọn cấu hình (mặc định `0 — Tắt`):**
  - **`0` — Tắt (Mặc định):** Giữ nguyên 100% hành vi cũ của `Xuất bán lẻ` và `In phiếu KCB`.
  - **`1` — Mở form Viện phí & chỉ Lập (chưa lưu):** Khi nhấn **In** ở phiếu chưa thu, mở ngay `FrmCPhiBenhNhan` đúng bệnh nhân/phiếu (`makh = "BL" + sohd` với `xbl`, `(mabn, makb)` với `xbb`), tự lập chi phí thuốc nhà thuốc (`btnThuocNT`), để nhân viên kiểm tra và bấm **Lưu** (sau khi lưu tự `ShowQR` chuẩn `Fees`).
  - **`2` — Mở form Viện phí, tự Lập & tự Lưu luôn (+ tự `ShowQR`):** Khi nhấn **In** ở phiếu chưa thu, mở nhanh `FrmCPhiBenhNhan` (Warm Cache, không treo UI), tự lập & tự lưu phiếu thu `current.thuchi` (`nhathuoc = 1`, `loaibldv = 1`, `pay_qrid` 10 ký tự prefix `9YDHMRU`), tự `ShowQR` và tự động kiểm tra trạng thái thanh toán QR mỗi 2.5s (kể cả máy 1 màn hình qua `FrmSingleScreenQrPreview`).
- **Khóa chặt 1 bệnh nhân (`SinglePatientLock`) & Chống thu nhầm:** Khi mở `FrmCPhiBenhNhan` từ `Printer`, hệ thống khóa chặt 3 lớp (UI/ô tìm kiếm/nút Thêm/lưới BN, phím tắt `F2`/`F3`/`Ctrl+F`, tầng dữ liệu) chỉ cho xem và thao tác đúng bệnh nhân đang chọn. Khi mở `Fees.exe` độc lập, form mở tự do 100% như trước.
- **Tắt hẳn QR tạm (`-TEMP`) & Chung luồng QR chuẩn `Fees`:** Khi bật mức `1` hoặc `2`, hệ thống tắt triệt để QR tạm (`-TEMP` trên `pshdxn.pay_payid`) và ẩn/vô hiệu hóa `qrStatus` trên **cả** `FrmXKXuatBL` lẫn `FrmInPhieuKCB`. 100% giao dịch QR đi chung 1 luồng duy nhất qua `current.thuchi` và `current.exchanges` như `Fees`, đảm bảo đối soát VietinBank và HĐĐT MISA Web chính xác.
- **Cảnh báo xác nhận khi xóa phiếu thu đã nhận tiền QR (`btnXoa`):** Khi nhân viên bấm **Xóa** trên chứng từ đã nhận tiền QR (đọc tươi DB), phần mềm hiển thị hộp thoại xác nhận (`Yes/No`, nút mặc định **`Bỏ qua` / `No`**), nêu rõ số chứng từ, số tiền, mã giao dịch, rủi ro lệch sao kê VietinBank và khuyến nghị dùng chức năng **`Nhập BN trả bán lẻ`** + báo Kế toán đối soát; bấm **Bỏ qua** giữ nguyên phiếu, bấm **Đồng ý** mới đi tiếp luồng xóa chuẩn (áp dụng đồng nhất trên cả `Printer → FrmCPhiBenhNhan` và `Fees.exe` độc lập).
- **Lưu ý vận hành (`P2-1`):** Ở `FrmXKXuatBL` mức `2`, sau khi đóng `FrmCPhiBenhNhan`, lưới bán lẻ tự làm tươi trạng thái đã thu (`soctvp`, `dathu = 1`) mà chưa tự đẩy lệnh in giấy; nếu cần in phiếu giấy bán lẻ, nhân viên nhấn **In** lại (hệ thống kiểm tra đã có `soctvp`, tuyệt đối không tạo trùng phiếu thu).
- **Yêu cầu CSDL & dịch vụ:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, không đổi bảng/cột/index) và **0 sửa `dh-javascript-sources`** (webhook `pgSQL.js` đã hỗ trợ sẵn `current.thuchi.pay_qrid`).
- **Tài liệu hướng dẫn khách hàng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167)
- **Bảng phiên bản tương thích (DAG 8 repo — `YEUCAU#1167`):**

| Thứ tự DAG | Module / Repo | Tập tin đầu ra | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.Entity` | `OTH.Entity.dll` | `1.26.1229.3` | `1.26.1230.0` |
| 2 | `OTH.XForms` | `OTH.XForms.dll` | `1.26.1229.4` | `1.26.1230.0` |
| 3 | `OTH.XForms.v.1.0` | `OTH.XForms.v.1.0.dll` | `1.26.1229.1` | `1.26.1230.0` |
| 4 | `HosFees` | `HosFees.dll` | `3.26.1228.1` | `3.26.1230.0` |
| 5 | `Fees` | `Fees.exe` | `3.26.1228.2` | `3.26.1230.0` |
| 6 | `HosPrinter.BangKe` | `HosPrinter.BangKe.dll` | `3.26.1226.0` | `3.26.1230.0` |
| 7 | `HosPrinter` | `HosPrinter.dll` | `3.26.1229.2` | `3.26.1230.1` |
| 8 | `Printer` | `HospitalPrinter.exe` | `3.26.1229.3` | `3.26.1230.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | `YEUCAU#1167` · `PR #888`] Đóng gói phát hành đồng bộ `HospitalPrinter.exe v.3.26.1230.1` (MSI `Setup-HospitalPrinter.exe`) tích hợp đầy đủ 7 DLL mới nhất trên `dhlibraries` (`OTH.Entity 1.26.1230.0`, `OTH.XForms 1.26.1230.0`, `OTH.XForms.v.1.0 1.26.1230.0`, `HosFees 3.26.1230.0`, `HosPrinter.BangKe 3.26.1230.0`, `HosPrinter 3.26.1230.1` + 5 `HosFees*.dll` & `QRCoder.dll`).
- 🐛: Đảm bảo bộ cài `HospitalPrinter.exe v.3.26.1230.1` đóng gói đúng phiên bản mới nhất của `HosPrinter.dll v.3.26.1230.1` và `HosPrinter.BangKe.dll v.3.26.1230.0` sau khi toàn bộ chuỗi DLL hoàn tất trên `dhlibraries`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`, `0` sửa `dh-javascript-sources`). `EXPLAIN (ANALYZE, BUFFERS)`: truy vấn poll QR & kiểm tra tươi `btnXoa` dùng khóa ăn index `idx_thuchi_mabn_makb` (`0.088 ms`) & `exchanges_idx` (`0.072 ms`), `0` `Seq Scan`; Warm Cache `FrmCPhiBenhNhan` đạt `< 200 ms` (warm hit) so với cold load và `0` treo UI.
- 📕: Review độc lập chỉ-đọc 3 vòng đều đạt **PASS (`0 P0 / 0 P1`)**; E2E thực địa đầy đủ (`TC01–TC14`, `TC08-No`, `TC08-Yes`, `TC11-Confirm` + đối soát 6 báo cáo `SQL == UI`, chênh lệch `0`) trên DB clone `tmp_repro_yc1167_pa4a` (`dh-his-bridge v3.31.6`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `27/27` media S3 `HTTP 200`):
  - **Vòng 3 — `TC08-No` (`Printer → FrmCPhiBenhNhan`, bấm `Xóa` phiếu QR `NA4.00009/12` → hộp thoại cảnh báo xác nhận mặc định `Bỏ qua`, bấm `Bỏ qua` giữ `xoa=0`):** ![TC08-No QR Confirm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612292202-1390_capture_agent-frmmain-06em_1798581703510.png)
  - **Vòng 3 — `TC08-Yes` (`FrmBangKeBL` Tab 4 `Phiếu thu đã xóa`, bấm `Đồng ý` xác nhận xóa phiếu QR `NA4.00009/12` `0000485` `6,500 đ` → `xoa=1`, nền hồng QR):** ![TC08-Yes Tab 4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612292206-1392_capture_agent-frmmain_expb-5hbz_1798581948730.png)
  - **Vòng 3 — `TC11-Confirm` (`Fees.exe` độc lập bấm `Xóa` phiếu QR `NA4.00002/12` `0000475` `19,500 đ` → hộp thoại cảnh báo xác nhận đồng nhất mặc định `Bỏ qua`, bấm `Bỏ qua` giữ `xoa=0`):** ![TC11-Confirm Fees](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612292204-1391_capture_agent-frmmain_expb-5hbz_1798581846610.png)
  - **Vòng 2 — `TC12` (`SinglePatientLock` khóa 1 BN trên `FrmCPhiBenhNhan` từ Printer):** ![TC12 SinglePatientLock](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1378_yc1167_tc12_single_patient_lock.png)
  - **Vòng 2 — `TC13` (Chuyển chéo Warm Cache `xbl → xbb` & khóa lại đúng BN #2):** ![TC13 Switch Lock xbb](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1379_yc1167_tc13_lock_switch_xbb.png)
  - **Vòng 2 — `TC11` (`Fees.exe` độc lập mở tự do không khóa):** ![TC11 Fees Unlocked](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1382_yc1167_tc11_fees_unlocked.png)
  - **Vòng 2 — `TC14` (Parity QR `Fees.exe` độc lập cùng luồng `9YDHMRU`):** ![TC14 Fees QR Parity](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1383_yc1167_tc14_fees_qr_parity.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 1 (Chỉ Nhà thuốc — `SQL == UI`, chênh lệch `0`):** ![FrmBangKeBL Tab 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291451-1384_yc1167_rpt_bangkebl_tab1_nhathuoc.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 3 (`BaoCaoThuTienKCB` — `SQL == UI`, chênh lệch `0`):** ![FrmBangKeBL Tab 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1385_yc1167_rpt_baocaothutienkcb_tab3.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 4 (`Phiếu thu đã xóa`):** ![FrmBangKeBL Tab 4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1386_yc1167_rpt_phieuthudaxoa_tab4.png)
  - **Vòng 2 — Báo cáo `FrmBKThuChi` (Chi tiết/Tổng hợp thu chi Nhà thuốc — `SQL == UI`, chênh lệch `0`):** ![FrmBKThuChi](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291451-1387_yc1167_rpt_bkthuchi_nhathuoc.png)
  - **Vòng 2 — Đối soát VietinBank `XFrmExchanges` (`thuchi.pay_payid ↔ exchanges.billid`):** ![XFrmExchanges](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1388_yc1167_rpt_vietinbank_exchanges.png)
  - **Vòng 2 — Báo cáo bán lẻ `FrmBKXuatBLe` trên `HospitalPrinter` (`SQL == UI`, chênh lệch `0`):** ![FrmBKXuatBLe](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1381_yc1167_rpt_printer_kebl.png)
  - **Vòng 1 — Giao diện tùy chọn `XFrmOptionPrinter` (3 mức `0/1/2` + link Wiki):** ![Option UI](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1362_yc1167_01_option_ui.png)
  - **Vòng 1 — `TC01` (Mode `0` Tắt giữ 100% hành vi cũ):** ![TC01 Mode 0](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1357_yc1167_tc01_mode0_old_behavior.png)
  - **Vòng 1 — `TC02A` (Mode `1` Mở & tự Lập `btnThuocNT`, chưa lưu):** ![TC02A Mode 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1359_yc1167_tc02a_mode1_lap_chua_luu.png)
  - **Vòng 1 — `TC02B` (Mode `1` Sau khi nhân viên bấm Lưu → tự `ShowQR` `9YDHMRU`):** ![TC02B Mode 1 QR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1360_yc1167_tc02b_mode1_after_save_qr.png)
  - **Vòng 1 — `TC03A` (Mode `2` Tự mở, tự Lập & tự Lưu + tự `ShowQR`):** ![TC03A Mode 2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1363_yc1167_tc03a_mode2_autosave_qr.png)
  - **Vòng 1 — `TC03B` (Webhook về → Auto-poll 2.5s tự cập nhật `Đã thanh toán thành công`):** ![TC03B Auto-poll](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1364_yc1167_tc03b_webhook_autopoll_paid.png)
  - **Vòng 1 — `TC04` (Đã thu rồi nhấn In lại không tạo trùng phiếu thu):** ![TC04 No Dup](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1361_yc1167_tc04_paid_reprint_no_dup.png)
  - **Vòng 1 — `TC03/TC05` (Bảng kê biên lai phân tách đúng Tiền mặt vs QRCODE):** ![TC03 TC05 BangKeBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1375_yc1167_tc03_tc05_fees_bangkebl.png)
  - **Vòng 1 — `TC06` (Warm Cache đổi BN #1 → BN #2 sạch state, không rò QR):** ![TC06 Warm Cache](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1366_yc1167_tc06_bn2_warm_cache_isolation.png)
  - **Vòng 1 — `TC07` (Máy chưa có `capsoct` lần đầu → mở `FrmQuyenBL` an toàn):** ![TC07 QuyenBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1370_yc1167_tc07_first_time_quyenbl_warn.png)
  - **Vòng 1 — `TC08` *(ảnh lịch sử bản chặn cứng Vòng 1 — đã đổi sang cảnh báo xác nhận `TC08-No`/`TC08-Yes` ở Vòng 3)*:** ![TC08 Historical](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1365_yc1167_tc08_btnxoa_qr_hard_blocked.png)
  - **Vòng 1 — `TC10` (Toa BS `xbb` trên `FrmInPhieuKCB` gộp 2 toa trước/sau):** ![TC10 xbb](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291405-1377_yc1167_tc10_xbb_before_after_composed_v2.png)
  - **Vòng 1 — `TC11` (Hồi quy `Fees.exe` độc lập Vòng 1):** ![TC11 V1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1371_yc1167_tc11_fees_standalone_regression.png)
  - **Video E2E có overlay (`TC03` / `TC06` Warm Cache Hit):** https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291404-1367_video_agent-frmmain-cnk3_1798552240114.mp4

## [v.3.26.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612300-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (YEUCAU#1167 · PR #888)

- **Vị trí trên phần mềm (UI HIS):**
  - `DHG.Hospital Printer` (`HospitalPrinter.exe`) → **Hệ thống → Cấu hình tham số** (`XFrmOptionPrinter`) → tab **Dành cho nhà thuốc** → mục **Mở form Viện phí khi nhấn In tại Nhà thuốc** (có nút link Wiki mở hướng dẫn trực tiếp).
  - Áp dụng tại màn hình **Xuất bán lẻ** (`FrmXKXuatBL` — nút **In**) và **In phiếu KCB** (`FrmInPhieuKCB` — toa bác sĩ `xbb` chưa thu tiền).
  - `DHG.Hospital Fees` (`Fees.exe`) → **Thu phí ngoại trú / nhà thuốc** (`FrmCPhiBenhNhan`) và toàn bộ báo cáo thu tiền / đối soát (`FrmBangKeBL` Tab 1–4, `FrmBKThuChi`, `XFrmExchanges`).
- **Mục đích & 3 mức tùy chọn cấu hình (mặc định `0 — Tắt`):**
  - **`0` — Tắt (Mặc định):** Giữ nguyên 100% hành vi cũ của `Xuất bán lẻ` và `In phiếu KCB`.
  - **`1` — Mở form Viện phí & chỉ Lập (chưa lưu):** Khi nhấn **In** ở phiếu chưa thu, mở ngay `FrmCPhiBenhNhan` đúng bệnh nhân/phiếu (`makh = "BL" + sohd` với `xbl`, `(mabn, makb)` với `xbb`), tự lập chi phí thuốc nhà thuốc (`btnThuocNT`), để nhân viên kiểm tra và bấm **Lưu** (sau khi lưu tự `ShowQR` chuẩn `Fees`).
  - **`2` — Mở form Viện phí, tự Lập & tự Lưu luôn (+ tự `ShowQR`):** Khi nhấn **In** ở phiếu chưa thu, mở nhanh `FrmCPhiBenhNhan` (Warm Cache, không treo UI), tự lập & tự lưu phiếu thu `current.thuchi` (`nhathuoc = 1`, `loaibldv = 1`, `pay_qrid` 10 ký tự prefix `9YDHMRU`), tự `ShowQR` và tự động kiểm tra trạng thái thanh toán QR mỗi 2.5s (kể cả máy 1 màn hình qua `FrmSingleScreenQrPreview`).
- **Khóa chặt 1 bệnh nhân (`SinglePatientLock`) & Chống thu nhầm:** Khi mở `FrmCPhiBenhNhan` từ `Printer`, hệ thống khóa chặt 3 lớp (UI/ô tìm kiếm/nút Thêm/lưới BN, phím tắt `F2`/`F3`/`Ctrl+F`, tầng dữ liệu) chỉ cho xem và thao tác đúng bệnh nhân đang chọn. Khi mở `Fees.exe` độc lập, form mở tự do 100% như trước.
- **Tắt hẳn QR tạm (`-TEMP`) & Chung luồng QR chuẩn `Fees`:** Khi bật mức `1` hoặc `2`, hệ thống tắt triệt để QR tạm (`-TEMP` trên `pshdxn.pay_payid`) và ẩn/vô hiệu hóa `qrStatus` trên **cả** `FrmXKXuatBL` lẫn `FrmInPhieuKCB`. 100% giao dịch QR đi chung 1 luồng duy nhất qua `current.thuchi` và `current.exchanges` như `Fees`, đảm bảo đối soát VietinBank và HĐĐT MISA Web chính xác.
- **Cảnh báo xác nhận khi xóa phiếu thu đã nhận tiền QR (`btnXoa`):** Khi nhân viên bấm **Xóa** trên chứng từ đã nhận tiền QR (đọc tươi DB), phần mềm hiển thị hộp thoại xác nhận (`Yes/No`, nút mặc định **`Bỏ qua` / `No`**), nêu rõ số chứng từ, số tiền, mã giao dịch, rủi ro lệch sao kê VietinBank và khuyến nghị dùng chức năng **`Nhập BN trả bán lẻ`** + báo Kế toán đối soát; bấm **Bỏ qua** giữ nguyên phiếu, bấm **Đồng ý** mới đi tiếp luồng xóa chuẩn (áp dụng đồng nhất trên cả `Printer → FrmCPhiBenhNhan` và `Fees.exe` độc lập).
- **Lưu ý vận hành (`P2-1`):** Ở `FrmXKXuatBL` mức `2`, sau khi đóng `FrmCPhiBenhNhan`, lưới bán lẻ tự làm tươi trạng thái đã thu (`soctvp`, `dathu = 1`) mà chưa tự đẩy lệnh in giấy; nếu cần in phiếu giấy bán lẻ, nhân viên nhấn **In** lại (hệ thống kiểm tra đã có `soctvp`, tuyệt đối không tạo trùng phiếu thu).
- **Yêu cầu CSDL & dịch vụ:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, không đổi bảng/cột/index) và **0 sửa `dh-javascript-sources`** (webhook `pgSQL.js` đã hỗ trợ sẵn `current.thuchi.pay_qrid`).
- **Tài liệu hướng dẫn khách hàng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Mo-form-Vien-phi-khi-nhan-In-Nha-thuoc-YEUCAU-1167)
- **Bảng phiên bản tương thích (DAG 8 repo — `YEUCAU#1167`):**

| Thứ tự DAG | Module / Repo | Tập tin đầu ra | Phiên bản cũ | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.Entity` | `OTH.Entity.dll` | `1.26.1229.3` | `1.26.1230.0` |
| 2 | `OTH.XForms` | `OTH.XForms.dll` | `1.26.1229.4` | `1.26.1230.0` |
| 3 | `OTH.XForms.v.1.0` | `OTH.XForms.v.1.0.dll` | `1.26.1229.1` | `1.26.1230.0` |
| 4 | `HosFees` | `HosFees.dll` | `3.26.1228.1` | `3.26.1230.0` |
| 5 | `Fees` | `Fees.exe` | `3.26.1228.2` | `3.26.1230.0` |
| 6 | `HosPrinter.BangKe` | `HosPrinter.BangKe.dll` | `3.26.1226.0` | `3.26.1230.0` |
| 7 | `HosPrinter` | `HosPrinter.dll` | `3.26.1229.2` | `3.26.1230.0` |
| 8 | `Printer` | `HospitalPrinter.exe` | `3.26.1229.3` | `3.26.1230.0` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | `YEUCAU#1167` · `PR #888`] Đăng ký `HosFeesNhaThuocBridge.Register()` trong `ProgramPrinter.cs` và bổ sung tham chiếu `HosFees*.dll` (`5` DLL) vào `Printer.csproj`, phát hành đồng bộ `HospitalPrinter.exe v.3.26.1230.0` mở thẳng `FrmCPhiBenhNhan` (Warm Cache + `SinglePatientLock` + chung luồng QR chuẩn `Fees` + cảnh báo xác nhận xóa phiếu QR).
- 🐛: Hợp nhất 100% giao dịch QR bán lẻ & toa BS về phiếu thu `current.thuchi` (tắt hẳn QR tạm `-TEMP` trên `pshdxn` khi bật Mode `1`/`2`), đảm bảo đối soát VietinBank, Báo cáo thu tiền KCB & HĐĐT MISA Web chuẩn như `Fees`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1167
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`, `0` sửa `dh-javascript-sources`). `EXPLAIN (ANALYZE, BUFFERS)`: truy vấn poll QR & kiểm tra tươi `btnXoa` dùng khóa ăn index `idx_thuchi_mabn_makb` (`0.088 ms`) & `exchanges_idx` (`0.072 ms`), `0` `Seq Scan`; Warm Cache `FrmCPhiBenhNhan` đạt `< 200 ms` (warm hit) so với cold load và `0` treo UI.
- 📕: Review độc lập chỉ-đọc 3 vòng đều đạt **PASS (`0 P0 / 0 P1`)**; E2E thực địa đầy đủ (`TC01–TC14`, `TC08-No`, `TC08-Yes`, `TC11-Confirm` + đối soát 6 báo cáo `SQL == UI`, chênh lệch `0`) trên DB clone `tmp_repro_yc1167_pa4a` (`dh-his-bridge v3.31.6`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `27/27` media S3 `HTTP 200`):
  - **Vòng 3 — `TC08-No` (`Printer → FrmCPhiBenhNhan`, bấm `Xóa` phiếu QR `NA4.00009/12` → hộp thoại cảnh báo xác nhận mặc định `Bỏ qua`, bấm `Bỏ qua` giữ `xoa=0`):** ![TC08-No QR Confirm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612292202-1390_capture_agent-frmmain-06em_1798581703510.png)
  - **Vòng 3 — `TC08-Yes` (`FrmBangKeBL` Tab 4 `Phiếu thu đã xóa`, bấm `Đồng ý` xác nhận xóa phiếu QR `NA4.00009/12` `0000485` `6,500 đ` → `xoa=1`, nền hồng QR):** ![TC08-Yes Tab 4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612292206-1392_capture_agent-frmmain_expb-5hbz_1798581948730.png)
  - **Vòng 3 — `TC11-Confirm` (`Fees.exe` độc lập bấm `Xóa` phiếu QR `NA4.00002/12` `0000475` `19,500 đ` → hộp thoại cảnh báo xác nhận đồng nhất mặc định `Bỏ qua`, bấm `Bỏ qua` giữ `xoa=0`):** ![TC11-Confirm Fees](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612292204-1391_capture_agent-frmmain_expb-5hbz_1798581846610.png)
  - **Vòng 2 — `TC12` (`SinglePatientLock` khóa 1 BN trên `FrmCPhiBenhNhan` từ Printer):** ![TC12 SinglePatientLock](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1378_yc1167_tc12_single_patient_lock.png)
  - **Vòng 2 — `TC13` (Chuyển chéo Warm Cache `xbl → xbb` & khóa lại đúng BN #2):** ![TC13 Switch Lock xbb](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1379_yc1167_tc13_lock_switch_xbb.png)
  - **Vòng 2 — `TC11` (`Fees.exe` độc lập mở tự do không khóa):** ![TC11 Fees Unlocked](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1382_yc1167_tc11_fees_unlocked.png)
  - **Vòng 2 — `TC14` (Parity QR `Fees.exe` độc lập cùng luồng `9YDHMRU`):** ![TC14 Fees QR Parity](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1383_yc1167_tc14_fees_qr_parity.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 1 (Chỉ Nhà thuốc — `SQL == UI`, chênh lệch `0`):** ![FrmBangKeBL Tab 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291451-1384_yc1167_rpt_bangkebl_tab1_nhathuoc.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 3 (`BaoCaoThuTienKCB` — `SQL == UI`, chênh lệch `0`):** ![FrmBangKeBL Tab 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1385_yc1167_rpt_baocaothutienkcb_tab3.png)
  - **Vòng 2 — Báo cáo `FrmBangKeBL` Tab 4 (`Phiếu thu đã xóa`):** ![FrmBangKeBL Tab 4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1386_yc1167_rpt_phieuthudaxoa_tab4.png)
  - **Vòng 2 — Báo cáo `FrmBKThuChi` (Chi tiết/Tổng hợp thu chi Nhà thuốc — `SQL == UI`, chênh lệch `0`):** ![FrmBKThuChi](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291451-1387_yc1167_rpt_bkthuchi_nhathuoc.png)
  - **Vòng 2 — Đối soát VietinBank `XFrmExchanges` (`thuchi.pay_payid ↔ exchanges.billid`):** ![XFrmExchanges](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1388_yc1167_rpt_vietinbank_exchanges.png)
  - **Vòng 2 — Báo cáo bán lẻ `FrmBKXuatBLe` trên `HospitalPrinter` (`SQL == UI`, chênh lệch `0`):** ![FrmBKXuatBLe](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291451-1381_yc1167_rpt_printer_kebl.png)
  - **Vòng 1 — Giao diện tùy chọn `XFrmOptionPrinter` (3 mức `0/1/2` + link Wiki):** ![Option UI](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1362_yc1167_01_option_ui.png)
  - **Vòng 1 — `TC01` (Mode `0` Tắt giữ 100% hành vi cũ):** ![TC01 Mode 0](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1357_yc1167_tc01_mode0_old_behavior.png)
  - **Vòng 1 — `TC02A` (Mode `1` Mở & tự Lập `btnThuocNT`, chưa lưu):** ![TC02A Mode 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1359_yc1167_tc02a_mode1_lap_chua_luu.png)
  - **Vòng 1 — `TC02B` (Mode `1` Sau khi nhân viên bấm Lưu → tự `ShowQR` `9YDHMRU`):** ![TC02B Mode 1 QR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1360_yc1167_tc02b_mode1_after_save_qr.png)
  - **Vòng 1 — `TC03A` (Mode `2` Tự mở, tự Lập & tự Lưu + tự `ShowQR`):** ![TC03A Mode 2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1363_yc1167_tc03a_mode2_autosave_qr.png)
  - **Vòng 1 — `TC03B` (Webhook về → Auto-poll 2.5s tự cập nhật `Đã thanh toán thành công`):** ![TC03B Auto-poll](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1364_yc1167_tc03b_webhook_autopoll_paid.png)
  - **Vòng 1 — `TC04` (Đã thu rồi nhấn In lại không tạo trùng phiếu thu):** ![TC04 No Dup](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1361_yc1167_tc04_paid_reprint_no_dup.png)
  - **Vòng 1 — `TC03/TC05` (Bảng kê biên lai phân tách đúng Tiền mặt vs QRCODE):** ![TC03 TC05 BangKeBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1375_yc1167_tc03_tc05_fees_bangkebl.png)
  - **Vòng 1 — `TC06` (Warm Cache đổi BN #1 → BN #2 sạch state, không rò QR):** ![TC06 Warm Cache](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1366_yc1167_tc06_bn2_warm_cache_isolation.png)
  - **Vòng 1 — `TC07` (Máy chưa có `capsoct` lần đầu → mở `FrmQuyenBL` an toàn):** ![TC07 QuyenBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1370_yc1167_tc07_first_time_quyenbl_warn.png)
  - **Vòng 1 — `TC08` *(ảnh lịch sử bản chặn cứng Vòng 1 — đã đổi sang cảnh báo xác nhận `TC08-No`/`TC08-Yes` ở Vòng 3)*:** ![TC08 Historical](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1365_yc1167_tc08_btnxoa_qr_hard_blocked.png)
  - **Vòng 1 — `TC10` (Toa BS `xbb` trên `FrmInPhieuKCB` gộp 2 toa trước/sau):** ![TC10 xbb](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291405-1377_yc1167_tc10_xbb_before_after_composed_v2.png)
  - **Vòng 1 — `TC11` (Hồi quy `Fees.exe` độc lập Vòng 1):** ![TC11 V1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1167/202612291404-1371_yc1167_tc11_fees_standalone_regression.png)
  - **Video E2E có overlay (`TC03` / `TC06` Warm Cache Hit):** https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1167/202612291404-1367_video_agent-frmmain-cnk3_1798552240114.mp4

## [v.3.26.1229.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612293-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612293-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612293-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (YEUCAU#1145)
- **Vị trí trên phần mềm (UI HIS):** `HospitalPrinter.exe` → **Hệ thống → Cấu hình tham số → Tab Dành cho Khoa dược → Nhóm Chức năng mở khóa chứng từ**, **Mở khóa chứng từ (`FrmMoKhoaCT`)**, và **In phiếu KCB (`FrmInPhieuKCB`)**.
- **Mặc định sau cập nhật:** **TẮT (`0 = Không`)** cho cả 2 tùy chọn mới (`V_HuyKyBangKeKhiMoKhoa`, `V_HuyKyToaThuocKhiMoKhoa`); giữ tương thích ngược nếu đơn vị đã bật `current.system.cks.phieu01 = '1'`.
- **Yêu cầu CSDL / dịch vụ:** **Zero-DDL 100%** (PostgreSQL `9.4+`, lưu `current.coderun['printer_option']`), `DH.ChuKySo >= v.24.26.1225.3`, không cần sửa NodeJS / `dh-chukyso-go`. Không sửa mã nguồn C# của EXE này.
- **Wiki hướng dẫn khách hàng:** https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Huy-ky-so-khi-mo-khoa-chung-tu-YEUCAU-1145
- **DAG phát hành:** `OTH.Entity` (`v.1.26.1229.3`) → `OTH.XForms.v.1.0` (`v.1.26.1229.1`) → `OTH.XForms` (`v.1.26.1229.4`) → `HosPrinter` (`v.3.26.1229.2`) → `Printer` (`v.3.26.1229.3`).
---
### Phần 2 — Chi tiết thay đổi (YEUCAU#1145)
- ✨: [Printer | `YEUCAU#1145`] Tích hợp chức năng cấu hình hủy ký số Bảng kê `01/KBCB` và Toa thuốc khi Mở khóa chứng từ (PA A 4 lớp, Zero-DDL, 2 bước hỏi `XMsgBox`, giữ nguyên toa BS ký tại `Prescription.exe`/`Treatment.exe`, chặn cứng `TOATRANG_`). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục tình trạng in lại phiếu cũ đã ký số sau khi mở khóa chứng từ tại Printer (BV YHCT Cần Thơ `92013`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1145
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)`: `current.chungtu` + `dmnhanvien` `Index Scan` (`0.276 ms`), `current.uuid_state` fast-path PK O(1).
- 📕: Tài liệu đặc tả `Mo-ta-he-thong/Printer/Mo-ta-huy-ky-so-khi-mo-khoa-chung-tu-yeucau-1145.md` & ảnh E2E Trước/Sau (`dh-his-bridge v3.31.4`, `0% PII`, 4/4 ảnh S3):
  - ![XFrmOptionPrinter Before vs After](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1145/debug-image-printer-xfrmoptionprinter-before-after.png)
  - ![FrmMoKhoaCT Before vs After](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1145/debug-image-printer-frmmokhoact-before-after.png)
  - ![Buoc hoi 1 Toa thuoc](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1145/debug-image-printer-frmmokhoact-step1-toa.png)
  - ![Buoc hoi 2 Phieu 01](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1145/debug-image-printer-frmmokhoact-step2-phieu01.png)

## [v.3.26.1229.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612292-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#298 · PR #878)

- **Vị trí trên phần mềm (UI HIS):** `HospitalPrinter` → **In phiếu KCB (`FrmInPhieuKCB` — Mẫu `01/KBCB` QĐ 6556/697)**.
- **Mục đích:** Đóng gói phát hành **`HospitalPrinter.exe v.3.26.1229.2`** tích hợp **`OTH.Adapter.dll v.1.26.1229.2`** (`Item #344` / `e10374` — PKĐK Phương Nam `96148` & toàn hệ thống). Không sửa mã nguồn C# của EXE này.
- **Yêu cầu CSDL & hiệu năng:** **Zero-DDL 100%** (tương thích **PostgreSQL `9.4+`**). Ghi chú riêng (chưa chạy DDL): `current.qtdieutri` hiện thiếu index `(mabn, maba, makb)`.
- **Bộ phiên bản tương thích (DAG B4 — `TOLAPTRINH#298` · `PR #878`):**
  | Thứ tự DAG | Module | Phiên bản trước | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 | `OTH.Adapter.dll` | `1.26.1229.1` | `1.26.1229.2` |
  | 2 | `HospitalAdmin.exe` | `3.26.1228.4` | `3.26.1229.0` |
  | 3 | `Reports.exe` | `3.26.1229.0` | `3.26.1229.1` |
  | 4 | `HospitalPrinter.exe` (`Printer`) | `3.26.1229.1` | `3.26.1229.2` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | `TOLAPTRINH#298` · `PR #878`] Phát hành `HospitalPrinter.exe v.3.26.1229.2` tích hợp `OTH.Adapter.dll v.1.26.1229.2` (vá 5 lỗi `bant=1` / `NGOAI_TRU`: `XML01.LY_DO_VV`, `XML05`, `XML01.MA_DOITUONG_KCB` lần in đầu, `BKChiPhiKCB`, `XML01.MA_LOAI_KCB` QĐ 1804). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục mất lý do vào viện phòng khám thường (`P24`) khi khám ghép phòng BANT ngày (`P18`), lỗi nối `",;"`, lặp đôi dòng `XML05` (`P18` `10:52` & `10:56`), sót ICD cấp chuyên môn 1 lần in đầu, lẫn dòng `xoa=1` ở `01/KBCB`, và nguy cơ ép nhầm `05`/`08` cho BN có BANT đợt (`bant=0`) xuất riêng hồ sơ ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/298
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)` trên `tmp_repro_pkpn_lydovv_2912`: `sQtdieutri` `0.194 ms` (0 thêm round-trip), `GetQtdieutriBANTMetaRows` `0.042 ms`, `GetdtChandoan_xoa0` `0.067 ms`, `HasICD_capchuyenmon1` `0.141 ms`.
- 📕: Unit probe `ProbeItem344.exe` **`17/17 PASS, 0 FAIL`**, review độc lập **`0 P0 / 0 P1`**, E2E WinForms MCP Trước vs Sau (`dh-his-bridge v3.31.4`, `makb=2612022635`, `maba=N2026008710`, `0% PII`, **5/5 ảnh S3 `HTTP 200`**):
  - **Side-by-side `FrmQD3176` Bảng 5 (`XML05` 3 → 2 dòng):** ![Side-by-side Bang 5](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1168_composed_horizontal_1798516358188.png)
  - **`FrmQD3176` Bảng 5 BEFORE (3 dòng):** ![Bang 5 BEFORE](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1166_capture_e2e-rpt-before_1798516324445.png)
  - **`FrmQD3176` Bảng 5 AFTER (2 dòng):** ![Bang 5 AFTER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1167_capture_e2e-rpt-after_1798516324615.png)
  - **`FrmQD3176` Bảng 1 BEFORE:** ![Bang 1 BEFORE](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1164_capture_e2e-rpt-before_1798516314057.png)
  - **`FrmQD3176` Bảng 1 AFTER:** ![Bang 1 AFTER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1165_capture_e2e-rpt-after_1798516315956.png)

## [v.3.26.1229.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612291-NasDHSolutions.json)</sup></sup></sub>
### YEUCAU#1146 — Chức năng chọn lại Kế toán viện phí ký số trên bảng kê chi phí 01/KBCB (Hướng D · Zero-DDL)
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Vị trí trên phần mềm (UI HIS):**
  - `HospitalPrinter` → **In phiếu KCB** (`FrmInPhieuKCB`): thanh đáy **Kế toán VP ký số** hiển thị tên nhân viên đang áp dụng + nút **Chọn / Đổi kế toán VP** 1-click (loại trừ lẫn nhau với Ê kíp ký số theo máy).
  - `HospitalPrinter` → **In phiếu khám bệnh ngoại trú** (`FrmInPhieuKK`): lấy đúng Kế toán VP ký số theo ngày làm việc `dNgayLV` (không dùng nhầm ngày KCB cũ của bệnh nhân) và đồng bộ cache liên phân hệ.
  - **Cấu hình phiếu 01 theo QĐ6556** (`XFrmBK6556Option`): gắn hyperlink mở Wiki hướng dẫn ngay dưới tùy chọn Kế toán VP (bấm được cả chế độ Xem) và áp dụng nóng ngay khi bấm Lưu.
- **Mặc định an toàn:** Tự động ẩn hoàn toàn (`0px`, `0` query DB) khi `V_SudungKeToanVienPhi != 1` (Mode `0` / Mode `2`) hoặc khi bật `SuDungEKipKySoTheoMay = true`. Giữ nguyên khóa snapshot chứng từ đã ký số `PR #854` (`current.uuid_state.state = 1`).
- **Yêu cầu CSDL & hiệu năng:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`). `EXPLAIN ANALYZE` truy vấn chọn nhân viên đạt `0.414 ms` và chỉ chạy khi mở popup chọn/đổi; `0` query DB khi mở form, kích hoạt form (`Activated`) hay in bảng kê đã có cache.
- **Hướng dẫn sử dụng (Wiki `dh-assets/dh-huong-dan`):** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Chon-lai-ke-toan-vien-phi-ky-so-YEUCAU-1146) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/printer/chon-lai-ke-toan-vien-phi-ky-so-yeucau-1146.html)
- **Mô tả thay đổi hệ thống:** [Chọn lại Kế toán viện phí ký số trên bảng kê chi phí (YEUCAU#1146)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-yeucau-1146-chon-lai-ke-toan-vien-phi-ky-so.md)
- **Bảng phiên bản tương thích (DAG B4 — `YEUCAU#1146`):**
  | Thứ tự DAG | Module | Vai trò |
  | :---: | :--- | :--- |
  | 1 | `OTH.Adapter.dll` | Tầng lõi atomic cache `KeToanVienPhi.json`, `KeToanChanged`, `OptionBK6556Changed` |
  | 2 | `OTH.XForms.v.1.0.dll` | Hot-reload cấu hình & hyperlink Wiki trên `XFrmBK6556Option` |
  | 3 | `OTH.XForms.dll` | Custom `XtraUserControl` `UcKeToanVienPhiBar` & vá `BKChiPhiKCB6556` |
  | 4 | `HosPrinter.dll` / `DH.BaoCao.dll` | Tích hợp UI & vá lệch ngày / Ê kíp trên `Printer` và `Treatment` |
  | 5 | `HospitalPrinter.exe`, `Prescription.exe`, `Treatment.exe` | Bộ cài phân hệ phát hành đồng bộ |
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Printer | `YEUCAU#1146` · `PR #872`] Đóng gói phát hành đồng bộ `HospitalPrinter.exe` tích hợp chuỗi DLL (`OTH.Adapter`, `OTH.XForms.v.1.0`, `OTH.XForms`, `HosPrinter`): bổ sung thanh trạng thái **Kế toán VP ký số** (`UcKeToanVienPhiBar`) trên `FrmInPhieuKCB`, cho phép xem và đổi lại Kế toán viện phí ký số 1-click trong ngày, đồng bộ nóng với `XFrmBK6556Option` và liên phân hệ `Prescription` / `Treatment`. Không sửa mã nguồn C# của EXE này.
- 🐛: Đóng gói phát hành đồng bộ bản vá từ `HosPrinter.dll` & `OTH.XForms.dll`: loại trừ lẫn nhau thanh Kế toán VP với `pnlEKipKySo` khi bật `SuDungEKipKySoTheoMay = true`; vá Bẫy #4 (truyền cache cấu hình vào `BKChiPhiKCB6556`) và Bẫy #2 trên `FrmInPhieuKK` (`cboNgayKCB.Value` → `dNgayLV`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1146
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN ANALYZE` trên `tra_yhct_kyso_hsba_092026` đạt `0.414 ms` (chỉ chạy khi mở popup chọn/đổi); `0` query DB khi mở form, focus form hay in bảng kê đã có cache. Mô tả: [Mo-ta-yeucau-1146-chon-lai-ke-toan-vien-phi-ky-so.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-yeucau-1146-chon-lai-ke-toan-vien-phi-ky-so.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/Printer/Mo-ta-yeucau-1146-chon-lai-ke-toan-vien-phi-ky-so.md))
- 📕: Build 6/6 dự án DAG `0` lỗi, review độc lập chỉ-đọc `PASS (0 P0, đã vá sạch 3/3 P1 + 3 P2)`, E2E MCP LIVE trên `tra_yhct_kyso_hsba_092026:5433` (`dh-his-bridge v3.31.4`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, 2 ảnh ghép S3 `HTTP 200`):
  - **Printer — Đối chiếu Trước/Sau & Hot-Reload Mode 0:** ![Printer Compare](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1146/202612290242-340_debug-image-printer-frminphieukcb-compare-yeucau1146.png)
  - **Prescription (đồng bộ nóng 3 form), Treatment (QĐ 697) & XFrmBK6556Option Wiki Link:** ![Multi-module Sync & Wiki](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1146/202612290242-341_debug-image-multimodule-sync-wiki-yeucau1146.png)

## [v.3.26.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612290-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#284 · PR #856)
- **Màn hình:** Register → **Nhận bệnh** (Thêm / Chỉnh); Printer → **In phiếu KCB** (chuột phải lưới bệnh nhân → *Tra cứu lũy kế miễn cùng chi trả*, *Chỉnh thông tin*); Treatment → **Chỉnh đối tượng**, **Bảo hiểm 2**.
- **Mặc định:** bật sẵn, không có tham số mới. Kiểm tra thông tuyến khi lưu theo `reg.thongtuyen` (có KTTT thì mới ghi trường nguồn cổng); ngưỡng miễn = 6 x `luongtt`.
- **Yêu cầu CSDL / dịch vụ:** Zero-DDL, PostgreSQL 9.2+. Bảng `current.lichsuthongtuyen` không bắt buộc (thiếu thì chỉ ghi log cảnh báo). Cần kết nối cổng BHXH như hiện tại.
- **Phát hành đồng bộ (DAG):** `OTH.Adapter` → `HosReg.DataAccess` → `OTH.XForms` → `HosReg.Plus` → `HosReg.Code` → `Treatment`, `Prescription`, `HosPrinter` → `HospitalRegister.exe`, `Printer.exe`. Không có API mới dùng chéo giữa các DLL.
- **Hướng dẫn:** [Wiki dh-assets/dh-huong-dan](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki) · Mô tả: [Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Printer] TOLAPTRINH#284: Cập nhật DLL `HosPrinter`, `HosReg.Plus`, `OTH.Adapter`: menu tra lũy kế MCCT trên In phiếu KCB; Hiệu chỉnh thông tin không xóa ngược ngày miễn.
- 🐛: Printer không ghi nhận lũy kế cổng theo dòng; Hiệu chỉnh xóa ngày miễn vừa tra.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/284
- 📗: Zero-DDL, không thêm tham số; câu cập nhật theo `(mabn, makb)` / `(mabn, maba)` dùng index sẵn có (Index Scan 0,024 ms trên ~894 nghìn lượt). Mô tả: [Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/BHXH-THONGTUYEN/Mo-ta-tolaptrinh-284-luy-ke-mcct-bao-toan-truong-kttt.md))
- 📕: E2E cổng BHXH GIẢ LẬP trên DB tái hiện PKĐK Phương Nam `tmp_repro_pkpn_luyke_2812`: SAU sửa 27/27 PASS (TRƯỚC sửa 12/27 - tái hiện đúng lỗi); review độc lập chỉ-đọc 6 vòng (vòng cuối 0 P0/P1), đã xử lý 1 P0 + 4 P1 + các P2.
  - ![Thêm mới TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-284/debug-image-register-frmdangkybh-truoc-sau-284-them-moi.png)
  - ![Chỉnh sửa hành chính TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-284/debug-image-register-frmdangkybh-truoc-sau-284-chinh.png)
  - ![Vượt ngưỡng 6 x LCS TRƯỚC/SAU](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-284/debug-image-register-frmdangkybh-truoc-sau-284-vuot-nguong.png)

## [v.3.26.1228.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612285-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612285-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612285-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):** `Prescription` → **Khám bệnh** (`FrmKhamBenh`) → **In phiếu 01/KBCB** (`FrmInPhieuKK`), và `HospitalPrinter` → **In phiếu KCB / Cập nhật giờ kết thúc KCB** (`XFrmInPhieuKCB`, `XFrmCapNhatGioKTKCB`).
- **Mục đích:** Khắc phục triệt để lỗi **giờ y lệnh công khám (`KB03`) bằng giờ ra viện (`NGAY_YL == NGAY_RA`)** khi in Phiếu 01/KBCB và xuất hồ sơ giám định BHYT XML 130/4750 (PKĐK Phương Nam `96148` & toàn hệ thống).
- **Trải nghiệm vận hành (UX 0-click / 1-click):**
  - Khi cơ sở bật `Sophuttoithieuinphieu > 0`: hệ thống tự đối chiếu cả **công khám (`current.chidinhcls` kho `KB`)** và **khám bệnh (`current.khambenh`)** ngoài các nhánh CLS/toa thuốc; nếu chưa đạt mốc hợp lệ thì hiện hộp đếm lùi 0-click kèm nhãn rõ mốc gốc (vd `Công khám (KB03): HH:mm:ss`) và tự động in khi đủ giờ.
  - Khi cơ sở để `Sophuttoithieuinphieu = 0`: chỉ kích hoạt rào chắn chống trùng phút `YYYYMMDDHH24MI` nếu giờ in nằm **cùng phút** với mốc y lệnh lớn nhất (tự chờ sang phút kế tiếp 0-click; nếu đã sang phút mới thì **0 popup**, in thẳng).
  - Tại cửa ngõ `HospitalPrinter` (`XFrmInPhieuKCB` / `XFrmCapNhatGioKTKCB`) và `FrmKhamBenh`: chặn chọn giờ kết thúc khám cùng phút với giờ y lệnh lớn nhất và hỗ trợ gợi ý 1-click sang phút hợp lệ kế tiếp.
- **Yêu cầu CSDL & hiệu năng:** **`Zero-DDL 100%`** — không thêm bảng/cột/index, tương thích hoàn toàn **PostgreSQL `9.4+`**. `EXPLAIN (ANALYZE, BUFFERS)` trên DB thật lớn đạt `0.540 ms` (28.52 GB) và `0.915 ms` (39.04 GB), 6/6 Index Scan/Index Only Scan, `0` Seq Scan.
- **Bảng phiên bản tương thích (6 repo DAG — `TOLAPTRINH#293` · `PR #867`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `OTH.Adapter.dll` | `v.1.26.1228.3` |
  | 2 | `DH.XML4750.dll` | `v.1.26.1228.1` |
  | 3 | `OTH.XForms.dll` | `v.1.26.1228.4` |
  | 4 | `HosPrinter.dll` | `v.3.26.1228.2` |
  | 5 | `Prescription.exe` | `v.3.26.1228.3` |
  | 5 | `HospitalPrinter.exe` | `v.3.26.1228.5` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | `TOLAPTRINH#293` · `PR #867`] Phát hành `HospitalPrinter.exe v.3.26.1228.5` tích hợp đồng bộ chuỗi DAG (`OTH.Adapter v.1.26.1228.3` → `DH.XML4750 v.1.26.1228.1` → `OTH.XForms v.1.26.1228.4` → `HosPrinter v.3.26.1228.2`) cho các cửa ngõ in Phiếu 01/KBCB (`XFrmInPhieuKCB`, `XFrmCapNhatGioKTKCB`, `ClsHauThem`). Không sửa mã nguồn C# của EXE này.
- 🐛: Đóng gói phát hành đồng bộ `HospitalPrinter.exe` để bảo đảm rào chắn cùng phút `NGAY_YL < NGAY_RA` (kể cả công khám `KB03` và khi `Sophuttoithieuinphieu = 0`) hoạt động nhất quán trên cả `Prescription.exe` và `HospitalPrinter.exe`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/293
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)` đạt `0.540 ms` trên `pkpn_26122026_full` (28.52 GB, 6/6 Index Scan/Index Only Scan, `0` Seq Scan) và `0.915 ms` trên `pknp_26122026_full` (39.04 GB, 60 dòng/lượt, 6/6 Index Scan/Index Only Scan, `0` Seq Scan).
- 📕: Build Release 6/6 dự án DAG `0` lỗi, review độc lập chỉ-đọc `PASS (0 P0 / 0 P1)`, E2E MCP LIVE Case 1–4 trên `tmp_repro_pkpn_gioyl_rv_2812` (`dh-his-bridge`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `6/6` ảnh S3 `HTTP 200`, `XML4750/130` `0 findings`):
  - **Tổng hợp 4 Case Sau sửa (2x2):** ![TOLAPTRINH#293 E2E Composite](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1325_tolaptrinh_293_e2e_after_composite.png)
  - **Case 1 (PKPN `Sophut=1.0`, đếm lùi A7 0-click hiện mốc `KB03`):** ![Case 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1320_case1_pkpn_a7_countdown_kb03.png)
  - **Case 2A (`Sophut=0`, rào chắn cùng phút tự chờ sang phút kế tiếp 0-click):** ![Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1321_case2a_same_minute_guard_param0.png)
  - **Case 3A (`HospitalPrinter` — `XFrmInPhieuKCB` chặn cùng phút & gợi ý 1-click):** ![Case 3A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1322_case3a_xfrminphieukcb_1click_kb03.png)
  - **Case 3B (`HospitalPrinter` — `XFrmCapNhatGioKTKCB` chặn cùng phút & gợi ý 1-click):** ![Case 3B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1323_case3b_xfrmcapnhatgioktkcb_1click_kb03.png)
  - **Case 4 (Hồi quy ca hợp lệ & đối chiếu `XML01 NGAY_RA=202612281529 > NGAY_YL=1526`, 0 findings):** ![Case 4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1324_case4_xml01_ngayra_after.png)

## [v.3.26.1228.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612284-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612284-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612284-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):** `Prescription` → **Khám bệnh** (`FrmKhamBenh`) → **In phiếu 01/KBCB** (`FrmInPhieuKK`), và `HospitalPrinter` → **In phiếu KCB / Cập nhật giờ kết thúc KCB** (`XFrmInPhieuKCB`, `XFrmCapNhatGioKTKCB`).
- **Mục đích:** Khắc phục triệt để lỗi **giờ y lệnh công khám (`KB03`) bằng giờ ra viện (`NGAY_YL == NGAY_RA`)** khi in Phiếu 01/KBCB và xuất hồ sơ giám định BHYT XML 130/4750 (PKĐK Phương Nam `96148` & toàn hệ thống).
- **Trải nghiệm vận hành (UX 0-click / 1-click):**
  - Khi cơ sở bật `Sophuttoithieuinphieu > 0`: hệ thống tự đối chiếu cả **công khám (`current.chidinhcls` kho `KB`)** và **khám bệnh (`current.khambenh`)** ngoài các nhánh CLS/toa thuốc; nếu chưa đạt mốc hợp lệ thì hiện hộp đếm lùi 0-click kèm nhãn rõ mốc gốc (vd `Công khám (KB03): HH:mm:ss`) và tự động in khi đủ giờ.
  - Khi cơ sở để `Sophuttoithieuinphieu = 0`: chỉ kích hoạt rào chắn chống trùng phút `YYYYMMDDHH24MI` nếu giờ in nằm **cùng phút** với mốc y lệnh lớn nhất (tự chờ sang phút kế tiếp 0-click; nếu đã sang phút mới thì **0 popup**, in thẳng).
  - Tại cửa ngõ `HospitalPrinter` (`XFrmInPhieuKCB` / `XFrmCapNhatGioKTKCB`) và `FrmKhamBenh`: chặn chọn giờ kết thúc khám cùng phút với giờ y lệnh lớn nhất và hỗ trợ gợi ý 1-click sang phút hợp lệ kế tiếp.
- **Yêu cầu CSDL & hiệu năng:** **`Zero-DDL 100%`** — không thêm bảng/cột/index, tương thích hoàn toàn **PostgreSQL `9.4+`**. `EXPLAIN (ANALYZE, BUFFERS)` trên DB thật lớn đạt `0.540 ms` (28.52 GB) và `0.915 ms` (39.04 GB), 6/6 Index Scan/Index Only Scan, `0` Seq Scan.
- **Bảng phiên bản tương thích (6 repo DAG — `TOLAPTRINH#293` · `PR #867`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `OTH.Adapter.dll` | `v.1.26.1228.3` |
  | 2 | `DH.XML4750.dll` | `v.1.26.1228.1` |
  | 3 | `OTH.XForms.dll` | `v.1.26.1228.4` |
  | 4 | `HosPrinter.dll` | `v.3.26.1228.2` |
  | 5 | `Prescription.exe` | `v.3.26.1228.2` |
  | 5 | `HospitalPrinter.exe` | `v.3.26.1228.4` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | `TOLAPTRINH#293` · `PR #867`] Phát hành `HospitalPrinter.exe v.3.26.1228.4` tích hợp đồng bộ chuỗi DAG (`OTH.Adapter v.1.26.1228.3` → `DH.XML4750 v.1.26.1228.1` → `OTH.XForms v.1.26.1228.4` → `HosPrinter v.3.26.1228.2`) cho các cửa ngõ in Phiếu 01/KBCB (`XFrmInPhieuKCB`, `XFrmCapNhatGioKTKCB`, `ClsHauThem`). Không sửa mã nguồn C# của EXE này.
- 🐛: Đóng gói phát hành đồng bộ `HospitalPrinter.exe` để bảo đảm rào chắn cùng phút `NGAY_YL < NGAY_RA` (kể cả công khám `KB03` và khi `Sophuttoithieuinphieu = 0`) hoạt động nhất quán trên cả `Prescription.exe` và `HospitalPrinter.exe`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/293
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)` đạt `0.540 ms` trên `pkpn_26122026_full` (28.52 GB, 6/6 Index Scan/Index Only Scan, `0` Seq Scan) và `0.915 ms` trên `pknp_26122026_full` (39.04 GB, 60 dòng/lượt, 6/6 Index Scan/Index Only Scan, `0` Seq Scan).
- 📕: Build Release 6/6 dự án DAG `0` lỗi, review độc lập chỉ-đọc `PASS (0 P0 / 0 P1)`, E2E MCP LIVE Case 1–4 trên `tmp_repro_pkpn_gioyl_rv_2812` (`dh-his-bridge`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, `6/6` ảnh S3 `HTTP 200`, `XML4750/130` `0 findings`):
  - **Tổng hợp 4 Case Sau sửa (2x2):** ![TOLAPTRINH#293 E2E Composite](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1325_tolaptrinh_293_e2e_after_composite.png)
  - **Case 1 (PKPN `Sophut=1.0`, đếm lùi A7 0-click hiện mốc `KB03`):** ![Case 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1320_case1_pkpn_a7_countdown_kb03.png)
  - **Case 2A (`Sophut=0`, rào chắn cùng phút tự chờ sang phút kế tiếp 0-click):** ![Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1321_case2a_same_minute_guard_param0.png)
  - **Case 3A (`HospitalPrinter` — `XFrmInPhieuKCB` chặn cùng phút & gợi ý 1-click):** ![Case 3A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1322_case3a_xfrminphieukcb_1click_kb03.png)
  - **Case 3B (`HospitalPrinter` — `XFrmCapNhatGioKTKCB` chặn cùng phút & gợi ý 1-click):** ![Case 3B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1323_case3b_xfrmcapnhatgioktkcb_1click_kb03.png)
  - **Case 4 (Hồi quy ca hợp lệ & đối chiếu `XML01 NGAY_RA=202612281529 > NGAY_YL=1526`, 0 findings):** ![Case 4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/fix/tolaptrinh-293-gioyl-rv/202612281415-1324_case4_xml01_ngayra_after.png)

## [v.3.26.1228.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612283-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Phát hành `HospitalPrinter.exe v.3.26.1228.3` tích hợp `LibraryApp v.4.26.1228.0` và `OTH.XForms.v.1.0 v.1.26.1228.1`: mở lại đầy đủ **3 hàng** trên màn hình `Hệ thống → Cấu hình máy` của `HospitalPrinter` bị ẩn từ đợt `YEUCAU#1142` (**Phân khu số thứ tự** `phankhu`, **Khu vực** `makv` lọc `loai = 5`, **Phân khu ký di động** `phankhu_ky`), giữ ẩn hàng `Mã máy` CLS (`mamay`), giữ gọn nút `Chọn kho...` (khi bật tùy chọn) và gắn link `Hướng dẫn (Wiki)` ngay trên thanh đáy form.
- **Tài liệu hướng dẫn triển khai & sử dụng (Wiki):** [Kho dược — Cấu hình nhiều kho dược trên cùng máy tính](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Kho-duoc-Cau-hinh-nhieu-kho-duoc-tren-cung-may-tinh) (đã kiểm chứng `HTTP 200`, bao phủ cả luồng cũ và luồng phân quyền kho `YEUCAU#1142`).
- **Yêu cầu CSDL:** **`Zero-DDL`** (tương thích hoàn toàn **PostgreSQL `9.4+`**; CSDL cũ thiếu cột `cauhinhmay.phankhu_ky` tự khóa ô kèm tooltip, không crash).

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | LibraryApp | `PR #861` (`d56b18afc9`)] Phát hành `HospitalPrinter.exe v.3.26.1228.3` (tích hợp `LibraryApp v.4.26.1228.0` & `OTH.XForms.v.1.0 v.1.26.1228.1`):
  - Mở lại và xếp sát 3 hàng trên `FrmCauHinhMay` cho `HopitalModule.Printer` (`681×456`, bước `27px`, 0 khoảng trắng chết): `Phân khu số thứ tự` (`phankhu`), `Khu vực` (`makv`, `loai=5`), `Phân khu ký di động` (`phankhu_ky`); giữ ẩn `Mã máy` CLS (`mamay`).
  - Bảo toàn 100% bố cục thu gọn `681×375` cho `HospitalMedicine` / `HospitalSecondStore` (không ghi đè chéo `phankhu`/`makv`/`phankhu_ky` của `Printer` cùng `tenmayw`) và `681×569` cho `Prescription` / `Diagnose`.
  - Gắn link `Hướng dẫn (Wiki)` trên `FrmCauHinhMay` (`Printer`/`Medicine`/`SecondStore`) và `UcQuanLyKhoDuocNT` (Tab 3 `HospitalAdmin`).
- 🐛: Sửa guard lưu DB theo `Visible`/`Enabled` từng control (`mamay`, `phankhu` hỗ trợ xóa về `NULL`, `LuuPhanKhuKy()`), nạp tươi `phankhu` trong `LoadData()`, và fallback `strComputerName` trong `NapPhanKhuKy()` khi cấu hình lần đầu để không xóa trắng `phankhu_ky` của phân hệ khác cùng máy Windows.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/292
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` (đã xác minh `EXPLAIN` và E2E thực tế trên PG `11.19` + PG `9.4.26`).
- 📕: Build Release `0` lỗi, review độc lập chỉ-đọc `0 P0 / 0 P1`, E2E MCP (`dh-his-bridge` v3.31.3) PASS toàn bộ Case 1–5 + Admin Tab 3 + PG 9.4 (`0% PII`, 5/5 ảnh S3 `HTTP 200`):
  - **Case 1 & 2 — `HospitalPrinter` Trước vs Sau (`681×375` → `681×456` + `Chọn kho...` + link Wiki):** ![1285_t292-compare-printer-before-after.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1285_t292-compare-printer-before-after.png)
  - **Case 3 — Hồi quy `HospitalMedicine` & `HospitalSecondStore` (`681×375`, 0 ghi đè chéo):** ![1286_t292-compare-regression-med-sec.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1286_t292-compare-regression-med-sec.png)
  - **Case 4 — Hồi quy `Prescription` & `Diagnose` (`681×569`):** ![1287_t292-compare-regression-pre-diag.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1287_t292-compare-regression-pre-diag.png)
  - **Bổ sung `e10055` — `HospitalAdmin` Tab 3 (`UcQuanLyKhoDuocNT`) link Wiki:** ![1278_t292-case6-admin-tab3-wiki-clean.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1278_t292-case6-admin-tab3-wiki-clean.png)
  - **Case 2c — CSDL cũ PG `9.4` thiếu cột `phankhu_ky` (tự khóa, không crash):** ![1284_t292-case2c-printer-nophankhuky-pg94.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1284_t292-case2c-printer-nophankhuky-pg94.png)

## [v.3.26.1228.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612282-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Phát hành HospitalPrinter.exe v.3.26.1228.2 tích hợp LibraryApp v.4.26.1228.0 và OTH.XForms.v.1.0 v.1.26.1228.1: mở lại đầy đủ **3 hàng** trên màn hình Hệ thống → Cấu hình máy của HospitalPrinter bị ẩn từ đợt YEUCAU#1142 (**Phân khu số thứ tự** phankhu, **Khu vực** makv lọc loai = 5, **Phân khu ký di động** phankhu_ky), giữ ẩn hàng Mã máy CLS (mamay), giữ gọn nút Chọn kho... (khi bật tùy chọn) và gắn link Hướng dẫn (Wiki) ngay trên thanh đáy form.
- **Tài liệu hướng dẫn triển khai & sử dụng (Wiki):** [Kho dược — Cấu hình nhiều kho dược trên cùng máy tính](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Kho-duoc-Cau-hinh-nhieu-kho-duoc-tren-cung-may-tinh) (đã kiểm chứng HTTP 200, bao phủ cả luồng cũ và luồng phân quyền kho YEUCAU#1142).
- **Phạm vi phát hành (6 repo DAG):** LibraryApp v.4.26.1228.0 → OTH.XForms.v.1.0 v.1.26.1228.1 → HospitalPrinter.exe v.3.26.1228.2 → HospitalMedicine.exe v.3.26.1228.0 → HospitalSecondStore.exe v.3.26.1228.0 → HospitalAdmin.exe v.3.26.1228.3.
- **Yêu cầu CSDL:** **Zero-DDL** (tương thích hoàn toàn **PostgreSQL 9.4+**; CSDL cũ thiếu cột cauhinhmay.phankhu_ky tự khóa ô kèm tooltip, không crash).

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | LibraryApp | PR #861 (d56b18afc9)] Phát hành HospitalPrinter.exe v.3.26.1228.2 (tích hợp LibraryApp v.4.26.1228.0 & OTH.XForms.v.1.0 v.1.26.1228.1):
  - Mở lại và xếp sát 3 hàng trên FrmCauHinhMay cho HopitalModule.Printer (681×456, bước 27px, 0 khoảng trắng chết): Phân khu số thứ tự (phankhu), Khu vực (makv, loai=5), Phân khu ký di động (phankhu_ky); giữ ẩn Mã máy CLS (mamay).
  - Bảo toàn 100% bố cục thu gọn 681×375 cho HospitalMedicine / HospitalSecondStore (không ghi đè chéo phankhu/makv/phankhu_ky của Printer cùng 	enmayw) và 681×569 cho Prescription / Diagnose.
  - Gắn link Hướng dẫn (Wiki) trên FrmCauHinhMay (Printer/Medicine/SecondStore) và UcQuanLyKhoDuocNT (Tab 3 HospitalAdmin).
- 🐛: Sửa guard lưu DB theo Visible/Enabled từng control (mamay, phankhu hỗ trợ xóa về NULL, LuuPhanKhuKy()), nạp tươi phankhu trong LoadData(), và fallback strComputerName trong NapPhanKhuKy() khi cấu hình lần đầu để không xóa trắng phankhu_ky của phân hệ khác cùng máy Windows.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/292
- 📗: Zero-DDL 100%, tương thích PostgreSQL 9.4+ (đã xác minh EXPLAIN và E2E thực tế trên PG 11.19 + PG 9.4.26).
- 📕: Build Release   lỗi, review độc lập chỉ-đọc   P0 / 0 P1, E2E MCP (dh-his-bridge v3.31.3) PASS toàn bộ Case 1–5 + Admin Tab 3 + PG 9.4 ( % PII, 5/5 ảnh S3 HTTP 200):
  - **Case 1 & 2 — HospitalPrinter Trước vs Sau (681×375 → 681×456 + Chọn kho... + link Wiki):** ![1285_t292-compare-printer-before-after.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1285_t292-compare-printer-before-after.png)
  - **Case 3 — Hồi quy HospitalMedicine & HospitalSecondStore (681×375, 0 ghi đè chéo):** ![1286_t292-compare-regression-med-sec.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1286_t292-compare-regression-med-sec.png)
  - **Case 4 — Hồi quy Prescription & Diagnose (681×569):** ![1287_t292-compare-regression-pre-diag.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1287_t292-compare-regression-pre-diag.png)
  - **Bổ sung 10055 — HospitalAdmin Tab 3 (UcQuanLyKhoDuocNT) link Wiki:** ![1278_t292-case6-admin-tab3-wiki-clean.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1278_t292-case6-admin-tab3-wiki-clean.png)
  - **Case 2c — CSDL cũ PG 9.4 thiếu cột phankhu_ky (tự khóa, không crash):** ![1284_t292-case2c-printer-nophankhuky-pg94.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1284_t292-case2c-printer-nophankhuky-pg94.png)

## [v.3.26.1228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612281-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Khắc phục triệt để lỗi tự cập nhật tên ê-kíp và 3 mốc giờ ký số (`+5s/+10s`) khi máy/ê-kíp khác in lại Phiếu `01/KBCB` (PKĐK Nam Phương `96152`). Khi in lần 1 thành công, hệ thống tự động khóa nguyên vẹn ê-kíp (`Người lập bảng kê`, `Kế toán viện phí`) cùng 3 mốc giờ ký (`Người lập BK / Người bệnh / Kế toán VP`) và giờ kết thúc; các lần in lại sau (kể cả trên máy cầm ê-kíp khác) giữ nguyên ê-kíp & giờ ký gốc. Chỉ sau khi **Mở khóa chứng từ** (`FrmMoKhoaCT`) thì lần in lại kế tiếp mới cập nhật sang ê-kíp & giờ mới.
- **Phạm vi phát hành (4 repo DAG):** `XtraRPT v.3.26.1228.1` → `OTH.XForms v.1.26.1228.1` → `HosPrinter v.3.26.1228.1` → `HospitalPrinter.exe v.3.26.1228.1`.
- **Yêu cầu CSDL & hiệu năng:** **`Zero-DDL`** (tương thích hoàn toàn **PostgreSQL `9.4+`**, không dùng `ON CONFLICT`, không cần chạy SQL nâng cấp), tái sử dụng bảng sẵn `current.uuid_state` & hàm `current.insert_uuid_state`, **`0` round-trip LAN thêm** (`dain = 0` không chạm `pk_uuid_state` — `0` buffer hit, `0.045 ms`; `dain > 0` đọc qua PK `0.088 ms`).
- **Ảnh hưởng khách hàng tắt Ê-kíp / CKS:** **`0` ảnh hưởng** — khi tắt đồng thời `cks.phieu01` và `SuDungEKipKySoTheoMay`, hệ thống bỏ qua hoàn toàn (**`0` câu SQL phát sinh**), giữ nguyên quy tắc ký số 3 tầng DH-EMR (`PR #848`).

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | HosPrinter | OTH.XForms | XtraRPT | `PR #854` (`ab6a34b2a1`)] Phát hành `HospitalPrinter.exe v.3.26.1228.1` (tích hợp `XtraRPT v.3.26.1228.1`, `OTH.XForms v.1.26.1228.1`, `HosPrinter v.3.26.1228.1`):
  - Khóa định danh ổn định UUID v5 trên `current.uuid_state` (`Phieu01EkipLockStore.cs`, `0% PII` trong JSONB), gộp đọc `CASE WHEN COALESCE(t.dain, 0) > 0 THEN (SELECT ...) ELSE '' END` ngay trong truy vấn `dain` tươi (`0` round-trip LAN thêm, `0` buffer hit khi `dain = 0`).
  - Ghi snapshot (`state = 1`) **chỉ sau khi ký/in thành công** bằng `pg_advisory_xact_lock` + `first-writer-wins` + `current.insert_uuid_state(...)` (100% PG `9.4+`, `0` `ON CONFLICT`).
  - In lại (`dain > 0 && state == 1`): không chặn máy cầm ê-kíp khác; ưu tiên `TryLayPdfDaKyConHieuLuc` (chặn PDF `[ĐÃ HỦY KÝ]` `trang_thai = 5 / da_huy = true`) lấy PDF gốc đã ký (0 gọi CA) khi Gateway bật kho EMR; nếu tắt kho EMR thì khôi phục nguyên vẹn ê-kíp gốc + 3 mốc giờ ký + `pNgayKetThucTheoGioKyKT`.
  - Mở khóa chứng từ (`FrmMoKhoaCT.cs`: `btnChon`, `btnExcel`, `setNullNgayInPhieu`): đồng bộ chuyển `current.uuid_state` sang `state = 5` (giữ JSON audit), kể cả khi `cks.phieu01 = 0 && SuDungEKipKySoTheoMay = true`.
- 🐛: Vá guard `IsTrueBenhAnHoSo` để `NGOAI_TRU` (kể cả BANT thanh toán hàng ngày `bant = 1`) luôn tra đúng `current.psdangky.dain`; tinh chỉnh `attachCts` trên probe `QT10` tương thích máy dùng ê-kíp khác tài khoản đăng nhập (`PR #848`) mà không phá quy tắc 3 tầng DH-EMR; gate `IsCksUrlConfigured()` cho Preview non-CKS.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/285
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` (0 `ON CONFLICT`). `EXPLAIN (ANALYZE, BUFFERS)` trên `tmp_repro_pknp_ekip_2812`: `dain = 0` (`pk_uuid_state never executed`, `shared hit = 1`, `0.045 ms`); `dain > 0` (`pk_uuid_state 0.005 ms`, `shared hit = 2`, `0.088 ms`).
- 📕: Build Release 3/3 module DAG `0` lỗi, review độc lập chỉ-đọc `0 P0 / 0 P1`, E2E `TC-01..TC-06` (`23/23` assertions PASS, `0% PII`, `HTTP 200`, đủ **3/3 ảnh E2E S3**):
  - **Tổng hợp Trước/Sau & EXPLAIN (`0% PII`):** ![item317_03_compose_e2e_summary_masked.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-317/202612280710-1273_item317_03_compose_e2e_summary_masked.png)
  - **`FrmInPhieuKCB` — Máy `N88` (`ANH VY 173/169`) in lại ca đã khóa `DANG` (`0% PII`):** ![item317_01_frminphieukcb_ekip_n88_masked.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-317/202612280710-1271_item317_01_frminphieukcb_ekip_n88_masked.png)
  - **`FrmMoKhoaCT` — Mở khóa chứng từ đồng bộ `current.uuid_state` `state = 5` (`0% PII`):** ![item317_02_frmmokhoact_unlock_masked.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-317/202612280710-1272_item317_02_frmmokhoact_unlock_masked.png)

## [v.3.26.1227.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612272-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Gộp in **Bảng kê 01/BV (BANT theo đợt)** trực tiếp vào radio **`Bệnh án Ng.Trú` (`rdoBANT`)** tại `Printer → In phiếu KCB`; bấm **`In toa thuốc + Mẫu BHYT`** 1 lần vừa trừ kho/in toa vừa in `01/BV` (bỏ radio thừa `BANT theo đợt (01/BV)`). Thêm **`Xem trước Bảng kê 01/BV (BANT đợt)`** (xem thuần, không trừ kho, không tăng lượt in) & **`Xem lịch sử in Bảng kê 01/BV`** trên mũi tên **`▼`** của nút `In toa thuốc + Mẫu BHYT`.
- **Phạm vi ảnh hưởng & mặc định:** Mặc định **TẮT (`0`)** tại `OptionPrinter → Dành cho Khoa dược → Quản lý bệnh án ngoại trú → In bảng kê 01/BV BANT theo đợt`. Không ảnh hưởng 7 radio còn lại, không mọc mũi tên `▼` khi tắt, không ảnh hưởng Nhà thuốc (`khoaduoc = 2`), không ảnh hưởng `Fees.exe` / `Prescription.exe` / `Treatment.exe`.
- **Yêu cầu CSDL / dịch vụ kèm theo:** `Zero-DDL` (tương thích PG `9.4+`).
- **Phiên bản tương thích:** `OTH.XForms.dll v.1.26.1227.6`, `HosPrinter.dll v.3.26.1227.1`, `HospitalPrinter.exe v.3.26.1227.2` (tương thích ngược với `Fees.exe v3.26.1226.1+`).
- **Hướng dẫn sử dụng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-In-bang-ke-01BV-BANT-theo-dot-Printer-Fees-YEUCAU-1155) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/printer/in-bang-ke-01bv-bant-theo-dot-printer-fees-yeucau-1155.html)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Printer | HosPrinter | OTH.XForms | PR #847 (`d7d6afc852`)] Phát hành `HospitalPrinter.exe v.3.26.1227.2` (tích hợp `OTH.XForms.dll v.1.26.1227.6` & `HosPrinter.dll v.3.26.1227.1`): gộp in `01/BV` BANT theo đợt vào radio **`Bệnh án Ng.Trú` (`rdoBANT`)**, gỡ radio thừa `rdoBantTheoDot` (`panel5.Height = 78`), bổ sung pure-preview `PreviewOnlyCleanDialogByOption` (`XemTruocThuanBangKe01`) & `Xem lịch sử in Bảng kê 01/BV` trên dropdown `btnIn ▼` tương thích 100% `UnifiedPrintSign`, miễn trừ `ToaXuatVien == 2` cho `YEUCAU#1148`.
- 🐛: Khắc phục KT1 `#71385` (Lỗi A mất thuốc & không trừ kho, Lỗi B lệch `ravien`/`madt`/`ct.namkt` mất ca), khóa đủ `R1..R12` + `R13a` (`maubhyt_qd3455 != "1"` chống in đúp) + `R13b` (cấu hình lệch `madv = '14'` / `msdvcp = '13'` có `dmkhocp.khoaduoc = 2`), chống trừ kho kép (`R2`) và đồng bộ 2 dòng `dain=0/1` (`R10`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1155
- 📗: Zero-DDL PG `9.4+`; `GetBenhNhanBANT` giữ nguyên `GROUP BY` (`MAX(...)`, parity `238 = 238`, `shared hit = 6886`, `29.4 ms`; `341 = 341` trên DB `1.27 GB`); PK `bnnoitru` `0.024 ms`.
- 📕: Đầy đủ **9/9 ảnh E2E S3 (`T1..T8`, `0% PII`, `HTTP 200`):**
  - T1 (`Option=0`, Non-Admin, `R6/R7`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1205_yc1155_pa1_T1_opt0_pure.png)
  - T2 (`Option=2`, `R10`, đủ thuốc + CLS): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1207_yc1155_pa1_T2_rdobant_list_costs.png)
  - T3 (Xem trước thuần `ravien=0` vs `ravien=1`, `R3/R4`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612271506-1221_yc1155_pa1_T3_preview_compare.png)
  - T4 (1 click trừ kho + mở `01/BV` `ravien=0`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1211_yc1155_pa1_T4_01bv_modal.png)
  - T5 (Chống trừ kho kép `R2`, `solanin=2`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1212_yc1155_pa1_T5_solanin2_no_double_stock.png)
  - T6 (Stale UI `ravien=0→1` đọc tươi bỏ watermark): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1222_yc1155_pa1_T6_stale_ui_and_pdf.png)
  - T7a (`Option=1` + `ravien=0`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1215_yc1155_pa1_T7a_mode1_ravien0.png)
  - T7b (`ketthucbant=1` + `#1148=Chặn` + `R5/R8/R10`): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612271506-1216_yc1155_pa1_T7b_ketthucbant1_r5_r8_r10.png)
  - T8 (`UnifiedPrintSign` ON/OFF & Nhà thuốc `13/13` + lệch `14/13`, `R6/R9/R13b`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612271506-1223_yc1155_pa1_T8_unified_and_nhathuoc.png)

## [v.3.26.1227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612271-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Bổ sung cấu hình **Cảnh báo / chặn in Phiếu 01 (Bảng kê KCB)** tại `Printer` (`XFrmOptionPrinter` → tab *Dành cho Khoa dược*) khi bác sĩ chưa xác nhận kết thúc khám (`madv_inphieu` hoặc `ket_qua_dtri` còn trống), kèm 3 tùy chọn đối tượng áp dụng (`BHYT`, `Thu phí`, `Vừa BHYT + Thu phí`).
- **Phạm vi ảnh hưởng & mặc định an toàn:** Mặc định **`0` (Cho phép / Không kiểm tra)** và 3 cờ đối tượng `false` (`0` truy vấn phát sinh thêm khi chưa bật). Khi lần đầu chuyển từ `0` sang `1` hoặc `2`, giao diện tự động tick sẵn cả 3 đối tượng.
- **CSDL:** `Zero-DDL` 100% (lưu JSON trong `current.coderun` `code = 'printer_option'`, tương thích PostgreSQL `9.4+`).
- **Phiên bản tương thích đợt phát hành:** `OTH.Entity v1.26.1227.0`, `OTH.XForms.v.1.0 v1.26.1227.1`, `HosPrinter v3.26.1227.0`, `Printer v3.26.1227.1`.
- **Tài liệu mô tả:** [Mo-ta-Canh-bao-chan-in-phieu-KCB-chua-xac-nhan-ket-thuc-kham.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-Canh-bao-chan-in-phieu-KCB-chua-xac-nhan-ket-thuc-kham.md)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Printer | HosPrinter | OTH.XForms.v.1.0 | OTH.Entity] Phát hành `HospitalPrinter.exe v3.26.1227.1` cho chức năng cảnh báo/chặn in Phiếu 01 khi chưa xác nhận kết thúc khám (`V_KiemTraKetThucKhamTruocKhiInPhieu01`, 3 mức `0/1/2` + 3 đối tượng `BHYT` / `Thu phí` / `Vừa BHYT + Thu phí`), chặn trước `TOLAPTRINH#237` và trước mọi side-effect tại `btnIn_Click`, `btnKhongIn_Click`, `BtnInBADT01KBCB_Click` (`!isHuyKy`), không miễn trừ `btnBnKhongKyTen`.
- 🐛: Lazy-evaluate `ResolvePatientSignMakb` (`0` query DB cho mức `0`, nhánh miễn trừ và đối tượng không tích chọn); xử lý đúng BANT quyết toán trong ngày (`bant = 1`), bẫy 375 hồ sơ thiếu `ket_qua_dtri`, bẫy `chidinhcls.bhyt = 1` giả trên BN `dt.bhyt = 0`, loại trừ dịch vụ chênh lệch BHYT (`dichvu = 1 AND chenhlech > 0`) và lọc toa thực xuất (`pshdxn.soluong > 0`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1148
- 📗: Zero-DDL 100%; `EXPLAIN (ANALYZE, BUFFERS)`: `Index Scan using psdangky_idx2` (`0.075 ms`) và `chidinhcls_idx` + `pshdxn_idx_fees` (`0.157 ms`, `0 Seq Scan`).
- 📕: Đã kiểm chứng E2E đầy đủ trên 2 CSDL (`nghia_db_vienydhdt_xnktkham_01bv` & `db_vienydhdt_122026`) qua `dh-his-bridge` v3.31.2 (`0% PII`, `HTTP 200`):
  - 🎬 **Video kiểm thử E2E (`0% PII`, `7.11 MB`, `HTTP 200`):** [Xem/Tải video (630_video_qa-1148-db2_1798345283287.mp4)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270421-630_video_qa-1148-db2_1798345283287.mp4)
  1. Case 0 (`XFrmOptionPrinter` 0 → 2 tự tick 3 đối tượng): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270334-614_debug-image-printer-xfrmoptionprinter-before-vs-after.png)
  2. Mức 1 (Cảnh báo) vs Mức 2 (Chặn): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270316-609_debug-image-printer-frminphieukcb-muc1-vs-muc2.png)
  3. DB1 Case 3a/3b (Đã XN vs Chưa XN — BANT `N2026150809`): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-618_debug-image-printer-db1-case3ab-compare.png)
  4. DB2 Case 2a (BN BHYT có dịch vụ chênh lệch `dichvu=1, chenhlech>0`): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-632_debug-image-printer-db2-case2a-compare.png)
  5. DB2 Case 3e (Stale UI 2 chiều — Chưa XN → Đã XN): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270450-637_debug-image-printer-db2-case3e-rev-compare.png)

## [v.3.26.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612270-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Khôi phục menu `Bệnh nhân ký` / `Xem lại chữ ký` trên `Treatment` (`xfrmTongKetCP_697`), sửa chữ ký scan (`pictureBox3` và `<<NVSIGN:[Footer.*]>>` kèm fix `Dpi=254`), sửa trống `Footer.TenTaiKhoanInPhieu01` và đồng bộ ký gộp trực tiếp 2/2 (`ForceCheDoTrinhKyTuanTu=false`, `LOI#1147` & Mục 8.1) trên `Printer` / `Prescription` / `Treatment`.
- **Đối tượng ảnh hưởng & mặc định an toàn:** Các cờ `IsGetChuky_*` mặc định `false` (0 truy vấn thêm khi tắt). **Lưu ý BV cũ:** các BV đã bật `IsGetChuky_TaiKhoanLapToa=true` hoặc `IsGetChuky_TaiKhoanNhapBenh=true` (trước giờ trống do lỗi truyền họ tên) sẽ bắt đầu hiển thị chữ ký scan nếu mẫu `.repx` có bind 2 trường này.
- **CSDL:** `Zero-DDL` (không cần chạy SQL Admin).
- **Phiên bản tương thích đợt phát hành (PR #825 / `4d448e9482`):** `OTH.Entity v1.26.1226.1`, `OTH.Adapter v1.26.1226.2`, `XtraRPT v3.26.1226.0`, `OTH.XForms v1.26.1226.0`, `OTH.XForms.v.1.0 v1.26.1226.2`, `DH.BaoCao v4.26.1226.0`, `HosPrinter v3.26.1226.0`, `Printer v3.26.1226.4`, `Prescription v3.26.1226.4`, `Treatment v4.26.1226.1`. *(Bản `Printer v3.26.1226.4` giữ nguyên toàn bộ thay đổi `YEUCAU#1155` từ `v3.26.1226.3`.)*
- **Tài liệu:** Hiện chưa có bài Wiki riêng trong `dh-assets/dh-huong-dan` cho `LOI#1146` (cấu hình tách riêng `SignWorkflowMode` theo `TOLAPTRINH#276`).
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Printer | HosPrinter | OTH.Entity | OTH.Adapter | XtraRPT | OTH.XForms | OTH.XForms.v.1.0 | DH.BaoCao] Phát hành `HospitalPrinter.exe v3.26.1226.4` bổ sung đầy đủ ghi chú phát hành `LOI#1146` (PR #825 / `4d448e9482`) trong commit body cho `@dhgitea`, **giữ nguyên 100% các thay đổi `YEUCAU#1155` (`v3.26.1226.3`, `c0f2e85`) đã có trên `main`**: khôi phục chữ ký scan (`pictureBox3` và `<<NVSIGN:[Footer.*]>>` kèm fix `Dpi=254`), cache RAM exact Index Seek, đồng bộ `TenNguoiLapBangKe` và `Sign_Nguoilapbangke_Chuky`, tách `layoutControlGroup5/6` khỏi group phim XQ/CT/MRI (8 Guards, Zero-DDL). Không thay đổi mã nguồn C# của `Printer.exe`.
- 🐛: Khắc phục lỗi trống chữ ký scan tài khoản in phiếu, truyền sai chuỗi họ tên cho `TaiKhoanLapToa_Chuky`/`TaiKhoanNhapBenh_Chuky`, lỗi `bytea` octal hỏng, lệch cache option `printer_bk6556_option` và bổ sung commit body 2 phần để `@dhgitea` tự đăng ghi chú phát hành.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1146
- 📗: Zero-DDL — không thay đổi cấu trúc CSDL, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)`: exact Index Seek `dmnhanvien_taikhoan_key` (`0.067 ms`) và `dmnhanvien_idx` (`0.062 ms`); `0` truy vấn `AGiamDinh.GetChuKy*` khi tắt cờ `IsGetChuky_*`.
- 📕: E2E WinForms thật trên `tra_yhct_kyso_hsba_092026:5433` (`blockSigning=true`, `eInvoiceMode=block`, `0% PII`, PR #825 / merge `4d448e9482`, **15/15 ảnh S3 HTTP 200**):
  1. ![A2 trước sửa — hỏi thiết kế lại](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261225-713_loi1146_A2_before_design_prompt.png)
  2. ![A2/A3 trước sửa — footer trống](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261227-717_loi1146_A2_before_footer_clean.png)
  3. ![Guard #7 XFrmBK6556Option Trước/Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261236-723_loi1146_guard7_opt_compare.png)
  4. ![B3a sau sửa <<NVSIGN>> Dpi=254](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261242-725_loi1146_B3a_after_dpi_fixed.png)
  5. ![B3a Trước/Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261242-726_loi1146_B3a_nvsign_compare.png)
  6. ![B3b IsGetChuky=true cả 2 chữ ký](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1146/202612261244-727_loi1146_B3b_after_both_sigs.png)
  7. ![B3a vs B3b + SQL Guard #2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1146/202612261244-728_loi1146_B3b_both_sigs_compare.png)
  8. ![Re-verify sau vá 2 P1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261256-729_loi1146_p1_reverified_footer.png)
  9. ![B1 popup gốc Bệnh nhân ký / Xem lại chữ ký](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261344-732_loi1146_B1_popupMenu_opened.png)
  10. ![B5/B6 XRDesignForm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261344-733_loi1146_B5_B6_designer.png)
  11. ![B6 Wizard FrmInsertNvSignDialog Item #258](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261344-736_loi1146_B6_wizard_nvsign_clean.png)
  12. ![B4/B5/B6 sau daMoThietKe=true](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1146/202612261344-738_loi1146_B5_B6_after_designer_sigs.png)
  13. ![C4 hồi quy xfrm03_CungCapTTNV](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1146/202612261344-740_loi1146_C4_xfrm03.png)
  14. ![C4 hồi quy xfrmGiayCamKet_XuatVien](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1146/202612261344-742_loi1146_C4_xfrmGiayCamKet.png)
  15. ![Prescription.exe + C2 đổi nóng 02](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1146/202612261344-747_loi1146_Rx_C2_compare.png)
---
### [YEUCAU#1148] Cảnh báo / chặn in Phiếu 01 khi chưa xác nhận kết thúc khám
- ✨: [Printer | HosPrinter | OTH.XForms.v.1.0 | OTH.Entity] Dồn nhật ký phát hành chức năng cảnh báo / chặn in Phiếu 01 khi bác sĩ chưa xác nhận kết thúc khám (`V_KiemTraKetThucKhamTruocKhiInPhieu01`, 3 mức `0/1/2` + 3 đối tượng `BHYT` / `Thu phí` / `Vừa BHYT + Thu phí`). Thực hiện theo mô tả [Cảnh báo / chặn in Phiếu 01 khi chưa xác nhận kết thúc khám](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-Canh-bao-chan-in-phieu-KCB-chua-xac-nhan-ket-thuc-kham.md).
- 🐛: Đảm bảo 0 query DB khi tắt (`0`), lazy-evaluate `ResolvePatientSignMakb` (0 query `current.bnnoitru` cho nhánh miễn trừ và đối tượng không tích chọn), chặn trước `TOLAPTRINH#237` và trước mọi side-effect; xử lý đúng BANT quyết toán trong ngày (`bant = 1`), bẫy 375 hồ sơ (`madv_inphieu <> ''` & `ket_qua_dtri = ''`), bẫy `chidinhcls.bhyt = 1` giả trên BN `dt.bhyt = 0`, loại trừ dịch vụ chênh lệch BHYT (`dichvu = 1 AND chenhlech > 0`) và lọc toa không lấy thuốc (`pshdxn.soluong > 0`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1148
- 📗: Zero-DDL 100% (`current.coderun` `code = 'printer_option'`); `EXPLAIN (ANALYZE, BUFFERS)`: `Index Scan using psdangky_idx2` (`0.075 ms`) và `chidinhcls_idx` + `pshdxn_idx_fees` (`0.157 ms`, `0 Seq Scan`).
- 📕: Đã kiểm chứng E2E đầy đủ trên 2 CSDL (`nghia_db_vienydhdt_xnktkham_01bv` & `db_vienydhdt_122026`) qua `dh-his-bridge` v3.31.2 (`0% PII`, `HTTP 200`, **31 ảnh S3 + 1 Video MP4 `0% PII`**):
  - 🎬 **Video kiểm thử E2E (`0% PII`, `7.11 MB`, `HTTP 200`):** [Xem/Tải video (630_video_qa-1148-db2_1798345283287.mp4)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270421-630_video_qa-1148-db2_1798345283287.mp4)
  1. Case 0 (Trước — mặc định 0): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270333-612_debug-image-printer-xfrmoptionprinter-before.png)
  2. Case 0 (Sau — đổi 0 → 2 tự tick 3 đối tượng): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270334-613_debug-image-printer-xfrmoptionprinter-after.png)
  3. Case 0 (Đối chiếu Trước vs Sau): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270334-614_debug-image-printer-xfrmoptionprinter-before-vs-after.png)
  4. Case 2d (Mức 2 - Chặn cứng): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270315-605_debug-image-printer-frminphieukcb-muc2-chan.png)
  5. Case 2c (Mức 1 - Cảnh báo, focus Bỏ qua): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270316-608_debug-image-printer-frminphieukcb-muc1-canhbao.png)
  6. Đối chiếu Mức 1 vs Mức 2: ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270316-609_debug-image-printer-frminphieukcb-muc1-vs-muc2.png)
  7. Case 3c (Bẫy 375 hồ sơ): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270315-606_debug-image-printer-frminphieukcb-trap375-chan.png)
  8. Case 3g (In BN không ký tên): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270315-607_debug-image-printer-frminphieukcb-bnkhongkyten-chan.png)
  9. Đối chiếu Bẫy 375 vs In BN không ký tên: ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270317-611_debug-image-printer-frminphieukcb-trap375-vs-bnkhongkyten.png)
  10. Phối hợp `TOLAPTRINH#237` (chặn chưa XN trước, không bật `FormSign`): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612270317-610_debug-image-printer-frminphieukcb-phoi-hop-237.png)
  11. DB1 Case 1 (Mặc định 0 — 0 query KTK): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-615_debug-image-printer-db1-case1-default0.png)
  12. DB1 Case 3a (Đã XN KTK — Cho phép in): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-616_debug-image-printer-db1-case3a-confirmed.png)
  13. DB1 Case 3a/3b (Chưa XN KTK — BANT `N2026150809` bị chặn): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-617_debug-image-printer-db1-case3ab-unconfirmed-blocked.png)
  14. DB1 Case 3a/3b (Đối chiếu Trước vs Sau): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-618_debug-image-printer-db1-case3ab-compare.png)
  15. DB2 Case 2e (Chỉ tick BHYT — BN Thu phí bỏ qua + 0 query `bnnoitru`/KTK): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-619_debug-image-printer-db2-case2be-thuphi-skipped.png)
  16. DB2 Case 2b (Chỉ tick Thu phí — BN `dt.bhyt=0` có `chidinhcls.bhyt=1` giả bị chặn): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-620_debug-image-printer-db2-case2b-thuphi-blocked.png)
  17. DB2 Case 2b & 2e (Đối chiếu Trước vs Sau): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-621_debug-image-printer-db2-case2be-compare.png)
  18. DB2 Case 2a (Miễn trừ toa xuất viện / nội trú `2612003487`): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-622_debug-image-printer-db2-case2a-vuabhyt-skipped.png)
  19. DB2 Case 2a (Chỉ tick BHYT — BN `2612003293` có dịch vụ chênh lệch bị chặn): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-623_debug-image-printer-db2-case2a-bhyt-blocked.png)
  20. DB2 Case 2a (Chỉ tick Vừa BHYT+Thu phí — BN `2612003293` bỏ qua): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-631_debug-image-printer-db2-case2a-2900-vuabhyt-skipped.png)
  21. DB2 Case 2a (Đối chiếu Trước vs Sau trên cùng BN `2612003293`): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-632_debug-image-printer-db2-case2a-compare.png)
  22. DB2 Case 2c (Nhánh bấm Đồng ý ở Mức 1 — đi tiếp luồng in): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-625_debug-image-printer-db2-case2c-dongy-allow.png)
  23. DB2 Case 3g (`btnKhongIn` nhánh BHYT bị chặn trước side-effect): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-624_debug-image-printer-db2-case3g-khongin-blocked.png)
  24. DB2 Case 3g (`BtnInBADT01KBCB_Click` khi `!isHuyKy` bị chặn trước ký số BAĐT 01/KBCB): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270450-634_debug-image-printer-db2-case3g-badt01-blocked.png)
  25. DB2 Case 3e Trước (Đã XN KTK `2612003554` — cho phép in): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-627_debug-image-printer-db2-case3e-stale-before.png)
  26. DB2 Case 3e Sau (Sau mở khóa từ `Prescription` — chặn tức thì không reload lưới): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-628_debug-image-printer-db2-case3e-stale-after.png)
  27. DB2 Case 3e (Đối chiếu Stale UI chiều Đã XN → Mở khóa): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-629_debug-image-printer-db2-case3e-stale-compare.png)
  28. DB2 Case 3e Ngược Trước (Chưa XN KTK `2612004074` — bị chặn cứng): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270450-635_debug-image-printer-db2-case3e-rev-before.png)
  29. DB2 Case 3e Ngược Sau (Sau khi XN bên `Prescription` — cho phép in tức thì không reload lưới): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270450-636_debug-image-printer-db2-case3e-rev-after.png)
  30. DB2 Case 3e Ngược (Đối chiếu Stale UI chiều Chưa XN → Đã XN): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270450-637_debug-image-printer-db2-case3e-rev-compare.png)
  31. DB2 Case 3d (Khám nhiều phòng `2612000195` bị chặn do thiếu `ket_qua_dtri`): ![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1148/202612270423-633_debug-image-printer-db2-case3d-nhieuphong-blocked.png)

## [v.3.26.1226.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612263-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Hỗ trợ in, xem trước, ký số và theo dõi lịch sử in **Bảng kê 01/BV BANT theo đợt** trực tiếp tại `Printer` (radio riêng `rdoBantTheoDot`) và `Fees` (menu dropdown `btnKetToan ▼`), đồng bộ 1-1 với `Prescription`.
- **Phạm vi ảnh hưởng & mặc định:** Mặc định **TẮT (`0`)** trên cả 2 phân hệ - không ảnh hưởng 8 radio cũ tại `Printer` hay nút Kết toán thường tại `Fees`. Bật/tắt tại `OptionPrinter` (tab *Dành cho Khoa dược* -> *Quản lý bệnh án ngoại trú*) và `OptionFees` (tab *Cấu hình chung*).
- **Yêu cầu CSDL / dịch vụ kèm theo:** `Zero-DDL` (tương thích PG `9.4+`). *(Lưu ý mẫu in: 2 mẫu `XRptBKChiPhiKCB6556[.0]` cần bind `Footer.Solanin` / `Footer.TenTaiKhoanInPhieu01` nếu đơn vị muốn in số lần in lên giấy.)*
- **Phiên bản tương thích:** `HospitalPrinter.exe v3.26.1226.3` (cùng chuỗi DLL `OTH.Entity v1.26.1226.2`, `OTH.Adapter v1.26.1226.3`, `OTH.XForms.v.1.0 v1.26.1226.3`, `OTH.XForms v1.26.1226.1`, `HosPrinter v3.26.1226.1`, `HosFees v3.26.1226.0`).
- **Hướng dẫn sử dụng:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-In-bang-ke-01BV-BANT-theo-dot-Printer-Fees-YEUCAU-1155) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/printer/in-bang-ke-01bv-bant-theo-dot-printer-fees-yeucau-1155.html)

---

### Phần 2 — Chi tiết thay đổi

- ✨: Phát hành `HospitalPrinter.exe` tích hợp DAG 5 DLL (`OTH.Entity v1.26.1226.2`, `OTH.Adapter v1.26.1226.3`, `OTH.XForms.v.1.0 v1.26.1226.3`, `OTH.XForms v1.26.1226.1`, `HosPrinter v3.26.1226.1`) hỗ trợ radio riêng `rdoBantTheoDot` in Bảng kê 01/BV BANT theo đợt, menu `cmsBantTheoDot`, watermark đỏ `ravien = 0` và link Wiki trên `XFrmOptionPrinter`.
- 🐛: Giữ nguyên 100% giao diện & 8 radio lọc cũ khi mặc định Tắt (`0`); vá rò rỉ static watermark `fXrptBkchiphi6556` sang Ngoại trú thường và lỗi đọc `makb_goc` khiến ngày vào `01/01/0001`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1155
- 📗: Zero-DDL 100% (PG 9.4+); tái sử dụng `current.uuid_state` (`Bitmap Index Scan on pk_uuid_state`, `0.069 ms`), `current.nhatky` và check PK `current.bnnoitru` (`0.024 ms`); `GetBenhNhanBantTheoDot` SARGable (`0.665 ms`).
- 📕: Đã kiểm chứng E2E qua `dh-his-bridge` v3.31.1 (`0% PII`, `HTTP 200`), so sánh 1-1 `Fees` vs `Printer` vs `Prescription` khớp `0.0000%` pixel diff trên `153,525` điểm mẫu PDF. Đầy đủ **14/14 ảnh E2E S3 (`0% PII`, `HTTP 200`)**:
  - #1 Printer mặc định Tắt (0): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1122_yc1155_01_printer_default_off.png)
  - #2 Option Printer (2): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1123_yc1155_02_option_printer_mode2.png)
  - #3 Printer rdoBantTheoDot hàng 4: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1124_yc1155_03_printer_rdoBantTheoDot_mode2.png)
  - #4 Fees mặc định Tắt (0): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261203-1125_yc1155_04_fees_default_off.png)
  - #5 Option Fees (1): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261203-1126_yc1155_05_option_fees_mode1.png)
  - #6 Fees btnKetToan split-button (104px): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261203-1128_yc1155_07_fees_mode1_dropdown.png)
  - #7 Printer 01/BV PDF v2 (sau vá makb_goc): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261205-1131_yc1155_06v2_printer_01bv_fixed_dates_clean.png)
  - #8 Option Printer kèm link Wiki: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_01_option_printer_wiki_link.png)
  - #9 Option Fees kèm link Wiki: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_02_option_fees_wiki_link.png)
  - #10 Bản tạm ravien=0 watermark đỏ: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_03_printer_rv0_watermark_top.png)
  - #11 Printer rdoBantTheoDot 3 dòng BANT: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1155/202612261329-yc1155_04_printer_rdoBantTheoDot_3rows.png)
  - #12 Ngoại trú thường không rò rỉ watermark: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261329-yc1155_05_outpatient_no_watermark_leak.png)
  - #13 Fees dropdown btnKetToan đang mở: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261329-yc1155_06_fees_btnKetToan_dropdown_open.png)
  - #14 Ghép song song 1-1 Fees vs Printer vs Prescription: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1155/202612261329-1147_composed_horizontal_1798291739458.png)

## [v.3.26.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612260-NasDHSolutions.json)</sup></sup></sub>
- ✨: [YEUCAU#1162 / Option 1] Đóng gói phát hành `HospitalPrinter.exe` tích hợp DAG 4 DLL (`OTH.Entity`, `OTH.Adapter`, `OTH.XForms.v.1.0`, `HosPrinter.BangKe`) cho tùy chọn cập nhật TK in phiếu thu cuối Xuất bán lẻ, đồng bộ QR Vietinbank & lọc `dain` 3 báo cáo (mặc định TẮT `0`, giữ nguyên `YEUCAU#908`).
- 🐛: Không thay đổi mã nguồn C# của EXE; khắc phục `solanin=NULL` khi in lại XBL, khử gọi lặp `UpdateDain` 2 lần ở mẫu `0/1/4`, đồng bộ đủ 6 rào chắn QR & kiểm tra khóa sổ im lặng (`IsMonthDayOpenSilent`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1162
- 📗: Zero-DDL 100% (PG 9.4+, lưu JSON trong `current.coderun["printer_option"]`, **mặc định TẮT = `0`** cho toàn bộ BV khác). Đề xuất SQL index `pay.exchanges(billid, transactionid)` & `current.exchanges(transactionid)` tách ticket riêng.
- 📕: Hướng dẫn triển khai & sử dụng (Wiki LIVE): https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Printer-Xuat-ban-le-Cap-nhat-TK-in-cuoi-YEUCAU-1162 (HTML offline: https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/printer/xuat-ban-le-cap-nhat-tk-in-cuoi-yeucau-1162.html). Đã gắn `HyperlinkLabelControl` mở Wiki ngay cạnh option mới trong `XFrmOptionPrinter` (*Dành cho nhà thuốc*). Toàn bộ **5/5 ảnh E2E S3 (0% PII, HTTP 200)**:
  - #1 UI XFrmOptionPrinter mặc định Mode 0 + link Wiki: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612261023-1117_capture_qa-yc1162-ui_1798280495358.png)
  - #2 FrmXKXuatBL Mode 0 (bảo toàn YEUCAU#908 + solanin 1->2): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612261023-1118_capture_qa-yc1162-ui_1798280518512.png)
  - #3 UI XFrmOptionPrinter chọn & lưu Mode 1: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612261023-1119_capture_qa-yc1162-ui_1798280534470.png)
  - #4 FrmXKXuatBL Mode 1 đồng bộ QR Vietinbank: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612261023-1120_capture_qa-yc1162-ui_1798280537539.png)
  - #5 Kê toa tổng hợp Mode 1 khớp NV in cuối (admin): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612261023-1121_capture_qa-yc1162-ui_1798280569899.png)

## [v.3.26.1225.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612252-NasDHSolutions.json)</sup></sup></sub>
- ✨: [LOI#1147 / PR #816] Đóng gói phát hành `HospitalPrinter.exe` tích hợp bản vá LOI#1147 (DH.ChuKySo v.24.26.1225.3 (9c8e488aa9), XtraRPT v.3.26.1225.2 (63f6814617), OTH.XForms v.1.26.1225.1 (86d2016571)). Không thay đổi mã nguồn C# của EXE.
- 🐛: Khắc phục bảng kê chi phí BANT theo đợt (`BANGKE_CHIPHI_KCB`) bị đẩy sang `DA_TRINH_KY` thay vì ký gộp trực tiếp 2/2 (`QT10 → QT4`), lỗi `Hủy ký lần 1 & 2` thiếu `manv`/quyền khác ê kíp (mở khóa `mo_khoa=true` chỉ cho Phiếu 01 khi actor khác người ký), và lỗi nút `Hủy ký lần 2` kẹt tắt sau ký lại 2/2 (`3cee7792fe`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1147
- 📗: Zero-DDL 100% (không thay đổi cấu trúc CSDL, tương thích PG 9.4+). Kiểm chứng `EXPLAIN ANALYZE` trên 3 DB thật đều dùng `Index Only Scan` / `Index Scan`.
- 📕: Tài liệu mô tả hệ thống: [Mo-ta-hoan-thien-ky-so-bang-ke-01-kcbc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-hoan-thien-ky-so-bang-ke-01-kcbc.md) · [Mo-ta-tolaptrinh-191-huy-ky-so-phieu-01-va-mo-khoa-khac-ekip.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-tolaptrinh-191-huy-ky-so-phieu-01-va-mo-khoa-khac-ekip.md). Kiểm chứng **30/30 UT** (`Loi1147UnitTests`) + E2E LIVE `dh-chukyso-go` + `http://demosign.easyca.vn:8080` (0 mock, 0% PII — 9/9 ảnh S3):
  - ![#L1 E2E-02 — 2/2 dấu EasyCA thật trang 2, Hủy ký 1 & 2 bật](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251524-1110_loi1147_live_go_cts00_stamps_0pii.png)
  - ![#L2 E2E-03 — Hủy ký lần 1 trang_thai=5, PDF sạch](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251526-1111_loi1147_live_go_huyky_0pii.png)
  - ![#L3 E2E-05 trước vá — Hủy ký lần 2 kẹt tắt](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251532-1112_loi1147_live_go_resign_0pii.png)
  - ![#L4 E2E-05 sau vá 3cee7792fe — bật đủ 2 nút Hủy ký + 2 dấu thật](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251532-1114_loi1147_live_go_resign_fixed_0pii.png)
  - ![#01 Trước sửa 50.88:5001 — DA_TRINH_KY](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251455-1104_loi1147_before_01_0pii.png)
  - ![#02 Sau sửa 50.88:5001 — QT10 manv_dang_nhap=""](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251457-1105_loi1147_after_5088_01_0pii.png)
  - ![#03 Sau sửa loopback 19501 — ký gộp 2/2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251458-1106_loi1147_after_2of2_0pii.png)
  - ![#04 Sau sửa loopback 19501 — hủy ký trang_thai=5](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251459-1107_loi1147_after_huyky_0pii.png)
  - ![#05 So sánh Trước / Sau ghép song song](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1147/202612251459-1108_loi1147_compare_before_after_0pii.png)

## [v.3.26.1225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản phát hành `HospitalPrinter.exe` đồng bộ `OTH.Adapter.v.1.26.1225.1` (commit `8cdfacd9eb00649861ea884512352aa62494813e`, `dhlibraries` `c086b91a08865c10a071db6d5baa3d2b5d65b4e4`): sửa `AGiamDinh.loadData` (PA A) rebuild `MA_BENHKHAC`/`TEN_BENH` cho `NGOAI_TRU` từ lượt khám hiện tại (`Khambenhs` → `CHI_TIET_THUOC` → `CHI_TIET_DVKT`), giữ nguyên chẩn đoán chính theo `MA_BENH`, bảo toàn guard `KQCDOAN_LAO` và hành vi `BA_NOI_TRU` / `BA_NGOAI_TRU`.
- 🐛: Khắc phục lỗi nối dồn chẩn đoán cũ vào `current.psdangky.kqcdoan` / `maicdp` khi đồng bộ XML 130 (ca PKĐK Nam Phương `96152`, `makb=2612016152`, ngày `21/12/2026`). Không thay đổi mã nguồn C# của `HospitalPrinter.exe`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/269
- 📗: Zero-DDL, tương thích PG 9.4+ (không thay đổi cấu trúc CSDL).
- 📕: E2E MCP (`dh-his-bridge` v3.31.0 trên DB tạm clone `tmp_repro_269_e2e`, `0% PII`, `HTTP 200`): ![Trước sửa FrmCheck4210_130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-269/202612251136-621_debug-image-tolaptrinh269-frmcheck4210-before.png) ![Sau sửa FrmCheck4210_130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-269/202612251136-622_debug-image-tolaptrinh269-frmcheck4210-after.png) ![So sánh Trước/Sau TOLAPTRINH#269](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-269/202612251136-623_debug-image-tolaptrinh269-before-after-compare.png)

## [v.3.26.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612250-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Item #258 — PR #810 + PR #811] Đóng gói bản build mới đồng bộ OTH.v.1.26.1225.0 và XtraRPT.v.3.26.1225.1 (bổ sung bộ công cụ Report Designer Zero-Script: nút dropdown Chèn mã QR 3 preset + cảnh báo mềm khi lưu và dropdown Chèn chữ ký / EMR 8 lệnh + Wizard 5 kiểu gán người ký + Auto-add Parameter Confirm + Validator 10 bẫy).
- 🐛: Không thay đổi mã nguồn C# của EXE; cập nhật tham chiếu DLL mới nhất từ dhlibraries (OTH.dll, XtraRPT.dll).
- ☑: Item #258 (PR #810 + PR #811)
- 📗: Zero-DDL — không thay đổi CSDL.
- 📕: Áp dụng tự động trên tất cả màn hình Trình thiết kế mẫu in (XtraDesign, XtraDesignV2, DesignForm, XtraPrint, ClsXtraReport Bar/Ribbon).

## [v.3.26.1224.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612245-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612245-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612245-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản phát hành mới tích hợp tính năng hiển thị đồng thời **Vân tay + Chữ ký điện tử** (Mẫu `01/KBCB` & DH EMR) với 4 chế độ cấu hình `CheDoVanTayVaChuKy` (`0/1/2/3`, mặc định `0` giữ nguyên hành vi cũ) từ các thư viện `OTH.Entity v1.26.1224.2`, `DH.SignEvolis v1.26.1224.0`, `OTH.Adapter v1.26.1224.4`, `OTH.XForms.v.1.0 v1.26.1224.2`, `OTH.XForms v1.26.1224.2`, `XtraRPT v3.26.1224.0`, `HosPrinter v3.26.1224.3`.
- 🐛: Đảm bảo chốt chặn `TOLAPTRINH#237`, `XemLaiChuKy` và luồng `"Ký sau"` (`dh-benhnhan-ky-go`) bảo toàn 100% vân tay & tương thích ngược DB cũ (`42703`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/251
- 📗: `XtraRPT.CreateTableChuKy()` tự kiểm tra 1 lần/phiên (`information_schema.columns`, PG 9.2+) bổ sung 4 cột (`vantay`, `ngay_vantay`, `nguon_ky`, `nguon_vantay`) trên `<db>_dinhkem.public.pschuky` (kèm script SQL PG 9.4+ idempotent & fallback `42703`). Mô tả: [Mo-ta-vantay-va-chuky-dong-thoi-tolaptrinh-251.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/Mo-ta-vantay-va-chuky-dong-thoi-tolaptrinh-251.md)
- 📕: Đã kiểm chứng E2E 10/10 TC qua `dh-his-bridge` v3.30.5 trên `pkpn_16122026_chuadoisoat` (`192.168.50.79:5433`, 0% PII):
![Đối chiếu cấu hình XFrmBK6556Option Trước/Sau](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-251/debug-image-hosprinter-xfrmbk6556option-before-after.png)
![Kiểm chứng E2E 4 trạng thái FormSign và FormViewSignature](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-251/debug-image-dhsignevolis-formsign-view-4states.png)

## [v.3.26.1224.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612244-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612244-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612244-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HosPrinter.BangKe / OTH.XForms / OTH.Adapter / OTH.Entity]` Tổng hợp triển khai PA 1A-V2 cho `HospitalPrinter.exe`: bổ sung Số CCCD & quét QR CCCD gắn chip trên `FrmXKXuatBL`, Smart Omnibox `Tìm toa cũ (F5)` (`FrmTimToaCuXBL`), Tầng 2 gợi ý đổi mã khác kho `14 -> 13` trên `FrmDieuChinhNgayUongXBL`, và đồng bộ tự điền CCCD xuất HĐĐT trên `XFrmVPNhaThuoc`.
- 🐛: Đảm bảo Zero `42703` trên DB chưa chạy SQL Admin, vá lỗi bám `txtCCCD_BN` trên `XFrmVPNhaThuoc`, và giữ trọn vẹn bất biến `mabn = makh = "BL" + sohd_moi` (0 bản ghi `BL%` trong `current.dmbenhnhan`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1154
- 📗: Script SQL Admin `UpdateStruc` [ScriptSQL_YEUCAU_1154_ChungTuCccdBL.sql](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/ScriptSQL_YEUCAU_1154_ChungTuCccdBL.sql) (`current.chungtu.cccdbl varchar(20)`, PG 9.4+, Zero runtime DDL).
- 📕: Thực hiện theo mô tả [Bổ sung Số CCCD trên Xuất bán lẻ nhà thuốc & Tìm toa cũ thông minh (F5) — PA 1A-V2](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-yeucau-1154-xuat-ban-le-cccd-va-tim-toa-cu.md).
![Case 1 Trước sửa FrmXKXuatBL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240401-550_yc1154_case1_before_xbl.png)
![Case 5a Printer Zero 42703 trước SQL Admin](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240402-551_yc1154_case5_nomig_printer_zero42703.png)
![Case 5b Fees Zero 42703 trước SQL Admin](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240403-552_yc1154_case5_nomig_fees_zero42703.png)
![Case 2a Quét QR CCCD và Lưu trên FrmXKXuatBL](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240404-553_yc1154_case2_printer_qr_cccd_save.png)
![Case 2b Fees Thu phí nhà thuốc tự điền CCCD](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240416-562_capture_yc1154_fees_1798085640424.png)
![Case 2c XFrmVPNhaThuoc tự điền CCCD](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240419-563_capture_yc1154_printer_v2_1798085950907.png)
![Case 3a Smart Omnibox F5 tra CCCD 12 số](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240416-yc1154_case3_omnibox_cccd_clean.png)
![Case 3b Điều chỉnh ngày uống trên RAM](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240406-555_yc1154_case3_dieuchinh_ngayuong.png)
![Case 4a Kho 14 sang 13 gợi ý vàng trước Đổi thuốc](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1154/202612240406-556_yc1154_case4_kho14_goiy_before.png)
![Case 4b Sau khi bấm Đổi thuốc HA02 sang SO08](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240407-557_yc1154_case4_kho14_goiy_after.png)
![Case 4c Toa Đông Y 06 7 thang](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240407-558_yc1154_case4_dongy06_thang.png)
![Case 5c Cảnh báo mềm CMND 9 số](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1154/202612240408-559_yc1154_case5_cmnd9_soft_warn.png)

## [v.3.26.1224.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612243-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[OTH.XForms, OTH.XForms.v.1.0]` Tự động nạp đủ 3 thông tin xuất hóa đơn (Tên Cty, Địa chỉ Cty, MST) cho phiếu thu Nhà thuốc (`loaixn == "xbb"`) khi bấm `btnThem` trên `XFrmVPNhaThuoc` (ưu tiên `current.thuchi` `ngayct DESC LIMIT 1` → fallback `current.dmbenhnhan`), kèm `DevExpress FlyoutPanel` cảnh báo Tiếp nhận / trường thiếu.
- 🐛: Vá lỗi copy-paste validate `QHNS` trên `XFrmVPNhaThuoc.cs` (`txtQHNS` thay vì `masothueTextEdit`), chặn fallback địa chỉ nhà riêng khi đã có Tên Cty/MST, và bảo toàn `diachi <= 250` ký tự.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/243
- 📗: Zero-DDL; cột `dmbenhnhan.mstnoict` đã có sẵn; dùng chung `InvoiceInfoAutoFillHelper` (`OTH.XForms.v.1.0`).
- 📕: Thực hiện theo mô tả [Tự động lấy thông tin xuất hóa đơn khi lập phiếu thu (Fees & Printer)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-tolaptrinh-243-auto-load-thong-tin-xuat-hoa-don.md).
![Case 4 Printer xbb Flyout](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230442-271_case4-printer-xbb-flyout.png)
![Case 5 Printer Validate QHNS](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-243/202612230442-272_case5-printer-qhns-validate.png)

## [v.3.26.1224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612242-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ phát hành OTH.Adapter.v.1.26.1224.2 (R3 P1-1 & P1-2 — AGiamDinh.4750.XML01.MA_DOITUONG_KCB.cs): thay CmdPgSQL.DbOid (live SQL pg_database) bằng KqClsToaThuocHelper.BuildDbScopeKey(CmdPgSQL.conn) (0 SQL round-trip, null-safe); bổ sung TTL 60s, giới hạn 256 entries và không cache giá trị rỗng "" cho _dmDoiTuongBhytFallbackCache; khóa chặt Guard Nhóm 0 (string.IsNullOrEmpty(bhyt) || bhyt == "0" trả "9" kể cả khi isTheTam == true).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát Unit (0 SQL pg_database, biên isTheTam) & E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 thấy trực tiếp cột MA_DOITUONG_KCB (0% PII):
  - ![R3 XML01 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240137-545_debug-image-r3-xml01-vienydhdt-case2-3-4-5c-1143.png)
  - ![R3 XML01 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240138-543_capture_qa-adm-r3_1798076196552.png)
- ✨: `[OTH.Adapter, HosPrinter]` Lọc đồng bộ `khole`, `muangoai` và ngày thuần `Date` (theo `benhan.ngoaitru.thoigian_dienbien`) khi kiểm tra chứng từ đã thu / đã phát thuốc trên *Mở khóa chứng từ* (`FrmMoKhoaCT`); cảnh báo `XMsgBox.Warn` nêu rõ `[mã] tên kho` đang thao tác.
- 🐛: Khắc phục lỗi mở khóa chứng từ kho cấp phát Nhà thuốc (`13`) bị cảnh báo/chặn oan bởi chứng từ kho Dược (`14`); cô lập `khole` & `muangoai` khi `UPDATE`/`SELECT` `chungtu`/`pshdxn` và hoàn tồn `pstonkho`; chặn hủy ký số Phiếu 01, xóa ngày in phiếu và gỡ/đồng bộ XML130 khi mở khóa toa mua ngoài (`muangoai = 1`); mở kết nối an toàn trong `ACheckCphiDaThu.GetChungtuDathu`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1157
- 📗: Zero-DDL 100%; tối ưu `Index Scan` trên `pshdxn_idx_fees`, `thuchi_idx_fees2`, `idx_chungtu_mabn_makh_thangkt_namkt` (`0.056–0.885 ms`, 0 Seq Scan).
- 📕: Đã kiểm chứng E2E MCP đầy đủ 2 vòng (10 ảnh 0% PII, HTTP 200) trên clone `nghia_db_vienydhdt_mokhoachungtu_nhamkho`, `db_vienydhdt_122026` và `92032 TRẠM Y TẾ PHƯỜNG Ô MÔN (11/2026)`.
![Vòng 1 - Before vs After (ghép ngang)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-1023_composed_horizontal_1798060009099.png)
![Vòng 1 - Case 1 Trước sửa (Kho 13 bị chặn oan bởi K3.00278 Kho 14)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case1_before_fix.png)
![Vòng 1 - Case 2 + 3d Sau sửa (Kho 13 mở khóa không bị chặn nhầm Kho 14)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case2_after_fix.png)
![Vòng 1 - Case 3b Chiều ngược lại Kho 14 KHO DƯỢC (BANT >=)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case3b_kho14_warn.png)
![Vòng 1 - Case 3d/3e Chính kho 14 đã phát thuốc bị chặn cứng XMsgBox.Error](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case3d_same_kho_hard_block.png)
![Vòng 2 - R2-1 Case 3a LIVE chặn thật chính kho 13 đã thu K95.00003/202612](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_1_block_k13_paid.png)
![Vòng 2 - R2-2 Chiều ngược lại Kho 14 mở khóa + hoàn tồn, giữ nguyên Kho 13 đã thu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_2_k14_reverse_unlock.png)
![Vòng 2 - R2-3 BN 2026002990 Kho 13 dain 1->0 + hoàn tồn đúng từng lô, giữ nguyên Kho 14](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_3_k13_stock_refund.png)
![Vòng 2 - R2-4 Chế độ Unknow giữ nguyên hành vi cũ trên Kho 14](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_4_unknow_mode_k14.png)
![Vòng 2 - DB 2 TYT Ô Môn 92032 (11/2026) mở khóa K14.00226/202611 kho 14, 0 regression](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_db2_tyt_omon.png)

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[OTH.Adapter, HosPrinter]` Lọc đồng bộ `khole`, `muangoai` và ngày thuần `Date` (theo `benhan.ngoaitru.thoigian_dienbien`) khi kiểm tra chứng từ đã thu / đã phát thuốc trên *Mở khóa chứng từ* (`FrmMoKhoaCT`); cảnh báo `XMsgBox.Warn` nêu rõ `[mã] tên kho` đang thao tác.
- 🐛: Khắc phục lỗi mở khóa chứng từ kho cấp phát Nhà thuốc (`13`) bị cảnh báo/chặn oan bởi chứng từ kho Dược (`14`); cô lập `khole` & `muangoai` khi `UPDATE`/`SELECT` `chungtu`/`pshdxn` và hoàn tồn `pstonkho`; chặn hủy ký số Phiếu 01, xóa ngày in phiếu và gỡ/đồng bộ XML130 khi mở khóa toa mua ngoài (`muangoai = 1`); mở kết nối an toàn trong `ACheckCphiDaThu.GetChungtuDathu`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1157
- 📗: Zero-DDL 100%; tối ưu `Index Scan` trên `pshdxn_idx_fees`, `thuchi_idx_fees2`, `idx_chungtu_mabn_makh_thangkt_namkt` (`0.056–0.885 ms`, 0 Seq Scan).
- 📕: Đã kiểm chứng E2E MCP đầy đủ 2 vòng (10 ảnh 0% PII, HTTP 200) trên clone `nghia_db_vienydhdt_mokhoachungtu_nhamkho`, `db_vienydhdt_122026` và `92032 TRẠM Y TẾ PHƯỜNG Ô MÔN (11/2026)`.

![Vòng 1 - Before vs After (ghép ngang)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-1023_composed_horizontal_1798060009099.png)
![Vòng 1 - Case 1 Trước sửa (Kho 13 bị chặn oan bởi K3.00278 Kho 14)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case1_before_fix.png)
![Vòng 1 - Case 2 + 3d Sau sửa (Kho 13 mở khóa không bị chặn nhầm Kho 14)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case2_after_fix.png)
![Vòng 1 - Case 3b Chiều ngược lại Kho 14 KHO DƯỢC (BANT >=)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case3b_kho14_warn.png)
![Vòng 1 - Case 3d/3e Chính kho 14 đã phát thuốc bị chặn cứng XMsgBox.Error](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232110-loi1157_case3d_same_kho_hard_block.png)
![Vòng 2 - R2-1 Case 3a LIVE chặn thật chính kho 13 đã thu K95.00003/202612](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_1_block_k13_paid.png)
![Vòng 2 - R2-2 Chiều ngược lại Kho 14 mở khóa + hoàn tồn, giữ nguyên Kho 13 đã thu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_2_k14_reverse_unlock.png)
![Vòng 2 - R2-3 BN 2026002990 Kho 13 dain 1->0 + hoàn tồn đúng từng lô, giữ nguyên Kho 14](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_3_k13_stock_refund.png)
![Vòng 2 - R2-4 Chế độ Unknow giữ nguyên hành vi cũ trên Kho 14](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_4_unknow_mode_k14.png)
![Vòng 2 - DB 2 TYT Ô Môn 92032 (11/2026) mở khóa K14.00226/202611 kho 14, 0 regression](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612232130-loi1157_r2_db2_tyt_omon.png)

## [v.3.26.1223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612231-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0]` Bổ sung kiểm tra trạng thái ký số BAĐT tươi khi bấm **Xác nhận toa thuốc** (`XFrmXacNhanToaThuoc`) theo cấu hình 3 mức trong `printer_option` → `Khoaduoc` (`0` Cho phép mặc định / `1` Cảnh báo hỏi xác nhận / `2` Không cho phép) kèm giao diện cấu hình trên `XFrmOptionPrinter`.
- 🐛: Lọc bỏ dòng `KY` có `filepath` rỗng trong `BatchLoadLatestSigns`; không chặn thao tác *Hủy xác nhận* ở tab *Đã xác nhận*.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1141
- 📗: Zero-DDL; dùng `current.coderun` (`printer_option`) và `badt_dhs.signs`, tự bỏ qua an toàn trên CSDL không có `badt_dhs.signs`.
- 📕: Thực hiện theo mô tả [Kiểm tra trạng thái ký số BAĐT khi Xác nhận toa thuốc](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-kiem-tra-ky-so-badt-khi-xac-nhan-toa-thuoc.md).
![E2E Summary](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/202612230256-247_debug-image-printer-yeucau1141-e2e-summary.png)
![Case 1 Mức 0 Cho phép](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/debug-image-printer-case1-muc0-chophep.png)
![Case 2 Mức 1 Cảnh báo hỏi xác nhận](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/202612230256-246_debug-image-printer-xfrmxacnhantoathuoc-muc1-canhbao.png)
![Case 3 Mức 2 Chặn cứng](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/202612230256-244_debug-image-printer-xfrmxacnhantoathuoc-muc2-chan.png)
![Case 4 Toa Đã ký OK](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/202612230256-245_debug-image-printer-xfrmxacnhantoathuoc-muc2-daky-ok.png)
![Case 5 BANT HUYKY chặn cứng](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/debug-image-printer-case5-dahuyky-bant-chan.png)
![Case 6b KY rỗng filepath chặn cứng](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/debug-image-printer-case6b-ky-rong-filepath.png)
![Case 7a Cấu hình 3 mức Khoa Dược](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/202612230255-243_debug-image-printer-xfrmoptionprinter-3muc.png)
![Case 7b Hủy xác nhận mức 2](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/debug-image-printer-case7b-huyxacnhan-muc2.png)
![Case 7c BANT Đã ký](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/debug-image-printer-case7c-bant-daky.png)
![Case 7d DB non-EMR](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1141/debug-image-printer-case7d-non-emr.png)

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` (`v.1.26.1223.0`): chuẩn hóa thứ tự xác định `MA_DOITUONG_KCB` theo QĐ 3276/QĐ-BYT (`XML4750_MA_DOITUONG_KCB_QD3276()`), bổ sung Guard không BHYT, tối ưu cache `Common.HisObj.Dmdoituong` & static cache `current.system` (TTL 60s), và xử lý các edge case theo chỉ đạo #67483.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên `db_vienydhdt_122026` (cấp 3) & `an_omon_full_07122026` (cấp 2) (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)
  - ![XML01 Grid Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-502_composed_grid_1797989102837.png)
  - ![XML01 Grid Case 5a, 5b & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-503_composed_grid_1797989104418.png)

## [v.3.26.1222.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612222-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đồng bộ logic xác định `MA_DOITUONG_KCB` theo QĐ 3276/QĐ-BYT từ `OTH.Adapter` (`XML4750_MA_DOITUONG_KCB_QD3276`): thêm Guard không BHYT (trừ thẻ tạm `thetam = 1`), đưa `10` và nhóm không phải tự đến (`1.2 -> 1.1 -> 1.3 -> 1.4 -> 1.5 -> 1.7`) lên trước nhóm tự đến (`1.16/1.17 -> 1.13/1.14/1.18 -> 1.11 -> 1.12 -> 1.15 -> 3.6 -> 3.2 -> 3.3`), dùng `IsNoiTruThuc()` cho `1.15`/`3.6`/`3.2`, và cache in-memory 5 tham số `current.system`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên `192.168.50.79:5433 / db_vienydhdt_122026` & `192.168.50.79:5438 / an_omon_full_07122026` (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
- ✨: YEUCAU#1142: HospitalPrinter.exe: chọn kho cấp phát khi đăng nhập (≥ 2 kho) và Hệ thống > “Đổi kho cấp phát (F9)”; menu / loại đơn vị / kiểm tồn / tiêu đề phiếu in theo kho phiên.
- 🐛: Đóng gói lại với DLL đã phát hành của YEUCAU#1142 (không đổi mã nguồn EXE): OTH.Adapter 1.26.1222.1, OTH.XForms 1.26.1222.0, OTH.XForms.v.1.0 1.26.1222.5, LibraryApp 4.26.1222.0, HosMed.Core 3.26.1222.0, HosPrinter 3.26.1222.3.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1142
- 📗: Zero-DDL — 1 dòng `current.coderun.option_phanquyen_kho_duoc_nt` (mặc định tắt => hành vi cũ 100%).
- 📕: Chi tiết: [Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md))
  - ![Printer: chọn kho, F9](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1142/debug-image-printer-chonkho-dangnhap-f9.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hoàn thiện tính năng kiểm tra / tự động mở *Bệnh nhân ký* trước khi in Phiếu 01 theo PA 1 (**Zero-DDL**) với 4 chế độ cấu hình `V_KiemTraBnKyTruocKhiInPhieu01` (mặc định `0 = KhongKiemTra`, `1 = CanhBaoChoTiepTuc`, `2 = ChanKhongChoIn`, `3 = TuDongMoBnKyTruocKhiIn`) xuyên suốt 5 module theo DAG: `OTH.Entity` → `XtraRPT` → `OTH.XForms.v.1.0` → `HosPrinter` → `Printer`.
- 🐛: Vá trọn vẹn các tình huống biên qua rà soát độc lập và kiểm thử thực địa: tôn trọng khóa `V_KyLaiSauKhiInPhieu01` (`TOLAPTRINH#179`) ở Mode 3, bảo toàn `[ThreadStatic] UnifiedPrintSignContext` (`TOLAPTRINH#194`) qua `await`, chống deadlock UI & chống bấm lặp, phân biệt `report_key = ''` với phiếu EMR `report_key <> ''`, ghi nhật ký `ClsOtherMethods.GhiNhatKy` khi *In BN không ký tên*, chuẩn hóa giá trị `"1.0"`/`"0.0"` từ PostgreSQL và dùng `XMsgBox.Ques(..., QuesFocus.BoQua, 0, this)` đặt focus đúng nút *Bỏ qua*.
- ☑: [TOLAPTRINH#237](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/237)
- 📗: **Zero-DDL** — không thay đổi bảng, cột, constraint hay index trên CSDL. Kiểm chứng `EXPLAIN (ANALYZE, BUFFERS)` trên DB `_dinhkem` thật đạt `Index Scan using pschuky_pkey`, `Buffers: shared hit=1`, `Execution Time: 0.034 ms`, `0 Seq Scan`, có fallback an toàn cho DB legacy (`42703`) và DB chưa có bảng (`42P01`); Mode `0` phát sinh `0` truy vấn tới `pschuky`.
- 📕: Hướng dẫn cấu hình & bằng chứng kiểm thử E2E (`0 video E2E`, 11 ảnh chụp sạch `0% PII`, đã xác minh `HTTP 200`):
  - Cấu hình tại *Hệ thống → Tùy chọn phần mềm In phiếu → Tab Dành cho Khoa dược* (nếu bật Mode `1/2/3`, cần bật *Sử dụng chữ ký bệnh nhân* trong *Cấu hình phiếu 01 theo QĐ6556*).
  - 1. Cấu hình 4 chế độ trên `XFrmOptionPrinter`: ![XFrmOptionPrinter Tab Khoa dược](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-237/202612211506-751_t237_01_option_printer_khoaduoc.png)
  - 2. TC-13 (UI) Cảnh báo chéo khi `ChuKyNguoiBenh = KhongSuDung`: ![TC-13 UI warning](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-237/202612211506-752_t237_02_option_printer_warn_bk6556_disabled.png)
  - 3. TC-13 (Runtime) Cảnh báo rõ đường dẫn bật QĐ6556 khi bấm In: ![TC-13 Runtime warning](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-237/202612211506-755_t237_04_tc13_runtime_bk6556_disabled_clean.png)
  - 4. TC-04 (Mode 2) Ghép Trước/Sau chặn cứng BN chưa ký trước mọi side-effect: ![TC-04 Mode 2 Before/After](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-237/202612211506-758_t237_compose_tc04_mode2_before_after.png)
  - 5. TC-02 (Mode 1) Hộp thoại hỏi xác nhận đặt focus mặc định tại nút *Bỏ qua*: ![TC-02 Mode 1 confirm](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-237/202612211506-759_t237_06_tc02_mode1_warn_confirm.png)
  - 6. TC-06/07 (Mode 3) Tự động mở `FormSign` khi BN chưa ký: ![TC-06 Mode 3 auto-open FormSign](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-237/202612211506-760_t237_07_tc06_mode3_auto_open_formsign.png)
  - 7. TC-07 (Mode 3) Bấm *Hủy* trong `FormSign` dừng sạch không in (`dain = 0`): ![TC-07 Mode 3 cancel stops print](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-237/202612211506-761_t237_08_tc07_mode3_cancel_stops_print.png)
  - 8. TC-06 (Mode 3) Luồng 2 bước ký chuột & Xác nhận → tự động in Phiếu 01 hiển thị chữ ký BN (`0 click thừa`): ![TC-06 Mode 3 2-step sign to Phieu 01](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-237/202612211506-765_t237_compose_tc06_mode3_sign_to_phieu01.png)
  - 9. TC-09 (Mode 2/3) BN đã ký (`report_key = ''`) chạy thẳng in không mở lại `FormSign`: ![TC-09 Signed skips FormSign](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-237/202612211506-766_t237_11_tc09_signed_skips_formsign.png)
  - 10. TC-10 Ngoại lệ *In BN không ký tên* (`danhdauthe = true`) vượt chốt chặn & ghi `current.nhatky`: ![TC-10 In BN khong ky ten exempt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-237/202612211506-767_t237_12_tc10_bn_khong_ky_ten_exempt.png)
  - 11. Retest P1-1 (Mode 3 + `V_KyLaiSauKhiInPhieu01 = 1`) tôn trọng khóa `TOLAPTRINH#179` trên hồ sơ đã in chưa ký: ![P1-1 Mode 3 respects TOLAPTRINH#179 lock](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-237/202612211519-768_t237_13_p1_retest_mode3_respects_179_lock.png)

## [v.3.26.1221.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612211-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms, OTH.XForms.v.1.0] Bổ sung Parameter động `pNgayKetThucCoGiay` & field `NGAY_RA_giophutgiayngay` (mục 9 có giây cho Mẫu `01/KBCB` & `02/KBCB`) và tùy chọn `"Cân đối giờ ký bệnh nhân:"` trên *Cấu hình phiếu 01 theo QĐ6556* (`XFrmBK6556Option`).
- 🐛: [OTH.XForms] Vá lỗi gọi 2 lần `BuildSignOption` (`CreateReport` + `PrintByOption` / `PrintPreviewDialogByOption`), đảm bảo Preview, PDF xuất ra, `pNgayGioKyBenhNhan` và `ThoiGianKyTheoThuTu[1..2]` khớp 100% từng giây; bảo toàn 100% mẫu in cũ, XML 130 (12 ký tự `NGAY_RA`) và `public.pschuky.ngayky`.
- ☑: [TOLAPTRINH#234](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/234) (Orca Item #173, Zero-DDL, PostgreSQL 9.4+).
- 📗: Zero-DDL 100%, tương thích PostgreSQL 9.4+, lưu cấu hình trong JSON `current.coderun` (`printer_bk6556_option`).
- 📕: Vào `Hệ thống` → `Cấu hình phiếu 01 theo QĐ6556` (`cauhinhbk6556`) → mục `Cân đối giờ ký bệnh nhân:`. Thực hiện theo mô tả [BỔ SUNG PARAMETER NGÀY KẾT THÚC CÓ GIÂY (MỤC 9) VÀ CẤU HÌNH CÂN ĐỐI GIỜ KÝ BỆNH NHÂN TRÊN MẪU 01/KBCB & 02/KBCB](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/Mo-ta-mau-01-kbcb-parameter-giay-va-can-doi-gio-ky-benh-nhan.md)
- Ảnh kiểm chứng E2E (11/11 — 7 ảnh R1 + 4 ảnh R2):
  - ![Đối chiếu 4 trạng thái XFrmBK6556Option](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180808-598_item173_case1_4states_grid.png)
  - ![Case 1A — Chế độ Không mặc định K=10s](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-173/202612180808-590_item173_case1a_khong_k10.png)
  - ![Case 1B — Chế độ Có K=10s](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-173/202612180808-591_item173_case1b_co_k10.png)
  - ![Case 1C — Chế độ Có K=20s](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-173/202612180808-588_item173_case1c_option_co_k20.png)
  - ![Case 1D — Chế độ Có biên K=1s](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-173/202612180808-592_item173_case1d_co_k1_fixed.png)
  - ![R1 Case 2A — Report Designer pNgayKetThucCoGiay](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180808-594_item173_case2a_designer_fieldlist.png)
  - ![R1 Case 2B — Preview Phiếu 01/KBCB](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180808-597_item173_case2b_preview_clean.png)
  - ![R2 Case 2A — Report Designer Field List -> Parameters -> pNgayKetThucCoGiay](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180909-618_item173_r2_case2a_designer_fieldlist_pNgayKetThucCoGiay.png)
  - ![R2 Case 2A-2 — Report Designer Field List -> PhanHanhChanh (NGAY_RA_CoGiay & NGAY_RA_giophutgiayngay)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180909-624_item173_r2_case2a_designer_phanhanhchanh_fields.png)
  - ![R2 Case 2B — Printer -> In phiếu KCB -> Mẫu 01/KBCB mục (9) có đủ giây từ pNgayKetThucCoGiay](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180909-626_item173_r2_case2b_inphieukcb_01kbcb_giay.png)
  - ![R2 Case 2C — Printer -> In phiếu KCB -> Footer 3 chữ ký chế độ Có (K=10s)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item-173/202612180909-628_item173_r2_case2c_inphieukcb_footer_co_k10.png)

## [v.3.26.1221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cho phép hai máy dùng chung người ký giữa các ê kíp Phiếu 01 và chờ khi trùng lượt ký.
- 🐛: Giữ quyền của máy đang chọn ê kíp khác khi dùng chung mã nhân viên.
- ☑: Nguồn Orca Item #189 (chưa có issue Gitea sản phẩm).
- 📗: Cấu hình lưu trong JSON hiện có, khóa advisory PostgreSQL cấp phiên. Zero-DDL. Đặc tả hệ thống: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-item-189-khoa-ky-so-phieu-01.md
- 📕: Ký thử trên DB cô lập với mock loopback. Ảnh popup chờ và hết giờ được chụp từ form chẩn đoán trong Printer. Bằng chứng gồm 4 ảnh WinForms đã kiểm tra PII và 0 video E2E.
  - ![Hai máy dùng chung mã ký và nhận cảnh báo](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-189/202612210732-debug-image-printer-frmchonekipkyso-soft-warning.png)
  - ![Màn hình chờ bệnh nhân ký với 0 khóa ký số](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-189/202612210741-debug-image-printer-patientsign-no-staff-lock-redacted.png)
  - ![MAY-B chờ khóa mã 103 do MAY-A giữ trong phiên chẩn đoán](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-189/202612210745-debug-image-printer-frmchokhoakyso-may-a.png)
  - ![Hộp thoại chọn thử chờ tiếp hoặc hủy ký khi hết 5 giây](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-189/202612210746-debug-image-printer-xmsg-timeout-5s.png)

## [v.3.26.1218.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612183-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612183-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612183-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[OTH.Adapter, OTH.XForms.v.1.0]` Bổ sung bộ lọc 03 trạng thái ký số BAĐT (`Tất cả toa thuốc` mặc định, `Toa thuốc đã ký số`, `Toa thuốc chưa ký số`) tại tab `Chưa xác nhận` và hiển thị cột trạng thái `Ký số BAĐT` (`Đã ký`, `Ký 1 phần`, `Đã hủy ký`, `Chưa ký` kèm màu sắc & tooltip 0% PII) trên cả 2 tab của Form `Xác nhận toa thuốc` (`XFrmXacNhanToaThuoc`, DHS-EMR `badt_dhs.signs`). Không thay đổi quy trình duyệt/hủy xác nhận toa thuốc, tự động ẩn trên CSDL không dùng DHS-EMR.
- 🐛: Tối ưu truy vấn `current.chungtu` SARGable (`ngayhd`, `loaixn`) và batch lookup 1 query `badt_dhs.signs` (`Index Scan`, 0 cột nặng), xử lý chính xác BANT / multi-toa / multi-PDF / log append-only / toa hướng thần-gây nghiện (`-H`, `-N`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1134
- 📗: Zero-DDL 100% — không thay đổi cấu trúc CSDL, không tạo index mới, tương thích PostgreSQL 9.4+.
- 📕: Vào `Printer` → `Quản lý in toa` → `Xác nhận toa thuốc` để lọc và đối chiếu trạng thái ký số BAĐT thực tế của từng toa thuốc.
  - Thực hiện theo mô tả [BỔ SUNG BỘ LỌC 3 TRẠNG THÁI VÀ HIỂN THỊ TRẠNG THÁI KÝ SỐ BAĐT (DHS-EMR) TẠI FORM XÁC NHẬN TOA THUỐC (PRINTER)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-yeucau-1134-xac-nhan-toa-thuoc-ky-so-badt.md)
  - Ảnh kiểm chứng E2E (16 ảnh · 0% PII):
    - Đối chiếu Trước/Sau Kho 14: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-396_yc1134_compare_before_after_kho14.png)
    - Đối chiếu Trước/Sau Kho 13: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-397_yc1134_compare_before_after_kho13.png)
    - Case 1 (Trước sửa Kho 14): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-382_yc1134_case1_before_kho14.png)
    - Case 1 (Trước sửa Kho 13): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-383_yc1134_case1_before_kho13.png)
    - Case 2A (Kho 14 · Tất cả · 5/5 Đã ký gồm BANT): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-384_yc1134_case2_kho14_tatca.png)
    - Case 2B (Kho 14 · Đã ký số · 5/5): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-385_yc1134_case2_kho14_daky.png)
    - Case 2C (Kho 14 · Chưa ký số · 0 dòng): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-386_yc1134_case2_kho14_chuaky.png)
    - Case 3A (Kho 13 · Tất cả · 10 Đã ký / 1 Chưa ký): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-388_yc1134_case3_kho13_tatca.png)
    - Case 3B (Kho 13 · Chưa ký số · K45.00156): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1134/202612180829-389_yc1134_case3_kho13_chuaky.png)
    - Case 3C (Kho 13 · Đã ký số · K8.00140 KY->HUYKY->KY): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1134/202612180829-390_yc1134_case3_kho13_daky.png)
    - Case 3 (Tab Đã xác nhận Kho 14 · K09.00143 Đã ký): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-387_yc1134_case3_kho14_daxn_k09_00143.png)
    - Case 3D (Tab Đã xác nhận Kho 13 · K09.00144 Chưa ký): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1134/202612180829-391_yc1134_case3_kho13_daxn_k09_00144.png)
    - Case 4A (Duyệt toa chưa ký không chặn): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1134/202612180829-392_yc1134_case4_after_confirm.png)
    - Case 4B (Thực tế 3 sắc thái Đã hủy ký / Chưa ký / Đã ký): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-393_yc1134_case4_omon_tatca_huyky.png)
    - Case 4C (Lọc Chưa ký số bao gồm Đã hủy ký): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612180829-394_yc1134_case4_omon_chuaky_huyky.png)
    - Case 5 (Hồi quy DB không có `badt_dhs.signs`): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1134/202612180829-398_yc1134_case5_nobadt_clean.png)

## [v.3.26.1218.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612182-NasDHSolutions.json)</sup></sup></sub>
- ✨: Rebuild & đồng bộ `HospitalPrinter.exe` theo `XtraRPT.v.3.26.1218.4` và `HosPre.Reports.v.1.26.1218.0` (hỗ trợ luồng số hóa không CKS `SOHOA` 0-DDL và marker vân tay `<<VTSIGN>>`).
- 🐛: Đảm bảo `HospitalPrinter.exe` trên CI `dh-msbuild` liên kết đúng các symbol mới từ `XtraRPT` và `HosPre.Reports`.
- ☑: [YEUCAU #1109](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1109)
- 📗: Không thay đổi DDL/CSDL (`0-DDL`).
- 📕: `HospitalPrinter.exe` được build lại đồng bộ sau khi `XtraRPT.dll` và `HosPre.Reports.dll` đã xuất bản lên `dhlibraries`.

## [v.3.26.1218.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `HospitalPrinter.exe` hợp nhất cùng các DLL `OTH.Entity.v.1.0`, `HospitalToaThuoc`, `HosPrinter.BangKe`, `HosPrinter` để bổ sung 3 tham số `chungtu_khole`, `chungtu_loaikhoaduoc`, `chungtu_loaikhoaduoc_nhan` cho các luồng Xuất bán lẻ (`FrmXKXuatBL`: nút `In ấn` / `SetParaSoThangVaSoNgayUong` và nút `In C21` / `MauC21C31Tuthietke`), In phiếu KCB (`FrmInPhieuKCB`: in lại toa TT05/TT55, `InTemChiDinhUong`, Da Liễu XtraRPT).
- 🐛: Bảo toàn xử lý `Số ngày uống = 0` (`LOI#1143`) trên `FrmXKXuatBL`, bọc `try/finally ClearKhoLeContext()` tại `ClsFrmInPhieuKCB` và giữ đúng `muangoai` / `Lable_BHYT_NT` cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1128 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/691
- 📗: Zero-DDL 100%; tra cứu `khole -> khocpc -> khoaduoc` trên bảng `current.dmkhocp` qua RAM cache TTL 5 phút (tự invalidate theo DB) và bổ sung đọc `COALESCE(ps.muangoai, 0) AS muangoai` trong `ClsInPhieuAdapter.GetChungTu`.
- 📕: Khi in phiếu thu/C21 từ Xuất bán lẻ (`FrmXKXuatBL`) hoặc in lại đơn thuốc / tem chỉ định từ `FrmInPhieuKCB` trên `HospitalPrinter.exe`, mẫu báo cáo nhận đúng kho lẻ và loại kho cha (`1 / BHYT` hoặc `2 / NHÀ THUỐC`). Xem đặc tả tại [Mo-ta-yeucau-1128-bo-sung-tham-so-chungtu-khole-loaikhoaduoc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Prescription/Mo-ta-yeucau-1128-bo-sung-tham-so-chungtu-khole-loaikhoaduoc.md). Ảnh kiểm chứng E2E (26/26 — 18 R2 + 8 R1): ![E2E R2 01 - Form 1A TT55 Thang Khoa duoc 01->14](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-711_e2e-r2-f1a-tt55-thang-bhyt.png) ![E2E R2 02 - Form 1B TT55 Thang Nha thuoc 13](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-759_e2e-r2-f1b-tt55-thang-nhathuoc.png) ![E2E R2 03 - Form 2A TT55 YHCT Khoa duoc 14](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-725_e2e-r2-f2a-tt55-yhct-bhyt.png) ![E2E R2 04 - Form 2B TT55 YHCT Nha thuoc 13](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-726_e2e-r2-f2b-tt55-yhct-nhathuoc.png) ![E2E R2 05 - Form 3A TT05 timkiem_bs Khoa duoc 14](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-742_e2e-r2-f3a-timkiem-bhyt.png) ![E2E R2 06 - Form 3B TT05 timkiem_bs Kho 13 co the BHYT](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-743_e2e-r2-f3b-timkiem-kho13-bhytcard.png) ![E2E R2 07 - Form 3C TT05 timkiem_bs Mua ngoai](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-744_e2e-r2-f3c-timkiem-muangoai.png) ![E2E R2 08 - Form 4A Toa N Design + Lien 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-738_e2e-r2-f4a-tt05-n-bhyt.png) ![E2E R2 09 - Form 4A Toa N Lien 2 va 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-739_e2e-r2-f4a-tt05-n-lien23.png) ![E2E R2 10 - Form 4B Toa H Design + Lien 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-740_e2e-r2-f4b-tt05-h-bhyt.png) ![E2E R2 11 - Form 5A XBL btnInan Kho 13](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-760_e2e-r2-f5a-xbl-inan-kho13.png) ![E2E R2 12 - Form 5A XBL btnInan Kho 14 ngayuong=0](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-761_e2e-r2-f5a-xbl-inan-kho14.png) ![E2E R2 13 - Form 5B XBL C21 Kho 13](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-762_e2e-r2-f5b-xbl-c21-kho13.png) ![E2E R2 14 - Form 5B XBL C21 Kho 14](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-763_e2e-r2-f5b-xbl-c21-kho14.png) ![E2E R2 15 - Form 6 FrmKhamBenh btnXemToa TT05](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-780_e2e-r2-f6-khambenh-tt05-bhyt.png) ![E2E R2 16 - Form 7A Treatment FrmNoiTruPhieuLinh Kho 13](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-787_e2e-r2-f7a-treatment-phieulinh-nt.png) ![E2E R2 17 - Form 7B Treatment FrmNoiTruPhieuLinh Kho 14](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171650-788_e2e-r2-f7b-treatment-phieulinh-bhyt.png) ![E2E R2 18 - Form 8 HospitalPrinter FrmInPhieuKCB btnIn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171650-774_e2e-r2-f8-inphieukcb.png) ![E2E R1 01 - TT55 Thang Truoc vs Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171422-686_debug-image-yeucau-1128-case1-case2-tt55-thang.png) ![E2E R1 02 - TT55 YHCT Truoc vs Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171422-687_debug-image-yeucau-1128-case1-case2-tt55-yhct.png) ![E2E R1 03 - TT05 timkiem_bs Lable_BHYT_NT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171422-688_debug-image-yeucau-1128-case3-timkiem-tt05-compare.png) ![E2E R1 04 - Toa N Truoc vs Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1128/202612171422-689_debug-image-yeucau-1128-case4-n-tt05-compare.png) ![E2E R1 05 - FrmXKXuatBL 4 khung](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171422-690_debug-image-yeucau-1128-case5-printer-xuatbl-compare.png) ![E2E R1 06 - Da caller FrmKhamBenh va FrmNoiTruPhieuLinh](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171422-691_debug-image-yeucau-1128-case6-callers-compare.png) ![E2E R1 07 - Direct Runtime Matrix 33/33 PASS](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171444-debug-image-yeucau-1128-runtime-matrix.png) ![E2E R1 08 - FullFlow Prescription FrmMain](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1128/202612171422-debug-image-yeucau-1128-prescription-fullflow.png)

## [v.3.26.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1218.0` (hỗ trợ Viettel MySign theo đơn vị `#64647`, mở đồng bộ ký PDF cho VNPT SmartCA `loai = 3`, cache CTS tổ chức XML4750).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản cập nhật `YEUCAU#1111#64746`.
- ☑: [hdhiswork/YEUCAU#1111#64746](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1111#issuecomment-64746 (hdhiswork/YEUCAU#1111)) | [PR #696](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/696)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: [Tích hợp chữ ký số VNPT SmartCA & đa nhà cung cấp CKS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md).

## [v.3.26.1217.8]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612178-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612178-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612178-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `HospitalPrinter.exe` cùng bộ DLL 0-DDL mới (`XtraRPT`, `OTH.XForms`, `HospitalToaThuoc`, `HosPrinter`) cho `YEUCAU#1110` và tích hợp Nền tảng Nút In & Ký số Hợp nhất (`#194`) trên `HosPrinter.Forms.XFrmInPhieuKCB` (`btnInPhieu`).
- 🐛: Khắc phục lỗi mất `EmrContext` khi ký số toa thuốc thang và lỗi rò rỉ biến static `Maba`/`EMR_makb` giữa các bệnh nhân trên `ClsFrmInPhieuKCB`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1110
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL). Mô tả: [Mo-ta-yeucau-1108-1109-1110-chuan-hoa-trinh-ky-so-hoa-emr.md](../../Mo-ta-he-thong/EMR/Mo-ta-yeucau-1108-1109-1110-chuan-hoa-trinh-ky-so-hoa-emr.md)
- 📕: E2E trên `HospitalPrinter.exe` (`XFrmInPhieuKCB` và `FrmInPhieuKCB`, `yhct_ct_full`) hoạt động ổn định, `SQL Trace errorCount = 0`, `xtrareports_emr = 0`.
![YEUCAU #1110 Printer XFrmInPhieuKCB](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1110/202612171439-281_e2e-01-hosprinter-xfrminphieukcb.png)
![YEUCAU #1110 Printer FrmInPhieuKCB](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1110/202612171441-286_e2e-02-hosprinter-frminphieukcb.png)

## [v.3.26.1217.7]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612177-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612177-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612177-NasDHSolutions.json)</sup></sup></sub>
- ✨: Không có (cập nhật bản phát hành kèm `OTH.Entity` `1.26.1217.3` và `OTH.Adapter` `1.26.1217.5`).
- 🐛: Khắc phục lỗi in Bảng kê 6556 mẫu 697 hiển thị sai đơn giá BH & tỷ lệ thanh toán đối với thuốc thanh toán theo tỷ lệ (`0 < tyle_tt < 100`) theo phương án PA-M3 (`xSQLTHUOC.cs`, `EBKChiPhiKCB.cs`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1139
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL). Giữ nguyên quy ước gốc `giabhyt` lưu giá đã nhân tỷ lệ.
- 📕: Tài liệu mô tả hệ thống: [Mo-ta-loi-1139-thuoc-ty-le-thanh-toan-bhyt-xml2-bang-ke-697.md](../../Mo-ta-he-thong/BHXH/Mo-ta-loi-1139-thuoc-ty-le-thanh-toan-bhyt-xml2-bang-ke-697.md) ([GitHub](https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-loi-1139-thuoc-ty-le-thanh-toan-bhyt-xml2-bang-ke-697.md)).
  ![LOI#1139 Bảng kê 697 trước/sau (BV Tâm Phúc)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1139/debug-image-admin-xfrmbkhosokcb-bangke-pam3-truoc-sau.png)

## [v.3.26.1217.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612176-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612176-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612176-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1217.2` và `XtraRPT.v.3.26.1217.2` (chặn cứng trùng CTS ký XML BHXH `xml = 1`, bổ sung `ORDER BY` xác định, và thông báo tường minh khi ký PDF với tài khoản gắn cờ `xml = 1`).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản vá hậu kiểm toán `TOLAPTRINH#201#issuecomment-64681`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/201#issuecomment-64681 (hdhiswork/TOLAPTRINH#201)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-201-chan-trung-cts-xml-va-cboloai.md

## [v.3.26.1217.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612175-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612175-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612175-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosPrinter.BangKe] Hoàn thiện chức năng Cập nhật SL theo Số ngày uống (`F4`) & Toa mẫu 1 ngày (`F3` / `Lập`) trên `FrmXKXuatBL` (`_theoToaPhien` giữ trạng thái `[Theo toa]` qua nhiều lần bấm `F4`, bỏ nhãn `(PA4)` trên `FrmLapToaMauXBL`, bọc `try/catch` thông báo lỗi qua `XMsgBox.Error`), và bổ sung 2 cột ẩn `kho`, `ngayuong` cho lưới `dgDs`.
- 🐛: Khắc phục đồng thời **2 lỗi**: (1) **`YEUCAU#1121`:** Khi `btnSua` bấm `F4` lần thứ 2 trở đi làm thuốc nguyên chai/hộp hoặc số lẻ tự bật lại `TheoToa=True` và nhân sai số lượng; (2) **`LOI#1143`:** Bấm `In phiếu thu` khi `Số ngày uống = 0` hoặc `txtLoaiToa` rỗng gây `NullReferenceException` tại `SetParaSoThangVaSoNgayUong()` (đã bọc guard `null` + `DataRowState` an toàn).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1121, https://i.dh-his.com/hdhiswork/LOI/issues/1143
- 📗: Zero-DDL 100%; tài liệu đặc tả: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-cap-nhat-sl-theo-ngay-uong-xuat-ban-le.md
- 📕: Đã kiểm chứng E2E trên `HospitalPrinter.exe` + `HosPrinter.BangKe.dll` cho **cả 2 lỗi**: **Lỗi 1 (`YEUCAU#1121`):** ![YEUCAU #1121 - btnSua F4 lần 2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1121/202612171126-644_debug-image-printer-btnsua-f4-lan2-truoc-sau.png) ![YEUCAU #1121 - P2 FrmLapToaMauXBL](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1121/202612171126-643_debug-image-printer-frmlaptoamauxbl-p2-truoc-sau.png) ![YEUCAU #1121 - FrmToaMauXBL xóa sạch](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1121/202612171126-640_debug-image-printer-frmtoamauxbl-after-p2.png) | **Lỗi 2 (`LOI#1143` — In phiếu thu khi Số ngày uống = 0):** ![Đối chiếu Trước/Sau LOI #1143 — In phiếu thu ngày uống = 0](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1143/202612170709-159_debug-image-printer-loi1143-truoc-sau.png) ![LOI #1143 - FrmPrintDia NT5.00002/1226 sau sửa PR #687](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1143/202612171208-646_debug-image-printer-loi1143-frmprintdia-after.png)

## [v.3.26.1217.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612174-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612174-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612174-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật HosPrinter.BangKe.dll cho chức năng Cập nhật số lượng theo Số ngày uống / Số thang (F4) và Toa mẫu 1 ngày (F3 / Lập) trên FrmXKXuatBL (Xuất bán lẻ).
- 🐛: Khắc phục NullReferenceException tại SetParaSoThangVaSoNgayUong() khi in phiếu thu (ngayuong = 0 hoặc txtLoaiToa rỗng), vá khóa manv LIKE 'XBL\_%' ESCAPE '\' và thứ tự xóa ctthuocbs trước toabacsi trên FrmToaMauXBL, bảo vệ thuốc nguyên chai/hộp khi btnSua.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1121, https://i.dh-his.com/hdhiswork/LOI/issues/1143
- 📗: Không thêm bảng/cột DB (0 DDL); tối ưu batch pstonkho (pstonkho_idx) và cách ly toa mẫu bán lẻ trên current.toabacsi/current.ctthuocbs. Tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-cap-nhat-sl-theo-ngay-uong-xuat-ban-le.md
- 📕: ![FrmXKXuatBL R2](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1121/202612170709-154_debug-image-printer-frmxkxuatbl-r2-ui-1121.png) ![Đối chiếu LOI #1143](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1143/202612170709-159_debug-image-printer-loi1143-truoc-sau.png) 🎬 [Video E2E R2](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1121/202612170709-158_video_e2e-r2-after_1797491333842.mp4)

## [v.3.26.1217.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612173-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận dồn nhật ký EXE cho **PA 1 (`YEUCAU#1131`)** từ `OTH.Entity`, `OTH.Adapter`, `OTH.XForms`: hỗ trợ truyền thêm mã tra cứu `current.thuchi.hddtprefixfkey` vào trường `BuyerCode` khi phát hành HĐĐT MISA qua MisaWeb (`SignType = 2`, MTT) trên màn hình `XFrmVPNhaThuoc` (`HospitalPrinter.exe`).
- 🐛: Xác nhận `XFrmVPNhaThuoc` sinh mã qua `CheckPrefixFKey` tại thời điểm phát hành nên truyền đủ `BuyerCode == RefID == hddtprefixfkey` khi bật tùy chọn, và ẩn hoàn toàn khỏi JSON khi tắt (`NotUse = 0`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1131
- 📗: Zero-DDL — cấu hình lưu JSON tại `current.coderun` (`code = 'hddt_allhisoption'`). Xem tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-buyercode-1131.md
- 📕: Đã kiểm chứng E2E trên `HospitalPrinter.exe` (`XFrmVPNhaThuoc`, Kho 13, MisaWeb MTT): https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1131/202612170619-604_debug-image-printer-xfrmvpnhathuoc-case3b-misaweb.png

## [v.3.26.1217.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612172-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận dồn nhật ký EXE cho **Đợt 3 (`A7` — In Phiếu 6556 / Kết thúc KCB)** từ `HosPrinter`, `OTH.XForms`, `OTH.Adapter`, `DH.XML4750`: nâng cấp luồng kiểm tra `OptionBK6556.Sophuttoithieuinphieu` trên `FrmInPhieuKCB`, `FrmInPhieuKK`, `XFrmCapNhatGioKTKCB`, `XFrmEditBenhAn` sang đếm lùi tự in 0-click (`0 query/giây`, `ESC` hủy sạch không ghi DB) và 1-click giờ cố định.
- 🐛: Không sửa mã nguồn C# trên `Printer`; tương thích ngược nhị phân 100% với bộ DLL Đợt 3.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/205 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/667
- 📗: Zero-DDL 100%. Xem đặc tả Đợt 3: [Mo-ta-tolaptrinh-205-cai-thien-ux-dem-lui-thoi-gian-toi-thieu-dot3.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/Mo-ta-tolaptrinh-205-cai-thien-ux-dem-lui-thoi-gian-toi-thieu-dot3.md)
- 📕: Đã kiểm chứng E2E trên `HospitalPrinter.exe` thật (`repro_tolaptrinh205_pkpn` và `repro_tolaptrinh205_yhct4m`).
![A7 In Phiếu 6556 Trước vs Sau PKPN](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-205/202612170241-debug-image-dot3-a7-inphieukcb-before-after.png)

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `HospitalPrinter.exe` liên kết với `HosPrinter.v.3.26.1217.1` (`MoKhoaChungTuAdapter.cs`), `OTH.Adapter.v.1.26.1217.0`, `OTH.XForms.v.1.26.1217.0` (`callForm.cs`).
- 🐛: Khắc phục tình trạng bỏ sót `SaveXML130()` khi in Phiếu 01/BV (kể cả bật `k0trukhoin38bv`) và đồng bộ `xml130` khi mở khóa chứng từ ngoại trú chưa in lại Phiếu 01.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/203
- 📗: Không thay đổi DDL mới trong EXE này. Mô tả: [Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md)
- 📕: In ấn (`HospitalPrinter.exe`) -> In Phiếu 01/KBCB (`callForm`) & Mở khóa chứng từ ngoại trú (`MoKhoaChungTuAdapter`).

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp bản sửa lỗi màn hình `In phiếu 01` (`XFrmInPhieuKCB`) chọn `B.A.Ng.Trú` (`rdBANgoaiTru`) và `Tái khám` (`rdTaiKham`) từ các module `OTH.Common`, `OTH`, `HosPrinter`.
- 🐛: Khắc phục lỗi `"Lỗi code [Chuyển đổi DataTable -> List<>]"` khi chọn `B.A.Ng.Trú`, sửa `rdTaiKham` gọi nhầm `sqlBANgoaiTru`, bổ sung guard `dataTable == null` cho `ToList<T>()`, và chuẩn hóa `COALESCE(..., 0)` cho `dain` trong `sqlBANgoaiTru`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/199
- 📗: Không thay đổi cấu trúc cơ sở dữ liệu (Zero-DDL).
- 📕: Đảm bảo `HospitalPrinter.exe` tải danh sách bệnh nhân `B.A.Ng.Trú` và `Tái khám` ổn định trên `XFrmInPhieuKCB`.
![E2E Trước/Sau — XFrmInPhieuKCB rdBANgoaiTru (PII Redacted)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-199/202612170053-126_debug-image-printer-xfrminphieukcb-rdbangoaitru-before-after.png)

## [v.3.26.1216.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612162-NasDHSolutions.json)</sup></sup></sub>
- ✨: (HosPrinter/OTH.XForms/XtraRPT) Hủy ký số Phiếu 01 khi mở khóa khác Ê kíp và menu **Hủy ký số Phiếu 01** trên In phiếu KCB, bật bằng tham số `cks.phieu01`.
- 🐛: In lại Phiếu 01 sau mở khóa không còn trả PDF chữ ký cũ; hủy ký lỗi thì dừng in và không khóa `dain`; nút Hủy ký lần 1/2 trên màn hình xem PDF reset đúng toàn bộ lượt ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/191#issuecomment-62559 (hdhiswork/TOLAPTRINH#191)
- 📗: Thêm tham số hệ thống mới `current.system.cks.phieu01` (chưa có = TẮT; `1` = bật khi `cks.url` hợp lệ), không đổi cấu trúc bảng; script INSERT (PG 9.2+) trong tài liệu: [Mo-ta-tolaptrinh-191-huy-ky-so-phieu-01-va-mo-khoa-khac-ekip.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-tolaptrinh-191-huy-ky-so-phieu-01-va-mo-khoa-khac-ekip.md) ([Local Relative](../../Mo-ta-he-thong/Printer/Mo-ta-tolaptrinh-191-huy-ky-so-phieu-01-va-mo-khoa-khac-ekip.md))
- 📕: Đơn vị ký số Phiếu 01 (PK. Phương Nam) cần nâng cấp dịch vụ `dhchukyso` và chạy script `cks.phieu01`. Hướng dẫn: [Huong-dan-trien-khai-tolaptrinh-191-huy-ky-so-phieu-01.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Huong-dan-trien-khai-tolaptrinh-191-huy-ky-so-phieu-01.md) ([Local Relative](../../Mo-ta-he-thong/Printer/Huong-dan-trien-khai-tolaptrinh-191-huy-ky-so-phieu-01.md))
![Pha TẮT: không có menu Hủy ký số Phiếu 01](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-191/debug-image-printer-frminphieukcb-191r2-pha1-tat-khong-menu-huyky.png)
![Pha BẬT: có menu Hủy ký số Phiếu 01](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-191/debug-image-printer-frminphieukcb-191r2-pha2-bat-co-menu-huyky.png)

## [v.3.26.1216.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612161-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Common, OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0, HosPrinter] Bổ sung chức năng Xác nhận phát thuốc (PA 1-UUID · Zero-DDL · Realtime 0-Conn 2 chiều tự động nạp đơn mới & đồng bộ đa quầy · UI chuẩn HIS XRptTime + Bottom Panel · XMsgBox màu đậm nghiêng · XtraReport tự thiết kế XtraV2 · Xuất Excel · Bảo vệ FrmMoKhoaCT) theo tham số printer.xacnhanphatthuoc (0/1/2).
- 🐛: Tách bạch 3 trạng thái Thanh toán · Trừ kho (01BV) · Phát thuốc thực tế, xử lý chuẩn ca BHYT miễn cùng chi trả 0đ, giữ nguyên 100% Bước 2 Xác nhận toa thuốc, chặn đủ ca nhiều toa / BANT khác ngày tại FrmMoKhoaCT, cache GDI+ Font tránh HFONT leak.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1126
- 📗: Zero-DDL 100% trên current.uuid_state & current.insert_uuid_state; tự thiết kế báo cáo trên current.xtrareports; đã phát hành tập tin cập nhật cấu trúc chính thức trên Admin — `UpdateStruc` → [ScriptSQL16122026.sql](https://drive.google.com/file/d/1ixnuFs3pSN-ddd0IF5otSTgOhjLYMp-5/view?usp=drivesdk) (*"Bổ sung tùy chọn cấu hình chức năng Xác nhận phát thuốc tại Kho thuốc trên phân hệ In toa thuốc, hỗ trợ theo dõi trạng thái đã giao thuốc cho người bệnh và bảo vệ chứng từ đã phát thuốc"*, khởi tạo tham số `printer.xacnhanphatthuoc` mặc định `0`). ![Cập nhật cấu trúc Admin — ScriptSQL16122026.sql](https://images-worker.tlt48.workers.dev/i/01a27d8c-3f5f-7c49-bc2e-61d781c3d567)
- 📕: Quản lý in toa -> Xác nhận phát thuốc (khi bật tham số 1/2); kiểm thử E2E đạt chuẩn trên 2 DB (binh_vienydhdt_11_13_122026 & pkpn_1312 - 662 toa/ngày), 0 PG connection mới. Thực hiện theo mô tả [PRINTER — BỔ SUNG CHỨC NĂNG XÁC NHẬN PHÁT THUỐC (PA 1-UUID · ZERO-DDL · REALTIME 0-CONN)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1126-printer-xac-nhan-phat-thuoc.md). ![Tổng hợp E2E R2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1126/202612160349-241_issue1126-r2-ui-xmsgbox-xtrav2-grid.png)

## [v.3.26.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân hệ In ấn (`Printer.exe`) tích hợp `OTH.Entity v.1.26.1216.0`, `OTH.Adapter v.1.26.1216.0`, `OTH.XForms v.1.26.1216.0`, `XtraRPT v.3.26.1216.0` và `HosPrinter v.3.26.1216.0`: triển khai Nền tảng Nút In & Ký số Hợp nhất (Zero-DDL) trên `FrmInPhieuKCB` (hỗ trợ `In không ký`, `In & ký số DH EMR`, `Ký số DHS (BAĐT)`, `▸ Xem lại các file đã ký số...`, `✕ Hủy ký`, In trực tiếp `DxPdfPrintHelper17`, In lại thông minh SHA-256 và Rollback 1 chạm).
- 🐛: Bảo toàn 100% nút `&In toa thuốc + Mẫu BHYT` và toàn bộ 5 menu gốc khi chưa bật cấu hình `print_sign_unified_option`; đảm bảo chế độ `In không ký` bỏ qua hoàn toàn ký số kể cả khi `cks.*` đang bật.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- 📗: Zero-DDL 100% (lưu cấu hình `current.coderun`, trạng thái `current.uuid_state`).
- 📕: Thực hiện theo mô tả [NỀN TẢNG NÚT IN & KÝ SỐ HỢP NHẤT (ZERO-DDL) VÀ CHUẨN HÓA PHIẾU KẾT QUẢ CHỨC NĂNG HÔ HẤP TỰ THIẾT KẾ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-194-nen-tang-in-kyso-hop-nhat.md). ![E2E HosPrinter](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-194/202612150811-091_e2e_194_omon_hosprinter_dhs_flow.png)

## [v.3.26.1215.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612153-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612153-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612153-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HosPrinter.BangKe, HosPrinter]` Bổ sung 2 parameter `sothang` và `songayuong` trên phiếu thu xuất bán lẻ (`XtraPhieuThuNhaThuoc_TuIn`, `FrmXKXuatBL`) và đồng bộ luồng dùng chung mẫu ở `ClsFrmInPhieuKCB` / `ClsToathuocInfo`; chỉ hiển thị `sothang` cho Toa Đông Y (`kho == "06"` / `"07"`), để trống với Toa Tây Y (`01`).
- 🐛: Giữ nguyên bố cục mẫu XML cũ `Printer_SuDungPhieuThu_TuIn` khi merge parameter mới và an toàn 0 lỗi `NullReferenceException` với mẫu cũ chưa kéo `sothang`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1120
- 📗: Không thay đổi cấu trúc CSDL (`nghia_db_vienydhdt2026016153_thuocthang`, `an_dalieu_thunhathuoc_19112026`).
- 📕: Vào `Printer -> Quản lý in toa -> Xuất Bán lẻ -> In phiếu thu`. Tài liệu mô tả: [Mo-ta-bo-sung-parameter-sothang-phieu-thu-xuat-ban-le.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-bo-sung-parameter-sothang-phieu-thu-xuat-ban-le.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1120/202612150210-090_debug-image-printer-xtraphieuthu-case1-2-compare.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1120/202612150928-103_debug-image-printer-xtraphieuthu-v3-fieldlist-bottom-sothang.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1120/202612150212-093_debug-image-printer-xtraphieuthu-case4-db2-nonadmin-preview.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1120/debug-image-printer-frminphieukcb-v5-case4b-dgthuoc-5rows.png)

## [v.3.26.1215.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản phát hành **`XtraRPT.dll v3.26.1215.1`** (Item #100 PA 1 — hotfix tương thích ngược mẫu `.repx` cũ `<<SIGN>>` nhỏ) tích hợp sẵn **`OTH.XForms.dll v1.26.1214.1`** (tự nhận diện mọi khổ giấy PDF & nhóm `Ép khổ in nhanh (1 chạm)` `A4/A5 Đứng/Ngang`, `F5–F8`, lưu cục bộ `Vừa trang (Fit)`) cho phân hệ In Bảng kê / Toa thuốc / Phiếu 01 (HospitalPrinter.exe): nâng ngưỡng nhận diện WYSIWYG 100% lên 2 chiều **`rawW >= 120 pt && rawH >= 36 pt`** (`~167×50` trăm-inch), đồng thời áp dụng sàn cứu hộ Nhóm 1 theo khổ trang — **A5/trang nhỏ (`< 550 pt`): `176×58 pt`** (tự co tối đa `floor(pageW * 0.42)` khi trang rất hẹp), **A4/trang lớn (`>= 550 pt`): `190×62 pt`**, lấy `Math.Max(raw, min)` và mở rộng căn theo `TextAlignment` (giữ nguyên mép trên với `Top*` không đè tiêu đề bác sĩ, kẹp biên an toàn `[1, pageSize - boxSize - 1]`).
- 🐛: Khắc phục triệt để tình trạng các mẫu `.repx` cũ có nhãn `<<SIGN>>` nhỏ (hẹp ngang như Toa thuốc A5 `123×74` = `88.5×53.3 pt`, Phiếu CĐ CLS XN `97–131×30–42 pt`, Điện tim `62–102×39 pt`, Siêu âm `100×75 pt`, hoặc mảnh dọc như CLS `181×23 pt`, CLS TH `110×18 pt`) bị thu nhỏ chữ ký số "tí tẹo" sau khi lên `XtraRPT` bản PR #613. Vẫn bảo toàn 100% WYSIWYG cho mọi khung chủ đích `>= 120×36 pt`, Nhóm 3 `RawPdfBytes`, ẩn viền nét đứt C1 và lưới nét liền `XRTableCell`; đã kiểm chứng thực tế trên **3 CSDL bệnh viện / 38 mẫu `.repx` riêng biệt (55 control ký số)** (0 lỗi, 0 hồi quy, 0 chồng đè nhiều chữ ký, chuẩn cả `HundredthsOfAnInch` lẫn `TenthsOfAMillimeter`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/190
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL). Tài liệu đặc tả DH-02: [Hotfix tương thích ngược mẫu .repx <<SIGN>> nhỏ (PA 1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-hotfix-tuong-thich-nguoc-mau-repx-sign-nho-item100-pa1.md) | [Kiến trúc ký số WYSIWYG VisualBrick.Rect (PA A + C1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md).
- 📕: Cập nhật gói cài đặt tự động kèm `XtraRPT.dll v3.26.1215.1` — không cần sửa các mẫu `.repx` cũ đang chạy tại bệnh viện; khi KTV kéo khung `<<SIGN>>` đạt đủ `>= 120×36 pt` trên Report Designer hệ thống tự động áp dụng WYSIWYG 100% (sai số `< 1 pt`).
![Item #100 PA 1 — Case 1: Toa thuốc A5 (123×74) Trước (88×53 pt) vs Sau (176×58 pt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item100-pa1/202612150257-188_debug-image-item100-pa1-case1-toathuoc-before-vs-after-v2.png)
![Item #100 PA 1 — Case 2: Phiếu CĐ CLS A5 mẫu gốc Trước (180×50 pt) vs Sau (180×58 pt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item100-pa1/202612150257-186_debug-image-item100-pa1-case2-cls-before-vs-after.png)
![Item #100 PA 1 — Case 3: Khung thiết kế chủ đích >= 120×36 pt WYSIWYG 100% (200×76 pt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-item100-pa1/202612150257-189_debug-image-item100-pa1-case3-wysiwyg-200x76-v2.png)

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung menu **Hủy ký số Phiếu 01** trên `FrmInPhieuKCB` (độc lập `sohoabadt`), tự động hủy ký số Phiếu 01 khi mở khóa chứng từ (`FrmMoKhoaCT`) hỗ trợ đổi Ê kíp, và kích hoạt nút **Hủy ký lần 2** trên `XFrmPdfSignVerification`.
- 🐛: Sửa lỗi mở khóa xóa giờ kết thúc khám in lại Phiếu 01 vẫn ra bản PDF 3 chữ ký cũ do không gọi `HUYKY` / nuốt lỗi khi đổi Ê kíp (`HospitalPrinter`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/191#issuecomment-61960 (hdhiswork/TOLAPTRINH#191)
- 📗: Không thay đổi CSDL (Zero-DDL).
- 📕: **BẮT BUỘC cập nhật dịch vụ ký số `dh-javascript-sources` (`src/chu-ky-so` / `dhchukyso`) bản `main` mới nhất (PR #16, commit `9b30a12`)** để có `pdf-lib` và hỗ trợ `emr.mo_khoa` hủy ký khác Ê kíp. ![So sánh Trước/Sau Hủy ký số Phiếu 01](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-191/debug-image-printer-frminphieukcb-truoc-sau-huy-ky-so-phieu01.png)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đồng bộ bản vá `TOLAPTRINH#189` từ `OTH.Adapter.v.1.26.1215.0` (đối chiếu chẩn đoán phòng khám có toa với `DSACH_CHI_TIET_THUOC` trong bộ nhớ 0 round-trip DB, dùng cache tĩnh `HisObj.OptionBK6556`, đồng bộ `MA_BENH_CHINH` theo `vChandoanKhambenh`, khử trùng token `;`, bảo toàn `MA_BENH_KT` nhánh `Use_Phieu01`), `HosReg.Plus.v.1.26.1215.0` và `HosPre.DataAccess.v.1.26.1215.0` giúp luồng In phiếu 01/BV (`XFrmInPhieuKCB`) và xuất XML 130 / QĐ 4750 nhất quán 100% chẩn đoán & mã bệnh.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/189
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); 0 thêm round-trip CSDL khi in phiếu 01/BV và sinh XML 130 / QĐ 4750.
- 📕: [Mô tả kỹ thuật & HDSD TOLAPTRINH#189 (DH-02)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/HosReg.Plus/Mo-ta-tolaptrinh-189-fix-correlated-makb-fixsuco-va-dong-bo-xml4750.md) | Ảnh đối chiếu Phiếu 01/BV Trước/Sau: ![Phiếu 01/BV Trước/Sau](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-189/202612141325-338_debug-image-hosreg-fixsuco-phieu01-truoc-sau-r2-final.png) | Ảnh đối chiếu XML 130/4750: ![XML 130/4750 Trước/Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-189/202612141325-335_debug-image-reports-frmqd130-truoc-sau-xml4750-r2-tolaptrinh189.png)

## [v.3.26.1214.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612145-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612145-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612145-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện phát hành mới (`OTH.XForms.dll v1.26.1214.1`, `XtraRPT.dll v3.26.1214.2` tích hợp cả `v3.26.1214.1`) áp dụng kiến trúc ký số WYSIWYG 100% theo `VisualBrick.Rect` (`PA A + C1`, ẩn viền nét đứt thiết kế, bảo toàn lưới `XRTableCell`) và chuẩn hóa in PDF tự động nhận diện mọi khổ giấy + nhóm **`Ép khổ in nhanh (1 chạm)`** (`A4/A5 Đứng/Ngang`, `F5–F8`, lưu cục bộ `Vừa trang (Fit)`) trên `XFrmPdfSignVerification` cho các phiếu in/ký số trên phân hệ In ấn (`Printer`, bao gồm Phiếu 01/KBCB QĐ6556 và Mẫu 01/BH TT12).
- 🐛: Khắc phục đồng bộ lỗi `PrintDialog` chưa nhận đúng khổ giấy thiết kế, in ký số trực tiếp (`view == false`) bị rơi về A4, bỏ ép `WidthF < 120` & chống chồng đè/lệch khung chữ ký số trên khổ A5.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/190
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL). Thực hiện theo mô tả [Kiến trúc ký số WYSIWYG 100% theo cấu hình mẫu in .repx (VisualBrick.Rect · PA A + C1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md) và [Chuẩn hóa in PDF tự detect mọi khổ & Nhóm Ép khổ in nhanh 1 chạm trên XFrmPdfSignVerification](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/OTH.XForms/Mo-ta-chuan-hoa-in-pdf-va-ep-kho-nhanh-xfrmpdfsign.md).
- 📕: Áp dụng trực tiếp cho các mẫu phiếu in/ký số hàng loạt trên `Printer` (Phiếu 01/KBCB A4 Dọc, Mẫu 01/BH A4 Ngang, phiếu A5/A4).
![E2E Chữ ký số thật SoftDream EasyCA trên 4 nhóm trang in](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612140901-r4_debug-image-item98-4-real-softdream-signed-docs.png)

## [v.3.26.1214.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612144-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612144-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612144-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện phát hành mới (`OTH.XForms.dll v1.26.1214.1`, `XtraRPT.dll v3.26.1214.2` tích hợp cả `v3.26.1214.1`) áp dụng chuẩn hóa in PDF tự động nhận diện mọi khổ giấy (`A5/A4/Ngang/Custom`), nhóm **`Ép khổ in nhanh (1 chạm)`** (`A4/A5 Đứng/Ngang`, phím tắt `F5–F8`, lưu cục bộ `Vừa trang (Fit)`), thanh trạng thái `RibbonStatusBar` trên `XFrmPdfSignVerification` và kiến trúc ký số WYSIWYG 100% theo `VisualBrick.Rect` (`PA A + C1`, ẩn viền nét đứt thiết kế, bảo toàn lưới `XRTableCell`) cho các phiếu in/ký số trên phân hệ In ấn (`Printer`, bao gồm Phiếu 01/KBCB QĐ6556 và Mẫu 01/BH TT12).
- 🐛: Khắc phục đồng bộ lỗi `PrintDialog` chưa nhận đúng khổ giấy thiết kế, in ký số trực tiếp (`view == false`) bị rơi về A4, bỏ ép `WidthF < 120` & chống chồng đè/lệch khung chữ ký số trên khổ A5.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/186
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1131
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/610
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/612
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL). Thực hiện theo mô tả [Chuẩn hóa in PDF tự detect mọi khổ & Nhóm Ép khổ in nhanh 1 chạm trên XFrmPdfSignVerification](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/OTH.XForms/Mo-ta-chuan-hoa-in-pdf-va-ep-kho-nhanh-xfrmpdfsign.md) và [Kiến trúc ký số WYSIWYG 100% theo cấu hình mẫu in .repx (VisualBrick.Rect · PA A + C1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md).
- 📕: Áp dụng trực tiếp cho các mẫu phiếu in/ký số hàng loạt trên `Printer` (Phiếu 01/KBCB A4 Dọc, Mẫu 01/BH A4 Ngang, phiếu A5/A4).
![E2E Chữ ký số thật SoftDream EasyCA trên 4 nhóm trang in](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612140901-r4_debug-image-item98-4-real-softdream-signed-docs.png)

## [v.3.26.1214.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612143-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612143-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612143-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện phát hành mới (`OTH.XForms.dll v1.26.1214.1`, `XtraRPT.dll v3.26.1214.2`) áp dụng chuẩn hóa in PDF tự động nhận diện mọi khổ giấy (`A5/A4/Ngang/Custom`), nhóm **`Ép khổ in nhanh (1 chạm)`** (`A4/A5 Đứng/Ngang`, phím tắt `F5–F8`, lưu cục bộ `Vừa trang (Fit)`), thanh trạng thái `RibbonStatusBar` trên `XFrmPdfSignVerification` và ký số WYSIWYG 1:1 theo cấu hình mẫu `.repx` cho các phiếu in/ký số trên phân hệ In ấn (`Printer`, bao gồm Phiếu 01/KBCB QĐ6556 và Mẫu 01/BH TT12).
- 🐛: Khắc phục đồng bộ lỗi `PrintDialog` chưa nhận đúng khổ giấy thiết kế, in ký số trực tiếp (`view == false`) bị rơi về A4, và chống chồng đè khung chữ ký số trên khổ A5.
- ☑: [dh-hos-code-only#610](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/610) | [dh-hos-code-only#612](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/612) | [hdhiswork/TOLAPTRINH#186](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/186) | [hdhiswork/LOI#1131](https://i.dh-his.com/hdhiswork/LOI/issues/1131)
- 📗: Không thay đổi cấu trúc CSDL (`0` DDL). Thực hiện theo mô tả [Chuẩn hóa in PDF tự detect mọi khổ & Nhóm Ép khổ in nhanh 1 chạm trên XFrmPdfSignVerification](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/OTH.XForms/Mo-ta-chuan-hoa-in-pdf-va-ep-kho-nhanh-xfrmpdfsign.md) và [Kiến trúc ký số WYSIWYG VisualBrick theo cấu hình .repx](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XtraRPT/Mo-ta-ky-so-wysiwyg-visualbrick-theo-cau-hinh-repx.md).
- 📕: Áp dụng trực tiếp cho các mẫu phiếu in/ký số hàng loạt trên `Printer` (Phiếu 01/KBCB A4 Dọc, Mẫu 01/BH A4 Ngang, phiếu A5/A4).
![E2E Chữ ký số thật SoftDream EasyCA trên 4 nhóm trang in](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612140901-r4_debug-image-item98-4-real-softdream-signed-docs.png)

## [v.3.26.1214.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612142-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ gói thư viện lõi XtraRPT, DH.ChuKySo, OTH.Entity, DH.XML4750 hỗ trợ cấu hình trình ký EMR (current.xtrareports_emr), số hóa không CKS (SOHOA, timeout cks.sohoa.timeout_ms) và chuẩn hóa tên hiển thị tiếng Việt trên HospitalPrinter.exe (#1108, #1109, #1110)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1108
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1109
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1110

## [v.3.26.1214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612141-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Printer / OTH.Entity / OTH.XForms / OTH.XForms.v.1.0 / HosPrinter] Nâng cấp đồng bộ cấu hình & ký số Phiếu 01 phân hệ `HospitalPrinter` (Cách B Zero-DDL): (1) Mở nút Phóng to trên `XFrmBK6556Option`; (2) Chặn con lăn chuột đổi nhầm `RadioGroup`/`SpinEdit`/`PopupBaseEdit` kèm forward cuộn `LayoutControl` trên cả `XFrmBK6556Option` và `XFrmOptionPrinter`; (3) Sửa `BKChiPhiKCB6556.ComputeSignatureTimestamps` hết lỗi cộng dồn `10s -> >50s`; (4) Bổ sung Ê kíp ký số Phiếu 01 theo từng máy (`SuDungEKipKySoTheoMay` mặc định `false`, `PrinterEkipActiveService` `< 5ms` 0-lock SQL + `RemoveMachineAndExpiredLocks` an toàn qua đêm, `ManvNguoiLapOverride` trên `BKChiPhiKCB6556`, popup `Chọn Ê kíp ký số Phiếu 01` & thanh trạng thái `✔ Ê kíp ký số [...]` + nút `Chọn / Đổi ê kíp ký số` trên `FrmInPhieuKCB`, chốt chặn trước khi Bệnh nhân ký / In Phiếu 01); (5) Thu gọn chiều cao `RadioGroup` (xếp ngang 2–3 mục ngắn), nhấn chữ đậm/màu, gắn icon 16x16 và chuyển toàn bộ cảnh báo sang `XMsgBox` HTML màu/đậm/nghiêng.
- 🐛: Bảo toàn 100% tương thích ngược khi chưa bật chế độ ê kíp ký số theo máy (`0` SQL thêm); gán chuẩn `ManvNguoiLapOverride` khi `ChuKyNguoiBenh == SuDung_ViewPhieu01`; loại bỏ hoàn toàn nhảy giá trị khi cuộn form lúc đang `Chỉnh`; tránh rò rỉ GDI `HICON`/`Font`; không còn xung đột nhân viên ký chéo giữa các bàn in và đã kiểm chứng `0` lock / `0` deadlock dưới stress 15 kết nối song song trên CSDL kiểm thử đến `45 GB`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/187
- 📗: Không thay đổi DDL (`0` DDL runtime); mở rộng JSON trong `current.coderun` (`printer_bk6556_option` & `printer_ekip_may_active`). Thực hiện theo mô tả [TỐI ƯU OPTION PRINTER VÀ Ê KÍP KÝ SỐ PHIẾU 01 THEO MÁY (CÁCH B ZERO-DDL)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-tolaptrinh-187-printer-option-ekip-kyso-phieu01.md)
- 📕: Đầy đủ bằng chứng E2E và hướng dẫn vận hành tại bảng Cấu hình phiếu 01 QĐ6556 & In phiếu KCB:
  - Phóng to `XFrmBK6556Option`: ![Phóng to XFrmBK6556Option](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/tolaptrinh-187/202612131947-debug-image-printer-bk6556-phongto-31.png)
  - Thu gọn `RadioGroup` & Icon: ![Thu gọn RadioGroup và Icon](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/tolaptrinh-187/202612131947-debug-image-printer-option-gon-icons.png)
  - Chặn `MouseWheel`: ![Chặn MouseWheel](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/tolaptrinh-187/202612131947-debug-image-printer-mousewheel-32.png)
  - Sửa khoảng cách ký `10s`: ![Thời gian ký Phiếu 01](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/tolaptrinh-187/202612131947-debug-image-printer-thoigianky-33.png)
  - Cấu hình & Chọn ê kíp ký số theo máy: ![Cấu hình Ê kíp ký số](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/tolaptrinh-187/202612131947-debug-image-printer-ekip-cauhinh-34.png)
  - Đối chiếu Tắt vs Bật Ê kíp ký số: ![Tắt vs Bật Ê kíp ký số](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/tolaptrinh-187/202612131947-debug-image-printer-ekip-tat-vs-bat-34.png)
  - Cảnh báo `XMsgBox` HTML & Chuyển quyền: ![XMsgBox HTML](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/tolaptrinh-187/202612131947-debug-image-printer-xmsgbox-html-34.png)
  - Chứng minh 0-Lock & E2E DB lớn (45 GB & 22 GB): ![E2E DB lớn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/tolaptrinh-187/202612131947-debug-image-printer-e2e-db-lon-45gb-22gb.png)

## [v.3.26.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612140-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.XForms] Đồng bộ phát hành nút **Đóng** nổi bật (+ phím tắt **ESC**) ngay bên phải cụm `Thao tác ký số` trên màn hình `[Xác nhận ký số]` (`XFrmPdfSignVerification`) khi xem/ký số Phiếu 01/KBCB và các biểu mẫu in ấn trên phân hệ `Printer`.
- 🐛: [OTH.XForms] Bảo đảm nhấn `ESC` khi thanh tìm kiếm `Find` của `PdfViewer` đang mở chỉ đóng thanh tìm kiếm trước, nhấn `ESC` lần kế tiếp mới đóng màn hình `[Xác nhận ký số]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/186
- 📗: Không thay đổi cấu trúc hoặc dữ liệu cơ sở dữ liệu (Zero-DDL / Zero-DML).
- 📕: Khi mở màn hình `[Xác nhận ký số]` từ phân hệ `Printer`, bấm nút **Đóng** bên phải cụm `Thao tác ký số` hoặc nhấn **ESC** để đóng nhanh về màn hình in.
- Thực hiện theo mô tả [BỔ SUNG NÚT ĐÓNG NỔI BẬT VÀ PHÍM TẮT ESC TRÊN MÀN HÌNH XÁC NHẬN KÝ SỐ DÙNG CHUNG TOÀN HỆ THỐNG](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUNG/Mo-ta-tolaptrinh-186-nut-dong-xac-nhan-ky-so.md)
  - So sánh Trước/Sau (`Prescription`): ![Prescription Trước/Sau](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-186/202612131529-debug-image-prescription-xfrmpdfsignverification-truoc-sau-nut-dong.png)
  - So sánh Trước/Sau (`Diagnose`): ![Diagnose Trước/Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-186/202612131529-debug-image-diagnose-xfrmpdfsignverification-truoc-sau-nut-dong.png)
- ✨: [OTH.Adapter] Tích hợp bản cập nhật `OTH.Adapter.dll` cho phân hệ `Printer` (in bảng kê & trích xuất XML 4750/3176): ưu tiên `current.qtdieutri.hoibenh` & fallback `bant=1` cho `LY_DO_VV` trên BANT, lọc `COALESCE(kb.xoa,0)=0` & lọc chuẩn dòng `bant=0` trùng `(madv,maphong)` trên BANT ngày (bảo toàn chuyên khoa khác), và khử trùng lặp phòng vệ `CHAN_DOAN_VAO`.
- 🐛: Khắc phục triệt để lỗi thẻ số 22 XML1 (`LY_DO_VV`) trên BANT lấy nhầm `Diễn biến` hoặc rỗng và lỗi `CHAN_DOAN_VAO` lặp x2..x21 lần khi tổng hợp/xuất XML1 từ `Printer`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/184
- 📗: Zero-DDL runtime. Thực hiện theo mô tả [XỬ LÝ TRIỆT ĐỂ LỖI TRƯỜNG SỐ 22 XML1 (LY_DO_VV) TRÊN BANT LẤY NHẦM DIỄN BIẾN & LỖI CHAN_DOAN_VAO NHÂN LẶP X2..X21 LẦN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Mo-ta-tolaptrinh-184-fix-lydovv-bant-va-chandoanvao-xml1.md)
- 📕: Printer → In bảng kê / Xuất XML 4750 hồ sơ BANT và Ngoại trú.
![Ảnh 1/4 — Lỗi 1A XML 4750: Đối soát 1-1 khách hàng vs Sau chỉnh R3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-184/202612132024-debug-image-xml4750-1a-lydovv-khachhang-vs-saufix-r3-tolaptrinh-184.png)
![Ảnh 4/4 — Hồi quy đa tuyến BVĐK 5 loại hồ sơ & BANT đa chuyên khoa bất biến 100%](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-184/202612132024-debug-image-xml4750-hoiquy-5loaihoso-bvdk-r3-tolaptrinh-184.png)

## [v.3.26.1213.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612132-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Printer / OTH.Entity / OTH.Adapter / OTH.XForms / OTH.XForms.v.1.1] Hỗ trợ tùy chọn `current.coderun` (`hddt_allhisoption`, mặc định TẮT) chặn lập HĐĐT khi còn phiếu thu ngày cũ chưa lập HĐĐT, tách bạch độc lập Viện phí (`nhathuoc = 0`) và Nhà thuốc (`nhathuoc = 1`, bao gồm `XFrmVPNhaThuoc` trên phân hệ In phiếu), dùng giờ server PostgreSQL + Cache RAM (`0` SQL khi đã sạch trong ngày) và lập bù tuần tự từ ngày cũ nhất.
- 🐛: Bảo toàn 100% phiếu thu vừa lưu/luồng in ấn tại `XFrmVPNhaThuoc` (`WhenSaveThuchi`/`WhenPrintThuchi`) khi bước lập HĐĐT bị chặn bởi phiếu thu ngày cũ; hiển thị cảnh báo `XMsgBox.Warn` rõ ngày tồn & số phiếu.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1116
- 📗: Không thay đổi DDL (`0` DDL runtime); mở rộng JSON `current.coderun` (`code = 'hddt_allhisoption'`). Thực hiện theo mô tả [OPTION CHẶN LẬP HÓA ĐƠN ĐIỆN TỬ KHI CÒN PHIẾU THU NGÀY CŨ CHƯA LẬP HĐĐT](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-chan-lap-hddt-ngay-cu-1116.md)
- 📕: Bật/tắt độc lập kênh Nhà thuốc tại `Hóa đơn điện tử` → `Cấu hình tham số` → tab `Cấu hình đặc thù`; Nhà thuốc kiểm soát độc lập, không bị khóa chéo bởi tồn đọng Viện phí:
  - Cấu hình `XFrmHisOption`: ![XFrmHisOption So sánh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmhisoption-chanhddt-sosanh-24px.png)
  - Đối chiếu Viện phí: ![Viện phí So sánh song song](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-vienphi-sosanh-songsong-24px.png)
  - Đối chiếu Nhà thuốc: ![Nhà thuốc So sánh song song](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-nhathuoc-sosanh-songsong-24px.png)

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.XForms.v.1.0, HosPrinter] Phát hành đồng bộ `HospitalPrinter.exe` bổ sung tùy chọn Khoa dược **`Khóa ký lại của bệnh nhân sau khi đã in phiếu thanh toán (Phiếu 01 / Bảng kê)`** (`Khoaduoc.V_KyLaiSauKhiInPhieu01`, mặc định `0` giữ nguyên hành vi cũ) trên tab **`Dành cho Khoa dược`** của `XFrmOptionPrinter` (áp dụng tức thời qua `HisObj.ReloadOptionPrinter()`), chặn ký lại ở cả nút **`Bệnh nhân ký`** lẫn menu **`Mã QR ký trên thiết bị di động`** (`btnMaQrKy`) trên `FrmInPhieuKCB` qua `PrinterActionGuard` (truy vấn PostgreSQL `LIMIT 1` dùng chỉ mục cho Ngoại trú / Toa xuất viện / BANT, hiển thị `XMsgBox.Warn` HTML màu sắc/in đậm nghiêng kèm **`Thời gian đã ký`**, mở `FormViewSignature` chỉ xem nếu đã có chữ ký và mở lại bình thường sau khi `Mở khóa in phiếu`).
- 🐛: Bảo toàn 100% hành vi mặc định cho mọi khách hàng cũ (`opt = 0`, 0 truy vấn DB bổ sung); tránh lách ký lại qua Mã QR và không phụ thuộc cache cũ trên lưới sau khi Mở khóa chứng từ.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/179
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime, 0 Seq Scan). Tài liệu đặc tả DH-02: [Mo-ta-tolaptrinh-179-printer-khoa-ky-lai-sau-in-phieu-01.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-tolaptrinh-179-printer-khoa-ky-lai-sau-in-phieu-01.md)
- 📕: Đã kiểm chứng Build Release 0 errors (`OTH.Entity.dll`, `OTH.XForms.v.1.0.dll`, `HosPrinter.dll`, `HospitalPrinter.exe`), Unit/Policy Matrix Test 37/37 PASS và E2E R2 đầy đủ 6 ảnh S3 trên nền màn hình thật:
![Ảnh 1 — Cấu hình XFrmOptionPrinter tab Dành cho Khoa dược](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-179/debug-image-printer-option-khoa-duoc-khoa-ky-lai-179-r2.png)
![Ảnh 2 — Chế độ mặc định opt 0 vẫn hỏi ký lại](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-179/debug-image-printer-opt0-mac-dinh-ky-lai-179-r2.png)
![Ảnh 3 — Chế độ opt 1 đã in đã ký chỉ cho xem lại](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-179/debug-image-printer-opt1-da-in-da-ky-chi-xem-179-r2.png)
![Ảnh 4 — Chế độ opt 1 chặn chưa ký và chặn Mã QR ký](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-179/debug-image-printer-opt1-chan-chua-ky-va-qr-179-r2.png)
![Ảnh 5 — Chế độ opt 1 sau khi mở khóa cho phép ký lại](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-179/debug-image-printer-opt1-sau-mo-khoa-ky-lai-179-r2.png)
![Ảnh 6 — Chế độ opt 1 BANT quyết toán trong ngày chưa in cho phép ký bình thường](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-179/debug-image-printer-opt1-bant-trong-ngay-179-r2.png)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp `XtraRPT v.3.26.1213.1` & `DH.ChuKySo v.24.26.1213.1` cho phân hệ In phiếu (`Printer` / `HospitalPrinter.exe`), hỗ trợ ký số phiếu in song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) với khung chữ ký 1:1 theo `XRLabel <<SIGN>>` (timeout `120s`).
- 🐛: Khắc phục lỗi hardcode `["loai"] = 0` trong luồng QT10 `kyTheoQuyTrinh` trên `XtraRPT` (đọc động `loai` từ `current.dmcts`), chuyển `MessageBox.Show` sang `XMsgBox` trên `DH.ChuKySo`, và đồng bộ bản vá `TOLAPTRINH#177` chống `read ECONNRESET` trên dịch vụ ký số.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575) | [PR NodeJS #11](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/11)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); dùng chung `cks.url = http://<server>:8440` và `current.dmcts` (`COALESCE(loai, 0)`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: In và ký số các mẫu phiếu XtraReport qua `HospitalPrinter.exe` hỗ trợ song song SoftDream và Viettel MySign chuẩn 1:1 kích thước khung `<<SIGN>>`.
![Ký số Toa thuốc TT05 thật trên Prescription bằng Viettel MySign](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-prescription-frmratoa-in-toa-cks-viettel-1x1.jpg)

## [v.3.26.1212.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612122-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter] Phát hành đồng bộ `HospitalPrinter.exe` hỗ trợ cấu hình con thuộc `XML07` (`HasExportXML07_BANT_TheoNgay`, `HasExportXML07_BANT_TheoDot`) khi tạo/lưu XML4750 lúc in phiếu 01/KBCB (`Print01Finished`).
- 🐛: Đảm bảo khi tắt gửi XML7 cho BANT theo ngày / BANT theo đợt, luồng lưu bảng XML130 không ghi dòng vào `xml130.bang7` và giữ nguyên 100% các bảng XML còn lại cũng như Bệnh án Nội trú.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1107
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md)
- 📕: Mặc định giữ nguyên hành vi cũ (`true/true`) với các bệnh viện không thay đổi cấu hình.
![XFrmOptionBHXH — Chế độ Xem tương thích ngược JSON cũ (2 option con thụt lề mặc định True, khóa ReadOnly & mờ khi XML07 cha tắt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-bant-default-view-1107.png)
![XFrmOptionBHXH — Chế độ Sửa bật XML07 cha & tắt riêng 2 option con BANT theo ngày / theo đợt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-edit-bant-off-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ BANT không sinh XML7 (tab XML07 trống, các bảng XML còn lại bất biến 100%)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-bant-no-xml7-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ Bệnh án Nội trú vẫn sinh đầy đủ XML7 (CHI_TIEU_DU_LIEU_GIAY_RA_VIEN)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-noitru-has-xml7-1107.png)

## [v.3.26.1212.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612121-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Đợt 2 — Misa HĐĐT hỗn hợp DLL+Web (`OTH.Adapter`, `OTH.XForms`)] Phát hành `Printer.exe` (`HospitalPrinter.exe`) hỗ trợ chế độ Misa hỗn hợp: lazy-init Misa DLL (`InitMisaDllSdkEndpoints` `NoInlining`) giúp `Printer` phát hành kênh Nhà thuốc Misa Web mà không cần `API3.SDK.dll`; bổ sung mã BV `79426` vào `HisPrivateCode.MabvUsePrinterCreateThuchi` mở cổng `XFrmVPNhaThuoc` trên `Printer`; tự động làm mới cache `ApiHddt` không cần khởi động lại `Printer`.
- 🐛: Khắc phục nguy cơ lỗi thiếu `API3.SDK.dll` khi mở `XFrmVPNhaThuoc` trên `Printer` ở chế độ `VP = DLL / NT = Web` và vá dead-code `WhenPrintThuchi` khi in phiếu thu Nhà thuốc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113#issuecomment-60054 (hdhiswork/YEUCAU#1113)
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md)
- 📕: Trên `Printer` (BV `79426`), quầy Nhà thuốc mở trực tiếp `XFrmVPNhaThuoc` phát hành hóa đơn MTT qua Misa Web sạch sẽ, không ảnh hưởng các bệnh viện ngoài whitelist.
![XFrmHisOption — Tương thích ngược mặc định Theo cấu hình chung (Nhóm 2)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-tuong-thich-nguoc-misa-1113.png)
![XFrmHisOption — Cấu hình hỗn hợp VP=Misa DLL / NT=Misa Web MTT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-cau-hinh-hon-hop-vp-dll-nt-web-1113.png)
![XFrmHisOption — Kiểm tra kết nối Misa Web thành công](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-kiem-tra-ket-noi-misaweb-1113.png)
![XFrmSync — Phát hành hóa đơn Viện phí qua Misa DLL (API v3)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-vp-misa-dll-1113.png)
![XFrmSync — Phát hành hóa đơn Nhà thuốc MTT qua Misa Web (meInvoice)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-nt-misa-web-mtt-1113.png)
![XFrmHisOption — Nhóm 1 không dùng Misa ẩn hoàn toàn cụm cấu hình Misa](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-nhom1-khong-dung-misa-1113.png)

## [v.3.26.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612120-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosPrinter] Khôi phục cơ chế lọc chặt đúng kho cấp phát đang cấu hình (`a.khole = strMaKhoCP`) tại `ClsInPhieuAdapter.GetBenhNhan` và tối ưu truy vấn ngày `a.ngayhd`/`a.giolap` sang dạng SARGable (loại bỏ `Nested Loop` với `current.dmkhocp`).
- 🐛: [HosPrinter] Khắc phục lỗi Printer cấu hình kho chẵn `14` hiển thị lẫn bệnh nhân có toa thuốc thuộc kho lẻ `01` (`khocpc = '14'`), đồng thời giữ nguyên 100% chốt chặn toa Nhà thuốc (`COALESCE(a.kyhieu, '') != 'TMN'`) của `LOI#1094`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1113 , https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/556
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); tối ưu câu truy vấn trên `current.chungtu` (`a.khole = strMaKhoCP`, `a.ngayhd = DATE 'yyyy-MM-dd'`).
- 📕: Printer cấu hình kho cấp phát nào chỉ hiển thị đúng bệnh nhân có toa thuốc thuộc kho đó (`Kho 14` không lẫn `Kho 01`, `Kho 01` hiển thị đủ toa `Kho 01`, vẫn chặn tuyệt đối toa Nhà thuốc `TMN`).
  - Thực hiện theo mô tả [KHÔI PHỤC LỌC CHẶT KHO CẤP PHÁT TRÊN PRINTER KHOA DƯỢC, GIỮ CHẶN TOA NHÀ THUỐC (TMN) VÀ TỐI ƯU SARGABLE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/Mo-ta-loi-1113-printer-loc-chat-kho-cap-phat.md)
  - ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1113/202612120325-168_debug-image-printer-loi-1113-kho14-chi-hien-2bn-kho14.png)
  - ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1113/202612120327-169_debug-image-printer-loi-1113-kho01-hien-2bn-kho01-6thuoc.png)
  - ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1113/202612120328-170_debug-image-printer-loi-1113-regression-loi1094-chan-tmn.png)

## [v.3.26.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612110-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Đợt 2A DHS-EMR / HosPrinter / OTH.XForms / DH.XML4750] Bổ sung menu dropdown `BAĐT - Ký số 01/KBCB` và `BAĐT - Hủy ký 01/KBCB` (`EMR130022`, tự ẩn khi `!CheckBADT()`, hoạt động độc lập không xung đột `cks.url`) trên `FrmInPhieuKCB` (`btnIn`), kèm cơ chế UX Zero-Config tự chèn ngầm marker chữ trắng `##{S1}##`, `##{S2}##`, `##{S3}##` trên bản clone RAM (không làm bẩn static cache `fXrptBkchiphi6556`).
- 🐛: Kế thừa cơ chế che sạch `Password` thành `"***"` và cắt gọn `JsonFileXML` (`< 1 KB`) trên `badt_dhs.signs` từ `DH.XML4750`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1102 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/545
- 📗: Không thay đổi DDL/DML CSDL (`0` DDL runtime). Thực hiện theo mô tả [TRIỂN KHAI ĐỢT 2A DHS-EMR — KÝ SỐ BAĐT BẢNG KÊ 01/KBCB (EMR130022), BẢO MẬT NHẬT KÝ SIGNS, ĐỒNG BỘ 2 CHIỀU QTDIEUTRI.SIGNSTATUS & CẢNH BÁO KÝ TỜ ĐIỀU TRỊ BANT CHƯA CÓ CLS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/EMR/Mo-ta-emr-dot-2a-ky-so-01kbcb-bao-mat-signs-signstatus-canh-bao-cls.md)
- 📕: Trên `Printer` -> `In phiếu KCB`, chọn mũi tên xổ xuống của nút `&In toa thuốc + Mẫu BHYT` -> chọn `BAĐT - Ký số 01/KBCB` hoặc `BAĐT - Hủy ký 01/KBCB`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1102/202612111328-112_debug-image-printer-frminphieukcb-menu-badt-01kbcb.png)
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1102/202612111409-122_debug-image-printer-emr130022-kyso-01kbcb-pdfviewer-r2.png)

## [v.3.26.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp bảng ký số điện tử **DS530S** (màn hình phụ 5" `800x480`, nút `Ký lại`/`Xác nhận` trực tiếp trên bảng ký, khóa phạm vi bút EMR `VID_256C`, nút 1 chạm `Bật màn hình DS530S` tự bật `Extend`, cảm biến vân tay Synochip `192x192`, chạy song song hoàn toàn với Evolis / ZKTeco / Tablet-QR / Chuột) cho chức năng **In phiếu KCB → Bệnh nhân ký** (cập nhật đồng bộ `OTH.v.1.26.1210.0`, `DH.SignEvolis.v.1.26.1210.1`, `XtraRPT.v.3.26.1210.0`, `HosPrinter.v.3.26.1210.0`).
- 🐛: Không đẩy nhầm PrintPreview phiếu 01 lên màn hình 5" `800x480` của bảng ký DS530S.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1094
- 📗: Không thay đổi cấu trúc CSDL (lưu chuẩn `{db}_dinhkem.public.pschuky`). Mô tả: [Mo-ta-yeucau-1094-tich-hop-bang-ky-dien-tu-ds530s.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/EMR/Mo-ta-yeucau-1094-tich-hop-bang-ky-dien-tu-ds530s.md) ([Local Relative](../../Mo-ta-he-thong/EMR/Mo-ta-yeucau-1094-tich-hop-bang-ky-dien-tu-ds530s.md))
- 📕: Cắm DS530S -> mở `Printer` -> `In phiếu KCB` -> bấm **Bệnh nhân ký** (nếu chưa bật Extend bấm nút **Bật màn hình DS530S** ngay trên form ký) -> ký bút / chấm vân tay và bấm **Xác nhận**.
- ![Kiểm chứng thực tế ký bút trên thiết bị DS530S FullFlow HIS đồng bộ realtime về FormSign PC](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1094/debug-image-signevolis-ds530s-thietbithat-fullflow.jpg)

## [v.3.26.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612092-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện QĐ 3556/QĐ-BYT & XML 130-4750 (`OTH.Entity v1.26.1209.0`, `OTH.Adapter v1.26.1209.1`): cập nhật `EBKChiPhiKCB.CalFooter()` phân bổ tỷ lệ `GiamTran6TLCS` theo từng dòng có `Cungchitra > 0` trên Bảng kê 6556, và `CalTachChiphiBHYT()` bảo toàn tự trả phạm vi BHYT (`1.14`, tỷ lệ TT, Stent 2) khi tách trang `LayGiaBH` (`B-3`).
- 🐛: Khắc phục lỗi trừ tham lam dồn hết tiền cùng chi trả vào 1 dòng (`C2`), lỗi làm tròn lệch `±1đ` (`H6`) và đồng bộ hoàn toàn Bảng kê 6556 PDF từ `FrmInPhieuKCB` với `XML1` & `Fees.exe`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-58044 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalPrinter.exe` -> `FrmInPhieuKCB` (Mẫu `01/KBCB` 6556): đối soát dòng `Cộng :`, phần bằng chữ và phân bổ từng dòng khớp 100% với `Fees.exe` & `HospitalAdmin.exe`.

## [v.3.26.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612091-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosReg.Plus] Đồng bộ `HosReg.Plus.dll` (`v.1.26.1209.1`) cho chức năng **Hiệu chỉnh thông tin bệnh nhân** (`FrmHieuChinhBN` gọi từ `FrmInPhieuKCB` / `XFrmInPhieuKCB` trên `HospitalPrinter.exe`): sửa lỗi ghi nhận sai `tuyenxml = 1` và `muc_huong_188 = 50` khi bệnh nhân BHYT có giấy chuyển tuyến hợp lệ theo Nghị định 188/2025/NĐ-CP; đồng bộ 2 chiều UI `grpTuyen`/`optCungTuyen` khi thêm hoặc xóa giấy chuyển tuyến và bổ sung cập nhật `muc_huong_188` cho BANT/OPC.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1129
- 📕: Trên `HospitalPrinter.exe`, khi mở **Hiệu chỉnh thông tin** từ màn hình in phiếu KCB để bổ sung hoặc xóa giấy chuyển tuyến cho bệnh nhân thuộc diện NĐ 188/2025, hệ thống tự đồng bộ đúng `tuyenxml` và `muc_huong_188` (`0` khi có giấy chuyển hợp lệ, `50` khi trái tuyến không giấy chuyển).
  - ![Hiệu chỉnh có giấy chuyển 50% → 0%](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090917-LOI1129_05_TC4a_Prescription_HieuChinh_0pct_overlay.png)
  - ![Hiệu chỉnh xóa giấy chuyển 0% → 50%](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090917-LOI1129_06_TC4b_Prescription_HieuChinh_50pct_overlay.png)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Common, OTH.Entity.v.1.0, OTH.Adapter, OTH.XForms.v.1.0, HosPrinter.BangKe, HosPrinter] Phát hành phân hệ Quầy phát thuốc / In phiếu KCB `HospitalPrinter.exe` đồng bộ Liên thông CSDL về Dược Quốc Gia (QĐ `232/QĐ-TTYQG`): tích hợp đẩy nền bất đồng bộ Non-Blocking (`RuleDqgV2.EnqueueAutoSyncChungTu` / `NotifyVoucherSaved`) kèm Toast Notification khi In phát toa bác sĩ (`xbb`, `dain >= 1` trên `FrmInPhieuKCB`), Lưu xuất bán lẻ (`xbl` trên `FrmXKXuatBL`), Lưu bệnh nhân trả thuốc (`nkt` trên `FrmNKBNTra`, `FrmNhapBNTraBL`), cùng cảnh báo đối soát (`state = -2`) khi mở khóa chứng từ đã gửi trên `FrmMoKhoaCT` và `FrmMoKhoCTXuatBL`.
- 🐛: [OTH.XForms.v.1.0, HosPrinter] Không tích hợp menu mở `XFrmDqgV2Manager` trên `HosPrinter.FrmMain` / `FrmRibMain` và chặn mở `XFrmDqgV2Manager` khi nhấn Toast trên `HospitalPrinter.exe` theo đúng phân quyền nghiệp vụ quầy in phát thuốc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/956 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/483
- 📗: Đọc cấu hình `EOptionDQGV2` từ `current.coderun` và ghi nhận trạng thái đồng bộ chứng từ trên bảng dùng chung `current.uuid_state`. Thực hiện theo mô tả [LIÊN THÔNG DỮ LIỆU DƯỢC PHẨM VỚI HỆ THỐNG CƠ SỞ DỮ LIỆU VỀ DƯỢC QUỐC GIA (API V1.1 - QĐ 232/QĐ-TTYQG)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-956-lien-thong-duoc-quoc-gia-v2.md)
- 📕: Trên `HospitalPrinter.exe`, khi kho phát thuốc đã bật liên thông và chế độ Auto-Sync tại `HospitalAdmin.exe`, thao tác In phát toa thuốc trên `FrmInPhieuKCB` hoặc Lưu phiếu bán lẻ/BN trả sẽ tự động xếp hàng đẩy ngầm lên Cổng Dược Quốc Gia mà không làm gián đoạn thao tác quầy.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalprinter-frminphieukcb-inphattthuoc-thucte.jpg)

## [v.3.26.1208.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành `HospitalPrinter.exe` đồng bộ bộ thư viện QĐ 3556/4750 (`OTH.Entity`, `OTH.Entity.v.1.0`, `OTH.Adapter`, `HosPrinter`): hỗ trợ `FrmInPhieuKCB` lưu `xml130.bang12` ngày 8 ký tự (`yyyyMMdd`), xuất đủ `xml130.bang4` CĐHA (`SI19`), đủ `ma_bs` trên `xml130.bang7`, phân bổ `GiamTran6TLCS` vào `PhanChiPhi` khớp dòng `Cộng :` với phần bằng chữ trên Bảng kê 6556 PDF (`C2`), và áp Phương án A miễn CCT (`MUC_HUONG_THE = 100%`, `T_BNCCT = 0`) khi tổng chi phí < 15% LCS hoặc có `MIEN_CUNG_CT` (`H6`).
- 🐛: Khắc phục lỗi SQL `missing FROM-clause entry for table "nt"` tại `xSQLBENHNHAN` nhánh ngoại trú khi in phiếu BHYT từ `FrmInPhieuKCB` (`#57590`, `#57616`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57590 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalPrinter.exe -> FrmInPhieuKCB`: kiểm thử thực tế đạt 9 ảnh minh chứng (`HS01`, `HS02_R2`, `HS03`, DB `xml130`).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitalprinter-frminphieukcb-hs01-thongtin.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitalprinter-frminphieukcb-hs01-bangke6556.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-db-xml130-bang12-hs01-ngay8kytu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-db-xml130-bang4-hs01-sieuam-si19.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-db-xml130-bang7-hs01-mabs.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitalprinter-frminphieukcb-hs02r2-thongtin.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitalprinter-frminphieukcb-hs02r2-bangke6556-c2.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitalprinter-frminphieukcb-hs03-thongtin.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitalprinter-frminphieukcb-hs03-bangke6556-h6.jpg)
- ✨: [OTH.Adapter] Đồng bộ cập nhật JSON hóa đơn điện tử VAT M-Invoice trên phân hệ Nhà thuốc (`HospitalPrinter.exe` -> `XFrmVPNhaThuoc`) khi cấu hình Chi tiết hàng hóa với VAT chung / VAT danh mục thuốc.
- 🐛: [OTH.Adapter] Sửa lỗi hóa đơn VAT M-Invoice phiếu nhà thuốc chi tiết: `stt_rec0` bắt đầu từ `1` (thay vì `0`), đồng thời gán đúng `details.data[*].inv_TotalAmountWithoutVat`, `details.data[*].inv_vatAmount` và `data[*].inv_TotalAmountWithoutVat`, `data[*].inv_vatAmount` (thay vì `0`) để bản thể hiện hóa đơn hiển thị đầy đủ STT và Thành tiền từng thuốc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091#issuecomment-57742 (hdhiswork/YEUCAU#1091) | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: Tắt và mở lại `HospitalPrinter.exe` sau khi cập nhật DLL mới; lập hóa đơn điện tử Nhà thuốc (`XFrmVPNhaThuoc`) ở chế độ **Chi tiết hàng hóa với VAT chung** sẽ hiển thị đúng STT `1..N` và Thành tiền từng dòng hàng.
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms] Đồng bộ chức năng phát hành hóa đơn điện tử VAT M-Invoice trên phân hệ Nhà thuốc (`HospitalPrinter.exe` $\rightarrow$ `XFrmVPNhaThuoc`): hỗ trợ chọn API phát hành ký số server `/api/InvoiceApi78/SaveSign` (giữ mặc định `/api/InvoiceApi78/Save`) và truyền trường `inv_nguoilap` vào JSON gửi M-Invoice theo cấu hình tài khoản lập hóa đơn sẵn có (`VUserCreateInvoice`: Không sử dụng / Tài khoản lập phiếu thu / Tài khoản đăng nhập HIS).
- 🐛: [OTH.Entity, OTH.Adapter] Khắc phục lỗi deserialize khi cổng M-Invoice trả `"shdon": null` ở chế độ `/Save` và bổ sung retry 1 lần khi hết hạn token 401 (`IsRunAgain`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL (dùng chung cấu hình JSON `current.coderun` `hddt_allhisoption` với `Fees.exe`, mặc định `Save`). Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: **Hướng dẫn cấu hình (dùng chung cho cả Viện phí `Fees.exe` và Nhà thuốc `HospitalPrinter.exe`):**
  1. Mở `Fees.exe` $\rightarrow$ **Cấu hình hóa đơn điện tử** (`XFrmHisOption`) $\rightarrow$ nhấn **Chỉnh**.
  2. Tại tab **Thông tin kết nối API - VAT M-Invoice** $\rightarrow$ nhóm **Tùy chọn áp dụng** $\rightarrow$ chọn `Phát hành hóa đơn - Không ký số (/api/InvoiceApi78/Save)` hoặc `Phát hành và ký số server (/api/InvoiceApi78/SaveSign)`.
  3. Tại tab **Cấu hình sử dụng** $\rightarrow$ sub-tab **Cấu hình đặc thù** $\rightarrow$ nhóm **Cấu hình tài khoản lập hóa đơn trên cổng Portal** $\rightarrow$ chọn nguồn tài khoản truyền vào `inv_nguoilap` (`Không sử dụng` / `Dùng tài khoản lập phiếu thu trên HIS` / `Dùng tài khoản gửi phiếu thu lên Portal — tài khoản đăng nhập`).
  4. Nhấn **Lưu**, sau đó tắt và mở lại `HospitalPrinter.exe` để áp dụng cấu hình khi thu phí và phát hành hóa đơn Nhà thuốc (`XFrmVPNhaThuoc`).
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-savesign.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-taikhoan-laphoadon.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-vatminvoice-e2e-summary.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-frmmain-fullflow.png)
- ✨: [HosPrinter.BangKe] Đồng bộ `strDongvaTayDuoc` khi nhập tay loại toa `01`/`06` và khi mở chỉnh sửa toa tại Xuất bán lẻ (`FrmXKXuatBL`).
- 🐛: [HosPrinter.BangKe] Sửa lỗi `DuplicateNameException: A column named 'ptbanle' already belongs to this DataTable` trong `FrmXKXuatBL.txtSoHD_TextChanged` khi mở/xem chức năng Xuất bán lẻ (kiểm tra `Columns.Contains` và `Remove` trước khi `Columns.Add` cột biểu thức `ptbanle` và `thanhtientang`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1117
- 📗: Không thay đổi cấu trúc CSDL (`current.pshdxn`).
- 📕: Vào phân hệ Printer -> Xuất bán lẻ (`FrmXKXuatBL`): mở màn hình Xuất bán lẻ và chuyển chọn chứng từ không còn báo lỗi `DuplicateNameException`; chỉnh sửa và lưu toa bán lẻ bình thường.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-chinhtoabanle.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06-thucte.jpg)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06.png)

## [v.3.26.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Đồng bộ cập nhật JSON hóa đơn điện tử VAT M-Invoice trên phân hệ Nhà thuốc (`HospitalPrinter.exe` -> `XFrmVPNhaThuoc`) khi cấu hình Chi tiết hàng hóa với VAT chung / VAT danh mục thuốc.
- 🐛: [OTH.Adapter] Sửa lỗi hóa đơn VAT M-Invoice phiếu nhà thuốc chi tiết: `stt_rec0` bắt đầu từ `1` (thay vì `0`), đồng thời gán đúng `details.data[*].inv_TotalAmountWithoutVat`, `details.data[*].inv_vatAmount` và `data[*].inv_TotalAmountWithoutVat`, `data[*].inv_vatAmount` (thay vì `0`) để bản thể hiện hóa đơn hiển thị đầy đủ STT và Thành tiền từng thuốc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091#issuecomment-57742 (hdhiswork/YEUCAU#1091) | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL. Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: Tắt và mở lại `HospitalPrinter.exe` sau khi cập nhật DLL mới; lập hóa đơn điện tử Nhà thuốc (`XFrmVPNhaThuoc`) ở chế độ **Chi tiết hàng hóa với VAT chung** sẽ hiển thị đúng STT `1..N` và Thành tiền từng dòng hàng.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-vatminvoice-e2e-summary.png)

## [v.3.26.1207.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612072-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612072-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612072-NasDHSolutions.json)</sup></sup></sub>
- ✨: Build và phát hành đồng bộ `HospitalPrinter.exe` với bộ thư viện QĐ 3556 mới (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`, `HosPrinter`).
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalPrinter.exe` đồng bộ phiên bản DLL QĐ 3556 mới nhất (in Phiếu 01, Bảng kê 6556).

## [v.3.26.1207.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612071-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms] Đồng bộ chức năng phát hành hóa đơn điện tử VAT M-Invoice trên phân hệ Nhà thuốc (`HospitalPrinter.exe` -> `XFrmVPNhaThuoc`): hỗ trợ chọn API phát hành ký số server `/api/InvoiceApi78/SaveSign` (giữ mặc định `/api/InvoiceApi78/Save`) và truyền trường `inv_nguoilap` vào JSON gửi M-Invoice theo cấu hình tài khoản lập hóa đơn sẵn có (`VUserCreateInvoice`: Không sử dụng / Tài khoản lập phiếu thu / Tài khoản đăng nhập HIS).
- 🐛: [OTH.Entity, OTH.Adapter] Khắc phục lỗi deserialize khi cổng M-Invoice trả `"shdon": null` ở chế độ `/Save` và bổ sung retry 1 lần khi hết hạn token 401 (`IsRunAgain`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1091 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/498
- 📗: Không thay đổi DDL/DML CSDL (dùng chung cấu hình JSON `current.coderun` `hddt_allhisoption` với `Fees.exe`, mặc định `Save`). Thực hiện theo mô tả [BỔ SUNG TÙY CHỌN PHÁT HÀNH KÝ SỐ SAVESIGN VÀ TRUYỀN inv_nguoilap CHO HÓA ĐƠN ĐIỆN TỬ VAT M-INVOICE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-yeucau-1091-vat-minvoice-savesign-inv-nguoilap.md)
- 📕: **Hướng dẫn cấu hình (dùng chung cho cả Viện phí `Fees.exe` và Nhà thuốc `HospitalPrinter.exe`):** (1) Mở `Fees.exe` -> **Cấu hình hóa đơn điện tử** (`XFrmHisOption`) -> nhấn **Chỉnh**; (2) Tại tab **Thông tin kết nối API - VAT M-Invoice** -> nhóm **Tùy chọn áp dụng** -> chọn `Phát hành hóa đơn - Không ký số (/api/InvoiceApi78/Save)` hoặc `Phát hành và ký số server (/api/InvoiceApi78/SaveSign)`; (3) Tại tab **Cấu hình sử dụng** -> sub-tab **Cấu hình đặc thù** -> nhóm **Cấu hình tài khoản lập hóa đơn trên cổng Portal** -> chọn nguồn tài khoản truyền vào `inv_nguoilap` (`Không sử dụng` / `Dùng tài khoản lập phiếu thu trên HIS` / `Dùng tài khoản gửi phiếu thu lên Portal — tài khoản đăng nhập`); (4) Nhấn **Lưu**, sau đó tắt và mở lại `HospitalPrinter.exe` để áp dụng cấu hình khi thu phí và phát hành hóa đơn Nhà thuốc (`XFrmVPNhaThuoc`).
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-save-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-vatminvoice-savesign.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-xfrmhisoption-taikhoan-laphoadon.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-vatminvoice-e2e-summary.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1091/debug-image-fees-frmmain-fullflow.png)

## [v.3.26.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ `HospitalPrinter.exe` (`Printer`) cùng các bản vá QĐ 3556/4750 (`OTH.Entity`, `OTH.Adapter`).
- 🐛: Đồng bộ thư viện `OTH.Entity` và `OTH.Adapter` mới nhất theo rà soát QĐ 3556/4750 (`comment-57096`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57096 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalPrinter.exe` chạy đồng bộ với các DLL QĐ 3556/4750 mới nhất.
- ✨: [HosPrinter.BangKe] Đồng bộ `strDongvaTayDuoc` khi nhập tay loại toa `01`/`06` và khi mở chỉnh sửa toa tại Xuất bán lẻ (`FrmXKXuatBL`).
- 🐛: [HosPrinter.BangKe] Sửa lỗi `DuplicateNameException: A column named 'ptbanle' already belongs to this DataTable` trong `FrmXKXuatBL.txtSoHD_TextChanged` khi mở/xem chức năng Xuất bán lẻ (kiểm tra `Columns.Contains` và `Remove` trước khi `Columns.Add` cột biểu thức `ptbanle` và `thanhtientang`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1117
- 📗: Không thay đổi cấu trúc CSDL (`current.pshdxn`).
- 📕: Vào phân hệ Printer -> Xuất bán lẻ (`FrmXKXuatBL`): mở màn hình Xuất bán lẻ và chuyển chọn chứng từ không còn báo lỗi `DuplicateNameException`; chỉnh sửa và lưu toa bán lẻ bình thường.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-chinhtoabanle.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06-thucte.jpg)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06.png)

## [v.3.26.1206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612060-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity.v.1.0, HosPrinter] Bổ sung trường `taikhamngaykhi` và 21 trường đồng bộ Toa Tây y (`soyte`, `songayuong`, `taikham`, `congkhoan`, `tenkhoa`, `tenphong`, `phantram`, `mabvdk`, `tenbvdk`, `ngaybd`, `ngaykt`, `cmndqh`, `dienthoaiqh`, `mobile`, `mach`, `huyetap`, `nhietdo`, `nhiptho`, `chieucao`, `hoibenh`, `chidinhcls`) cho Toa thuốc YHCT TT55 & Toa thuốc thang TT55; truyền `taikhamngaykhi`, `songayuong`, `taikham`, `congkhoan`, `tenkhoa`, `phantram`, `chidinhcls` từ `HosPrinter.ClsFrmInPhieuKCB`.
- 🐛: Không phát sinh.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1087
- 📗: Không thay đổi cấu trúc CSDL. Mô tả chi tiết: [Mo-ta-yeucau-1087-bo-sung-taikhamngaykhi-toa-yhct-thuoc-thang.md](../../Mo-ta-he-thong/KHAMBENH/Mo-ta-yeucau-1087-bo-sung-taikhamngaykhi-toa-yhct-thuoc-thang.md)
- 📕: Phân hệ Printer (`HospitalPrinter.exe`) -> In phiếu KCB / In lại toa thuốc YHCT & toa thuốc thang TT55.

## [v.3.26.1204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612041-NasDHSolutions.json)</sup></sup></sub>
- ✨: QĐ 3556/QĐ-BYT (Phát hành đồng bộ `HospitalPrinter.exe` kèm `HosPrinter.dll v.3.26.1204.0`): Phiếu 01 (`FrmInPhieuKCB`) cảnh báo phát sinh chi phí / kiểm tra chưa đóng đồng chi trả trừ phần vượt trần 6 lần lương cơ sở (6 TLCS) theo QĐ 3556/QĐ-BYT.
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Chạy script cập nhật cấu trúc CSDL QĐ 3556 trong mô tả trước khi bật QĐ 3556 (phần mềm tự kiểm tra, thiếu thì báo danh sách cột và không cho bật). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: In ấn (`HospitalPrinter.exe`) -> In phiếu 01 (`FrmInPhieuKCB`): không cảnh báo sai chưa đóng đồng chi trả khi hồ sơ có cấn trừ trần 6 TLCS.

## [v.3.26.1204.0]()
- ✨: [OTH, OTH.XForms] Đóng gói bản build `HospitalPrinter.exe` đồng bộ sửa lỗi cô lập chữ ký điện tử người bệnh giữa các lần in bảng kê (`BKChiPhiKCB6556`) và giữ trạng thái khóa/mở khóa nút `Print` đúng luồng review ký / xem in.
- 🐛: Sửa lỗi in bảng kê ở `HospitalPrinter` lấy chữ ký điện tử của bệnh nhân trước cho bệnh nhân sau không có chữ ký điện tử.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1026
- 📗: Không thay đổi cấu trúc CSDL. [Mo-ta-yeucau-1026-ten-nguoi-ky-chu-ky-benh-nhan.md](../../Mo-ta-he-thong/SO-HOA/Mo-ta-yeucau-1026-ten-nguoi-ky-chu-ky-benh-nhan.md)
- 📕: ![Kiểm chứng Bảng kê QĐ 697 mở khóa nút Print và cô lập chữ ký giữa các bệnh nhân](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1026/debug-image-dhbaocao-tongket697-mokhoanutin.jpg)
- ✨: [HosPrinter.BangKe] Đồng bộ `strDongvaTayDuoc` khi nhập tay loại toa `01`/`06` và khi mở chỉnh sửa toa tại Xuất bán lẻ (`FrmXKXuatBL`).
- 🐛: [HosPrinter.BangKe] Sửa lỗi `DuplicateNameException: A column named 'ptbanle' already belongs to this DataTable` trong `FrmXKXuatBL.txtSoHD_TextChanged` khi mở/xem chức năng Xuất bán lẻ (kiểm tra `Columns.Contains` và `Remove` trước khi `Columns.Add` cột biểu thức `ptbanle` và `thanhtientang`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1117
- 📗: Không thay đổi cấu trúc CSDL (`current.pshdxn`).
- 📕: Vào phân hệ Printer -> Xuất bán lẻ (`FrmXKXuatBL`): mở màn hình Xuất bán lẻ và chuyển chọn chứng từ không còn báo lỗi `DuplicateNameException`; chỉnh sửa và lưu toa bán lẻ bình thường.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-chinhtoabanle.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06-thucte.jpg)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06.png)

## [v.3.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosPrinter.BangKe] Đồng bộ `strDongvaTayDuoc` khi nhập tay loại toa `01`/`06` và khi mở chỉnh sửa toa tại Xuất bán lẻ (`FrmXKXuatBL`).
- 🐛: [HosPrinter.BangKe] Sửa lỗi `DuplicateNameException: A column named 'ptbanle' already belongs to this DataTable` trong `FrmXKXuatBL.txtSoHD_TextChanged` khi mở/xem chức năng Xuất bán lẻ (kiểm tra `Columns.Contains` và `Remove` trước khi `Columns.Add` cột biểu thức `ptbanle` và `thanhtientang`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1117
- 📗: Không thay đổi cấu trúc CSDL (`current.pshdxn`).
- 📕: Vào phân hệ Printer -> Xuất bán lẻ (`FrmXKXuatBL`): mở màn hình Xuất bán lẻ và chuyển chọn chứng từ không còn báo lỗi `DuplicateNameException`; chỉnh sửa và lưu toa bán lẻ bình thường.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-chinhtoabanle.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06-thucte.jpg)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06.png)

## [v.3.26.1202.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612021-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosPrinter] Chức năng `Xem lại chữ ký` trên `FrmInPhieuKCB` hiển thị kèm tên người ký qua `XtraRPT.Xtra.ViewSignature`; trang review khóa nút In (`Print`, `PrintDirect`) và cập nhật tên người ký sau khi ký (`OTH`, `OTH.XForms`, `XtraRPT`).
- ✨: [HosPrinter.BangKe] Đồng bộ `strDongvaTayDuoc` khi nhập tay loại toa `01`/`06` (Enter/Tab) và khi chỉnh sửa toa tại màn hình Xuất bán lẻ (`FrmXKXuatBL`).
- 🐛: [HosPrinter] Sửa lỗi xem lại chữ ký ở Printer chỉ truyền base64 chữ ký mà thiếu tên người ký.
- 🐛: [HosPrinter.BangKe] Sửa lỗi Chỉnh toa Xuất bán lẻ (`FrmXKXuatBL`) lưu lại báo lỗi thiếu cột `ptbanle` trong `XKXuatBLAdapter.GetChungTuDetail`, và sửa lỗi nhập tay loại toa `06: Toa đông y` không tự tính số lượng thuốc theo số thang do `strDongvaTayDuoc` bị comment out trong `txtLoaiToa_KeyDown`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1026 | https://i.dh-his.com/hdhiswork/LOI/issues/1117
- 📗: [Mo-ta-yeucau-1026-ten-nguoi-ky-chu-ky-benh-nhan.md](../../Mo-ta-he-thong/SO-HOA/Mo-ta-yeucau-1026-ten-nguoi-ky-chu-ky-benh-nhan.md) | Không thay đổi cấu trúc CSDL; bổ sung `COALESCE(a.ptbanle,0) AS ptbanle` khi truy vấn chi tiết `current.pshdxn`.
- 📕: ![Kiểm chứng Xem lại chữ ký](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1026/debug-image-signevolis-xemlaichuky-tennguoiky.png)
![Kiểm chứng trang Review khóa nút In và hiển thị tên người ký](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1026/debug-image-xtrarpt-review-tennguoiky-xemlaichuky.jpg)
- 📕: Vào phân hệ Printer -> Xuất bán lẻ (`FrmXKXuatBL`): Chỉnh sửa và Lưu toa bán lẻ không còn báo lỗi; nhập tay mã loại toa `06` rồi nhập số ngày uống (số thang) và số lượng thuốc sẽ tự động nhân theo số thang.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-chinhtoabanle.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06-thucte.jpg)

## [v.3.26.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32612020-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosPrinter.BangKe] Đồng bộ `strDongvaTayDuoc` khi nhập tay loại toa `01`/`06` (Enter/Tab) và khi chỉnh sửa toa tại màn hình Xuất bán lẻ (`FrmXKXuatBL`).
- 🐛: [HosPrinter.BangKe] Sửa lỗi Chỉnh toa Xuất bán lẻ (`FrmXKXuatBL`) lưu lại báo lỗi thiếu cột `ptbanle` trong `XKXuatBLAdapter.GetChungTuDetail`, và sửa lỗi nhập tay loại toa `06: Toa đông y` không tự tính số lượng thuốc theo số thang do `strDongvaTayDuoc` bị comment out trong `txtLoaiToa_KeyDown`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1117
- 📗: Không thay đổi cấu trúc CSDL; bổ sung `COALESCE(a.ptbanle,0) AS ptbanle` khi truy vấn chi tiết `current.pshdxn`.
- 📕: Vào phân hệ Printer -> Xuất bán lẻ (`FrmXKXuatBL`): Chỉnh sửa và Lưu toa bán lẻ không còn báo lỗi; nhập tay mã loại toa `06` rồi nhập số ngày uống (số thang) và số lượng thuốc sẽ tự động nhân theo số thang.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-chinhtoabanle.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1117/debug-image-printer-frmxkxuatbl-toadongy06-thucte.jpg)

## [v.3.26.1130.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611300-NasDHSolutions.json)</sup></sup></sub>
- ✨: **Tên người ký trên bảng kê chi phí (từ OTH.Entity, OTH.Adapter, OTH.XForms & XtraRPT):** Bảng kê lấy được họ tên người ký (bệnh nhân / thân nhân, public.pschuky.tennguoiky) dưới chữ ký người bệnh. Trên mẫu Phiếu 01 dùng song song: parameter pTenNguoiKyBenhNhan, marker <<BNNAME>> (giữ cỡ chữ của ô, tự xuống hàng) hoặc trường Footer.TenNguoiKyBenhNhan.
- 🐛: Bệnh nhân ký lại xong in bảng kê vẫn ra chữ ký cũ khi form còn giữ bảng kê; mẫu có ô <<BNSIGN>> làm mất marker <<BNNAME>>. Nay mỗi lần in bảng kê đọc lại chữ ký, ngày ký, tên người ký từ pschuky (ưu tiên chữ ký dùng chung).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1026
- 📗: Tài liệu: [Mo-ta-yeucau-1026-ten-nguoi-ky-chu-ky-benh-nhan.md - mục VIII](../../Mo-ta-he-thong/SO-HOA/Mo-ta-yeucau-1026-ten-nguoi-ky-chu-ky-benh-nhan.md). Không đổi cấu trúc CSDL.
- 📕: Printer → In phiếu KCB → Bệnh nhân ký → in bảng kê ngoại trú: chữ ký và tên người ký mới nhất, không cần đóng form.

## [v.3.26.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Nâng cấp `RecheckRooExeDll()` trong `Printer/ProgramPrinter.cs` sang so sánh `AssemblyVersion` giữa tài nguyên nhúng và `Roo.Exe.dll` trên đĩa qua tệp tạm `%TEMP%\roover_*.dll` (không nạp vào AppDomain) và đóng gói lại `Resources/Roo.Exe.dll.zip` chuẩn `1.26.0916.7`.
- 🐛: Sửa lỗi `RecheckRooExeDll()` kiểm tra `md5File != md5InResource` gây hạ cấp nhầm `Roo.Exe.dll` trên đĩa về `1.26.0915.12` khiến `HospitalPrinter.exe` không bật hộp thoại `MsgBoxUpdater` thông báo phiên bản mới từ remote DB (`3.26.1120.1`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845#issuecomment-54852 (hdhiswork/YEUCAU#845)
- 📗: Không thay đổi DDL; sử dụng cấu hình `current.coderun` (`code = 'EOptionAdmin'`) trên DB HIS và kiểm tra metadata/MD5 trong `public.module` trên DB AppUpdate remote (`tra_codo_092026`).
- 📕: Khi khởi chạy `HospitalPrinter.exe`, nếu `Roo.Exe.dll` trên đĩa thiếu hoặc cũ hơn bản nhúng sẽ tự chữa lành lên `1.26.0916.7`, nếu đĩa đang có bản cao hơn hoặc bằng sẽ giữ nguyên không hạ cấp, sau đó hiển thị `MsgBoxUpdater` thông báo phiên bản mới. Xem chi tiết: [Mo-ta-sua-loi-cap-nhat-module-admin-printer-khong-ha-cap-roo-exe.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-sua-loi-cap-nhat-module-admin-printer-khong-ha-cap-roo-exe.md)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitalprinter-msgboxupdater-thongbao.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitalprinter-frmmain-fullflow-main.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitalprinter-frmhome-fullflow.png)

## [v.3.26.1123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật phân hệ HospitalPrinter đồng bộ thư viện HosPrinter xử lý mở khóa chứng từ BANT
- 🐛: Khắc phục lỗi khi mở khóa chứng từ BANT trên HospitalPrinter không reset dain = 0 trong current.bnnoitru
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/729
- 📗: Cập nhật kèm DLL: HosPrinter. Sau khi mở khóa chứng từ BANT, cho phép phân hệ khám bệnh / nội trú chuyển lại chi phí vào nội trú bình thường
- 📕: Reset dain = 0 trong current.bnnoitru khi mở khóa chứng từ (hoặc trả về đang điều trị) trên form Mở khóa chứng từ
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-729/debug-image-printer-frmmokhoachungtu-bant-dain.png)

## [v.3.26.1120.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Form ký bệnh nhân: rê chuột vào nút **Ký sau** / **Mã QR** có gợi ý ngắn. Cập nhật kèm DLL: DH.SignEvolis.
- 🐛: ---
- ☑: [hdhiswork/YEUCAU#1027](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1027)
- 📗: Không đổi cấu trúc CSDL.
- 📕: Hướng dẫn: [Huong-dan-trien-khai-va-su-dung-ky-benh-nhan-tablet-yeucau-1027.md](../../Mo-ta-he-thong/SO-HOA/Huong-dan-trien-khai-va-su-dung-ky-benh-nhan-tablet-yeucau-1027.md)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1027/debug-image-signevolis-goi-y-nut-ky-sau.png)

## [v.3.26.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ký bệnh nhân giai đoạn 2: ký **song song** SignPad / vân tay / chuột và Tablet / điện thoại của **phân khu** (ai ký trước lấy chữ ký đó); **Ký sau** (phiếu vào danh sách chờ ký trên thiết bị, giữ 4 giờ, ký xong tự lưu hồ sơ); **Mã QR** mở trang ký (URL mã hóa hạn 4 giờ) ở form ký, menu Trợ giúp và menu Bệnh nhân ký; ô **Phân khu ký di động** trong Cấu hình máy. Cập nhật kèm DLL: DH.SignEvolis, XtraRPT, LibraryApp, HosPrinter.
- 🐛: L1 – thông báo thiết bị ký chung chung: form ký ghi rõ từng thiết bị có / không và vì sao. L2 – 2 tab cùng URL ký giành kết nối liên tục (sửa ở web `dh-benhnhan-ky-go` 1.1.0).
- ☑: [hdhiswork/YEUCAU#1027 – comment #53953](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1027#issuecomment-53953 (hdhiswork/YEUCAU#1027))
- 📗: Cột mới `current.cauhinhmay.phankhu_ky varchar(50)`. Phiếu ký sau: máy chủ ký ghi `pschuky` (CSDL `_dinhkem`) cùng câu lệnh SaveSignature của HIS, không thêm bảng. Chi tiết: [Mo-ta-yeucau-1027-53953-ky-song-song-qr-phan-khu.md](../../Mo-ta-he-thong/SO-HOA/Mo-ta-yeucau-1027-53953-ky-song-song-qr-phan-khu.md)
- 📕: Cần máy chủ ký `dh-benhnhan-ky` từ 1.1.0; link `/printer/<máy>` cũ không còn dùng, thiết bị quét mã QR. Hướng dẫn triển khai và sử dụng: [Huong-dan-trien-khai-va-su-dung-ky-benh-nhan-tablet-yeucau-1027.md](../../Mo-ta-he-thong/SO-HOA/Huong-dan-trien-khai-va-su-dung-ky-benh-nhan-tablet-yeucau-1027.md)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1027/debug-image-signevolis-formsign-ky-song-song.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1027/debug-image-bnkyweb-k-ipad-ds-phieu-ky-sau.png)

## [v.3.26.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ký xác nhận của bệnh nhân trên Tablet (web Go dh-benhnhan-ky-go): in phiếu có ô ký bệnh nhân / "In bệnh nhân ký" -> phiếu hiện trên Tablet ghép với máy, bệnh nhân ký xong HIS lưu chữ ký và in như SignPad. Cập nhật kèm DLL: DH.SignEvolis, XtraRPT.
- 🐛: ---
- ☑: [hdhiswork/YEUCAU#1027](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1027)
- 📗: Không đổi cấu trúc CSDL. Server web ghi 1 dòng `current.coderun` code 'bnky_tablet_web'. Chi tiết: [Mo-ta-yeucau-1027-ky-benh-nhan-tren-tablet.md](../../Mo-ta-he-thong/SO-HOA/Mo-ta-yeucau-1027-ky-benh-nhan-tren-tablet.md)
- 📕: Hướng dẫn triển khai và sử dụng (tải, cài, cấu hình, ghép Tablet, sử dụng, xử lý sự cố): [Huong-dan-trien-khai-va-su-dung-ky-benh-nhan-tablet-yeucau-1027.md](../../Mo-ta-he-thong/SO-HOA/Huong-dan-trien-khai-va-su-dung-ky-benh-nhan-tablet-yeucau-1027.md)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1027/debug-image-bnkyweb-ky-ipad-da-ve-chu-ky.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1027/debug-image-signevolis-ketqua-chuky-gan-vao-phieu.png)

## [v.3.26.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611170-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Printer] Bổ sung và đồng bộ tính năng ghi nhận người thực hiện, ngày kết quả công khám bảng XML3 theo QĐ 3176/4750 (BV TMĐ TG)
- 🐛: Đồng bộ cập nhật từ OTH.Entity, OTH.Adapter và OTH.XForms.v.1.0 cho phân hệ In ấn (HospitalPrinter)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/993
- 📗: Lưu cấu hình EOptionBHXH vào current.coderun
- 📕: Phân hệ In ấn đồng bộ dữ liệu xuất XML 4750/3176 với người thực hiện và ngày kết quả công khám
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmbkxuatxml4750-xml03-congkham.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmoptionbhxh-cauhinh-xml3.png)

## [v.3.26.1116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Xác nhận toa thuốc tại Dược dùng cho tất cả khách hàng theo tham số xacnhantoathuoc (bỏ bắt cứng mabvbh 87014): in phiếu 01 khi còn toa chưa xác nhận -> 1: hỏi tiếp tục, 2: chặn; thông báo kèm "(Tham số: xacnhantoathuoc = <giá trị>)". Form Xác nhận toa thuốc thêm mã thẻ BHYT, hạn thẻ, liều sáng/trưa/chiều/tối, cách dùng. Cập nhật kèm DLL: OTH.Adapter 1.26.1116.1, OTH.XForms.v.1.0 1.26.1116.0, HosPrinter 3.26.1116.0.
- 🐛: ---
- ☑: [hdhiswork/YEUCAU#997](https://i.dh-his.com/hdhiswork/YEUCAU/issues/997)
- 📗: Không đổi cấu trúc CSDL. Tham số current.system.xacnhantoathuoc (0 / 1 / 2). Chi tiết: [Mo-ta-yeucau-997-xac-nhan-toa-thuoc.md](../../Mo-ta-he-thong/Printer/Mo-ta-yeucau-997-xac-nhan-toa-thuoc.md)
- 📕: Quy trình bác sĩ ra toa -> Dược xác nhận -> in bảng kê 01. BV Sa Đéc (87014) đặt xacnhantoathuoc = 1 để giữ như cũ. Hướng dẫn triển khai: [Huong-dan-quy-trinh-xac-nhan-toa-thuoc-yeucau-997.md](../../Mo-ta-he-thong/Printer/Huong-dan-quy-trinh-xac-nhan-toa-thuoc-yeucau-997.md)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-997/debug-image-printer-frminphieukcb-ts2-chan-in-bangke.png?v=2)

## [v.3.26.1115.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mở rộng bộ lọc kho cấp phát cho màn hình In toa nội trú (XfrmInToa), đồng bộ cấu hình kho cấp phát của máy in Khoa Dược.
- 🐛: Khắc phục lỗi phân hệ in ấn HospitalPrinter.exe tại Kho 14 Khoa Dược vẫn hiển thị toa thuốc của Kho 13 Nhà thuốc khi mở màn hình In toa nội trú.
- ☑: [hdhiswork/LOI#1094](https://i.dh-his.com/hdhiswork/LOI/issues/1094)
- 📗: FrmMain.cs truyền FrmMain.strMaKhoCP khi mở XfrmInToa; getChungTuInToa lọc điều kiện a.khole theo kho cấp phát máy in.
- 📕: Phân hệ In phiếu (HospitalPrinter.exe) tại Kho 14 Khoa Dược chỉ hiển thị và nhận thuốc các toa thuốc trực thuộc Kho 14, không bị lẫn toa mua ngoài của Nhà thuốc.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1094/debug-image-printer-khoduoc-khongloctoanhathuoc.png)

## [v.3.26.1115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mở rộng bộ lọc kho cấp phát cho màn hình In toa nội trú (XfrmInToa), đồng bộ cấu hình kho cấp phát của máy in Khoa Dược.
- 🐛: Khắc phục lỗi phân hệ in ấn HospitalPrinter.exe tại Kho 14 Khoa Dược vẫn hiển thị toa thuốc của Kho 13 Nhà thuốc khi mở màn hình In toa nội trú.
- ☑: [hdhiswork/LOI#1094](https://i.dh-his.com/hdhiswork/LOI/issues/1094)
- 📗: FrmMain.cs truyền FrmMain.strMaKhoCP khi mở XfrmInToa; getChungTuInToa lọc điều kiện a.khole theo kho cấp phát máy in.
- 📕: Phân hệ In phiếu (HospitalPrinter.exe) tại Kho 14 Khoa Dược chỉ hiển thị và nhận thuốc các toa thuốc trực thuộc Kho 14, không bị lẫn toa mua ngoài của Nhà thuốc.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1094/debug-image-printer-khoduoc-khongloctoanhathuoc.png)

## [v.3.26.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mở rộng bộ lọc kho cấp phát ClsInPhieuAdapter.GetBenhNhan nhận diện toàn bộ các kho cấp phát con (khocpc = kho cha) của Khoa Dược (Kho 14).
- 🐛: Khắc phục lỗi máy in Kho 14 Khoa Dược hiển thị bệnh nhân và toa Nhà thuốc (khole = 13, kyhieu = TMN); chặn nạp chi tiết chứng từ toa TMN tại GetChungTuChiTiet_Mau01BV.
- ☑: [hdhiswork/LOI#1094](https://i.dh-his.com/hdhiswork/LOI/issues/1094)
- 📗: Bổ sung điều kiện AND COALESCE(a.kyhieu, '') != 'TMN' và a.khole IN (SELECT khocp FROM current.dmkhocp WHERE khocp = '{0}' OR khocpc = '{0}') trong current.chungtu.
- 📕: Phân hệ In phiếu (HospitalPrinter.exe) tại Khoa Dược in phiếu cấp phát thuốc chính xác theo các kho trực thuộc, không bị lẫn toa mua ngoài của Nhà thuốc.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1094/debug-image-printer-khoduoc-khongloctoanhathuoc.png)

## [v.3.26.1111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp thư viện `OTH.Adapter` mới nhất (`v.1.26.1106.0`), hỗ trợ nhận diện toa thuốc 0 đồng (chương trình viện trợ ARV) trong `sqlToa0Dong` khi tính toán Bảng 1 XML130/4750 và XML3176.
- 🐛: Sửa lỗi phân hệ in ấn `HospitalPrinter` bị lệch thông tin XML 3176 `so_ngay_dtri = 0` và `ma_loai_kcb = 08` so với module Reports (`so_ngay_dtri = 35`, `ma_loai_kcb = 05`). Loại bỏ điều kiện lọc cứng `AND COALESCE(bhyt,0) = 1` trong `sqlToa0Dong` tại `XML4750_MA_LOAI_KCB()` và `XML4750_MA_LOAI_KCB_1804()` trong `AGiamDinh.4750.XML01.cs` để thống nhất với hàm `get_SO_NGAY_DTRI_Toa0Dong`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1081
- 📗: Không thay đổi cấu trúc database; truy vấn dữ liệu từ bảng `current.pshdxn`, `current.pscls`, `xml130.bang1`.
- 📕: Nghiệp vụ bệnh nhân điều trị ARV ngoại trú theo ngày (`bant = 1`), cấp toa thuốc ARV 0 đồng (`thanhtien = 0, thanhtienbhyt = 0, bhyt = 0`). Khi in bảng kê chi phí KCB hoặc kết xuất dữ liệu XML từ module `HospitalPrinter`, hệ thống nhận diện đúng toa 0 đồng để xác định `ma_loai_kcb = 05` và tính đủ `so_ngay_dtri = 35` ngày dùng thuốc, khớp chính xác 100% giữa HospitalPrinter, Admin và Reports.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1081/debug-image-admin-xuatxml-so-ngay-dtri-35.jpg)

## [v.3.26.1110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp thư viện `DH.XML4750` và `OTH.XForms.v.1.0`: Luôn luôn cảnh báo chặn in bảng kê ngoại trú đối với bệnh nhân đã xử trí nhập viện và ẩn tùy chọn Cảnh báo trên form cấu hình Option 6556 (`XFrmBK6556Option`).
- 🐛: Khắc phục lỗi in bảng kê ngoại trú cho bệnh nhân đã xử trí nhập viện gây xung đột đồng bộ trạng thái EMR (SyncADM kéo bệnh nhân đã xuất viện về đang điều trị) và xuất toán BHYT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/988
- 📗: Kiểm tra bảng `current.bnnoitru`, `current.chidinhcls` và cấu hình `current.coderun` (`printer_bk6556_option`) trên CSDL `emr_omon` (Port 5433 - TTYT KV Ô Môn).
- 📕: [Mo-ta-chan-update-psdangky-ngayinphieu-in-bang-ke-noi-tru-issue-988.md](../../Mo-ta-he-thong/NOITRU/Mo-ta-chan-update-psdangky-ngayinphieu-in-bang-ke-noi-tru-issue-988.md)
![](https://i.vgy.me/SUx6Cg.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-988/debug-image-printer-xfrmbk6556option-da-an-canhbao.png)

## [v.3.26.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung quyền mở trình thiết kế trang in DevExpress cho tài khoản admin và tự động fallback in mẫu mặc định khi chưa có mẫu trong CSDL.
- 🐛: Sửa lỗi không in được phiếu thu tại form Xuất bán lẻ (FrmXKXuatBL) khi dùng mẫu tự thiết kế (sdmauphieuthu = 3) do truyền thiếu tài khoản và bị nuốt mẫu in mặc định.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1079
- 📗: Không thay đổi cấu trúc bảng, kiểm tra nạp mẫu từ bảng current.xtrareports (reports = 'Printer_SuDungPhieuThu_TuIn').
- 📕: Phân hệ Printer -> Màn hình Xuất bán lẻ (FrmXKXuatBL), bấm [In phiếu thu]. Khi đăng nhập admin sẽ hỏi xác nhận mở trình thiết kế; khi in bình thường sẽ nạp mẫu in ra máy in hợp lệ.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1079/debug-image-printer-frmxkxuatbl-inphieuthu-thanhcong.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1079/debug-image-printer-thietke-trangin-admin-prompt.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1079/debug-image-printer-frmmain-fullflow.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1079/debug-image-printer-inthu-preview.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1079/debug-image-printer-thietke-trangin-admin.png)

## [v.3.26.1102.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32611020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói lại HospitalPrinter kèm XtraRPT 3.26.1031.0 (bỏ tiền kiểm tra `LayPdfDaKy` trước khi in / ký số Bảng kê 01/KBCB) cho các trạm đang chạy bản cũ.
- 🐛: Khắc phục lỗi in Bảng kê chi phí KCB (Mẫu 01/KBCB - QĐ 6556/697) chậm 2-3 phút mỗi bệnh nhân khi dịch vụ ký số (`cks.url`) không kết nối được: XtraRPT < 3.26.1029.0 gọi `CallAPI.LayPdfDaKy` (thử 5 tên tài liệu / phiếu) trước khi in, mỗi lệnh chờ hết lượt kết nối. Cập nhật XtraRPT 3.26.1031.0 (đã bỏ `LayPdfDaKy` trong `_ShowPdfSignVerificationForm`): khi tắt dịch vụ ký số, thời gian đứng giao diện giảm từ 147-160 s xuống khoảng 4-10 s.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/985 - Báo cáo: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/274
- 📗: Tham số `cks.url` trong `current.system`; mẫu in `current.xtrareports` (`XReports.HosPrinter.XRptBKChiPhiKCB6556`). Không thay đổi cấu trúc CSDL.
- 📕: In toa thuốc + Mẫu BHYT (FrmInPhieuKK.btnIn -> InMauBHYT01BV -> BKChiPhiKCB6556.PrintByOption) -> bảng kê in ngay, kể cả khi dịch vụ ký số tắt (phiếu in không ký số).
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/985/debug-image-prescription-frmkhambenh-inbangke697-saufix.gif)

## [v.3.26.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa trình tự thời gian ký số trên Bảng kê chi phí KCB (Mẫu 01/KBCB - QĐ 6556) theo quy luật Người lập < Bệnh nhân < Kế toán viện phí; tự động nạp mã nhân viên Kế toán viện phí và Người lập bảng kê từ cấu hình Option Phiếu 01 (QĐ 6556) qua cơ chế fallback tự phục hồi, đảm bảo hiển thị đúng marker `<<SIGN:2:[manv]>>` và kích hoạt đầy đủ ký số kế toán viện phí.
- 🐛: Khắc phục lỗi in lại bảng kê trong ngày vẫn nhận giờ ký cũ, in lại qua ngày mới bị lệch IdHoSo; khắc phục lỗi ô chữ ký số Kế toán viện phí bị bỏ trống khi in do `eKeToanVienPhi` không được truyền từ form gọi; kích hoạt `KyTrungGianKhongLuuFile` khi có từ 2 chữ ký số trở lên để NodeJS EMR Gateway không đóng băng văn bản sau bước ký thứ nhất, bảo đảm hiển thị đầy đủ chữ ký số Kế toán viện phí; kiểm tra trạng thái `dain` từ `current.psdangky` theo `mabn` và `makb` qua `toPgVAR()` để gọi `cksHuy.HuyKySo` chuẩn xác khi in lại sau khi mở khóa chỉnh sửa dữ liệu.
- ☑: [YEUCAU Issue #916: Hoàn thiện ký số bảng kê 01/KBCB](https://i.dh-his.com/hdhiswork/YEUCAU/issues/916)
- 📗: Tham chiếu CSDL PostgreSQL `current.khambenh`, `current.psdangky`, `current.coderun` (`printer_bk6556_option`) và bảng lưu chữ ký bệnh nhân `public.pschuky` trên CSDL `_dinhkem`.
- 📕: Nghiệp vụ in và ký số bảng kê 01/KBCB: thời gian Kế toán lấy `CmdPgSQL.DATESYS`, thời gian Bệnh nhân lấy từ `pschuky`, thời gian Người lập lùi tối thiểu `giaytoithieu` giây so với Bệnh nhân. Mã NV Kế toán tự động đọc từ cấu hình kế toán mặc định hoặc bảng phân công theo ngày.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-frminphieukcb-in-toa-thuoc-mau-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-da-ky-so-day-du-hop-le.png)

## [v.3.26.1028.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610282-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tham số Parameter `pNgayGioKyBenhNhan` và 02 thuộc tính `NgayGioKyBenhNhan_Format`, `ThoiGianKyBenhNhan` vào model bảng kê chi phí KCB; Cải tiến sự kiện `BeforePrint` trên mẫu in Bảng kê 01 (`XRptBKChiPhiKCB6556`) tự động nhận diện và tôn trọng 100% `FormatString` của người dùng (ví dụ `{0:dd/MM/yyyy h:mm tt}` hoặc `{0:HH:mm:ss dd/MM/yyyy}`).
- 🐛: Khắc phục triệt để lỗi kéo thả trường `Footer.NgayKyBenhNhan` vào mẫu in tự thiết kế nhưng không hiển thị được giờ ký (bị biến thành ngày chữ hoặc để rỗng).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/916#issuecomment-50851 (hdhiswork/YEUCAU#916)
- 📗: current.xtrareports, public.pschuky
- 📕: Phân hệ HospitalPrinter.exe (callForm.cs - BKChiPhiKCB6556)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-thucte-gio-ky.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-gio-ky-benh-nhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-reportdesigner-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-chuky-nguoibenh.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-hoten-nhanvien.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmchonnhanvien-f2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-hospitalprinter-phieu01-thucte.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-kyso-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-khoangcachgiay.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-real-flow.png)

## [v.3.26.1028.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610281-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung 02 Textbox hiển thị Họ tên nhân viên liền kề Mã nhân viên kế toán và Người lập bảng kê trên Form Cấu hình phiếu 01 (XFrmBK6556Option). Hỗ trợ phím tắt F2 mở Popup XFrmChonNhanVien tra cứu danh mục nhân viên đang làm việc (kèm icon DevExpress chuẩn cho nút Chọn và Đóng), tự động điền Mã NV và Họ tên.
- 🐛: Tối ưu kích thước Form XFrmBK6556Option gọn gàng (840 x 680, FixedDialog, MaximizeBox = false), mở rộng ô nhập mã nhân viên (136px), tối ưu các dòng chia cột đa control triệt tiêu hoàn toàn thanh cuộn ngang (horizontal scrollbar) mà không bị bể thông tin. Thêm ràng buộc kiểm tra hợp lệ khi bấm [Lưu], ngăn lưu mã nhân viên không tồn tại trong danh mục đang làm việc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/916#issuecomment-50787 (hdhiswork/YEUCAU#916)
- 📗: current.dmnhanvien (lấy holot, ten, macv, mack, taikhoan với điều kiện COALESCE(trangthai, '1') = '1')
- 📕: Form Cấu hình phiếu 01 theo QĐ 6556 (XFrmBK6556Option) và Form chọn nhân viên F2 (XFrmChonNhanVien) thuộc phân hệ HospitalPrinter.exe
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-hoten-nhanvien.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmchonnhanvien-f2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-chuky-nguoibenh.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-hospitalprinter-phieu01-thucte.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-kyso-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-reportdesigner-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-khoangcachgiay.png)

## [v.3.26.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hoàn thiện quy trình hiển thị chữ ký người bệnh trên Bảng kê chi phí KCB (Mẫu 01/KBCB - QĐ 6556) kết hợp ký số hai lượt (Người lập & Kế toán) trong phân hệ HospitalPrinter.exe.
- 🐛: Khắc phục lỗi Bảng kê chi phí KCB không hiển thị chữ ký của người bệnh tại khung XÁC NHẬN CỦA NGƯỜI BỆNH dù đã có thiết kế `pictureBox1`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/916#issuecomment-50692 (hdhiswork/YEUCAU#916)
- 📗: Đọc dữ liệu nét vẽ chữ ký người bệnh từ bảng `public.pschuky` thuộc CSDL đính kèm (`_dinhkem`).
- 📕: Kiểm thử thực tế trên bệnh nhân 2026023099 (Test 2), chữ ký nét vẽ hiển thị chuẩn xác tại vị trí xác nhận người bệnh trên mẫu in 01 qua phân hệ HospitalPrinter.exe.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-chuky-nguoibenh.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-kyso-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-reportdesigner-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-khoangcachgiay.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-hospitalprinter-phieu01-thucte.png)

## [v.3.26.1027.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ cấu hình và thư viện in ấn với các phân hệ HosPrinter, HospitalToaThuoc, XtraRPT phục vụ kiểm thử và phát hành HospitalPrinter.exe mới.
- 🐛: Sửa lỗi không in được toa thuốc YHCT và bảng kê 697 khi dịch vụ ký số không sẵn sàng, đồng thời khắc phục lỗi in trực tiếp không nhận đúng số bản in cấu hình (iCopies).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1066
- 📗: CSDL an_yhct_lechxml01_19102026.
- 📕: Phân hệ Printer in ấn thông suốt toa thuốc và bảng kê viện phí ngay cả khi dịch vụ chữ ký số gặp sự cố hoặc chưa cấu hình; đảm bảo lấy đúng số bản in và in đủ liên ra máy in.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1066/debug-image-printer-frminphieukcb-kiem-thu-thanh-cong.png)

## [v.3.26.1021.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610211-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa nhãn "Khoảng cách thời gian ký tối thiểu giữa Người lập và Kế toán (giây)" trên Form Cấu hình phiếu 01 (QĐ6556), giải quyết triệt để lỗi biên dịch trung gian giữa OTH.XForms.v.1.0 và OTH.XForms; bảo toàn đầy đủ các tính năng ký số 2 cấp và ngày ký bệnh nhân trên phiếu 01.
- 🐛: Sửa lỗi Tester kiểm tra chưa thấy ô cấu hình khoảng cách thời gian ký tối thiểu trên Form Cấu hình phiếu 01 của HospitalPrinter.exe.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/916
- 📗: Đọc và lưu `KhoangCachGiayKySo` trong JSON `printer_bk6556_option` (bảng `current.coderun`).
- 📕: Quản trị viên mở HospitalPrinter.exe $\rightarrow$ Hệ thống $\rightarrow$ Cấu hình phiếu 01 theo QĐ6556 $\rightarrow$ thấy ô SpinEdit với nhãn chuẩn xác, chỉnh sửa và bấm Lưu thành công.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-khoangcachgiay.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-reportdesigner-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-kyso-ngaykybenhnhan.png)

## [v.3.26.1021.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hoàn thiện ký số bảng kê 01/KBCB: Đồng bộ ô SpinEdit cấu hình khoảng cách ký số (1 - 300s), kiểm tra điều kiện phát sinh chi phí thực tế trước khi in từng bảng kê theo loại chi phí, cố định `ngayKcb` để sinh `IdHoSo` v7 tất định cho tra cứu Server-First, và tự động vẽ dòng thời gian xác nhận dưới dấu vân tay/chữ ký người bệnh.
- 🐛: Sửa lỗi in bảng kê ra 3 bản 01/KBCB dù chỉ có BHYT; Sửa lỗi in lại bảng kê bị sinh thời gian ký số mới dù chưa mở khóa; Sửa lỗi form cấu hình phiếu 01 chưa lưu khoảng cách thời gian ký; Bổ sung hiển thị thời gian xác nhận dưới vân tay bệnh nhân.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/916
- 📗: Đọc `current.khambenh.ngaykcb` và `public.pschuky.ngayky` (CSDL đính kèm); Lưu `Option.KhoangCachGiayKySo` vào `current.coderun: printer_bk6556_option`.
- 📕: Quản trị viên cấu hình khoảng cách ký số trên form Phiếu 01; Khi in bảng kê 01/KBCB, hệ thống in đúng phân nhóm có chi phí, hiển thị thời gian xác nhận vân tay và bảo toàn bản ký số gốc khi in lại.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-khoangcachgiay.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-reportdesigner-ngaykybenhnhan.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-kyso-ngaykybenhnhan.png)

## [v.3.26.1017.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hoàn thiện tính năng ký số Bảng kê chi phí KCB (Mẫu 01/KBCB - QĐ 6556) theo chuẩn EMR mới:
  - Bổ sung cấu hình khoảng cách thời gian ký số KhoangCachGiayKySo (mặc định 10 giây) trên Form cấu hình phiếu 01 (XFrmBK6556Option.cs), lưu trữ vào printer_bk6556_option (current.coderun).
  - Lấy ngày ký bệnh nhân ngayky từ bảng public.pschuky hiển thị lên tham số báo cáo tại cụm "Xác nhận của người bệnh" trên Mẫu 01.
  - Chuẩn hóa quy trình ký số kép tuần tự (Dual Sign) giữa Người lập bảng kê (lượt 1, SIGN:1) và Kế toán viện phí (lượt 2, SIGN:2) với độ trễ giãn cách tự động N giây, đảm bảo mốc thời gian ký hợp lệ.
  - Tích hợp chuẩn hóa ngữ cảnh EMR (DHEmrContext), sinh mã phiếu nghiệp vụ phân định theo số thứ tự phiếu (mabn_makb_maba_1 cho BHYT, mabn_makb_maba_2 cho Ngoài BHYT), định danh UUID v7 tất định độc lập và đồng bộ tên phiếu TenPhieu sang Backend NodeJS EMR.
  - Xử lý triệt để xung đột định danh khi in tách trang (KhacTrangIn): Phiếu 1 (BHYT) và Phiếu 2 (Ngoài BHYT/Thu phí) mang mã định danh UUID v7 riêng biệt, không bị hiểu nhầm đã ký và in lặp lại.
  - Chuẩn hóa metadata gửi sang NodeJS Gateway: lượt 1 manv = 068, lượt 2 manv = 077; thiết lập is_hoso_emr = 0 đối với các chứng từ in ấn tại Printer/Prescription.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/916
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/165
- 📗: [Mo-ta-hoan-thien-ky-so-bang-ke-01-kcbc.md](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-hoan-thien-ky-so-bang-ke-01-kcbc.md)
- 🐛: Sửa lỗi HospitalPrinter không hiển thị ghi chú số lượng phim X-quang/CT/MRI trên bảng kê chi phí KCB 697 khi in phiếu KCB (đồng bộ hiển thị với Prescription)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/958
- ✨: In phiếu ký số (toa thuốc...): bác sĩ chưa cấu hình chữ ký số thì cảnh báo tài khoản chưa cấu hình và in phiếu không ký số, không còn báo lỗi chặn in.
- 🐛: Printer In toa thuốc + Mẫu BHYT báo lỗi "Ký số thất bại ... chưa được cấu hình thông tin ký số" và không in được toa (LOI #1044).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1044
- 📗: Cập nhật DLL liên quan: XtraRPT (CallSignAPI, ShowPdfSignVerificationForm). Không phát sinh cột mới. Thực hiện theo mô tả [Mô tả lỗi 1044 - in phiếu khi tài khoản chưa cấu hình chữ ký số](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-loi-1044-in-phieu-khi-tai-khoan-chua-cau-hinh-chu-ky-so.md)
- 📕: Cập nhật Printer, OTH.XForms, XtraRPT, DH.ChuKySo, OTH.XReports.
### Hình ảnh kiểm chứng thực tế (Evidence)
| Tên ảnh | Mô tả chức năng kiểm thử | Hình ảnh giao diện |
| :--- | :--- | :--- |
| `debug-image-printer-frmmain-inphieukcb-tongchiphi.png` | Giao diện DHG.Hospital Printer - In phiếu KCB tổng hợp chi phí BN Bùi Thị Cẩm Hiền (710.780đ) | ![In phiếu KCB](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-frmmain-inphieukcb-tongchiphi.png) |
| `debug-image-prescription-donthuoc-daky-easyca.png` | Đơn thuốc ngoại trú đã ký số EasyCA của BS Nguyễn Thị Hồng Vân | ![Đơn thuốc ký số](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-prescription-donthuoc-daky-easyca.png) |
| `debug-image-printer-phieu01-bhyt-daky-2cap.png` | Phiếu 1: Bảng kê chi phí BHYT (Mẫu 01/KBCB - 458,480đ) đã ký số 2 cấp (người lập 068 và kế toán 077) | ![Phiếu 01 BHYT](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-bhyt-daky-2cap.png) |
| `debug-image-printer-phieu01-ngoaibhyt-thuphi-daky-2cap.png` | Phiếu 2: Bảng kê chi phí ngoài BHYT (Phiếu thu phí - 252,300đ) đã ký số 2 cấp độc lập | ![Phiếu Ngoài BHYT](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-phieu01-ngoaibhyt-thuphi-daky-2cap.png) |
| `debug-image-emrweb-bangke-chiphikcb-daky-2phieu-thanhcong.png` | Hệ thống EMR Web xác nhận cả 2 phiếu ký thành công độc lập kèm lịch sử ký 2 cấp chi tiết | ![Web EMR xác nhận](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-emrweb-bangke-chiphikcb-daky-2phieu-thanhcong.png) |
| `debug-image-printer-xfrmbk6556option-khoangcachgiay.png` | Form cấu hình phiếu 01 (QĐ6556) bổ sung ô SpinEdit cấu hình khoảng cách thời gian ký (1 - 300 giây, mặc định 10s) | ![Cấu hình giãn cách ký số](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-xfrmbk6556option-khoangcachgiay.png) |
| `debug-image-printer-frmmain-fullflow.png` | Khởi chạy HosPrinter.FrmMain qua FullFlow Launcher, tự động xử lý đăng nhập và mở màn hình in ấn | ![HosPrinter FullFlow FrmMain](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-916/debug-image-printer-frmmain-fullflow.png) |

## [v.3.26.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung trường thông tin Email và cơ chế tự động lấy email trên form Viện phí Nhà thuốc (XFrmVPNhaThuoc) khi lập phiếu thu tiền thuốc tại quầy dược; tự động ưu tiên lấy email từ phiếu thu gần nhất hoặc hồ sơ bệnh nhân phục vụ xuất hóa đơn điện tử.
- 🐛: Đồng bộ dữ liệu email khi in và xuất hóa đơn điện tử nhà thuốc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/960
- 📗: current.thuchi (cột email), current.dmbenhnhan (cột email)
- 📕: Phân hệ In ấn & Quầy Dược (HospitalPrinter): Viện phí Nhà thuốc (XFrmVPNhaThuoc).
![](https://i.vgy.me/AfhjPq.png)

## [v.3.26.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610150-NasDHSolutions.json)</sup></sup></sub>
- ✨: In phiếu ký số (toa thuốc...): bác sĩ chưa cấu hình chữ ký số thì cảnh báo tài khoản chưa cấu hình và in phiếu không ký số, không còn báo lỗi chặn in.
- 🐛: Printer In toa thuốc + Mẫu BHYT báo lỗi "Ký số thất bại ... chưa được cấu hình thông tin ký số" và không in được toa (LOI #1044).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1044
- 📗: Cập nhật DLL liên quan: XtraRPT (CallSignAPI, ShowPdfSignVerificationForm). Không phát sinh cột mới. Thực hiện theo mô tả [Mô tả lỗi 1044 - in phiếu khi tài khoản chưa cấu hình chữ ký số](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-loi-1044-in-phieu-khi-tai-khoan-chua-cau-hinh-chu-ky-so.md)
- 📕: Không sửa code Printer.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1044/debug-image-xtrarpt-kyso-canh-bao-chua-cau-hinh.png)

## [v.3.26.1013.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sửa lỗi HospitalPrinter không hiển thị ghi chú số lượng phim X-quang/CT/MRI trên bảng kê chi phí KCB 697 khi in phiếu KCB (đồng bộ hiển thị với Prescription)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/958

## [v.3.26.1012.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa in toa nhà thuốc nội trú tại Printer theo tham số tt05 và dùng chung mẫu DevExpress XtraReport ToaThuoc_TT05
- 🐛: Sửa lỗi Printer in toa nhà thuốc nội trú không lấy được thông tin hoạt chất, hàm lượng theo tham số tt05
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1038
- 📗: Bổ sung các trường `tenhc`, `hamluong`, `dachat`, `tenhh_goc` vào query `getChungTuDetail` (`current.pshdxn` JOIN `current.dmthuoc`), đọc cấu hình `tt05` từ `current.system`
- 📕: In toa nhà thuốc nội trú tại `Printer` (`XfrmInToa`) định dạng tên thuốc theo `tt05 = 5` (thuốc đơn chất: `[tên hoạt chất] ([tên thuốc] [hàm lượng])`, thuốc đa chất: giữ nguyên tên thương mại); đồng bộ mẫu in `Prescription_ToaThuoc_TT05` thống nhất với `Prescription`
![In toa nhà thuốc nội trú theo tham số TT05 tại Printer](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1038/debug-image-printer-xfrmintoa-preview-tt05.png)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa toàn bộ các câu lệnh truy vấn nạp dữ liệu phiếu in kết quả khám chữa bệnh, phiếu chỉ định, xác nhận toa thuốc sử dụng OTH.Common.ClsSqlOidHelper.CastOid(...) và đồng bộ build HospitalPrinter.exe phòng ngừa lỗi tràn số OID > 2.14 tỷ
- 🐛: Khắc phục triệt để lỗi OverflowException / ArgumentException khi nạp phiếu in KCB ngoại trú, kê toa tổng hợp, xác nhận toa thuốc trên các cơ sở dữ liệu có OID vượt ngưỡng 2.14 tỷ
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/161
- 📗: Toàn bộ các bảng inphieu, phieukcb, phieuchidinh, toathuoc truy vấn cột oid được ép kiểu CAST(oid AS bigint) AS oid
- 📕: Phân hệ In ấn & Quản lý Biểu mẫu Bệnh viện (HospitalPrinter) - In phiếu khám chữa bệnh, xác nhận toa thuốc và phục vụ người bệnh. Chi tiết tài liệu: [Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md](../../Mo-ta-he-thong/PGDATABASE/Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-bang-ke-bien-lai.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chi-tiet-hoa-don-thu-phi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktoncuoi-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktrunglo-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmtkthekho-the-kho-duoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-secondstore-frmtkthekhotutruc-tu-truc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmcanlamsang-chi-dinh-cls.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmratoa-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frminphieukcb-kcb-ngoaitru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmketoa-ke-toa-tong-hop.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmphucvu-phuc-vu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmxacnhan-xac-nhan-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmmau192021-mau-21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu-vtyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-monitor-goi-so.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-frmbctonghop-ngoaitru-mau21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-xfrmbkxuatxml4750-thuoc-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmdoituong.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmphankhu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-thtoant-du-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-chungtu-noi-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-cls-chidinhcls-xet-nghiem.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Printer (Máy in thông minh) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tiếp nhận và truyền ngày đủ 5 năm liên tục khi kiểm tra thông tuyến BHYT tại các nút Kiểm tra thông tuyến trên phân hệ In ấn (Printer) qua HosReg.Plus
- 🐛: Khắc phục lỗi khi gọi hàm setCheckMaThe kiểm tra thông tuyến trên màn hình Hiệu chỉnh thông tin bệnh nhân (FrmHieuChinhBN), đảm bảo bệnh nhân đã có ngày 5 năm trên hệ thống khớp đúng ngày 5 năm, không bị cảnh báo sai lệch thẻ hoặc hiện popup hỏi cập nhật ngày 5 năm
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015#issuecomment-46368 (hdhiswork/LOI#1015)
- 📗: Lấy giá trị ngày đủ 5 năm từ control cboNgay5Nam (tương ứng trường ngay5nam bảng current.psdangky) truyền vào hàm setCheckMaThe
- 📕: Phân hệ In ấn (Printer) - Hiệu chỉnh thông tin bệnh nhân: hệ thống kiểm tra và khớp đúng ngày 5 năm, không cảnh báo sai lệch
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-prescription-frmhieuchinhbn-kttt-khop-ngay5nam.png)

## [v.3.26.1006.0]()
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Printer.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Printer.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.1005.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610050-NasDHSolutions.json)</sup></sup></sub>
- ✨: 
- 🐛: Cấu hình Bảng kê 6556: Bổ sung ghi chú rõ ràng cho tùy chọn "Lấy giá BHYT làm giá bệnh viện (Không áp dụng cấu hình chi phí trên cùng 1 trang in)" và "Chi phí thuộc BHYT và ngoài BHYT trên cùng 1 trang in (Chỉ áp dụng lấy giá bệnh viện thực tế)" để người dùng nắm rõ quy tắc ràng buộc in tách 2 trang khi lấy giá BHYT.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1018
- 📗: Không thay đổi cấu trúc bảng CSDL.
- 📕: Giao diện form Cấu hình phiếu 01 theo QĐ6556 (XFrmBK6556Option).
![](https://i.vgy.me/Oyb97s.png)

## [v.3.26.1002.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Không có
- 🐛: Cập nhật build phân hệ Printer đồng bộ OTH.Adapter v1.26.1001.1: Sửa lỗi Bảng kê 697 lấy sai tên bệnh kèm theo ngoại trú và Bệnh án ngoại trú BANT. Khắc phục triệt để lỗi bản quyền Trial DevExpress qua licenses.licx.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1006
- 📗: Không thay đổi cấu trúc bảng CSDL; đọc chẩn đoán từ bảng current.khambenh.
- 📕: Thực hiện theo mô tả [Mo-ta-Sua-loi-bang-ke-697-sai-ten-benh-kem-theo.md](../../Mo-ta-he-thong/Quyet-dinh-697/Mo-ta-Sua-loi-bang-ke-697-sai-ten-benh-kem-theo.md): Đồng bộ hiển thị Bảng kê chi phí KCB 697 cho phân hệ Printer. Ảnh kiểm chứng: https://i.vgy.me/gUd5HD.png

## [v.3.26.1001.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610011-NasDHSolutions.json)</sup></sup></sub>
- ✨: Không có
- 🐛: Cập nhật DLL liên quan OTH.Adapter: Sửa lỗi Bảng kê 697 lấy sai tên bệnh kèm theo ngoại trú và Bệnh án ngoại trú BANT. Khắc phục triệt để lỗi bản quyền Trial DevExpress thông qua InMemoryPatch v8 và bổ sung khai báo control XtraEditors trong licenses.licx.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1006
- 📗: Không thay đổi cấu trúc bảng CSDL.
- 📕: Thực hiện theo mô tả [Mo-ta-Sua-loi-bang-ke-697-sai-ten-benh-kem-theo.md](../../Mo-ta-he-thong/Quyet-dinh-697/Mo-ta-Sua-loi-bang-ke-697-sai-ten-benh-kem-theo.md): Đồng bộ hiển thị Bảng kê chi phí KCB 697 cho phân hệ Printer. Ảnh minh họa: https://i.vgy.me/4cJOb8.png

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

## [v.3.26.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32610010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tự động gán ngày 5 năm liên tục khi kiểm tra thông tuyến BHYT
- 🐛: Khắc phục lỗi mất ngày 5 năm và bỏ cảnh báo sai lỗi mạng khi bấm Bỏ qua
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📗: Bảng current.psdangky trường ngay5nam
- 📕: Đóng gói EXE Printer với DLL cập nhật: HosReg.Plus
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-ngay5nam.gif)

## [v.3.26.0925.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609252-NasDHSolutions.json)</sup></sup></sub>
- ✨: 
- 🐛: Sửa lỗi in bảng kê 697 của BANT lần 1 lấy sai mã đối tượng (1.1 thay vì 1.16) và lặp đôi tên bệnh kèm theo
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1011
- 📗: 
- 📕: Cập nhật nạp đúng mã đối tượng KCB 1.16 cho Bệnh án ngoại trú ngày mắc bệnh thuộc Phụ lục II TT 01/2025/TT-BYT khi in bảng kê 697 từ phân hệ Viện phí / In phiếu; khử trùng lặp chẩn đoán phụ. Chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quyet-dinh-697/Mo-ta-Sua-loi-in-bang-ke-697-BANT-sai-ma-doi-tuong-lan-dau.md

![](https://pacuujokpkfteaofgkkd.supabase.co/storage/v1/object/public/vuongdh-his-project/issues/issue-1011/debug-image-prescription-bangke697-chandoanphu-khongtrung.png)
![](https://pacuujokpkfteaofgkkd.supabase.co/storage/v1/object/public/vuongdh-his-project/issues/issue-1011/debug-image-prescription-bangke697-madoituong-116.png)
![](https://pacuujokpkfteaofgkkd.supabase.co/storage/v1/object/public/vuongdh-his-project/issues/issue-1011/debug-image-prescription-frmmain-fullflow.png)

## [v.3.26.0925.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói các DLL OTH.Entity.dll, OTH.Adapter.dll mới nhất — khắc phục lỗi XML1 thiếu thông tin giấy chuyển tuyến (GIAY_CHUYEN_TUYEN) đối với đối tượng KCB 1.3 (bệnh nhân có giấy chuyển viện đến tiếp nhận ngoại trú/nội trú).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1009
- 📕: Thực hiện theo mô tả [BỔ SUNG THÔNG TIN GIAY_CHUYEN_TUYEN TRONG XML1 ĐỐI VỚI ĐỐI TƯỢNG KCB 1.3](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-bo-sung-giay-chuyen-tuyen-xml1-doi-tuong-1.3.md)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-giaychuyentuyen13.png)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-chuoixml-chitiet.png)

## [v.3.26.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói HosReg.Plus.dll đã sửa - 'Hiệu chỉnh thông tin bệnh nhân' (FrmHieuChinhBN): bấm KTTT khi chưa bấm 'Chỉnh' nay hỏi chuyển sang Chỉnh và gán 'ngày đủ 5 năm liên tục' từ Cổng BHXH (Cổng không trả về thì cảnh báo), thay vì bỏ qua kết quả như trước.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-1.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-2.png)

## [v.3.26.0924.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói OTH.Entity đã sửa — in bảng kê không còn báo lỗi 'Lỗi thao in phiếu / No transaction in progress' (AGiamDinh.SaveXML130 INSERT current.psxml).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/865
- 📕: Thực hiện theo mô tả [SỬA LỖI "NO TRANSACTION IN PROGRESS" KHI IN BẢNG KÊ (LƯU XML130 VÀO CURRENT.PSXML)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Mo-ta-sua-loi-no-transaction-in-bang-ke-luu-xml130-current-psxml.md)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-865/debug-image-othentity-bkxml917-insertpsxml.png)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-865/debug-image-prescription-frmbenhanngoaitru-inbangkebantdot.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-865/debug-image-prescription-frmbenhanngoaitru-ketthucdieutribant.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-865/debug-image-printer-frminphieukcb-inbangke.png)

## [v.3.26.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói lại `HosReg.Plus.dll` mới nhất — sửa lỗi chức năng "Hiệu chỉnh thông tin bệnh nhân" (`FrmHieuChinhBN.cs`, nút "KTTT") không cảnh báo khi kiểm tra thông tuyến thất bại hoặc không trả về "ngày đủ 5 năm liên tục" BHYT.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Hiệu chỉnh thông tin bệnh nhân → bấm "Sửa" → bấm "KTTT". Nếu Cổng BHXH không trả về "ngày đủ 5 năm liên tục" hoặc bản thân việc kiểm tra thất bại, hệ thống hiển thị cảnh báo thay vì bỏ trống âm thầm như trước. Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

⚠️ Chưa build/test được trên máy hiện tại (thiếu `DevExpress.Patch.Common` đúng phiên bản — lỗi môi trường có sẵn từ trước, không liên quan đến thay đổi lần này).

## [v.3.26.0916.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tích hợp máy quét vân tay ký mẫu bảng kê chi phí KCB 697 #865
[Driver máy quét vân tay ZKTeco](https://gofile.me/78TQg/je9yDymWN)
[Mô tả tích hợp](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-tich-hop-chuc-nang-quet-van-tay.md)
![](https://i.vgy.me/1ieebG.png)
![](https://i.vgy.me/ZcUHBX.png)
![](https://i.vgy.me/v0BqAC.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/865

## [v.3.26.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; nhận Resources/Roo.Exe.dll.zip đóng gói tự động khi build Roo.Exe
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📕: Updater Roo.Exe trong phân hệ luôn là bản mới nhất, thống nhất nguồn tải cập nhật remote/local
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0910.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng tra cứu tiền miễn cùng chi trả theo phụ lục công văn 1839/CNTT-PM #900
- tab Tra cứu tiền MCCT bị che khuất -> đề nghị mỡ rộng form hoặc đưa ra phía tab bệnh nhân để người dùng nhìn thấy.
- Khi tra cứu tiền miễn cùng chi trả báo lỗi 400
![](https://i.vgy.me/mhdkbI.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/900

## [v.3.26.0908.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609082-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Printer & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung tùy chọn cấu hình trong Form Option BHXH (`XFrmOptionBHXH`) cho phép xác định `MA_DOITUONG_KCB (1.16, 1.17)` theo toàn bộ mã ICD (mặc định) hoặc chỉ theo mã ICD bệnh chính.
- 🐛: [Printer & OTH.Adapter] Khắc phục lỗi Cổng BHXH từ chối hồ sơ khi xác định mã đối tượng KCB 1.16/1.17 dựa trên chẩn đoán phụ trong khi chẩn đoán chính không thuộc cấp chuyên môn 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/911
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/26
- 📕: Cập nhật nạp thư viện OTH mới phục vụ in ấn phiếu KCB và đồng bộ dữ liệu giám định BHXH (HospitalPrinter.exe).
- Thực hiện theo mô tả [TÙY CHỌN XÁC ĐỊNH MÃ ĐỐI TƯỢNG KCB (1.16, 1.17) THEO ICD CHÍNH TRONG FORM OPTION BHXH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-xac-dinh-ma-doi-tuong-kcb-116-117-theo-icd-chinh.md)
  ![](https://images-worker.tlt22.workers.dev/i/01a080ee-1446-74e7-91b0-f92d16f8247e)

## [v.3.26.0908.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609081-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Printer & HosPrinter] Gom và xử lý chung giải thuật phân rã mã thẻ BHYT hiển thị trên 6 ô TextBox (`txtMT1` đến `txtMT6`), hỗ trợ đồng bộ cả thẻ 15 ký tự cũ và thẻ 17 ký tự mới (theo CCCD) tại `txtMaThe_TextChanged`
- 🐛: [Printer & HosPrinter] Sửa lỗi không hiển thị thông tin thẻ BHYT 17 ký tự trên form In phiếu KCB do điều kiện cũ chỉ chấp nhận duy nhất độ dài 15 ký tự và xóa trắng các ô mã thẻ (`setNullMaThe()`)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/909
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/25
- 📗: Tương thích với cột `mathe` trong `current.dmthebhyt`, `current.psdangky` (varchar 255)
- 📕: Phân hệ In ấn (HospitalPrinter.exe) -> Form In phiếu KCB (`FrmInPhieuKCB`, `FrmInPhieuKCB111`, `FrmInPhieuKCB_20220328`), tự động hiển thị đầy đủ thông tin mã thẻ BHYT 15 và 17 ký tự khi chọn bệnh nhân
- Thực hiện theo mô tả [Mở rộng hỗ trợ mã thẻ BHYT 17 ký tự (CCCD/ĐDCN)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-Mo-rong-ho-tro-ma-the-BHYT-17-ky-tu-CCCD.md)
  ![](https://images-worker.tlt24.workers.dev/i/01a08003-fde2-7993-a2f1-27c6e30a536b)

## [v.3.26.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalPrinter & HosPrinter] Mở rộng in ấn thẻ BHYT và các mẫu phiếu tiếp nhận, bảng kê chi phí KCB tương thích trọn vẹn với mã thẻ BHYT 17 ký tự (mã số CCCD).
- 🐛: [HospitalPrinter] Đảm bảo mẫu in hiển thị đầy đủ 17 ký tự mã thẻ, không bị tràn dòng hay cắt bớt 2 ký tự cuối.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/909
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/25
- Thực hiện theo mô tả [MỞ RỘNG HỖ TRỢ MÃ THẺ BHYT 17 KÝ TỰ (CCCD/ĐDCN)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Thong-mo-ta-Mo-rong-ho-tro-ma-the-BHYT-17-ky-tu-CCCD.md)
- 📗: current.psdangky, current.dmthebhyt
- 📕: Mẫu in phiếu đăng ký tiếp nhận và thẻ khám bệnh BHYT 17 ký tự.
- ✨: [HospitalPrinter & HosPrinter] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_Load` (trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Printer`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (ebPrinter.Groups["trogiup"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).

![](https://images-worker.tlt40.workers.dev/i/01a07f0f-6a88-75df-9d3f-5519df9a8612)
![](https://images-worker.tlt37.workers.dev/i/01a07f15-70bd-7b34-a6d6-b5aa1e3a1fa7)
![](https://images-worker.tlt33.workers.dev/i/01a07f11-332c-7292-8740-11ad3b851c5f)

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [Printer & HosPrinter.BangKe] Sửa hàm UpdateDain trong FrmXKXuatBL để bảo lưu tài khoản in ban đầu (userin) khi in lại chứng từ xuất bán lẻ quầy thuốc: sử dụng COALESCE(NULLIF(userin, ''), '<username>') khi cập nhật current.chungtu và current.pshdxn.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/908
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/19
- 📗: Cập nhật current.chungtu và current.pshdxn bảo lưu userin ban đầu.
- 📕: Vào Phân hệ Printer / Medicine -> Xuất kho -> Xuất bán lẻ: khi in lại chứng từ đã in, hệ thống bảo lưu nguyên vẹn tài khoản người in đầu tiên.
- Thực hiện theo mô tả [BỔ SUNG THÔNG TIN TÀI KHOẢN VÀ BẢO LƯU NGƯỜI IN KHI THỐNG KÊ THANH TOÁN QRCODE NHÀ THUỐC](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Hau-mo-ta-bo-sung-thong-tin-tai-khoan-khi-thong-ke-thanh-toan-qrcode.md)
  ![](https://images-worker.tlt24.workers.dev/i/01a06b3c-cdf4-760a-884f-95e21afdc257)

## [v.3.26.0824.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng kiểm tra thông tuyến => Sửa lỗi form hiệu chỉnh thông tin bệnh nhân sau khi kiểm tra thông tuyến/lưu: ghi nhận sai họ tên, giới tính, ngày kết thúc thẻ, ngày đủ 5 năm, ...
![](https://lh3.googleusercontent.com/pw/AP1GczMFhQPdiIPPPeE0S57bY9D6_YI0EaGCC_JHBjid3Oq7RhSljn2GRx-ehxeM5q50PJWl2SM_wzRvbk4LNSAhkWvnWICtfXrcm6SNh3JXCJBC2w_mysJYVrMIYGvJFpnhdMdJ5V__R3UjWO_y4TgQFBeu=w1553-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOR97da7W744vwD8Iwm4kc9xNFWq64X4GKN_eTpc6wCfdOTKulXgOZx510ukfJ1lwi66Vl9LfhLN8oJmqG0_nobMTCsDWgKuORBkRqqbom_uoXWE4TBoed1J4KQXmOpjFb8efBxKj6dECcZhS8RTr8t=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33724 (hdhiswork/YEUCAU#862)

## [v.3.26.0822.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật chức năng kiểm tra thông tuyến => Form hiệu chỉnh thông tin bệnh nhân: Khi thực hiện hiệu chỉnh => Cho phép kiểm tra thông tuyến: Bỏ ràng buộc phải có thông tin mã đối tượng, nếu có thì chỉ áp dụng cho đối tượng BHYT. Nếu chưa có đối tượng, sau khi kiểm tra thông tuyến sẽ gán giá trị mặc định cho đối tượng (phụ thuộc vào mã thẻ).
![](https://lh3.googleusercontent.com/pw/AP1GczMjhc6_zE5jq2PAxlGxKaM1M-cR9iN-ia75rm_OOI7P2YYnk7nDIlZsCMIwKmXv3HrvPjqFqPhRgsiWGNhTqpDgspIPvBZNSagSEje-seS2sTkyZT7BiTPcs6scfTa-bCh7mc3GhaQZePg7nIfkgoQ4=w1529-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMYmJpeOR9NeywLrs5oYO_YLbakEzwQFShx2ckWooK3T-gdI5y0PkhQIP340f_jT1FHb-zCVijpYjxHAJQ1MJWBbIVCPQg1MM6ngvdl6NlVus5H3b9mhgBfyNG1k2l5BR_Bg1yR068--E-YfJU7ZdZ3=w1529-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMpxYMSiFbYCgHSf4WTClOIMYKrkIPR2icmDKdw8_viD_0dVZbvGsMX8cpz3Ww96iAcJxFBSK5brV667KyvbM8CKnzjhPd6s152dX8jd2nOEUDTv54vAMaj7i1FhXDyAl2ECZYIS1vEg9WvCPmKmG2g=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33587 (hdhiswork/YEUCAU#862)

## [v.3.26.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng load dữ liệu `XML4750/XML3176` `bang1.ngay_vao_noi_tru` theo `bang1.ma_loai_kcb là 05 hoặc 08` theo mô tả: [XML130/QD3176/bang1.ngay_vao_noi_tru.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/bang1.ngay_vao_noi_tru.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPy7DKJxeeL23ICtX91dnnpk8rHXJLIkv-m1rY6noxowcLvHaQdxZQoT1yUXZkBh6Qt5DW12EzxieIXjqSVs5q9SaHLhlGKxrIfzPLRlrUbki1Fb6CMhbaRTfFLDBL3eFddIwAkAm4XMxmg_3qoIPEN=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPI07rkWYwhrFa8k3jK6ayX0Tno0u5k82v-buG3g3dlzYBBfoBrAuCEi_3V2P8_iXp3HPVSsMbp8vpxSqO6KOdTMF-CSvEGvwpw0vsYx3TAShJ9il9FiCFzAz-mEYjdAGwpMn7-O4d0swL_jKxsOsEP=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/882#issuecomment-33248 (hdhiswork/YEUCAU#882)

## [v.3.26.0814.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608141-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ công văn 2746/BHXH-CNTT sử dụng ĐDCN/CCCD thay thế mã số BHXH - Hệ thống thông tin giám định BHYT. Bổ sung chức năng cấu hình `[Sử dụng mã kiểm tra thông tuyến cổng BHYT]` theo mô tả [BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md). Lưu ý: hiện tại test trên cổng đào tạo => cổng chưa cập nhật.
![](https://lh3.googleusercontent.com/pw/AP1GczPK7T-jgKgMibDneH2zJXWJqZxLurYKGwNHpkjVT9ynUu99TC1GxN6pHgPQVNNcqKCvQEXPSWNI9QoEZnq5JyApq58WDHNewC-0AqHFt9QfkV8iB3buBezs1QEuh1MBAVfw_wAFHlRL3BTqKirLhdKk=w1651-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoABq7MlhxSEmP1QpK7nIR0dLORBu9Z_AhsFOWk1a0BrAmKjZTTgZMSVuHAjTdNyPqPZQEiLDFGteqoCntwetWPnVXxQcYnKdxpNLSS4LSSvfo285beACBr4cRKPYy9fzsRk2CWmMrRGKi0NUjyMh_=w1452-h826-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-32791 (hdhiswork/YEUCAU#862)

## [v.3.26.0814.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng in tem cách dùng để dán lên vĩ thuốc (Phòng khám Sầm Sơn) theo mô tả [CHUC-NANG-RIENG/Chuc-nang-in-tem-chi-dinh-uong-toa-thuoc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/Chuc-nang-in-tem-chi-dinh-uong-toa-thuoc.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNV1dMm8HxdozM6l6_MLYHEKFrbQGY5sTaVFrOfKzPUznkjYP4KQGDpBxgQaPFSxF6WhMRlFV_pYzuZBYHcWwkge6-KHqL6vJraqT9Eu6QxLJqqB5l4vQyDzkjPVgMjw10bAnQwHk-753T1BXlaO89b=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNvHLlS33KIHKf-KpAGOlK2wgk-g6OO08rALbaYOkNir1JynAXly6r3e1UR3k8gm3k5xxaBjm7ZvWgshkw0WllSDxSKu5TFVKA5zz0D0_Aqq9y-0uXIFEDrRsedBTKBOS2bD0lhgn0q1gmKLnvmStZh=w1659-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/881#issuecomment-32938 (hdhiswork/YEUCAU#881)

## [v.3.26.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription: Bổ sung parameters liều dùng, sáng, trua, chieu, toi trên toa thuốc YHCT (TT55)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/849
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/BO_SUNG_TOA_THUOC_THANG_TT55_2025TT_BYT.md
- 📕: Lấy thêm thông tin sáng, trưa, chiều, tối để hỗ trợ in toa thuốc thang/YHCT theo TT55

![](https://i.vgy.me/FuN5fA.png)

## [v.3.26.0811.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Prescription, Printer bảng kê bệnh nhân ngoại trú in thiếu tên chẩn đoán phụ (BV Ngã Năm) #953
	- PRINTER: cập nhật para: TEN_BENH_KEM_THEO
	
	+ Lấy chẩn đoán kèm theo, theo option:

	![](https://i.vgy.me/AHeZlO.png)

	+ Lấy tất cả chẩn đoán kèm theo:

	![](https://i.vgy.me/9iLQCV.png)

	+ Lấy lấy chẩn đoán kèm theo, theo phòng:

	![](https://i.vgy.me/QruNzE.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/953
<<<<<<< HEAD

## [v.3.26.0811.0]()
- ✨: Lỗi - Prescription, Printer bảng kê bệnh nhân ngoại trú in thiếu tên chẩn đoán phụ (BV Ngã Năm) #953
	- PRINTER: cập nhật para: TEN_BENH_KEM_THEO
	
	+ Lấy chẩn đoán kèm theo, theo option:

	![](https://i.vgy.me/AHeZlO.png)

	+ Lấy tất cả chẩn đoán kèm theo:

	![](https://i.vgy.me/9iLQCV.png)

	+ Lấy lấy chẩn đoán kèm theo, theo phòng:

	![](https://i.vgy.me/QruNzE.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/953
=======

## [v.3.26.0810.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32608100-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sửa lỗi XML4750/XML3175 `bang3.NGAY_KQ` lấy sai giờ trả kết quả.
![](https://lh3.googleusercontent.com/pw/AP1GczNZuEVEcnlaX0nFPuw9244OJGJBD_SHp-_ga2R6a4Gn3Zk6txUT4eHKylw_U11bYM6Uuq2R-0ZDrpT4kf0Zz1NJpISg9sPnGToVDHS9S5Wz3DwRJUUAxXtullL7az69428JRBf6rfwX-qSAc_im2yfh=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/952#issuecomment-31851

## [v.3.26.0730.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung `mabvbh = 74167`, cho phép in tem chỉ định uống toa thuốc theo mô tả [CHUC-NANG-RIENG/Chuc-nang-in-tem-chi-dinh-uong-toa-thuoc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/Chuc-nang-in-tem-chi-dinh-uong-toa-thuoc.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOlVwIh_99a9tq1RV-ajMe_lzmKF0Jf1_ClT3RKz7f7R-FfmpO4FkV2in437Xz1IF-GpM72zfTB4yauJamQVZ5Eo-k_2438ph1REDYxde3l5_wi9MxKWmbmZLyb8r_YTsuV35nJQFdZ8C1ueJzBcuYI=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMxLMUde-TU_0CZz2VWyCiXSp2InfKCZvGrQJCqKLnzYIJvmT0L2-p-AZxZtQVY7z_9-hWFw-zInSTqE4rycRWqmdWlx1lrStvKNyuHsGe4mgdZaYu_gD00bDnuj29oxM7wUPcXsdcoPKRVye9SAX9S=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/859#issuecomment-31565

## [v.3.26.0729.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607291-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: In toa thuốc không in được chữ ký số lên toa (PK Minh Quang) #947
![](https://i.vgy.me/yiZNPU.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/947

## [v.3.26.0729.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607290-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML cột `ma_loai_kcb`
1. BN có BANT đợt khám bệnh thuộc phụ lục I, có toa thuốc, không có CLS trừ công khám => ma_loai_kcb = 05. (Hiện tại phần mềm ghi nhận ma_loai_kcb = 02)
![](https://lh3.googleusercontent.com/pw/AP1GczPOti77N8jbpENFMuWaSB4skAxd0_Rwiii87xMlIFZ_oV5mJrLhAyBmhGGqbhIhzEqe3rlouJNrepuUkoHMwu9uwze1SzQijmCxuzP0WhKaajmyfHgcQU7xCluditsqnyKUjjXzGoJFV1EbTt6h9jzs=w1555-h879-s-no-gm?authuser=0)
2. BN có BANT đợt khám bệnh thuộc phụ lục I, có hoặc không toa thuốc, có CLS khác công khám => ma_loai_kcb = 08 (Hiện tại phần mềm ghi nhận ma_loai_kcb = 02)
![](https://lh3.googleusercontent.com/pw/AP1GczPrclyZ8FPZ4TVhR0yjqq8qePKvWRoe-ErTusr1K8Pzw1OplZu33JtCNJpVhPG_nfnRv689vuBs59euvVcC245zjr4rSbLsLvguz-2ihW9IgqkP3qGoP2augJtnRZDdrDt8iN-NA-QZAJ-PHmvT-e8j=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31482

## [v.3.26.0728.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung xuất ma_loai_kcb theo cập nhật mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md): 
![](https://lh3.googleusercontent.com/pw/AP1GczOa0AWjFF78unZDpPPcSXkectC30WoyPUhy3kOdG7bU_91Jr_aFgIdB0yuKTG7O6l0ihxO6poQq3skkA5VnPfEFg9BoIMWZeMuIpW6jKcYfRHJghzFM88hMuEVdA-_ywIsqhjepVmqClSgePepXDjG4=w1025-h837-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN68_UmJiyuPSWhsM6ACxTF_7OvO3mjwPk912ETBaGVL4M41oF9hf_5kHEx3CQ26uGzVidXtntmqsuHNGcpWnmHbcGS1GZJocwwmNfGyQ7Q183-Hu5yoGdjMInrb56IhiU3Fw_LXI6WGJuEBQuSD6QQ=w1028-h555-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNaFOCXcFohOr5kyC_z_n6AuRObYQyQ_QvvmrZMHNNDZRcYFHXqxmfN9TgeQzF2IVhUk7x161N6rNwlAjy9esYHwNjJwbHn9rZonfNjReYarB8nat5bKsOYjTy4y3matxVKWSZ7wikvBEwrNu25HE5j=w1554-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31428

## [v.3.26.0723.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607231-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật cách tính mức hưởng khi xuất XML và phiếu 01 đối với người bệnh bệnh án ngoại trú theo mô tả: [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNg8SjTo5N5ju8W1O73C6DXgSi7tEm4tgTawvHpCpPfKSdMdl48NRoHhb6nc5Ox1kqxuJOJmxSR3KC-b5MN0byKRyvfZRNJiDEmuskpimlcW4cx-dCv7o4JpGXLNB0BYBcfBGieT-XuromB8Qzjvk-Y=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOClubb2ZiyJ5Zt-iScibElpXumHM-q204ZZL-QiZ39eYT82CtcVQ6rvVWwpWJ6jzBTVRaXoWKoU9wu9WmdRbK5nIked_IFymQjJVNaMBVcwqXQkwpJp6j7hywGxaazXzQEl-LAg0FE2JGZewrxkAhK=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPoCXu4xtcxhSLjejbw9sTNDsz-5lVrs-73EsmZI6AU6y641PIVHmoMziMi9WiM6QDkguWhUwS_CYR_diotl_KrY3PfZnQ61NMNbMdnBgwFuPTxgnA9ZcPoBIO8OQMlq91UYghDy4e0pkvy-umsGp3q=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMWT7v9h_BS942DtGp7rP334bzBW2vmW03nxO4OVxkjK9OjfXe0oYdx9wRQMRRyhx_4da0-Q9BbLQiYpuxswC8QCZ6-nUJfGHUwNS1JYs-J0LuCawERXySXw4pD9pdavPYC7yDQ6fJy4FZG1ssULFD8=w763-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31238

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨: cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨: **_Bổ sung key theo Hợp đồng: `74167`._**
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0721.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607212-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607212-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607212-NasDHSolutions.json)</sup></sup></sub>

- ✨: Xuất dữ liệu XML ma_loai_kcb theo mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMYCP5XTSV4X6YPWI8I5Md_65BN9IPKPgpADRQmYSjR90eUsUW3JIeNgjPxILvDis_9BkLh0sCe73a7h00B1zpLxZ9RAhpCP2pHbaSzBV2Ji6TwQEOkYqJfoCqhKNw-ondO6ibrg3W95HhBz0WYRpvk=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31029

## [v.3.26.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607211-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/BO_SUNG_CAU_HINH_AP_DUNG_VA_IN_BANG_KE_QD_697_BYT.md
- 📕: Cập nhật thay đổi Option 6556

![](https://i.vgy.me/ndvlks.png)

## [v.3.26.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu 01 (697) hiển thị sai bệnh kèm theo (khi không có chẩn đoán phụ).
![](https://lh3.googleusercontent.com/pw/AP1GczO6cBU4bVY21KXYq02beqVHEyGcof79YzUYNrqf6y3BhhVSxBCFGjWykB3lIkl_2KVx_dy2L4TR0JurKpOLaICnqTgYJAyVV-iEwJKIHUQkryxWdSnkoVYsSIoM-580Zp437y1dhbgPJeaxmt1Q9K2k=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/844#issuecomment-31141

## [v.3.26.0720.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607200-NasDHSolutions.json)</sup></sup></sub>

- ✨: Mẫu 01 (697) ⇒ Điều chỉnh lấy tên bệnh khác không bao gồm bệnh chính không thay thế các ký tự theo tham số `pcchandoan`.
![](https://lh3.googleusercontent.com/pw/AP1GczPW4oytg_7R2-b7ce4_MeDYONWG74sA_9Cj8enaLm1B-eWpdW_XXJrVKhZgeFDDX3_mqbqBHMxOUJ2q6HkonRnetRm4hDtw2hkFplgmqR78tPo3VikcvIxGSPAymQa4f6AmAU9A_9f6dAOAgFt6NSNL=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN9sjTp-XhM5SV8YI2bAxdEML26zfIU6e4XP1ZaZZs4vx7DJJdEBNm28jNDI6gmZy-Pm_kmDNI_yO_wIJSe1cXrMpw0L8WPkr2tK8xWS25Cw6EkeLSRkUebEVjXr_WUQSQ9nZO-CriPAWacGRWh3XNl=w1555-h805-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/844#issuecomment-31026

## [v.3.26.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sử dụng UserControl `MaMayControl` cho phép chọn nhiều mã máy khi thực hiện CLS/TT/PT. Hỗ trợ xuất XML theo nhiều mã máy.
![](https://lh3.googleusercontent.com/pw/AP1GczMUKP9wfiT0u17bkprQXhuhdWdDwzLO6j8FzehyQtFM6AZ7mduluBq0M-6vIZgG9nIdwN6pwuzREvRAF7fdIUM6kPNMNbxDU5d2bYJm2mrOaowoTw6Qf6RAdScHHo6_BwADbBfPiscrrQhwMDiX9wt9=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/706#issuecomment-30270

## [v.3.26.0709.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer, Prescription hỗ trợ chữ ký số bác sĩ đối với toa thuốc thang TT55 (BV YHCT)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/815

![](https://i.vgy.me/6JQJWk.png)

## [v.3.26.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lấy trạng thái và chi phí trái tuyến mẫu 01 theo Nghị định 188/2025/NĐ-CP người bệnh trái tuyến theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNcSBXWZ3dg2656Gq249HHqzmb740h1CU5Qn_IigaJiIC4UlU6wXs-en8waSq16pUQ4qYXUhFSlyS-PqM_o7uCRhhlv6eiT3MUreN4aYO4Xum1wNhM6Wpz0O-geENTNcqV3s3iA7UG6N8dir5gdlnDd=w1288-h671-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPqyzX3athHC22qYC8cynaHUxVLQhp95MfJpepZqNF3Ep4oLhAnKw2og3G2sjdA-0WNimvF3iIteqeONg3ldZ-3Ifk1z14ocsjj-uWvC1ZoTgjMyhVo4LyTTUy9r5l_Oc3z-8GqpNmwOedWq90LvwmT=w767-h813-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM0TIcdP0ztoda0tVDkEU39BArwfaAxEOKNtriHdmkhzhe8_ZQu0QAz85IuhcfZrKQwC2aGPj_SRMsYKsbNQc9JQBw4pZAUxByy6n0UQ_tn1suNYBgaWuGApioVi_3srB0fXQuJearVcRN22yKUMAwZ=w770-h844-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0707.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- 🐛: Fix xử lý lại sai tên nhóm khi cận lâm sàng có cho toa VTYT và sai nhóm đối với thuốc thuộc toa VTYT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716

![](https://i.vgy.me/aQ8e1A.png)

## [v.3.26.0706.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi tách sai chi phí thuộc đối tượng miễn phí nhưng tách ra thêm 1 bảng kê BHYT 
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716

![](https://i.vgy.me/gL0hV3.png)

## [v.3.26.0701.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32607010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung Option 6556 và para để tuỳ chọn ký số cho Người lập bảng kê.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/BO_SUNG_CAU_HINH_AP_DUNG_VA_IN_BANG_KE_QD_697_BYT.md

![](https://i.vgy.me/wmyFxu.png)

![](https://i.vgy.me/7bu2uZ.png)

![](https://i.vgy.me/Rnvjxa.png)

## [v.3.26.0630.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606303-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606303-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606303-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- 🐛: Fix lỗi chưa lưu được tên nhóm bảng kê vào XML3 cho VTYT và mất giá trị ma_doituong_kcb trên bảng kê
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: Set giá trị cho Ma_doituong_KCB trên bảng kê

![](https://i.vgy.me/7E2ckV.png)

## [v.3.26.0630.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606302-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- 🐛: Fix in dư trang in bảng kê KCB
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: Bổ sung EKeToanVienPhi khi in bảng kê FrmInphieuKK để ký số kế toán viện phí lên bảng kê

![](https://i.vgy.me/XVGAeT.png)

![](https://i.vgy.me/tB4FKf.png)

## [v.3.26.0630.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026 #716 (push lại)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: fix lỗi - Trên cùng một máy, khi đang dùng chức năng ký số bệnh nhân trên một module, thì module khác không thể kết nối tới máy ký số.

## [v.3.26.0630.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không tìm thấy hàm in PDF khi in bảng kê
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716

![](https://i.vgy.me/o0L2uF.png)

## [v.3.26.0629.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606293-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606293-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606293-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: Bổ sung option sử dụng ký số cho kế toán viện phí
- 📕: Demo ký số kế toán viện phí cho bảng kê 6556
- 📕: Đặt lại tên Gói thiết bị y tế cho nhóm 10 thể hiện trên bảng kế

![](https://i.vgy.me/uo4GDW.png)

![](https://i.vgy.me/jvh9ME.png)

## [v.3.26.0629.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606292-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi phiếu 01 theo QĐ6556 không hiển thị được chữ ký người bệnh.
![](https://lh3.googleusercontent.com/pw/AP1GczM_fCLwxAkndMOlPVmyuZaRWa_DqGOcMPp_3GctG7xleqWM6gdnrKlpQBHfbTTiApt-QMGvLaXiESzLKl5P2Ywjyng8iW80WelbVV2JWYVsBCJU76kGfYJGOnauQrXRE4xZpQUbVfATy9lJ9uVmafYq=w1270-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMzxeRPvaM0LNrg7eA8CWgJ4tbUObXoaixPXEMIw8Ve3rpLOORuKudASz_AAC6632oCdlpMzdQvWOxQFEaJV5BZYlE0MPuj2O_4Z61CHqJffDxtTai7jUEzeRZm7twbtPKhl_iKVhY8TXvS--AvOVt8=w731-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716#issuecomment-30144

## [v.3.26.0629.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026 #716 (push lại)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: fix lỗi khi bấm `xem lại chữ ký` không thấy lưu chữ ký lại.
- 📕: fix lỗi không lấy được tên bệnh nhân trên form ký
![](https://i.vgy.me/NVDOzj.png)

## [v.3.26.0629.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026 #716
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: fix lỗi khi bấm `bệnh nhân ký` mà chưa tạo bảng đính kèm.

## [v.3.26.0626.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606262-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026 #716
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: Bổ sung thêm chức năng view trước khi ký
- 📕: Bổ sung para chữ ký bệnh nhân
![](https://i.vgy.me/j477q4.png)
- 📕: Cập nhật giải quyết vấn đề dll STPadLib 32 pit và 64 pit
- 📕: thay đổi giao diện ký số của bệnh nhân và xem lại chữ ký
![](https://i.vgy.me/nGSdRi.png)

## [v.3.26.0626.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: Demo thêm chức năng ký số kế toán viện phí

![](https://i.vgy.me/DLJxZL.png)

![](https://i.vgy.me/J7T8KW.png)

## [v.3.26.0626.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- Bổ sung các function hổ trợ bệnh nhân ký số
- Bổ sung nút `bệnh nhân ký` và `xem lại chữ ký`
![](https://i.vgy.me/W1Jygq.png)
![](https://i.vgy.me/YoKWu4.png)
![](https://i.vgy.me/weycdR.png)
[Mô tả Scan_chu_ky_Evolis](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Scan_chu_ky_Evolis.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716

## [v.3.26.0625.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606253-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606253-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606253-NasDHSolutions.json)</sup></sup></sub>
- ✨: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 🐛: Dư cột khi lưu thông tin xml130.bang3
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📕: Demo in bảng kê theo QĐ697

## [v.3.26.0625.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu bảng kê chi phí KCB mới theo QĐ 697/QĐ-BYT ngày 19/3/2026
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/BO_SUNG_CAU_HINH_AP_DUNG_VA_IN_BANG_KE_QD_697_BYT.md
- 📕: Bổ sung option ngày áp dụng mẫu bảng kê theo QĐ 697

![](https://i.vgy.me/iN8NjP.png)

## [v.3.26.0625.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606251-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình `Chữ ký người bệnh` tại form `Cấu hình phiếu 01 theo QĐ6556` theo mô tả [Chu-ky-so/Scan_chu_ky_Evolis.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Scan_chu_ky_Evolis.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNjzOc7x5fwUJyZbLsPlQHHbd4rdOISLEm3_-Rxf1Z_1o4Ls30ZylbBj0rNS1eHVhw4UI0z6fu5gU6N1U6QI0Cxno-5f2_LHm0J__gC6CGRBioVlEFuKE1UNKuIYunfmnvfBJ6tR5AVgYo2GadPPWyd=w1039-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716#issuecomment-29940

## [v.3.26.0625.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606250-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình `Chữ ký người bệnh` tại form `Cấu hình phiếu 01 theo QĐ6556` theo mô tả [Chu-ky-so/Scan_chu_ky_Evolis.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Scan_chu_ky_Evolis.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNjzOc7x5fwUJyZbLsPlQHHbd4rdOISLEm3_-Rxf1Z_1o4Ls30ZylbBj0rNS1eHVhw4UI0z6fu5gU6N1U6QI0Cxno-5f2_LHm0J__gC6CGRBioVlEFuKE1UNKuIYunfmnvfBJ6tR5AVgYo2GadPPWyd=w1039-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/716#issuecomment-29940

## [v.3.26.0608.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tự động tính chỉ số BMI trên form thông tin sinh hiệu theo mô tả: [THONG-TIN-BENH-NHAN/Chi-so-BMI.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Chi-so-BMI.md). Chỉ số BMI tự thay đổi khi cân nặng hoặc chiều cao thay đổi giá trị.
![](https://lh3.googleusercontent.com/pw/AP1GczM1yxUP_CUcC3cdYiaWS83c_fFkRlvYeZ7KlX4eXKTo3JJcjF-ofsBq0pxKdllTAmZGrtTtsSh9hspIDmGne71tF_Mlj6Wx64pzg6cFct7u1cX9bz2pax_2KE0o_XXeo3mnsYklGR-89704d7KWCGi6=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/777#issuecomment-29272

## [v.3.26.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606050-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tự động tính chỉ số BMI trên form thông tin sinh hiệu theo mô tả: [THONG-TIN-BENH-NHAN/Chi-so-BMI.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Chi-so-BMI.md).
![](https://lh3.googleusercontent.com/pw/AP1GczM1yxUP_CUcC3cdYiaWS83c_fFkRlvYeZ7KlX4eXKTo3JJcjF-ofsBq0pxKdllTAmZGrtTtsSh9hspIDmGne71tF_Mlj6Wx64pzg6cFct7u1cX9bz2pax_2KE0o_XXeo3mnsYklGR-89704d7KWCGi6=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/777#issuecomment-28830

## [v.3.26.0604.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi sai chính tả toa thuốc thang para chidinhuong khi tham số toathuocthang = 1
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/770

![](https://i.vgy.me/VMMxca.png)

## [v.3.26.0603.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer hỗ trợ toa thuốc YHCT, Thuốc Thang theo thông tư 55/2025/TT-BYT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/770
- 📕: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Printer/PRINTER_HO_TRO_IN_TOA_THUOC_THANG_TT55.md

- toathuocthang = 0

![](https://i.vgy.me/4gZXwA.png)

- toathuocthang = 1

![](https://i.vgy.me/8EQPcF.png)

- toathuocthang = 2

![](https://i.vgy.me/bjYhKU.png)

## [v.3.26.0602.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606021-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi 
1. Hiển thị bệnh nhân BANT sai kho cấp phát:
![](https://lh3.googleusercontent.com/pw/AP1GczNgHDJaIvSjAuh2tMZAMutonp9c8IIe-JRCWryf_QZrGFfUEgnLQg9jWPHzjh_k5GVHEANyiHNCD6vmR_xtYFwmvljbDCdlRvUXn-h6YGIWiz00fSdy1RvTuTH8MbNJToaIEqNAoXFIFSiZj0PYZBVx=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMVoTCZhZslQoOap8I1mYM2QxSIiriM2gl5ghtJUTxCtiv-rZFHa1Y15lA4-mSWZMz0qr3EAHGtiDtFnh5DGaeU9uUHtsogKhBOA-nmLDpmrZUm_xa6wAywqPivEtdZWmh9dLhTn5Fmtv-0Ohp3sRno=w1653-h879-s-no-gm?authuser=0)
2. Lỗi mở khóa toa trước ngày:
![](https://lh3.googleusercontent.com/pw/AP1GczMVoTCZhZslQoOap8I1mYM2QxSIiriM2gl5ghtJUTxCtiv-rZFHa1Y15lA4-mSWZMz0qr3EAHGtiDtFnh5DGaeU9uUHtsogKhBOA-nmLDpmrZUm_xa6wAywqPivEtdZWmh9dLhTn5Fmtv-0Ohp3sRno=w1653-h879-s-no-gm?authuser=0)
3. Lưu ý load bệnh nhân theo đối tượng và theo kho cấp phát theo cấu hình: nếu cấu hình mà đối tượng chưa có kho cấp phát
![](https://lh3.googleusercontent.com/pw/AP1GczOKq0Bi0kLsDf-4adAxmLP1YgDyo6WMIxgRJ1yQiM74vNK4KFJ2Xi-bWTYKxDndO-v8Lsx-6LsDIILqtwdaUh9Rsq1LS5ovsp0ijbNABxpPgxLYgxRTl6LPz3Dy7f7Ccx7G_ozU2G4YzRHgxYMD45oA=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM1AbvnAqLyFsGMLR4-mU6UL6yoanOY0l_B_yNncPy27N80sqyImxYS0dI8wi6y3GOViOkcCwZ1HHYgYXrm1SBRixVN3Qg6bEhXv86-C-Wo-AT_tgMtZ8q0xEMdhWpnGi0pT5U558BMkouHPsOmy8N3=w1330-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/784#issuecomment-28877

## [v.3.26.0602.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32606020-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi 
1. Hiển thị bệnh nhân BANT sai kho cấp phát:
![](https://lh3.googleusercontent.com/pw/AP1GczNgHDJaIvSjAuh2tMZAMutonp9c8IIe-JRCWryf_QZrGFfUEgnLQg9jWPHzjh_k5GVHEANyiHNCD6vmR_xtYFwmvljbDCdlRvUXn-h6YGIWiz00fSdy1RvTuTH8MbNJToaIEqNAoXFIFSiZj0PYZBVx=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMVoTCZhZslQoOap8I1mYM2QxSIiriM2gl5ghtJUTxCtiv-rZFHa1Y15lA4-mSWZMz0qr3EAHGtiDtFnh5DGaeU9uUHtsogKhBOA-nmLDpmrZUm_xa6wAywqPivEtdZWmh9dLhTn5Fmtv-0Ohp3sRno=w1653-h879-s-no-gm?authuser=0)
2. Lỗi mở khóa toa trước ngày:
![](https://lh3.googleusercontent.com/pw/AP1GczMVoTCZhZslQoOap8I1mYM2QxSIiriM2gl5ghtJUTxCtiv-rZFHa1Y15lA4-mSWZMz0qr3EAHGtiDtFnh5DGaeU9uUHtsogKhBOA-nmLDpmrZUm_xa6wAywqPivEtdZWmh9dLhTn5Fmtv-0Ohp3sRno=w1653-h879-s-no-gm?authuser=0)
3. Lưu ý load bệnh nhân theo đối tượng và theo kho cấp phát theo cấu hình: nếu cấu hình mà đối tượng chưa có kho cấp phát
![](https://lh3.googleusercontent.com/pw/AP1GczOKq0Bi0kLsDf-4adAxmLP1YgDyo6WMIxgRJ1yQiM74vNK4KFJ2Xi-bWTYKxDndO-v8Lsx-6LsDIILqtwdaUh9Rsq1LS5ovsp0ijbNABxpPgxLYgxRTl6LPz3Dy7f7Ccx7G_ozU2G4YzRHgxYMD45oA=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM1AbvnAqLyFsGMLR4-mU6UL6yoanOY0l_B_yNncPy27N80sqyImxYS0dI8wi6y3GOViOkcCwZ1HHYgYXrm1SBRixVN3Qg6bEhXv86-C-Wo-AT_tgMtZ8q0xEMdhWpnGi0pT5U558BMkouHPsOmy8N3=w1330-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/784#issuecomment-28877

## [v.3.26.0529.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bệnh án ngoại trú hỗ trợ điều chỉnh ngày diễn biến trước ngày theo mô tả [THAM_SO_HE_THONG/Thay-doi-dien-bien-benh-an-ngoai-tru-truoc-ngay.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Thay-doi-dien-bien-benh-an-ngoai-tru-truoc-ngay.md).
![](https://lh3.googleusercontent.com/pw/AP1GczN9uLX3Bddk7KK4D4RGANPoI-Z-4EEJggG3eCbh4ZE20_dQ21fKsyQVVoVosM_DIWsGDc5Oxw_VK9xO9KQFiJm3oIbVioNqzH0_5_frdiXL5iLVw3GWhr718TaDHZ96We3g5zwCkq4Yzrf3RtkcW6Gj=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/784#issuecomment-28772

## [v.3.26.0528.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Lỗi In toa thuốc ký số mẫu A5 in ra giấy A4 (PK Minh Quang)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/861
- 📕: Thiết đặt lại loại giấy lần nữa để in đúng khổ giấy trong hàm PrintReportDirect

![](https://i.vgy.me/FGEMxU.jpg)
![](https://i.vgy.me/EfQubP.jpg)

## [v.3.26.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Lỗi In toa thuốc ký số mẫu A5 in ra giấy A4 (PK Minh Quang)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/861

- 📕: Cập nhật hàm ký số in trực tiếp không show preview và xác định ký số toa thuốc dựa vào tham số cks.toathuoc

![](https://i.vgy.me/YG0I2i.png)
![](https://i.vgy.me/pwK420.png)

## [v.3.26.0526.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
- 🐛: Phần mềm vẫn còn lỗi khi chọn đối tượng từ danh sách, nếu chọn đối tượng BHYT khác thì mất thông tin thẻ, nếu chọn đúng đối tượng đang có thì mất thông tin thẻ và khóa ô nhập thông tin thẻ:
![](https://i.vgy.me/SLy9oX.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0526.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
- 🐛: Khi chọn đối tượng BHYT khác thì phần mềm tự cập nhật lại hạn dùng thẻ, mất thông tin thẻ, khóa nhập thông tin thẻ:
![](https://i.vgy.me/ELKL3p.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0522.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
![](https://i.vgy.me/ad32ts.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0522.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Lỗi In toa thuốc ký số mẫu A5 in ra giấy A4 (PK Minh Quang)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/861

- 📕: Lỗi do truyền vào hàm ký số cũ, khi xuất ra PDF làm thay đổi PaperKind
- 📕: Xử lý gọi và truyền thêm chữ ký vào hàm ký số mới.

![](https://i.vgy.me/b9gr1y.png)

## [v.3.26.0519.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605191-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình `XML01.NGAY_VAO_NOI_TRU` đối với hồ sơ có `XML01.MA_LOAI_KCB = 02`.
![](https://lh3.googleusercontent.com/pw/AP1GczMvPFIsymuz1Q_pxf-tz2GKYCqVt7Fl_Jxt4W_GSR3nc8wVNR8g6WzmkYUZhD_nnHVEwVjQrBUb2X31RRuOkEsO1AQLJy-i-5nxzRchDzKk6gVVBn2wWf4ECM9DfYEmUbxxh8nn1pAhrPANUe1j-4L4=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNgRTLYydV6D6KQ-H62-VDDWQh7QZmuNyeI7ah3Skj5h3fqs5WtdDijuRtWjuOJcZ5opaZl18wxZMWrDgtpviXZR7nEoGGS1hmAcJwIYtRNTDXT9P16LViV8JDirvIt0x9QK5nNiT4Z6G9eXol0V6dy=w1185-h543-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/855#issuecomment-27975

## [v.3.26.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32605190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Xuất XML04.MA_BS_DOC_KQ theo cấu hình lấy Ekip TT/PT từ mô tả [DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md), [XML130/QD4570/Table xml130.bang04 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md), [XML130/QD3176/Table xml3176.bang04 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNrES4WLNZwaoXm_Fqcrt3V2qUv6qkjbdMrMiFmxsa_XObvV0d9cMQuJ3-bDiNVZ3xClujyQ5wqYxaXOGWaBoqAX5F5YN-QdD5GmF8-toB8QIzZTkGqEWleiZ6wGw2FlEFG-iOnSlLxDf90gXcVRQVk=w1576-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713#issuecomment-27926

## [v.3.26.0429.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604290-NasDHSolutions.json)</sup></sup></sub>
- ✨- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	- Cập nhật: 
		XML5: Cập nhật printer
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0425.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604250-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo shortcut khi cài đặt.*** ![](https://images-worker.tlt46.workers.dev/i/019dc306-389a-742c-9786-28e47fccf28b)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Ẩn trường dain trên giao diện Form in phiếu KCB
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/817

![](https://i.vgy.me/5GqraD.png)

## [v.3.26.0421.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Ẩn trường dain trên giao diện Form in phiếu KCB
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/817

![](https://i.vgy.me/6yx4SP.png)

## [v.3.26.0413.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32604130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Không mở khóa được Toa mua ngoài BANT theo đợt (Medic Miền Đông)
- 🐛: Fix lỗi kho BHYT vẫn load thông tin BANT đối tượng thu phí
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/768

![](https://i.vgy.me/AUrtp4.png)

## [v.3.26.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi in toa thuốc mua ngoài BANT đợt sinh ra 2 dòng ở kho 14
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/768

![](https://files.catbox.moe/ywarfg.png)

## [v.3.26.0320.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603200-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Printer : Bảng kê -> Kê tổng hợp chi phí KCB không load được bệnh nhân chỉ có cận lâm sàng của Bệnh án ngoại trú theo ngày- Lỗi
- 🐛:  ***Chỉnh lỗi không thấy được bệnh nhân trong danh sách Mở khóa chứng từ.*** ![](https://images-worker.tlt15.workers.dev/i/019d0540-ff2e-75c2-ae87-103dc62ecb57)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/794#issuecomment-25163

## [v.3.26.0319.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603190-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Printer : Bảng kê -> Kê tổng hợp chi phí KCB không load được bệnh nhân chỉ có cận lâm sàng của Bệnh án ngoại trú theo ngày- Lỗi
- 🐛:  ***Chỉnh lỗi không thấy được bệnh nhân trong danh sách Mở khóa chứng từ.*** ![](https://images-worker.tlt15.workers.dev/i/019d0540-ff2e-75c2-ae87-103dc62ecb57)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/794#issuecomment-25163

## [v.3.26.0318.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603181-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi Printer : Bảng kê -> Kê tổng hợp chi phí KCB không load được bệnh nhân chỉ có cận lâm sàng của Bệnh án ngoại trú theo ngày- 
- 🐛:  ***Chỉnh lỗi không lấy được BANT theo ngày thực hiện in chỉ có CLS (nguyên nhân SQL bị sai điều kiện maxt!=07).*** ![](https://images-worker.tlt18.workers.dev/i/019d000a-1e9b-7b6b-8df1-5a2caed61c2b)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/794

## [v.3.26.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: In phiếu 01 hiển thị lỗi nhưng vẫn in được phiếu #771
	
	- Cập nhật: không được chiều cao từ 2.3m đến 2.5m
		![](https://i.vgy.me/Y7cQqb.gif)

	P/s: @tvnghia: Có chức năng nào liên qua chiều cao em test hết dùm anh hén.

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771

## [v.3.26.0312.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn điện tử Softdream
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698

![](https://files.catbox.moe/7e20x6.png)

## [v.3.26.0311.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Không mở khóa được Toa mua ngoài BANT theo đợt
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/768

![](https://files.catbox.moe/036n1c.png)

![](https://files.catbox.moe/4bie4l.png)

## [v.3.26.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ In tại Printer là in ra Toa thuốc có ký số luôn không cần view lên
- 🐛: Lỗi - Printer In toa thuốc + Phiếu thu (Thuộc kho nhà thuốc) không Ký số được Toa thuốc #777
![](https://i.vgy.me/KCJ4Km.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/777

## [v.3.26.0309.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ In tại Printer là in ra Toa thuốc có ký số luôn không cần view lên
- 🐛: Lỗi - Printer In toa thuốc + Phiếu thu (Thuộc kho nhà thuốc) không Ký số được Toa thuốc #777
![](https://i.vgy.me/KCJ4Km.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/777

## [v.3.26.0304.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603041-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ hóa đơn điện tử Softdream
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/698
- 📗: Mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_THONG_TIN_CCCD_VA_QHNS_CHO_HDDT_SOFTDREAM.md

![](https://i.vgy.me/KVj0OB.png)

## [v.3.26.0304.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: In phiếu 01 hiển thị lỗi nhưng vẫn in được phiếu #771
	- Cập nhật:
		+ Nguyên nhân: nhập chiều cao quá lớn

		![](https://i.vgy.me/w0Novn.png)

		+ Printer chặn không cho in nếu chiều cao không hợp lệ 
		![](https://i.vgy.me/Qa62ji.png)

		+ Chỉnh chiều cao về đúng: 1.2m, in thành công và tạo được xml
		![](https://i.vgy.me/85DJTA.png)


- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771

## [v.3.26.0302.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32603020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer cải thiện lại Báo cáo khi xem theo sản phẩm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/693

![](https://i.vgy.me/NFeITN.png)

## [v.3.26.0228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - PRINTER - In toa mua ngoài (kho nhà thuốc) chưa loại trừ khi đã lập BANT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/759

![](https://i.vgy.me/dfIwgX.png)

## [v.3.26.0225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer chức năng mở khóa không load được bệnh nhân chỉ có công khám đã in phiếu 6556
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/756

![](https://i.vgy.me/SYiqdk.png)

## [v.3.26.0225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602250-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - XML3176: cột MA_BENH_KT và CHAN_DOAN_RV tự động loại bỏ các khoảng trắng dư thừa mã ICD khi có khoản trắng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/687

![](https://i.vgy.me/DVP7sU.png)

## [v.3.26.0224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602242-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Xử lý không loại bỏ các ký tự rác (không thể hiện trong unicode) đối với trường TEN_DICH_VU, đảm bảo giống danh mục gửi cổng BHXH.***
- ![](https://images-worker.tlt31.workers.dev/i/019c8e89-0e51-7527-a862-b2a2c76555c8)
![](https://images-worker.tlt34.workers.dev/i/019c8e88-d3d4-754b-bcb5-421444e46ef5)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602241-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - ADMIN - QĐ 3176: XML1 - CHAN_DOAN_RV không có dữ liệu - LOI - dh-issue- #749
- 🐛:  ***Chỉ lấy bản ghi có kqcdoan không rỗng, thay vì chỉ lấy bản ghi mới nhất bất kể có dữ liệu hay không, đối với trường hợp cấu hình sử dụng chỉ lấy phòng khám cuối.***
- 🐛: Thay đổi chính: Thêm .Where(x => !String.IsNullOrEmpty(x.kqcdoan)) trước OrderByDescending để lọc ra các bản ghi có kết quả chẩn đoán, sau đó mới sắp xếp theo ngày và lấy bản ghi mới nhất — đảm bảo CHAN_DOAN_RV luôn có dữ liệu ![](https://images-worker.tlt33.workers.dev/i/019c8e4c-729c-7ce3-815e-97fe1e0a58d4)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/749

## [v.3.26.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Chỉnh lỗi mất dấu Tiếng  Việt khi xuất XML4750.*** ![](https://images-worker.tlt36.workers.dev/i/019c8dd1-d764-71df-8881-3e0813f253dd)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi _ Printer Khi bấm nút In Toa thuốc + Mẫu BHYT (Toa thuốc hiển thị sai tiêu đề)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/731

![](https://i.vgy.me/y4kxtH.png)

## [v.3.26.0204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa #733
![](https://i.vgy.me/dOKFbk.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer Bệnh án ngoại trú theo ngày In bảng kê 01KCB và vào Form Mở khóa hiện 2 dòng cùng một bệnh nhân
![](https://i.vgy.me/D2AXKq.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/723

## [v.3.26.0202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32602020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin bổ sung chức năng Ngưng sủ dụng chữ ký số và thêm nút Xóa Chữ ký số
- Cập nhật lại chức năng ký số, khi kiểm tra chứng thư số, chỉ kiểm tra chứng thư số có `current.dmcts.xoa = 0`
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-ngung-su-dung-chu-ky-so.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/657

## [v.3.26.0128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601281-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer hỗ trợ cập nhật lại đúng Chẩn đoán Ra viện của Bệnh án ngoại trú theo ngày khi In phiếu 01KCB
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/665
- 📕: Mô tả https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/THAY_DOI_LAY_CHAN_DOAN_BANT_NGAY_XML_6556.md

![](https://files.catbox.moe/36ia02.png)

![](https://files.catbox.moe/mw347o.png)

## [v.3.26.0128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer hỗ trợ cập nhật lại đúng Chẩn đoán Ra viện của Bệnh án ngoại trú theo ngày khi In phiếu 01KCB
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/665

- 📕: Mô tả https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/THAY_DOI_LAY_CHAN_DOAN_BANT_NGAY_XML_6556.md

![](https://files.catbox.moe/36ia02.png)

![](https://files.catbox.moe/mw347o.png)

## [v.3.26.0126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Bảng kê -> Kê toa tổng hợp -> Theo sản phẩm không hiểu thị đơn vị tính của hàng hóa #715
	- Cập nhật:
		
		![](https://i.vgy.me/5DjglL.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/717

## [v.3.26.0126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin cảnh báo thiếu sinh hiệu nhưng nhập vào không lưu được #714
![](https://i.vgy.me/u3ZqgS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/714

## [v.3.26.0122.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601222-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer Toa thuốc thang in sai mẫu so với Prescription (BV YHCT CT)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/703

![](https://files.catbox.moe/9ule34.png)

## [v.3.26.0122.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin bệnh nhân có BANT không chỉnh được thông tin lãnh thuốc Lao, thông tin chuyển viện #710
![](https://i.vgy.me/44GRcO.png)
![](https://i.vgy.me/8Swtms.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/710

## [v.3.26.0122.0]()

- 🐛: Sửa lỗi chức năng chỉnh thông tin bệnh nhân ngoại trú.
![](https://lh3.googleusercontent.com/pw/AP1GczNyuMsT4TrCA1zLwWcnmyAyU1_wngFutkc97E4Kbq_dJiMSPc_6wyWciF1jdudbVKQQX3VATOzszXePDOD_2LHoD6Gzly0EOKN5RzmI-kP3DppqirmZlo8iiEQAeiACIBMJxSqj2WhuQsnxrKUm5W97=w1653-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/704

## [v.3.26.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer : Bảng kê -> Kê toa theo bác sĩ bổ sung cho lọc theo tài khoản chỉ định #644
	- Cập nhật lại tiêu đề thống kê:

	 ![](https://i.vgy.me/yaCwmT.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/644

## [v.3.26.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer : Bảng kê -> Kê toa theo bác sĩ bổ sung cho lọc theo tài khoản chỉ định #644
	- Cập nhật:
		- Theo sản phẩm:
			- Thống kê theo bác khám

			![](https://i.vgy.me/0UCzsP.png)

			- Thống kê theo tài khoản nhập

			![](https://i.vgy.me/G9csl6.png)

		- Theo hóa đơn:
			- Thống kê theo bác khám

			![](https://i.vgy.me/zV3F0y.png)

			- Thống kê theo tài khoản nhập

			![](https://i.vgy.me/id2zgl.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/644

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung kiểm tra trường hợp bệnh nhân không lấy thuốc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/570
- 📕: Điều chỉnh điều kiện kiểm tra số phút tối thiểu in phiếu 6556 trường hợp không lấy thuốc

![](https://files.catbox.moe/4yee0a.png)

- 🐛: Lỗi - Printer chức năng in bảng kê 6556 cảnh báo sai tiền bệnh nhân trả (BV Ô Môn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/684
- 📕: Set giá trị tiền bệnh nhân trả khi có áp giá BHYT cho thuốc tại EGiamDinh_XML2.GetBntra()

![](https://files.catbox.moe/4yee0a.png)

## [v.3.26.0111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601110-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Thuốc không cấu hình loại toa bị in 2 toa khác nhau.
![](https://lh3.googleusercontent.com/pw/AP1GczOYDhrhpSa_sxUL0BZ90OilAjTibgkIgXMf8mgTsPEMNMhHtIhkWmsORpo72l5HnVJzDCh4I8PTA3CHhaCZwK4-hhd7Y9achfake3PlqOe1lgIUODaAkS61NoGOu1b8M_kCCcHEJ30XhFAZgIGGlzu7=w1059-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM6AEuJqUaLfPL6Ux9Jy-pm4Pk4F1qIRHdoR5rHmJQEyVCx9eP7s-TLz8FKIYlS5wQlEZtgYubLwHxmNapp-7uKUGnaOX4hrcYra_liYp7EBT8T2r5ZNXovgntO7EZF3KdnuAeIQp9YyJrpTU9oDZ0Q=w1050-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0110.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601101-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung toa thuốc ARV theo mô tả [ARV/Thuoc-ARV-quy-toan-cau.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/ARV/Thuoc-ARV-quy-toan-cau.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPwWjgU5MfqCXeVdrAjrL-IgrISTzl8UkZQYXZpr3k1h3C1KIDAxOyWnn1T6NZPPYriBGVjGZqCQcmFweW3ph0Mbb4MDZNJ4ohaGO_dpcKz187Fs9uII4hjTJ69ke8UMVZFsgOKYqotKg-zvK7t0Ibn=w610-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32601100-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung toa thuốc ARV theo mô tả [ARV/Thuoc-ARV-quy-toan-cau.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/ARV/Thuoc-ARV-quy-toan-cau.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPwWjgU5MfqCXeVdrAjrL-IgrISTzl8UkZQYXZpr3k1h3C1KIDAxOyWnn1T6NZPPYriBGVjGZqCQcmFweW3ph0Mbb4MDZNJ4ohaGO_dpcKz187Fs9uII4hjTJ69ke8UMVZFsgOKYqotKg-zvK7t0Ibn=w610-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.25.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer : In toa thuốc + Mẫu BHYT Không lấy đúng chữ Ký số của bác sĩ cho toa thuốc
![](https://i.vgy.me/pCOatS.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/673

## [v.3.25.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Đông Tây: Cấu hình số phút từ ngày giờ cấp toa, kết quả CLS đến ngày giờ in phiếu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/570

- 📗: Mô tả [CAU_HINH_SO_PHUT_TOI_THIEU_IN_PHIEU_6556.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/CAU_HINH_SO_PHUT_TOI_THIEU_IN_PHIEU_6556.md)

![](https://i.vgy.me/Ace6Ip.png)

![](https://i.vgy.me/o78ZCV.png)

## [v.3.25.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Admin chức năng xuất XML 4750 bổ sung XML13.ten_dich_vu đối với bệnh nhân không có chi phí cls (BV Ô Môn) - YEUCAU - dh-issue- #622
- ✨:  ***Bổ sung cấu hình mặc định khi XML13 không có dịch vụ được chỉ định.***
- ![](https://images-worker.tlt30.workers.dev/i/019b6d8a-2fe5-700a-beaf-95dfb1066e14)![](https://images-worker.tlt27.workers.dev/i/019b6d8e-87ab-7509-bbdd-855462d2ed2f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/622#issuecomment-21413

## [v.3.25.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng xuất XML4750 khi in phiếu 01 ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512230-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán theo phòng khám đối với khám ngoại trú khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMHUM0iTM8gf48O0TICFZBwpqtfvH6tnYAwfxp9M6reFnk6XV86zfrf4qjHk2HNxDTRZH0WUURy_wgwnOXcvIpF4RnKF272xdOhs8epDfuoT8PYpoM4T2ytkxrVreenzZkmsiRag-XFTfzxgoBey3-J=w954-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1219.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng bổ sung chỉ số chuẩn đoán hình ảnh đối với XML4
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/585

- Cập nhật thư viện xuất XML4 theo option tách dòng chỉ số cho CDHA

![](https://i.vgy.me/sgxZQ8.png)

## [v.3.25.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512092-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Chỉnh thời gian token (phiên làm việc giá trị 10 phút, tự động lấy lại token mới khi hết hạn).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h09p11.227.png) ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-13h45p09.655.png)
- ✨: ***Thêm chi tiết cảnh báo từ cổng giám định nếu thực hiện kiểm tra thông tuyến không được.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h06p04.834.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549#issuecomment-20300

## [v.3.25.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512091-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Chỉnh thời gian token (phiên làm việc giá trị 10 phút, tự động lấy lại token mới khi hết hạn).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h09p11.227.png) ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-13h45p09.655.png)
- ✨: ***Thêm chi tiết cảnh báo từ cổng giám định nếu thực hiện kiểm tra thông tuyến không được.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h06p04.834.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549#issuecomment-20300

## [v.3.25.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin : Hiệu chỉnh thời gian của ngày đăng ký - Ngày in phiếu 01KCB không lưu được - LOI - dh-issue- #658
- 🐛:  ***Chỉnh lỗi không lưu được dữ liệu khi gõ ngày thay đổi mà không chọn.*** 
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-09h28p18.536.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/658#issuecomment-20267

## [v.3.25.1208.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512082-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Printer bổ sung nhật ký in bảng kê tại printer (BV Thạnh Trị) - YEUCAU - dh-issue- #569
- ✨:  ***Bổ sung chức năng ghi nhật ký và phiên bản khi in phiếu thanh toán 01.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-20h01p05.050.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/569

## [v.3.25.1208.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512081-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ✨:  ***Cải tiến kiểm thông tuyến, lưu phiên làm việc 50 phút để sử dụng cho lần sau, trên cùng phân hệ.***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-13h19p29.752.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-11h41p42.454.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-13h19p29.752.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32512060-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung ghi nhận chẩn đoán đầu tiên cập nhật theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/586

## [v.3.25.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511261-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán ra viện đối với hồ sơ khám ngoại trú theo cập nhật mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNhYsTQTp-ge_cJROeHuypsTut15xZ9ywWirItIbXe92eIsKXj6H75tQTyYAjSKl5mIw2CnyM5bTdlFLmnOBPegp_PRIqwT5ceVURkpzgMalLEiNnCt1zHmdlV96r3V-S1_3Eq_Zgfmuhs25eLJU02I=w1160-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjE1vzgDUT7hg6Iuz3m0M64YdToJ50nCfzCTXD_Os-pSM0fguTl4J5x5d5VjDroYPxqlTupQhBabeZqA0pKeUZACM1cNiE4diPxJD6Y9TegPsiGG8geGUWs5R24g5qhQ10VACnD9XdgvgEOn8-4mV2=w1246-h494-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2lWfBJHlTRHgnppLwh_f_cB7NhM_tR73us4A-blHwI-Vi0UuhOO6XmwOxqhN_G44UBLDzsGnxvtE9KU2Y7tVNaCR_kievD0aeeY7wJDDJ-kgTpW2llSvRCwNBK80uRxvkapSH1xYvsPsLSoo9FtDJ=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/576

## [v.3.25.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán ra viện đối với hồ sơ khám ngoại trú theo cập nhật mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNhYsTQTp-ge_cJROeHuypsTut15xZ9ywWirItIbXe92eIsKXj6H75tQTyYAjSKl5mIw2CnyM5bTdlFLmnOBPegp_PRIqwT5ceVURkpzgMalLEiNnCt1zHmdlV96r3V-S1_3Eq_Zgfmuhs25eLJU02I=w1160-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjE1vzgDUT7hg6Iuz3m0M64YdToJ50nCfzCTXD_Os-pSM0fguTl4J5x5d5VjDroYPxqlTupQhBabeZqA0pKeUZACM1cNiE4diPxJD6Y9TegPsiGG8geGUWs5R24g5qhQ10VACnD9XdgvgEOn8-4mV2=w1246-h494-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2lWfBJHlTRHgnppLwh_f_cB7NhM_tR73us4A-blHwI-Vi0UuhOO6XmwOxqhN_G44UBLDzsGnxvtE9KU2Y7tVNaCR_kievD0aeeY7wJDDJ-kgTpW2llSvRCwNBK80uRxvkapSH1xYvsPsLSoo9FtDJ=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/576

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh cột bang3.ngay_kq theo mô tả XML4750.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất dữ liệu XML4750 không lấy được ngày kết quả XML3.
![](https://lh3.googleusercontent.com/pw/AP1GczN2sAcCYM0ZNjKv7pWgQZ_tM2fruHvN46ua-nI0bj7bu5PWoHrCMIQMppJn1yQptI5E6IWud7ZkN3TJX_kLw2HKv1R1sOwQa_sb2fQb1nVEByzqIuDOjtJRT16abC_xRAsd2PsB16kiIiFJ3727fpQI=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511141-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới
- ✨: Bổ sung cấu hình `custName` để trả lời đối với bước verify của đối tác, nếu có cấu hình sẽ lấy giá trị này gửi cho đối tác. Cấu trúc sẽ giống với cấu hình `"01":"9TNHLXS{{billNumber}}"`.
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/14/DESKTOP-2FLMTI6-explorer-2025-11-14-16h00p05.896.png)

## [v.3.25.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511140-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới
- ✨: Bổ sung chức năng gửi các thông tin thanh toán lên serverQR để phục vụ cho bank thực hiện nghiệp vụ verify số tiền trước khi xác nhận thanh toán.
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/14/DESKTOP-2FLMTI6-sidekick-2025-11-14-08h17p42.333.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/14/DESKTOP-2FLMTI6-explorer-2025-11-14-08h23p11.344.png)

## [v.3.25.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin bệnh nhân ngoại trú không load được thông tin bệnh nhân (BV Ô Môn ) #542(tt)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/619

## [v.3.25.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511120-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Phiếu Phẫu thuật: Chọn Mã máy nhưng không hiển thị tên máy - XML3 không load được MA_MAY - LOI - dh-issue- #617
- 🐛:  ***Chỉnh lỗi không lấy được XML03.MA_MAY (Lý do, trong danh mục không lưu dạng Upper, mà lúc lập phiếu, lưu dữ liệu trong bảng current.phauthuat lại Upper lên).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/12/DESKTOP-2FLMTI6-explorer-2025-11-12-18h41p24.397.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/617

## [v.3.25.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Đăng ký nhận bệnh tìm kiếm tên địa phương - chọn tên đia phương có trùng tên viết tắt thì lỗi khi Chọn - LOI - dh-issue- #455
- 🐛:  ***Chỉnh lỗi khi chọn Xã, lại thể hiện sai thông tin.*** 
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/09/DESKTOP-2FLMTI6-explorer-2025-11-09-16h39p42.227.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/09/DESKTOP-2FLMTI6-explorer-2025-11-09-16h35p08.076.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/455

## [v.3.25.1106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511061-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ghi nhận chẩn đoán sơ bộ theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md) khi xuất XML4750, cột `bang1.chan_doan_vao`:
![](https://lh3.googleusercontent.com/pw/AP1GczPPLQrg0O_KsVekrxgR9tetGMZFB8cz3ZO0F2-XRMzE5pbP4k4iLOGBkRgNa1g-jOBAi87YUCT-fV-POUTmsrpBmhku72u0ZfjOtijSmDSNnumpAavw8QldzxlZfkGk42Utj8P56slLr9kSFcYo6vWL=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/553

## [v.3.25.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không thay thế được HDDT Viettel
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

![](https://files.catbox.moe/21prmw.png)

## [v.3.25.1104.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511042-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `MA_DOITUONG_KCB = 1.3`: psdangky.trangthaichuyentuyen=2 -> mã 1.3 nhưng phần mềm xuất mã khác.
![](https://lh3.googleusercontent.com/pw/AP1GczM-wVtPzqsiA6dPz1NmR36ddrJr9UJbrfWGZC6o8mWKNG29FORdmpaNfmJ2mXf62kn5kU1QTyUlBzwolkGdOaRxZLGJ3h9TwF8Nx48G-kEOSWzddSKUT988HLbd_lHdE1Olz4wNOexV8Umm-O7HFFYo=w909-h319-s-no-gm?authuser=0)

- 🐛: Cập nhật Mô tả: [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md). Chi tiết tại tại sheet `[MA_DOITUONG_KCB_3276]` của [Google Sheet: MA_DOITUONG_KCB_3276](https://docs.google.com/spreadsheets/d/1BJ-fbwLxY8W1kzgqmW-xd6CwgVw1g28TUTcZxblSans/edit?pli=1&gid=1845462824#gid=1845462824). Gồm:
1. Tại `MA_DOITUONG_KCB = 1.18`: Thêm điều kiện của ngoại trú `&& system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczNvX7qZxsC5btnpJNggc1WqF9pTulC15OANKj0lSJm-GV2lqvzxJaqncr9sTphOM38iNKKOZ83N7cqfVCGEHaKklggV-vh6zPCtRg7MIn3UoB65Byl7k7dkHBBOZ3dYpswo5rzHIGMq6q38LNQq8xoj=w1239-h210-s-no-gm?authuser=0)
2. Tại `MA_DOITUONG_KCB = 3.2`: Điều chỉnh điều kiện của nội trú `system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczM00wHVkCVMbD3l3d05KKfvXfI3EyqWMbIGgWIrclUEZ9qaKxi-WN_xU9KpLFEAj81GRUTgm0asyBHq3EFWQsn0ezb-xQ7vUT4I5TlQ0e4TpJZRL6nzGMbWT1YJYOcHKeEMaAoNyCoIMX7p-99h5ziO=w1299-h127-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1104.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511041-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Printer: Cảnh báo hoặc chặn in phiếu 01 khi có đang trong điều trị nội trú - YEUCAU - dh-issue- #546
- ✨:  ***Bổ sung thêm chức năng kiểm tra theo mã thẻ truyền vào. Trường hợp tìm theo makb không có thì tìm theo mathe, kèm điều kiện ngày nhập viện nhỏ hơn hoặc bằng ngày in phiếu, và trạng thái chưa ra viện.*** 
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-14h15p07.837.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/546

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Không load được thông tin BANT đợt khi mở Chỉnh thông tin từ Printer
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/542

![](https://files.catbox.moe/hwn8pd.png)

## [v.3.25.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật `ma_doituong_kcb` theo [Quyết định 3276/QĐ-BYT](https://gofile.me/78TQg/twkbxNC6l) và theo mô tả [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md) khi xuất dữ liệu XML4750/XML3176.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1024.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510240-NasDHSolutions.json)</sup></sup></sub>
🐛: Fix - Phát sinh lỗi khi thay thế hoá đơn từ Form Printer > Hoá đơn điện tử
☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

![](https://i.vgy.me/cG8oiI.png)

## [v.3.25.1023.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Fees: Lỗi khi thay thế hóa đơn MTT GTGT của VAT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

![](https://files.catbox.moe/3c4c6x.png)

## [v.3.25.1020.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510201-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Chức năng in phiếu KCB module printer ẩn bệnh nhân không có chi phí (BV Thạnh Trị) - YEUCAU - dh-issue- #520
- ✨:  ***Không lấy bệnh nhân đã lập BANT theo đợt trong phần CLS+CLS.*** ![](https://i.vgy.me/rzkEWm.png) ![](https://i.vgy.me/4WJnjU.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/520#issuecomment-17296

## [v.3.25.1020.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Chức năng in phiếu KCB module printer ẩn bệnh nhân không có chi phí (BV Thạnh Trị) - YEUCAU - dh-issue- #520
- ✨:  ***Không lấy bệnh nhân đã lập BANT theo đợt trong phần CLS+CLS.*** ![](https://i.vgy.me/rzkEWm.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/520#issuecomment-17296

## [v.3.25.1017.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng cập nhật thông tin hóa đơn điện tử
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307

- Cho phép mở khoá, chỉnh toa nhà thuốc khi có phiếu thu và có Mở khoá thay thế.
- Cho phép mở khoá, chỉnh toa bản lẻ nhà thuốc khi có phiếu thu và có Mở khoá thay thế.
- Cập nhật lại chi phí là lý do thu cho đúng với tổng tiền chứng từ khi thực hiện nghiệp vụ Chỉnh phiếu thu đã lập HDDT nhà thuốc

![](https://files.catbox.moe/ra84ia.png)

## [v.3.25.1016.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510161-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu in phiếu thu bán lẻ bị khuất chữ ở cột STT và chuỗi số tiền bằng chữ.
![](https://lh3.googleusercontent.com/pw/AP1GczOYLeQ19dWU-B8MjpCNalKVP05ENmzcuf7E1mAQRyoYVXUbi1kTzTTkM8i9mdCY7qa88OuCZnvUj1m4l9Lltz7Tfo3zCXjRAdlIXvZnv9honIFhGSpesn9FYyU787doaeRH7O9zG_Ib6x-WHJxdPWlF=w585-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/574

## [v.3.25.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510160-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới

## [v.3.25.1015.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng kiểm tra hạn dùng thẻ BHYT (BV Thạnh Trị) #517
![](https://files.catbox.moe/a50kqg.png)
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-tham-so-kiem-tra-han-dung-the.md
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/517

## [v.3.25.1015.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng kiểm tra hạn dùng thẻ BHYT (BV Thạnh Trị)
![](https://files.catbox.moe/kz88p2.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/517

## [v.3.25.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất bán lẻ kho nhà thuốc => Chức năng In phiếu thu chỉ in 3 trang (trong khi có tổng cộng 6 trang).
![](https://lh3.googleusercontent.com/pw/AP1GczMUQQii9QBn4K0xgHky-VKEwuvHOmbMT6mJ73NXLebuOCn9YgS0wPqUC5oOrGdwyjiMJ_k0cN7ekeaF1uDQkH6_m-P14jdYbCQvR0dO-6qzlu7JZt8W3z69foB4F8093XoU0-laoZTRcOnoc63-JKop=w1185-h879-s-no-gm?authuser=1)

- 🐛: Sửa lỗi xuất bán lẻ kho nhà thuốc => Chức năng in mẫu C21 ở xuất bán lẻ không lấy được thông tin hàng hóa và đơn vị lên trang in.
![](https://lh3.googleusercontent.com/pw/AP1GczM1LQoLBpdOoQlBVrf2kgrYQgH6yPehMMJ2QrjPvJ0qakqN0Pp2jB2qBx0DjvyYkiraK-kqG_oWDQYYzNviXcS1a0EmZ8dOnXER_gNTtJYuVrdChsFCUl_RhYaCMaqRO3a0CRbi5_S3ZTolrTYbYn4K=w1658-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/574

## [v.3.25.1014.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510140-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung chức năng kiểm tra cân nặng khi in bảng kê 6556 (BV Thạnh Trị) - YEUCAU - dh-issue- #503
- ✨:  ***Bỏ qua chức năng kiểm tra cân năng đối với BANT (vì đã kiểm tra ở chức năng ra viện).*** ![](https://i.vgy.me/yDmf7j.png) ![](https://i.vgy.me/cnL78l.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/503

## [v.3.25.1012.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510120-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️Kết nối QR - Viettinbank cách mới

## [v.3.25.1008.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510081-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Printer: Cảnh báo hồ sơ đã gửi Cổng trước khi mở khóa và xóa giờ kết thúc khám. - YEUCAU - dh-issue- #327
- ✨:  ***Bổ sung nhật ký mở khóa đã gửi BHXH.*** ![](https://i.vgy.me/h1NyQ5.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/327

## [v.3.25.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung chức năng kiểm tra cân nặng khi in bảng kê 6556 (BV Thạnh Trị) - YEUCAU - dh-issue- #503
- ✨:  ***Bổ sung chức năng kiểm tra cân nặng khi in phiếu 01, phải lớn hơn 1.*** ![](https://i.vgy.me/9wdxfO.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/503

## [v.3.25.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - FEES: Các vấn đề liên quan nghiệp vụ HĐĐT
- 🐛: Fix lỗi khi vừa lập HDDT vừa lập xong bấm xoá thì không lấy được thông tin HDDT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/338
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/307
- Cập nhật dll bổ sung nghiệp vụ xoá HDDT bằng cách thay thế hoá đơn 0 đồng.

![](https://i.vgy.me/DqpkrK.png)

![](https://i.vgy.me/DnlkQ6.png)

## [v.3.25.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật/thay đổi `ma_doituong_kcb` theo mô tả: [XML130/QD4570/ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md)
=> Thay đổi thứ tự ưu tiên:
![](https://lh3.googleusercontent.com/pw/AP1GczPIMIp3Zb2ii38ELIOeOPdf4tItbeMP-Rldxngmg0drpRa5D2r4GIHgP0AYd5YOlQs8kA6bRkXiPJ44QJrfg6BRn9_z73ZEDUr2yW0eiXPnYzUTHMq8QTjDoiIABDmSVd4_xZ51yjElmzVh-EjVuG9C=w1534-h608-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPdmIv7XLQM1x2scHDonWeZwE1Kly-gaUqU22lw6-HSM99W--4zD7wBbBt4Aqltnc1oIr7_KFHaXnx7J_hGCK-SComzeuxBQNUYadWhFwKZZTX8_-4TAZxDWIfKrRKbsAUaoslLKVJ80gAIacLhUdtw=w1658-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.2`:
![](https://lh3.googleusercontent.com/pw/AP1GczPEUwlFeHlv2oHFVrZMcrTcisPnUyeKpiAeQeW04QEB4UOz_7vZqeJ0pmoV5bpeHHBJCVsk2sNt-fT8rXINLRRp4_jHkQQp1Okkq6y9kOgLEd0dDJt0W-UGsSRDCIM_TXQaHv7JVLTFPv289CZxXE-3=w1397-h387-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMA6L-UhO2XZcuUVDUkai-ey5fuITAE9_v6oDWVxgW3lz_CWBQFihi_BVLeRpJb7oCFY2GUG6v0pNP2s015Fmz-XTgJ-6IDdOE5tUecWDo_2nWvFVpTIO88VZXaHkX4XQVaSesUcMlz7KPTxSPyJzx7=w1654-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.7 và 1.11`:
![](https://lh3.googleusercontent.com/pw/AP1GczNyDlPSKW7kQLRJG-xWgy6L3y3-SyJItWCeAZN8zsth4L6ZMnQbIxuNuuYdKPPApEnR7aOpWGGSiDOxEvRwafbCboQOHXiZOZF35kbyZaBNcx44ijW27oQhg5hj7HBKUClxC8HjynKIWWdC4a_Kybn9=w1411-h604-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNg4qBeCX-B8tT1-SbdJRa2dsnRuTj8JmjGs2snT86nJYVkQuJ4OP339Nz9epgR87R-GHHQa7CiuIkEFNr1MRvow1bGGjSJgG--iC8NMTYShliA81Me209qHY1XOxLIwbgnpWucw3riMcRVhzwheCBP=w1654-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNAC6VQj7bD-4EIzmLabFfMQrbzy-HUPAcjbsmR30lrgcPK-zmF02j_VGcFgzz82Zt_iAkDfNCh4RIdO95BQ7DJT0O2WGCJs5ESJ25Jvp4Nqisz-ODKV4WIdTouSxO2nmArBk1TLlOlmhglxlYmZvC9=w1658-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.1003.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32510031-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.1003.0]()
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung Thay thế `chuỗi Không chịu thuế` (nếu có) của cấu hình cho các mặt hàng cấu hình thuế nhỏ hơn 0
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/344

- Cập nhật thư viện lấy chuỗi thay thế (nếu có) khi lập hoá đơn điện tử

![](https://i.vgy.me/fg84c7.png)

![](https://i.vgy.me/RRYHQn.png)

## [v.3.25.0923.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Ràng buộc mã QHNS bắt buộc 7 ký tự theo Nghị định 70
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/372

![](https://i.vgy.me/Ibnx4x.png)

## [v.3.25.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix khi `In BN không ký tên` của lần khám cũ có thông báo đã khoá nhưng vẫn đánh dấu dmthebhyt.chuaky = 1
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/520

![](https://i.vgy.me/VUFl2h.png)

## [v.3.25.0918.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees, Printer: Bổ sung thông tin theo NĐ70 khi lập hóa đơn điện tử
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/372

![](https://i.vgy.me/lI5HJ5.png)

![](https://i.vgy.me/9asQH9.png)

![](https://i.vgy.me/sAo1AH.png)

## [v.3.25.0910.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Lập hóa đơn điện tử bị sai tên thuốc.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/491

- Xử trí lại sẽ không Replace ký tự "." khi lập HDDT cho phiếu thu nhà thuốc và sử dụng option chi tiết theo hàng hoá

![](https://i.vgy.me/xGQSPB.png)

![](https://i.vgy.me/sXTrQH.png)

## [v.3.25.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Mã đối tượng không thuộc kho cấp phát vẫn load được bệnh nhân
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/480

- Chỉnh lại query lấy danh sách bệnh nhân chỉ có CLS+CK theo tham số hienthidsbncls

- hienthidsbncls = 0

![](https://i.vgy.me/OB6u4z.png)

![](https://i.vgy.me/5FYjf4.png)

![](https://i.vgy.me/9JcHkR.png)

- hienthidsbncls = 1

![](https://i.vgy.me/a4VOPj.png)

## [v.3.25.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32509040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Cột TH không check thực hiện trong form in phiếu KCB đối với PT/TT đã lập phiếu #479
	- Cập nhật:
	![](https://i.vgy.me/FE5Ewm.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/479

## [v.3.25.0829.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508291-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Mã thẻ có ký Hiệu TQ tại XML4750_Bảng 1 cột gt_the_den không hiển thị hạn thẻ - rebuild
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/468

- Cập nhật thư viện Loại trừ chữ cái TQ của mã thẻ không áp dụng theo option BHXH giá trị thẻ đến khi in bảng kê và xuất XML

![](https://i.vgy.me/Ueq7wb.png)

## [v.3.25.0829.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Bấm vào nút Không lấy thuốc đối tượng Thu phí báo lỗi tương tác với hệ thống (Push lại do nas đầy -> link ko tải được)
![](https://i.vgy.me/sG9Pyn.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/460

## [v.3.25.0828.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Mã thẻ có ký Hiệu TQ tại XML4750_Bảng 1 cột gt_the_den không hiển thị hạn thẻ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/468

- Cập nhật thư viện Loại trừ chữ cái TQ của mã thẻ không áp dụng theo option BHXH giá trị thẻ đến khi in bảng kê và xuất XML

![](https://i.vgy.me/Ueq7wb.png)

## [v.3.25.0828.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Bấm vào nút Không lấy thuốc đối tượng Thu phí báo lỗi tương tác với hệ thống
![](https://i.vgy.me/sG9Pyn.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/460

## [v.3.25.0825.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: In phiếu 01 cột maicd trong psdangky load 2 mã ICD
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/466

![](https://i.vgy.me/987TcI.png)

## [v.3.25.0825.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Cập nhật nội dung nhật ký thao tác Mở khóa và xóa giờ kết thúc khám
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/429

![](https://i.vgy.me/m29owD.png)

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Phụ Sản: Cập nhật danh mục mã đối tượng khám bệnh chữa bệnh theo QĐ 2010/QĐ-BYT - YEUCAU - dh-issue- #376
- ✨:  ***Cập nhật theo mô tả [ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md).*** 
- ![](https://live.staticflickr.com/65535/54707350475_f09e427448_b.jpg)
- ![](https://live.staticflickr.com/65535/54707214108_b164970a2c_c.jpg) ![](https://live.staticflickr.com/65535/54733205091_8408f3406f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508190-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Chỉnh lỗi không xuất được XML130 khi in phiếu 01 ở Prescription, lên Printer xác nhận, nhưng cấu hình số bản in 0.***![](https://live.staticflickr.com/65535/54730920725_aa87f789af_b.jpg) ![](https://live.staticflickr.com/65535/54730567591_f99c1890bb_b.jpg) 
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0818.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508182-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Prescription: Bảng kê 6556 in thiếu tên chẩn đoán phụ (BV Cù Lao Minh) - LOI - dh-issue- #433
- 🐛:  ***Xử lý lỗi trùng chẩn đoán, điều kiện kiểm tra cùng nếu chẩn đoán phụ có chứa tên chẩn đoán chính, và phải có dấu ; mới tính là trùng.***
- ![](https://live.staticflickr.com/65535/54728172044_e584e921cc_b.jpg) ![](https://live.staticflickr.com/65535/54727946691_4522f6c142_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/433

## [v.3.25.0818.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508181-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Chỉnh lỗi in và không tạo xml130 khi in phiếu 01.*** ![](https://live.staticflickr.com/65535/54727146322_cf4c0d193f_b.jpg) ![](https://live.staticflickr.com/65535/54728204079_cb709999f1_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508180-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi khi in và xuất XML130.***
- ![](https://live.staticflickr.com/65535/54728056553_491beb41f0_b.jpg)![](https://live.staticflickr.com/65535/54728071699_5f7318fcaf_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0815.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508152-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer In Toa thuốc + Mẫu BHYT không xuất được XML 4750
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/429

![](https://i.vgy.me/XwJx38.png)

## [v.3.25.0815.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508151-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Không mở khóa chứng từ được.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/447

![](https://i.vgy.me/RNTGsO.gif)

## [v.3.25.0815.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lấy số lẻ theo option cấu hình làm tròn số lẻ riêng cho nhà thuốc sử dụng HDDT VAT MTT, Bổ sung thông tin CCCD và QHNS lên Form lập hoá đơn nhà thuốc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/391
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/339

- Bổ sung thông tin CCCD và QHNS lên Form lập hoá đơn nhà thuốc [YEUCAU/issues/339](https://i.dh-his.com/hdhiswork/YEUCAU/issues/339)

- Mô tả : [BO_SUNG_THONG_TIN_CCCD_VA_QHNS_CHO_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_THONG_TIN_CCCD_VA_QHNS_CHO_HDDT.md)

- Lấy số lẻ theo option cấu hình làm tròn số lẻ riêng cho nhà thuốc sử dụng HDDT VAT MTT [YEUCAU/issues/391](https://i.dh-his.com/hdhiswork/YEUCAU/issues/391)

![](https://i.vgy.me/OEEx6G.png)

## [v.3.25.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Fees/Printer: Bổ sung cấu hình số lẻ cho hóa đơn GTGT MTT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/391

![](https://i.vgy.me/r9L5k6.png)

## [v.3.25.0807.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508070-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Xuất XML2 với số lượng 3 chữ số thập phân.***
- ![](https://live.staticflickr.com/65535/54704797211_8d893a2d41_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0806.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508064-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508064-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508064-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi in phiếu 01.*** ![](https://live.staticflickr.com/65535/54703854555_cc22e82e9a_b.jpg)![](https://live.staticflickr.com/65535/54702687517_897844de63_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0806.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508063-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508063-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508063-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi code không cập nhật được xml.***![](https://live.staticflickr.com/65535/54703098515_0557950e96_b.jpg) ![](https://live.staticflickr.com/65535/54702968608_51f46006dc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0806.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508062-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi code không cập nhật được xml.***![](https://live.staticflickr.com/65535/54703098515_0557950e96_b.jpg) ![](https://live.staticflickr.com/65535/54702968608_51f46006dc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0806.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508061-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Tăng số chữ số làm tròn đối với tiền thuốc, vtyt lên 3 con số.*** ![](https://live.staticflickr.com/65535/54698688405_7329156e63_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0806.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508060-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi code không cập nhật được xml.***![](https://live.staticflickr.com/65535/54703098515_0557950e96_b.jpg) ![](https://live.staticflickr.com/65535/54702968608_51f46006dc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0801.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508011-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lấy sai thông tin đơn vị khi sử dụng Hoá đơn VAT MTT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

- Không có tên đơn vị
![](https://i.vgy.me/BYoCVG.png)

- Có tên đơn vị
![](https://i.vgy.me/o0bOQA.png)

## [v.3.25.0801.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32508010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không thể hiện chi tiết theo mặt hàng khi lập hoá đơn nhà thuốc Hoá đơn VNPT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/292

![](https://i.vgy.me/SQBrcj.png)

## [v.3.25.0729.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507292-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Prescription in bảng kê 01KCB tại Prescription XML4210 và 4750 mã bệnh chính lại đem qua cột mã bệnh khác #418
	- Cập nhật printer
	- mở khóa
	![](https://i.vgy.me/iSD27k.png)

	- In phiếu:
	![](https://i.vgy.me/bNDFg8.png)

	- Report
	![](https://i.vgy.me/tjWBj2.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/418

## [v.3.25.0729.1]()
- 🐛: Lỗi - Prescription in bảng kê 01KCB tại Prescription XML4210 và 4750 mã bệnh chính lại đem qua cột mã bệnh khác #418
	- Cập nhật printer
	- mở khóa
	![](https://i.vgy.me/iSD27k.png)

	- In phiếu:
	![](https://i.vgy.me/bNDFg8.png)

	- Report
	![](https://i.vgy.me/tjWBj2.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/418
<<<<<<< HEAD

## [v.3.25.0729.0]()
- 🐛: Lỗi - Prescription in bảng kê 01KCB tại Prescription XML4210 và 4750 mã bệnh chính lại đem qua cột mã bệnh khác #418
	- Cập nhật printer
	- mở khóa
	![](https://i.vgy.me/iSD27k.png)

	- In phiếu:
	![](https://i.vgy.me/bNDFg8.png)

	- Report
	![](https://i.vgy.me/tjWBj2.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/418
=======

## [v.3.25.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không sử dụng được Nút Lập và in hoá đơn điện tử khi lập hoá đơn tại Printer HDDT VAT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

![](https://i.vgy.me/17P68v.png)

## [v.3.25.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ điều chỉnh/thay thế HĐĐT đối với Hóa đơn điện tử - VAT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/283

- Cập nhật bổ sung tổng tiền thuế khi lập HDDT VAT
![](https://i.vgy.me/yJKygB.png)

## [v.3.25.0722.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: BV Thanh Bình - Printer không in được bảng kê (Bác sĩ chưa xác nhận kết thúc khám, không thể in phiếu!)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/415

![](https://live.staticflickr.com/65535/54670679749_c061b6616a_b.jpg)
![](https://live.staticflickr.com/65535/54670441796_957e1cc63c_b.jpg)

## [v.3.25.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507211-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: BV Tâm Phúc: Printer báo cáo Kê toa theo đối tượng -> Theo sản phẩm thống kê sai chi phí
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/417

![](https://live.staticflickr.com/65535/54668332096_cece00b18c_b.jpg)
![](https://live.staticflickr.com/65535/54668571864_6ddd7c6c1d_b.jpg)

## [v.3.25.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Cập nhật đối tượng chưa đúng khi bệnh nhân BANT (theo ngày, theo đợt) có hiệu chỉnh thông tin
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/409

- Fix Load sai thông tin madt đối với BANT quyết toán theo đợt.
- Đối với BANT ngày => psdangky.madt. BANT đợt => bnnoitru.madt

![](https://live.staticflickr.com/65535/54667419307_ab069685da_b.jpg)
![](https://live.staticflickr.com/65535/54668474398_3d240486c3_b.jpg)

## [v.3.25.0718.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer nút In Toa thuốc + Mẫu BHYT (In phiếu 01KCB) không set được trạng thái dain bảng psdangky
![](https://i.vgy.me/E1ooQf.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/416

## [v.3.25.0717.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer nút In Toa thuốc + Mẫu BHYT (In phiếu 01KCB) không set được trạng thái dain bảng psdangky #416
![](https://i.vgy.me/6kQULA.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/416

## [v.3.25.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507140-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507140-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Printer: Mở chức năng hóa đơn điện tử cho BỆNH VIỆN ĐA KHOA SỐ 10 - YEUCAU - dh-issue- #366
- ✨:  ***Bổ sung theo yêu cầu và biên bản họp tuần.*** ![](https://live.staticflickr.com/65535/54653392961_c3b34ef161_c.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/366

## [v.3.25.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507130-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
![](https://live.staticflickr.com/65535/54648317038_e8184fcbfd_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0712.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507120-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
![](https://live.staticflickr.com/65535/54648317038_e8184fcbfd_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0711.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	+ Cập nhật script:
	![](https://i.vgy.me/vTbckx.png)

	+ Điều chỉnh tham số tính vượt ngưỡng theo thành tiền bhyt
	![](https://i.vgy.me/UVDU74.png)
	![](https://i.vgy.me/kWYtHU.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294
<<<<<<< HEAD

## [v.3.25.0711.0]()
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	+ Cập nhật script:
	![](https://i.vgy.me/vTbckx.png)

	+ Điều chỉnh tham số tính vượt ngưỡng theo thành tiền bhyt
	![](https://i.vgy.me/UVDU74.png)
	![](https://i.vgy.me/kWYtHU.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294
=======

## [v.3.25.0708.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507081-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Printer: Mở chức năng hóa đơn điện tử cho KHOA SỨC KHỎE SINH SẢN -TT KIỂM SOÁT BỆNH TẬT TP CẦN THƠ - YEUCAU - dh-issue- #333
- ✨:  ***Bổ sung chức năng hddt đối với mã 92000-001.*** ![](https://live.staticflickr.com/65535/54639880067_733439e5a9_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/333

## [v.3.25.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Printer: Mở chức năng hóa đơn điện tử cho KHOA SỨC KHỎE SINH SẢN -TT KIỂM SOÁT BỆNH TẬT TP CẦN THƠ - YEUCAU - dh-issue- #333
- ✨:  ***Bổ sung chức năng hddt đối với mã 92000-001.*** ![](https://live.staticflickr.com/65535/54639880067_733439e5a9_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/333

## [v.3.25.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Printer không cho in phiếu 01KCB ***In Toa thuốc + Mẫu BHYT*** nếu Prescription Chưa xác nhận kết thúc khám #280
	- Cập nhật:
	- Tham số: xacnhanketthuckham = 1 và đã xác nhận kết thúc khám mới in phiếu được
	![](https://i.vgy.me/3pk07N.png)
	![](https://i.vgy.me/VJM7SO.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/280

## [v.3.25.0702.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32507020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Printer Tách Phiếu thu đối với hàng tiện ích và Thuốc tại chức năng In toa nội trú
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/309

![](https://live.staticflickr.com/65535/54626910962_75052defb0_b.jpg)

## [v.3.25.0623.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung nghiệp vụ mới đối với Hóa đơn điện tử - VAT (BV SỐ 10)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/248

- Bổ sung cho phép chỉnh và thay thế hoá đơn khi lưu.
- Bổ sung không cho xoá khi phiếu thu đã lập hoá đơn điện tử.

![](https://live.staticflickr.com/65535/54607136782_a3ef52f6ee_b.jpg)

## [v.3.25.0620.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Tim Mạch CT: Thủ thuật đã lập phiếu in bảng kê báo chưa thực hiện #358
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/358

## [v.3.25.0605.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506051-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án ngoại trú thanh toán theo ngày (BV Thốt Nốt)
![](https://upanh.tv/image/PgManager-qe337kq2uC.e4Nxn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/346

## [v.3.25.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32506050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Printer Tách Phiếu thu đối với hàng tiện ích và Thuốc ra 2 phiếu thu riêng Tại nút In Toa thuốc + Mẫu BHYT tại Printer
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/289

![](https://live.staticflickr.com/65535/54567461097_58e3c1ac66_b.jpg)

## [v.3.25.0531.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505311-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Lập hóa đơn điện tử theo cấu hình riêng. - YEUCAU - dh-issue- #278
- ✨:  ***Bổ sung cấu trúc hỗ trợ cấu hình chức năng HDDT-MTT đối với kết nối VNPT.*** ![](https://live.staticflickr.com/65535/54557366089_8f19334b14_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/278

## [v.3.25.0531.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505310-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Lập hóa đơn điện tử theo cấu hình riêng. - YEUCAU - dh-issue- #278
- ✨:  ***Bổ sung cấu trúc hỗ trợ cấu hình chức năng HDDT-MTT đối với kết nối VNPT.*** ![](https://live.staticflickr.com/65535/54554444097_c4b438bd88_b.jpg)![](https://live.staticflickr.com/65535/54555659210_389ba462ea_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/278

## [v.3.25.0530.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung cấu hình gen QR theo từng đối tác riêng. - YEUCAU - dh-issue- #228
- ✨:  ***Chỉnh lỗi không lấy được QRSacombank theo chuẩn VietQR.*** ![](https://live.staticflickr.com/65535/54555615049_42d225d6f0_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/228

## [v.3.25.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Mất toa trả nhà thuốc khi chỉnh toa trả
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/321


- Fix sai kyhieu khi chỉnh toa bệnh nhân trả khám bệnh nhà thuốc 
![](https://i.ibb.co/CsB020Mx/Ct-DGS5-UZz2.png)

## [v.3.25.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung cấu hình gen QR theo từng đối tác riêng. - YEUCAU - dh-issue- #228
- ✨:  ***Bổ sung sinh QR đối với đối tác HDBank, Sacombank theo chuẩn VietQR.*** ![](https://live.staticflickr.com/65535/54532084678_8e20e46734_b.jpg)![](https://live.staticflickr.com/65535/54530964757_9b3ef7c2c2_b.jpg)![](https://live.staticflickr.com/65535/54532087503_431061ec99_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/228

## [v.3.25.0517.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505171-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Xử lý XML03.*** 
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì t_trantt = 18.000.000***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì vẫn tính THANH_TIEN_BH = SO_LUONG * DON_GlA_BH * TYLE_TT_DV/100 * TYLE_TT_BH/100.***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì tyle_tt_bh = 100.***
- ![](https://live.staticflickr.com/65535/54525106753_40e000f815_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0517.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505170-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Bệnh nhân in không lấy thuốc không in bảng kê (BV Đông Hải) - LOI - dh-issue- #291
- 🐛:  ***Xử lý không phát sinh XML4750 khi Không lấy thuốc - Không in phiếu 01.*** ![](https://live.staticflickr.com/65535/54525170670_bdfa1a5a11_b.jpg) ![](https://live.staticflickr.com/65535/54524821906_04d40a2f52_b.jpg) ![](https://live.staticflickr.com/65535/54524802476_6b6f3e4887_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/291

## [v.3.25.0508.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505081-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Thống nhất cách in phiếu thu tự thiết kế theo tham số - YEUCAU - dh-issue- #203 
- ✨:  ***Mở rộng tham số sdmauphieuthu: (5: in phiếu thu tự thiết kế có thông tin thanh toán QRCode, xem trước in , 6: in phiếu thu tự thiết kế có thông tin thanh toán QRCode, in trực tiếp).*** ![](https://i.imgur.com/YtX5kKA.png)
- ✨: Mẫu tự thiết kế: [Tải về](https://gofile.me/78TQg/Abkw5lw4W) ![](https://i.imgur.com/Hgn0auR.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/203

## [v.3.25.0508.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Thống nhất cách in phiếu thu tự thiết kế theo tham số - YEUCAU - dh-issue- #203 
- ✨:  ***Mở rộng tham số sdmauphieuthu: (5: in phiếu thu tự thiết kế có thông tin thanh toán QRCode, xem trước in , 6: in phiếu thu tự thiết kế có thông tin thanh toán QRCode, in trực tiếp).*** ![](https://i.imgur.com/YtX5kKA.png)
- ✨: Mẫu tự thiết kế: [Tải về](https://gofile.me/78TQg/Abkw5lw4W) ![](https://i.imgur.com/Hgn0auR.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/20

## [v.3.25.0505.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xử lý không cho in phiếu đối với BN xử trí nhập viện 
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/13

- Bổ sung option
![](https://i.imgur.com/QPQgcc9.png)

- Chặn
![](https://i.imgur.com/SvtKRWq.png)

- Cảnh báo
![](https://i.imgur.com/uA2PtpX.png)

## [v.3.25.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32505050-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/NG1PhhF.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0429.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Tim Mạch: Printer mới không in được toa thuốc có số lượng khi bệnh nhân không lấy thuốc
![](https://i.imgur.com/CTj9xQS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/264

## [v.3.25.0423.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504232-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV QDY CT: Lỗi bảng kê 6556 khi bệnh nhân có CLS thanh BHYT có check lấy giá DV #250
	+ Cập nhật:
		![](https://i.imgur.com/JSJOZDi.png)
		![](https://i.imgur.com/CEZ5nDy.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/250
<<<<<<< HEAD

## [v.3.25.0423.1]()
- 🐛: Lỗi - BV QDY CT: Lỗi bảng kê 6556 khi bệnh nhân có CLS thanh BHYT có check lấy giá DV #250
	+ Cập nhật:
		![](https://i.imgur.com/JSJOZDi.png)
		![](https://i.imgur.com/CEZ5nDy.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/250

## [v.3.25.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504221-NasDHSolutions.json)</sup></sup></sub>

- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0422.0]()

- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0421.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 4750, C79, 21 khi bệnh nhân có CLS thanh BHYT có check lấy giá DV.
![](https://i.imgur.com/MBKgtk5.png)
![](https://i.imgur.com/XqiI8g0.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/249

## [v.3.25.0416.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504162-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung para QR cho phiếu thu nhà thuốc - YEUCAU - dh-issue- #190
- ✨:  ***Bổ sung thông tin thanh toán QR trên phiếu thu Nhà thuốc.*** ![](https://i.imgur.com/U5cpCMP.png) ![](https://i.imgur.com/P1E4Lie.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/190

## [v.3.25.0416.1]()
- ✨:  Yêu cầu - Bổ sung para QR cho phiếu thu nhà thuốc - YEUCAU - dh-issue- #190
- ✨:  ***Bổ sung thông tin thanh toán QR trên phiếu thu Nhà thuốc.*** ![](https://i.imgur.com/U5cpCMP.png) ![](https://i.imgur.com/P1E4Lie.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/190

## [v.3.25.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Không hiển thị mã YHCT trong mẫu 01/KBCB (TTYT H. Phước Long BLI)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/226

- Thêm mã YHCT vào mã chẩn đoán phụ theo tuỳ chọn 6556.
![](https://i.imgur.com/UDWY42x.png)
![](https://i.imgur.com/CGEaKPs.png)

## [v.3.25.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Prescription cho xử trí lập BANT theo đợt và chuyển chi phí vào Bệnh án ngoại trú nếu có toa và cls.
- ✨: Tại form [In phiếu]: Kiểm tra nếu người bệnh BHYT đã có lập bệnh án ngoại trú thì KHÔNG CHO PHÉP in phiếu 01/6556 trên các chi phí đã phát sinh tại khám ngoại trú. 
- 🐛: Bổ sung Chỉ áp dụng chặn và cảnh báo đối với Bệnh án ngoại trú quyết toán cuối đợt (bnnoitru.bant = 0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/136

## [v.3.25.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504140-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lệch MA_LOAI_KCB trên XML4750 giữa Admin và Reports (Sai do xuất XML130 khi in phiếu 01).
![](https://i.imgur.com/bngZQpM.png)
![](https://i.imgur.com/QEAxO9V.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/227

## [v.3.25.0410.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504100-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Form Hóa đơn điện tử hiển thị đúng kho - YEUCAU - dh-issue- #164
- ✨:  ***Mở rộng tất cả hóa đơn điện tử chỉ lấy chứng từ theo kho trong phần cấu hình máy.*** ![](https://i.imgur.com/ivZjcL0.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/164

## [v.3.25.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer: Bổ sung chức năng tự thiết kế cho mẫu xuất bán lẻ (BV Tam Nông)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/170

![](https://i.imgur.com/VcN3dTV.png)

## [v.3.25.0408.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32504080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Prescription cho xử trí lập BANT theo đợt và chuyển chi phí vào Bệnh án ngoại trú nếu có toa và cls
- Cập nhật theo mô tả
![](https://i.imgur.com/Xd6bMiL.png)
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/Benh-an-ngoai-tru-BHYT.md
![](https://i.imgur.com/biAi8hg.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/136

## [v.3.25.0322.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503220-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - PRINTER - Không hiển thị tên BN in phiếu 01 khi Trạng thái khambenh.dakham =3 - LOI - dh-issue- #153
- 🐛:  ***Xử lý lấy thêm những bệnh nhân CK+CLS chỉ có toa mua ngoài (không toa BHYT) vào danh sách CK+CLS.*** ![](https://i.imgur.com/vfrh4xE.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/153#issuecomment-3773

## [v.3.25.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer (thuốc có check tiện ích) khi chọn không lấy thuốc, không có tác dụng đối với bệnh nhân nội trú đã xử trí xuất viện
![](https://i.imgur.com/TbDP8BI.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/138

## [v.3.25.0313.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bắt buộc nhập CCCD đối với đối tượng Khám sức khỏe (BV Thanh Bình)
- Cập nhật theo mô tả
![](https://i.imgur.com/LmAEkAd.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/82

## [v.3.25.0312.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bắt buộc nhập CCCD đối với đối tượng Khám sức khỏe (BV Thanh Bình)
- Cập nhật theo mô tả: Khi Click Lưu, dựa vào madt kiểm tra bảng current.dmdoituong.
	Nếu `current.dmdoituong.cccd_required == 0 `=> Cho phép lưu lại bình thường
	Nếu `current.dmdoituong.cccd_required == 1 ` và `txtCMND.text == ''` => Cảnh báo bắt buộc nhập căn cước công dân, không cho lưu lại.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/82

## [v.3.25.0307.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503071-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - PRINTER - BN có chi phí Thu phí đã thu tiền - nhưng không in được phiếu 01 - LOI - dh-issue- #120
- 🐛:  ***Xử lý lỗi khi có miễn giảm cận lâm sàng, dẫn đến không in phiếu 01.*** ![](https://i.imgur.com/FD3goVd.png)![](https://i.imgur.com/AL6CEGn.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/120

## [v.3.25.0307.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503070-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Đông Tây: Không mở khóa và phục hồi được toa mua ngoài không lấy thuốc
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/96

![](https://i.imgur.com/vfO5zsx.png)
![](https://i.imgur.com/hll30UC.png)

## [v.3.25.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32503030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: Phần mềm Printer và Fees không ẩn danh sách quyển Biên lai (gọi chung các quyển thu phí) đã ngưng sử dụng - LOI - dh-issue- #112
- 🐛:  ***Xử lý loại bỏ những quyển hóa đơn ngưng sử dụng (sudung=1).*** ![](https://i.imgur.com/8kM1fHF.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/112

## [v.3.25.0228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Đông Tây: Không mở khóa và phục hồi được toa mua ngoài không lấy thuốc
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/96

![](https://i.imgur.com/zqmFXvt.png)

## [v.3.25.0228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ràng buộc số điện thoại bệnh nhân Form hiệu chỉnh thông tin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/74

![](https://i.imgur.com/NwmUWj2.png)

## [v.3.25.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - XML4 - DON_VI_DO: Đơn vị đo % không hiển thị - LOI - dh-issue- #76
- 🐛: ***Chỉnh lỗi mất XML04.DON_VI_DO, những hồ sơ đã ghi nhận sai phải thực hiện đối soát lại. Cập nhật hồ sơ khi in phiếu 01 thông tin lỗi DON_VI_DO.*** ![](https://i.imgur.com/8JNfwKW.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/76

## [v.3.25.0220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502200-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Tách nguồn quản lý thuốc BV Phụ sản - fix lỗi Bảng kê tổng hợp chưa lọc được tiện ích
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

![](https://i.imgur.com/UYu0bIX.gif)

## [v.3.25.0218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502180-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Tách nguồn quản lý thuốc BV Phụ sản - Bổ sung control lọc hàng hoá tiện ích trên các báo cáo 
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

- [x] 1. Bảng kê-> Kê Toa theo Bác sĩ (Theo sản phẩm)

![](https://i.imgur.com/0YuwuRp.png)

- [x] 2. Bảng kê-> Kê xuất bán lẻ (tab Theo sản phẩm)

![](https://i.imgur.com/tnB9Nfy.png)

- [x] 3. Bảng kê-> Kê bệnh nhân trả (Theo sản phẩm)

![](https://i.imgur.com/c74VbLw.png)

- [x] 4. Bảng kê-> Kê theo đối tượng (Theo sản phẩm)

![](https://i.imgur.com/2rGWpiX.png)

- [x] 5. Bảng kê-> Kê Toa tổng hợp (Theo sản phẩm)

![](https://i.imgur.com/ilnFGNe.png)

## [v.3.25.0212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - in toa thuốc bệnh nhân ngoại trú (BV YHCT TPCT)
![](https://i.imgur.com/huytBU1.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/61

## [v.3.25.0207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502070-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - HIS không cập nhật được trạng thái thanh toán QR của nhà thuốc. - (dh-issue/LOI/#57)
- 🐛: ***Chỉnh lỗi thêm phần in toa thuốc từ phòng khám*** ![](https://i.imgur.com/zgbQQtV.png) ![](https://i.imgur.com/xeDfMsQ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/57

## [v.3.25.0206.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện kết nối QR (HD Bank) - BV Cù Lao Minh - (dh-issue/YEUCAU/#32)
- ✨: Bổ thanh PrivateCode: `thanhtoanqr`, ![](https://i.imgur.com/UpTWyVA.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/32

## [v.3.25.0206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32502060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - HIS không cập nhật được trạng thái thanh toán QR của nhà thuốc. - (dh-issue/LOI/#57)
- 🐛: Thay đổi cách cập nhật QRID tạm, nếu có mã tạm trước sẽ lấy mã đó cập nhật các mặt hàng còn lại, ngược lại sẽ tạo qrid mới để cập nhật. Thêm điều kiện chỉ cập nhật khi qrid trong database là tạm hoặc rỗng. ![](https://i.imgur.com/pQQaIA2.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/57

## [v.3.25.0121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501210-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Tách nguồn quản lý thuốc BV Phụ sản - Hỗ trợ lọc và in phiếu thu và phiếu xuất kho riêng cho hàng hoá tiện ích
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

- Hỗ trợ lọc theo mặt hàng tiện ích

![](https://i.imgur.com/eJZ0E9d.gif)

- Tách riêng in hàng hoá tiện ích

![](https://i.imgur.com/QXowNQU.png)

![](https://i.imgur.com/G2A2cP0.png)

![](https://i.imgur.com/lHQhCvl.png)

## [v.3.25.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hiển thị màn hình QR cho chức năng xuất bán lẻ nhà thuốc. - (dh-issue/YEUCAU/#29)
- ✨: Chỉnh lỗi không thể hiện ngày sinh trên màn hình QR. ![](https://i.imgur.com/dOVYf6U.png) ![](https://i.imgur.com/E0tIJV8.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/29

## [v.3.25.0119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hiển thị màn hình QR cho chức năng xuất bán lẻ nhà thuốc. - (dh-issue/YEUCAU/#29)
- ✨: ***Bổ sung chức năng sinh cấu hình sử dụng QRCode trên chức năng xuất bán lẻ, thiết kế riêng cho Khoa dược và Nhà thuốc.*** ![](https://i.imgur.com/ku6BAW5.png) ![](https://i.imgur.com/kVtRSxt.png)
- ✨: ***Bổ sung chức năng sinh QRCode khi in phiếu thu tại chức năng xuất bán lẻ.*** ![](https://i.imgur.com/ApJTVc2.png) ![](https://i.imgur.com/FLo9SUp.png)
- ✨: ***Bổ sung chức năng sinh QRCode ra màn hình phụ thứ 2 trên chức năng xuất bán lẻ.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/29

## [v.3.25.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Bảng kê 6556 lấy tên bệnh chính bị sai khi bệnh nhân khám nhiều phòng và có phòng có chẩn đoán YHCT - (dh-issue/LOI/#12) ![](https://i.imgur.com/aZMy9Ys.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/12

## [v.3.25.0108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Bảng kê 6556 lấy tên bệnh chính bị sai khi bệnh nhân khám nhiều phòng và có phòng có chẩn đoán YHCT
- 🐛: ***Không phải lỗi:*** `Thiết kế bảng kê 6556 bệnh chính lấy para TEN_BENH chỉ lấy tên bệnh ICD 10 nhưng phần mềm lấy tên bệnh có YHCT` phụ thuộc vào tham số `xml421yhct` 
- ✨: ***Xử lý thêm để không trùng do tham số xml421yhct***: `Thiết kế bảng kê 6556 bệnh chính lấy para TEN_BENH_CO_YHCT bị trùng tên bệnh YHCT` ![](https://i.imgur.com/1vH33GU.png)
- ✨: ***Xử lý không ghép tên YHCT vào tham số TEN_BENH_CO_YHCT theo phòng khám*** ![](https://i.imgur.com/zssaJHE.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/12

## [v.3.25.0104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32501040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình khu vực.
![](https://i.imgur.com/wyLjxMx.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.24.1227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1227.0]()
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1218.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412181-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lấy giá BH làm giá BV 
- 🐛: ***Chỉnh lỗi lấy sai giá BV*** 
![](https://i.imgur.com/KViBEGt.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/96

## [v.3.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lấy giá BH làm giá BV 
- 🐛: ***Chỉnh lỗi lấy sai giá BV*** ![](https://i.imgur.com/KViBEGt.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/96

## [v.3.24.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Bảng kê 6556 lấy luôn chi phí không thanh toán BHYT (BV Tâm Phúc) ![](https://i.imgur.com/uZC9CBA.png)
- ☑: https://github.com/dhhiswork/Loi/issues/88

## [v.3.24.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- ✨: ***Bổ sung cấu hình cho phép Phát file âm thanh khi chọn chức năng mời nhận thuốc*** ![](https://i.imgur.com/L9WNQGy.png) ![](https://i.imgur.com/LD5Oriw.png)
- ✨: Có thể sử dụng các công cụ sau để tạo tệp tin mp3: https://j2team.dev/tools/text-to-speech (có app cho window), https://tts.klmedia.vn/
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.3.24.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc ![](https://i.imgur.com/c3KsZuM.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.3.24.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV QDY CT: Printer in không lấy thuốc không hiện thông báo in phiếu, trạng thái dain có lúc = 2 (không hiện thông báo in phiếu), có lúc = 3 (có hiện thông báo có in phiếu không bấm bỏ qua), ... ·
- 🐛: Bổ sung chức năng ghi nhật ký đối Khi in BN không ký tên, Không lấy thuốc không in phiếu ![](https://i.imgur.com/aP7DfkT.png)
- ☑: https://github.com/dhhiswork/Loi/issues/33#issuecomment-2539577215

## [v.3.24.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin bệnh nhân trên Admin, Register, Prescription, Printer, hiệu chỉnh thông tin BANT không cập nhật lại trạng thái tuyenxml từ 1 thành 0 khi đổi BV cấp thẻ trong psdangky, bnnoitru -> khi in bảng kê bị sai trang thái tuyến (trái tuyến) đúng là thông tuyến.
![](https://i.imgur.com/PCmnZNx.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412060-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: TYT Long Hưng: Phần mềm in bảng kê khi chưa đủ thời gian tối thiểu in phiếu ![](https://i.imgur.com/kgGb7vX.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/74

## [v.3.24.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- 🐛: Mở chức năng thể hiện tivi đối với `mabvbh: 60152`
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.3.24.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32412030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng mở QRCODE đối với 92014, 60152
- ☑: https://github.com/dhhiswork/YeuCau/issues/2

## [v.3.24.1129.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm cách nhập Hộ chiếu mẫu mới gồm 1 chữ cái + 8 số (hiện tại phần mềm chưa cho nhập)
- 🐛: Cho phép nhập thêm dạng hộ chiếu 9 ký tự (1 chữ, 8 số) ![](https://i.imgur.com/FIXDzaJ.png) ![](https://i.imgur.com/PsbqqQY.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/28

## [v.3.24.1128.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411283-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Test: Prescription In không lấy thuốc và In bệnh nhân không ký tên không lấy được XML130 lên Reports và XML4750 lên Admin, in ngày cũ phần mềm ghi nhận ngày in là ngày hiện tại
- 🐛: Thêm chức năng cập nhật giờ kết thúc khi Không lấy thuốc khác ngày. ![](https://i.imgur.com/1J5tkbS.png) ![](https://i.imgur.com/GQ04rGl.png) ![](https://i.imgur.com/oSjWSEH.png)
- ☑: https://github.com/dhhiswork/Loi/issues/55

## [v.3.24.1128.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411282-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Test: Prescription chỉnh toa thuốc phần mềm tự ghi nhận trạng thái tái khám
- ✨: Loại bỏ chức năng hẹn thanh toán (taikham) khi thực hiện thao tác in phiếu, không lấy thuốc ![](https://i.imgur.com/MijYnf7.png) ![](https://i.imgur.com/8SUPv9o.png)
- ☑: https://github.com/dhhiswork/Loi/issues/53

## [v.3.24.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411281-NasDHSolutions.json)</sup></sup></sub>
- ✨: - 🐛: Lỗi - Admin load sai danh sách đối tượng KHÔNG BHYT
- 🐛: Chỉnh lỗi ghi nhận sai giá trị XML01.T_TONGCHI_BH khi tạo XML4750 (những trường hợp có PHAM_VI=2). Những trường hợp đã ghi nhận sai phải dùng Chức năng đối soát, nếu không có hồ sơ đối soát phải dùng module mới để in lại phiếu 01.
- ![](https://i.imgur.com/KIRuxe5.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/27

## [v.3.24.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register, Prescription không nhập được cân nặng với 4 kí tự
- 🐛: Kiểm tra cân nặng vượt quá 200 thì cảnh báo
![](https://i.imgur.com/El7nflk.png)
- ☑: https://github.com/dhhiswork/Loi/issues/35

## [v.3.24.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BỔ SUNG NGÀY CẤP - NƠI CẤP CỦA CMND TRONG FROM HIỆU CHỈNH THÔNG TIN
![](https://i.imgur.com/pR3bRVS.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/18
<<<<<<< HEAD

## [v.3.24.1127.0]()
- ✨: Yêu cầu - BỔ SUNG NGÀY CẤP - NƠI CẤP CỦA CMND TRONG FROM HIỆU CHỈNH THÔNG TIN
![](https://i.imgur.com/pR3bRVS.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/18
=======

## [v.3.24.1125.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411252-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PRINTER IN PHIẾU 01 KHÔNG HIỂN THỊ HỌ TÊN NGƯỜI LẬP BẢNG KÊ
- 🐛: Chỉnh lỗi in lần đầu thiếu tên người in phiếu. ![](https://i.imgur.com/zb55LKA.png)
- ☑: https://github.com/dhhiswork/Loi/issues/34

## [v.3.24.1125.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer In tem xuất bản lẻ và in tem trong phần In phiếu KCB thêm para cột số lượng
- 🐛: Chỉnh lỗi mất tên hàng hóa khi in tem ![](https://i.imgur.com/aRol7XC.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/8

## [v.3.24.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer In tem xuất bản lẻ và in tem trong phần In phiếu KCB thêm para cột số lượng
- 🐛: Bổ sung các para vào tem toa thuốc (soluong, soluongstr,dvt) ![](https://i.imgur.com/49MB8GW.png) ![](https://i.imgur.com/Lke5Q08.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/8

## [v.3.24.1119.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411192-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Trường XML1.MA_BENH_YHCT không lấy được mã yhct đã chỉ định (BV Hồng Ngự) ![](https://i.imgur.com/USUxBqr.png)
- ☑: https://github.com/dhhiswork/Loi/issues/14

## [v.3.24.1119.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411191-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Trường XML1.MA_BENH_YHCT không lấy được mã yhct đã chỉ định (BV Hồng Ngự)
- ☑ : https://github.com/dhhiswork/Loi/issues/14

## [v.3.24.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **Lỗi - Bảng kê 6556 hiển thị VTYT kèm theo bằng tên cận lâm sàng** ![](https://i.imgur.com/F638XwF.png)
- ☑: https://github.com/dhhiswork/Loi/issues/7

## [v.3.24.1118.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411184-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411184-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411184-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật chức năng thể hiện QR Nhà thuốc bị chậm (cập nhật SQL để cập nhật giá trị QRID lại, để tốc độ nhanh hơn)

## [v.3.24.1118.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411183-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411183-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411183-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật chức năng thể hiện QR Nhà thuốc bị chậm (cập nhật SQL để cập nhật giá trị QRID lại, để tốc độ nhanh hơn)

## [v.3.24.1118.2]()
- 🐛: Cập nhật chức năng thể hiện QR Nhà thuốc bị chậm (cập nhật SQL để cập nhật giá trị QRID lại, để tốc độ nhanh hơn)

## [v.3.24.1118.1]()
- 🐛: Cập nhật chức năng thể hiện QR Nhà thuốc bị chậm (cập nhật SQL để cập nhật giá trị QRID lại, để tốc độ nhanh hơn)

## [v.3.24.1118.0]()
- 🐛: Cập nhật chức năng thể hiện QR Nhà thuốc bị chậm (cập nhật SQL để cập nhật giá trị QRID lại, để tốc độ nhanh hơn)

## [v.3.24.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411140-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411140-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **💼**: **_Lỗi - Không hiên thị tên BYT trên mẫu 19_**
- 🐛: ***Chỉnh lỗi không ghi nhận mahh khi lưu trữ hồ sơ XML4750 trên XML02,XML03***. Trường hợp những hồ sơ chưa lưu được mahh, thì thực hiện chức năng kiểm tra hồ sơ giữa 4210 và 4750 để cập nhật lại.
- ![](https://i.imgur.com/SJoH7Ap.png) ![](https://i.imgur.com/oBRMKPJ.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/38

## [v.3.24.1107.2]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411072-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411072-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalPrinterexe%2F32411072-NasDHSolutions.json)</sup></sup></sub>
Push lại lần 2
- 🐛: Fix lỗi khi đăng ký không nhập ngày chứng nhận lao nhưng vào hiệu chỉnh thông tin lại thấy có ghi nhận
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1107.1]()
- 🐛: Fix lỗi khi đăng ký không nhập ngày chứng nhận lao nhưng vào hiệu chỉnh thông tin lại thấy có ghi nhận
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1107.0]()
- 🐛: Fix lỗi khi đăng ký không nhập ngày chứng nhận lao nhưng vào hiệu chỉnh thông tin lại thấy có ghi nhận 
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1022.1]()
- 🐛: Lỗi - Giao diện che khuất thông tin trên Form chỉnh thông tin bệnh nhân ngoại trú
![](https://i.imgur.com/lwbarva.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/717

## [v.3.24.1022.0]()
- 🐛: **💼**: **_Lỗi - Bảng kê 6556 hiển thị chi phí ngoài BHYT_**
- 🐛: ***Chỉnh lỗi số bản in tách trang in không theo cấu hình*** ![](https://i.imgur.com/jw8OaFU.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/175

## [v.3.24.1021.0]()
- ✨: `--- 🐛: **💼**: **_Lỗi - Phần mềm xuất XML 4750 sai mã bệnh chính và mã bệnh kèm theo khi bệnh nhân khám nhiều phòng_**
- 🐛: ***Chỉnh lỗi khi in phiếu 01 không sinh đúng dữ liệu XML4750 và chẩn đoán bị sai*** ![](https://i.imgur.com/cRXTjTR.png) ![](https://i.imgur.com/mQ29Ykw.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/174

## [v.3.24.1018.1]()
- ✨: `--- 🐛: **💼**: **_Lỗi - Phần mềm xuất XML 4750 sai mã bệnh chính và mã bệnh kèm theo khi bệnh nhân khám nhiều phòng_**
- 🐛: ***Chỉnh lỗi khi in phiếu 01 không sinh đúng dữ liệu XML4750 và chẩn đoán bị sai*** ![](https://i.imgur.com/cRXTjTR.png) ![](https://i.imgur.com/mQ29Ykw.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/174

## [v.3.24.1018.0]()
- ✨: `--- 🐛: **💼**: **_Lỗi - Phần mềm xuất XML 4750 sai mã bệnh chính và mã bệnh kèm theo khi bệnh nhân khám nhiều phòng_**
- 🐛: ***Chỉnh lỗi khi in phiếu 01 không sinh đúng dữ liệu XML4750*** ![](https://i.imgur.com/r4t57mw.png) ![](https://i.imgur.com/pJdvSHb.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/174

## [v.3.24.1015.2]()
- ✨: **💼**: **_Yêu cầu - in bảng kê lấy đơn vị khám cuối (BV Quảng Ngãi)_**
- ✨: ***Lấy đơn vị in phiếu theo cấu hình chức năng lấy chẩn đoán theo phòng đầu hay phòng cuối của cấu hình 6556*** ![](https://i.imgur.com/2qDROdC.png) ![](https://i.imgur.com/rwKvd5b.png) ![](https://i.imgur.com/UCFZjYV.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/708

## [v.3.24.1015.1]()
- 🐛: **💼**: **_Lỗi - PHÁT SINH LỖI KHI IN BẢNG KÊ NGOẠI TRÚ _**
- 🐛: Chỉnh lỗi khi in phiếu 01. ![](https://i.imgur.com/vPeDCMf.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/176

## [v.3.24.1015.0]()
- 🐛: **💼**: **_Lỗi - PHÁT SINH LỖI KHI IN BẢNG KÊ NGOẠI TRÚ _**
- 🐛: Chỉnh lỗi khi in phiếu 01. ![](https://i.imgur.com/sZ0el9b.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/176

## [v.3.24.1014.1]()
- 🐛: **💼**: **_Lỗi - Phần mềm xuất XML 4750 sai mã bệnh chính và mã bệnh kèm theo khi bệnh nhân khám nhiều phòng_**
- 🐛: ***Chỉnh lỗi Mã ICD chính không giống XML4750*** ![](https://i.imgur.com/V6K87z9.png) ![](https://i.imgur.com/gGuveoM.png) ![](https://i.imgur.com/xTAa6Bq.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/174

## [v.3.24.1014.0]()
- 🐛: **💼**: **_Lỗi - Phần mềm xuất XML 4750 sai mã bệnh chính và mã bệnh kèm theo khi bệnh nhân khám nhiều phòng_**
- 🐛: Thêm chức năng load XML không cập nhật ICD vào psdangky để, chủ yếu tính chi phí ![](https://i.imgur.com/V6K87z9.png) ![](https://i.imgur.com/gGuveoM.png) ![](https://i.imgur.com/xTAa6Bq.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/174

## [v.3.24.1010.2]()
- 🐛: Hiệu chỉnh thông tin - Trường hợp bệnh nhân khám lao có giấy hẹn lãnh thuốc : khi chọn psdangky.trangthaichuyentuyen = 6 (giấy hẹn lãnh thuốc người bệnh lao) thì hỗ trợ check chọn mặc định [Bệnh nhân khám lao] = true đồng thời không bắt buộc phải nhập mã bệnh viện nơi giới thiệu
![](https://i.imgur.com/mThubHZ.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/173

## [v.3.24.1010.1]()
- 🐛: **💼**: **_Lỗi - GHI NHẬN SAI THÁNG QUYẾT TOÁN KHI IN BẢNG KÊ BỆNH NHÂN THÁNG CŨ_**
- 🐛: Chỉnh lỗi liên quan tới xuất XML4750 trên báo cáo Admin, Reports ![](https://i.imgur.com/1DKpyWX.png) ![](https://i.imgur.com/bn684Rf.png)![](https://i.imgur.com/ryo2V1I.png)![](https://i.imgur.com/NUJNtfn.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/172

## [v.3.24.1010.0]()
- 🐛: **💼**: **_Lỗi - BA TRẢ VỀ ĐIỀU TRỊ KẾT THÚC TẠI THÁNG MỚI GHI NHẬN SAI THÔNG TIN TRÊN 4750_**
- 🐛: Kiểm soát hồ sơ XML trường hợp trả về điều trị, cho xuất viện, thay đổi tháng ra viện ![](https://i.imgur.com/gGSup0k.png) ![](https://i.imgur.com/pqBY5NR.png) ![](https://i.imgur.com/4tT8wcp.png)
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/276

## [v.3.24.0930.0]()
- 🐛: **💼**: **_Lỗi - Không in phiếu 6556 được đối với BN có thuốc tỷ lệ và được hỗ trợ ngân sách._**
- 🐛: Chỉnh lỗi không in được phiếu 01 ![](https://i.imgur.com/2YuHGga.png) ![](https://i.imgur.com/ZTNjQME.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/171

## [v.3.24.0921.0]()
- 🐛: **💼**: **_Lỗi - Chỉnh toa và lưu chưa bắt được trạng thái đang thu._**
- 🐛: Thêm chức năng hỗ trợ kiểm tra số chứng từ đã được lập phiếu thu ![](https://i.imgur.com/ozigJQk.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/170

## [v.3.24.0916.0]()
- ✨: **💼**: **_Yêu cầu - Printer - Triển khai thanh toán mã QR MOMO_**
- ✨: Cập nhật các chức năng thể hiện QR giống như Fees
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/417

## [v.3.24.0915.0]()
- ✨: **💼**: **_Yêu cầu - Thiết kế bảng kê chi phí bệnh nhân thu phí_**
- ✨: ***Bổ sung option để chọn lấy trang in theo loại bhyt của đối tượng*** (current.dmdoituong.bhyt) ![](https://i.imgur.com/YTA6gML.png) 
- ✨: ***Đăng nhập tài khoản admin để thiết kế trang in*** ![](https://i.imgur.com/sSQTuRG.png)
- ✨: ***Chức năng thiết kế theo loại đối tượng*** ![](https://i.imgur.com/suJzmtd.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/626

## [v.3.24.0910.0]()
- 📕: Sử dụng DH.XML4750.HOSO.RemoveXML130();
- ✨: **💼**: **_💼 Printer - Thực hiện xóa hồ sơ XML4750 khi thực hiện mở khóa phiếu 01⏳Dự kiến : 2024-09-11_**
- ✨: Thêm chức năng xóa hồ sơ XML4750 (đối với cấu hình Khoa dược) ![](https://i.imgur.com/KibRy3f.png) ![](https://i.imgur.com/4ywEOHF.png) ![](https://i.imgur.com/5Zjcmi5.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/639

## [v.3.24.0825.0]()
- ✨: **💼**: **_Yêu cầu - Printer - Triển khai thanh toán mã QR MOMO_**
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/417

## [v.3.24.0821.1]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - Toa thuốc không load được liều dùng (BV YHCT CT)_**
- 🐛: Truyền lieu_dung khi in toa thuốc ![](https://i.imgur.com/M00xA5y.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/168

## [v.3.24.0821.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - TEST - HIỆU CHỈNH THÔNG TIN NGOẠI TRÚ CHECK BN LAO KHÔNG GÁN psdangky.trangthaichuyentuyen = 5_**
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/89

## [v.3.24.0820.1]()
- ✨: **Thực hiện**: **_Yêu cầu - Printer Hỗ trợ chọn máy in mặc định khi in tem dán lên thuốc_**
- ✨: Không giới hạn số lượng trên control Chỉ định trên form Xuất bán lẻ
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/605

## [v.3.24.0820.0]()
- ✨: **Thực hiện**: **_Yêu cầu - Printer Hỗ trợ chọn máy in mặc định khi in tem dán lên thuốc_**
- ✨: Không giới hạn số lượng trên control Chỉ định trên form Xuất bán lẻ
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/605

## [v.3.24.0818.2]()
- ✨: **Thực hiện**: **_Yêu cầu - Printer Hỗ trợ chọn máy in mặc định khi in tem dán lên thuốc_**
- ✨: Bổ sung chức năng nhập chỉ định uống và in tem trên phiếu bán lẻ![](https://i.imgur.com/qnAEi6V.png)
- ✨: In tem chỉ định uống đối với **96133** sẽ theo tham số **temchidinhuong.tenmayin** (Cấu hình tên máy in tem chỉ định uống (chỉ áp dụng đối với 96133): Khác rỗng sẽ in theo giá trị cấu hình, ngược lại sẽ thể hiện form để chọn máy in.)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/605

## [v.3.24.0818.1]()
- ✨: **Thực hiện**: **_Yêu cầu - Printer Hỗ trợ chọn máy in mặc định khi in tem dán lên thuốc_**
- ✨: Bổ sung chức năng nhập chỉ định uống và in tem trên phiếu bán lẻ![](https://i.imgur.com/qnAEi6V.png)
- ✨: In tem chỉ định uống đối với **96133** sẽ theo tham số **temchidinhuong.tenmayin** (Cấu hình tên máy in tem chỉ định uống (chỉ áp dụng đối với 96133): Khác rỗng sẽ in theo giá trị cấu hình, ngược lại sẽ thể hiện form để chọn máy in.)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/605

## [v.3.24.0818.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - Không in phiếu 6556 khi chưa phát sinh cùng chi trả._**
- 🐛: Tính sai chi phí đối với PHAM_VI=2 ![](https://i.imgur.com/q6QjHnw.png) ![](https://i.imgur.com/KhNIfU3.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/164

## [v.3.24.0817.0]()
- ✨: **Thực hiện**: **_💼 Ghi nhận sdnguonkhac vào XML02 và XML03 khi lưu XML4750 ⌛Dự kiến: 2024-08-22_**
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/606

## [v.3.24.0814.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - THIẾU CÂN NẶNG KHI IN TOA THUỐC TẠI PRINTER_** ![](https://i.imgur.com/6szvFNA.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/167

## [v.3.24.0813.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - không in được phiếu 01 đối với bệnh nhân đã có phiếu thu chi phí không thanh toán bhyt (KP Đông Tây)_** ![](https://i.imgur.com/76b6T6c.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/165

## [v.3.24.0812.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - Không in phiếu 6556 khi chưa phát sinh cùng chi trả._** ![](https://i.imgur.com/gu2LQMt.png) ![](https://i.imgur.com/0fdzRDS.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/164

## [v.3.24.0811.0]()
- ✨: Yêu cầu - Hỗ trợ hàm kiểm tra thông tuyến theo Công văn 1923/BHXH-CNTT ngày 20/06/2024
- ✨: Mô tả thực hiện [Ham API tra cuu TT - theo CV 1923-BHXHVN.md
](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Ham%20API%20tra%20cuu%20TT%20-%20theo%20CV%201923-BHXHVN.md)
- ✨:  + Chuyển hàm sử dụng thông tuyến KQNhanLichSuKCB2024 (Không theo cấu hình trên Admin)
- ✨:  + Sử dụng tài khoản kiểm tra theo tài khoản đăng nhập, điều kiện cụ thể để tài khoản có thể sử dụng tra cứu là có tài khoản BHXH cung cấp khác rỗng, có họ lót và Số CCCD
- ✨:  + Trường hợp tài khoản đăng nhập không hợp lệ, sẽ tìm theo tài khoản được cấu hình theo khoa, và theo bệnh viện trên Danh mục Nhân viên
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/565

## [v.3.24.0810.1]()
- ✨: Yêu cầu - BỔ SUNG THÔNG TIN LIỀU DÙNG LÊN LƯỚI TẠI PRINTER ![](https://i.imgur.com/xNjydyN.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/578

## [v.3.24.0810.0]()
- 🐛: Lỗi - Printer không in được bảng kê 01KCB![](https://i.imgur.com/5utpQkn.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/163

## [v.3.24.0805.0]()
- 🐛: Lỗi - Printer không in được bảng kê 01KCB khi bệnh nhân có thuốc Thanh bhyt và thuốc Check không thanh BHYT
 ![](https://i.imgur.com/lLogXbf.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/162

## [v.3.24.0731.0]()
- 🐛: Lỗi - Không in được 6556 cho BN đã thu tiền rồi, sai do chưa trừ tiền ngân sách ![](https://i.imgur.com/jY847Ef.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/161

## [v.3.24.0724.0]()
- ✨: Yêu cầu - Mở chức năng in tem chỉ định uống (Dược và nhà thuốc) [mabvbh=96133] ![](https://i.imgur.com/WEkNH5F.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/498

## [v.3.24.0702.0]()
- 🐛: Fix Lỗi - Lỗi in toa ngoại trú (Toa xuất viện) không trừ kho 
 ![](https://i.imgur.com/Ix2bed7.png)
 ![](https://i.imgur.com/JB9wX8r.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/158

## [v.3.24.0701.0]()
- ✨: Ghi nhận XML4750 trong schema xml130
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/32
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0627.0]()
- 🐛: Fix lỗi ma_giuong_bak_ trong bảng chidinhcls
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/403

## [v.3.24.0626.2]()
- ✨: Test KS

## [v.3.24.0626.0]()
- ✨: Test KS

## [v.3.24.0625.2]()
- ✨: Bổ sung chức năng cấu hìn máy, cho chọn phân khu số thứ tự
 ![](https://i.imgur.com/OwReH26.png)
- ✨: Bổ sung para PhanKhu_Monitor_Sott trên bảng kê 6556
 ![](https://i.imgur.com/HxcxiWN.png)
 ![](https://i.imgur.com/z5gM7LM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/413

## [v.3.24.0625.1]()
- ✨: Bổ sung chức năng cấu hìn máy, cho chọn phân khu số thứ tự
 ![](https://i.imgur.com/OwReH26.png)
- ✨: Bổ sung para PhanKhu_Monitor_Sott trên bảng kê 6556
 ![](https://i.imgur.com/HxcxiWN.png)
 ![](https://i.imgur.com/z5gM7LM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/413

## [v.3.24.0625.0]()
- ✨: Bổ sung chức năng cấu hìn máy, cho chọn phân khu số thứ tự
 ![](https://i.imgur.com/OwReH26.png)
- ✨: Bổ sung para PhanKhu_Monitor_Sott trên bảng kê 6556
 ![](https://i.imgur.com/HxcxiWN.png)
 ![](https://i.imgur.com/z5gM7LM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/413

## [v.3.24.0624.0]()
- 🐛: Lỗi - Bảng kê hiển thị sai tên VTYT toa kèm theo
![](https://i.imgur.com/PJEJDwU.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/157

## [v.3.24.0618.0]()
- 🐛: Lỗi - Trùng chẩn đoán chính và chẩn đoán kèm theo bệnh nhân khám nhiều phòng
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/253 
- ![](https://i.imgur.com/493rDKv.png)
- 📕: Xử lý trim khoảng trắng trước và sau trước khi replace, để loại bỏ trùng

## [v.3.24.0617.0]()
- ✨: Yêu cầu - Form Hóa đơn điện tử hiển thị đúng kho
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/376#issuecomment-2172211678

## [v.3.24.0612.0]()
- 🐛: Fix Yêu cầu - Xác định mã lý do vào viện trên bảng kê 6556 và XML 4210 ( trường hợp bệnh nhân có giấy xác nhận cư trú) ![](https://i.imgur.com/lJrTENa.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0611.1]()
- ✨: Thực hiện [CHỦ ĐỀ: CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md)
![](https://i.imgur.com/sDpfvF4.png)
![](https://i.imgur.com/eNNVLHF.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0611.0]()
- ✨: Thực hiện [CHỦ ĐỀ: CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md)
![](https://i.imgur.com/BlhPztm.png)
![](https://i.imgur.com/dVtIYn3.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0606.1]()
- ✨: Yêu cầu - Form Hóa đơn điện tử hiển thị đúng kho (lấy theo khocp cấu hình)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/376

## [v.3.24.0606.0]()
- 🐛: Lỗi - Hiển thị sai BN chuyển viện vào danh sách CK+CLS
- ![](https://i.imgur.com/wugBdE9.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/143

## [v.3.24.0605.0]()
- 🐛: Fix lỗi in bệnh nhân ở đầu danh sách bị mất các tên còn lại trên lưới
- ![](https://i.imgur.com/wdIGlQn.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/140

## [v.3.24.0601.1]()
- ✨: Ẩn chức năng Mở khóa và xóa giờ kết thúc khám đối với nhà thuốc
- 🐛: Lỗi - Chức năng Mở khóa và xóa giờ kết thúc khám ở kho nhà thuốc xóa ICD, chẩn đoán, ngày in phiếu BHYT
![](https://i.imgur.com/cZ0pQ9R.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/149

## [v.3.24.0601.0]()
- 🐛: Lỗi - In Toa thuốc và Vật tư y tế tại Printer lấy sai tiêu đề
![](https://i.imgur.com/9obPAFx.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/139

## [v.3.24.0531.0]()
- 🐛: Kiểm nếu đã in phiếu thu thì không in lại đối với phiếu thu nhà thuốc
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/142

## [v.3.24.0526.0]()
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/144
- ✨: Bổ sung Tham số trong Footer đối với bảng kê 6556 (SYSTEM_DATETIME: Ngày giờ hệ thống, psdangky_ngayinphieu: Ngày giờ in phiếu)

## [v.3.24.0524.1]()
- ✨: Mở chức năng xuất màn hình tivi lúc phát thuốc đối với ~84006
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0524.0]()
- ✨: Thực hiện theo mô tả [CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md) để xác định MA_LYDO_VVIEN và check THÔNG TUYẾN
![](https://i.imgur.com/xBKCcAB.png)
- 🐛: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/12

## [v.3.24.0522.1]()
- ✨: Fix lỗi không load lại được chi phí mới nếu thời gian chọn bệnh nhân và in phiếu lớn hơn 60 giây
- 🐛: https://github.com/dh-hos/dhg.hospitalprinter/issues/140

## [v.3.24.0522.0]()
- 🐛: Fix lỗi không in được phiếu thu đối với Nhà thuốc
![](https://i.imgur.com/l7Cmjgf.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/150
- 📕: Fix code kiểm tra tham số `DongvaTayDuoc` bị sai

## [v.3.24.0521.1]()
- ✨: Thêm button với chức năng Mở khóa và xóa giờ kết thúc khám
![](https://i.imgur.com/5larpF1.png)
- 🐛: https://github.com/dh-hos/To_Lap_Trinh/issues/364

## [v.3.24.0521.0]()
- ✨: Bổ sung Logo Vietin trên màn hình thể hiện QRCode
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/93

## [v.3.24.0520.0]()
- ✨: Bổ sung chức năng để kiểm tra trạng thái thanh toán QRCode
![](https://i.imgur.com/Fok6cJm.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/363

## [v.3.24.0518.5]()
- ✨: Thêm chức năng tự động lấy lại chi phí sau khi thời gian giữa lúc chọn bệnh nhân và in phiếu lớn hơn 60s, để tránh tình trạng chi phí có thay đổi  khi in phiếu, không đánh dấu đúng trạng thái của bệnh nhân
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/140

## [v.3.24.0518.4]()
- ✨: Thêm chức năng cho phép cấu hình in toa nghiện, hướng thần khi tham số kd.khoaduoc=0
![](https://i.imgur.com/i2ydDCH.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/135

## [v.3.24.0518.3]()
- 🐛: Lỗi - Bệnh nhân nội trú không in được phiếu thu từ kho nhà thuốc
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/150

## [v.3.24.0518.1]()
- 🐛: Fix lỗi không build được dll mới trên hệ thống build tự động
![](https://i.imgur.com/EcJSMmr.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/153#issuecomment-2118137206
- 📕: Build lại và kiểm tra build tự động không lấy được phiên bản mới

## [v.3.24.0518.0]()
- 🐛: Fix lỗi không build được dll mới trên hệ thống build tự động
![](https://i.imgur.com/EcJSMmr.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/153#issuecomment-2118137206
- 📕: Build lại và kiểm tra build tự động không lấy được phiên bản mới

## [v.3.24.0517.1]()
- 🐛: Fix lỗi cảnh báo sai số tiền trên form ![image](https://i.imgur.com/JCGGlH0.png)
Nguyên nhân do module ghi nhận phiếu phẫu thuật bị double row. Cái này phải ghi nhận lại để module Prescription kiểm tra lại. ![image](https://i.imgur.com/7ccdrBw.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/148

## [v.3.24.0517.0]()
- 🐛: Cập nhật lại readme.md

## [v.3.24.0514.7]()
- ✨: Xuất QRCode đối với phiếu in phiếu khám chữa bệnh đối với nhà thuốc (Bệnh viện Nội Tiết Quảng Ngãi)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/300