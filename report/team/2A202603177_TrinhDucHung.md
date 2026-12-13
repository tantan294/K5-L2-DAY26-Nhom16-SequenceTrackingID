# Báo cáo cá nhân — TrinhDucHung-2A202603177

## 1. Thông tin thành viên

- Họ tên: Trịnh Đức Hưng
- MSSV: 2A202603177
- Email: 14919751+tdhung@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 4 (`4.json`)
- Khúc phụ trách (frame): 11–16 (gán chính thức frame 12–16 theo thống nhất với trưởng nhóm do frame 11 lấy từ STT 3 khi ghép)
- Vai trò trong nhóm: QC (phụ trách biên bản kiểm chéo `KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh đồng thuận ban đầu trên frame 0 và frame 12 để thống nhất tiêu chuẩn gán lớp, kích thước và hướng khối.
- Phase 1: gán cuboid 3D (chế độ Shape) cho khúc frame 12–16 trên CVAT 2.81.0, lưu bản gốc (`nop_bai/p1/goc/4.json`) và bản nộp (`nop_bai/p1/4.json`).
- Phase 2: tạo task `P2` từ `nhom_p1.zip`, gộp cuboid thành Track cho 12 vật trong khúc 12–16, đối chiếu `SO_ID.csv` để điền `gid` (6–15) và cấp mới 2 `gid` (`16` — `Car`, `17` — `Cyclist`) vào `SO_ID.csv`, xuất bản gốc (`nop_bai/p2/goc/4.json`) và bản nộp (`nop_bai/p2/4.json`).
- Vai trò QC: kiểm chéo khúc 16–24 của STT 5 (`nop_bai/p2/5.json`), rà soát khớp nối tại frame 16 và tổng hợp ghi nhận lỗi vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 (14 khối) và frame 12 (17 khối) trên task `P1`, đối chiếu cùng nhóm về phạm vi 40 m, ngưỡng ≥ 10 điểm LiDAR và các thuộc tính `occlusion`, `truncated`, `uncertain`.
- **Phase 1 (cuboid):** Gán hoàn chỉnh 5 frame 12–16 (77 cuboid gồm `Car`, `Van`, `Pedestrian`, `Cyclist`; tổng file `4.json` có 91 khối tính cả frame 0 hiệu chỉnh), giữ nguyên bản gốc `nop_bai/p1/goc/4.json` và commit trước mốc Phase 1 (`afd7fea`).
- **Kiểm chéo & sửa lỗi:**
  - Tự rà soát phát hiện và sửa lỗi đảo `gid` giữa 2 người đi bộ nhóm xa bên phải (`gid=9` tại `y ≈ -5.2 → -4.8` và `gid=11` tại `y ≈ -3.8 → -3.3`) trước khi push Phase 2 để tránh tráo ID tại frame gối 16.
  - Kiểm chéo `nop_bai/p2/5.json` (STT 5, khúc 16–24): phát hiện `gid=14` đang gán nhầm lớp `Van` thay vì `Car` (gây xung đột `một gid có nhiều lớp`), `gid=7` và `gid=8` thiếu frame gối 16, còn 9 shape rời ở frame 16 và 4 Track (`T07, T08, T10, T11`) chưa điền `gid`, đồng thời thiếu `nop_bai/p2/goc/5.json`.
- **Phase 2 (tracking & `gid`):** Gộp thành công 12 Track trong khúc 12–16, điền đủ 12/12 `gid` hợp lệ (`6` đến `17`), không trùng lặp và khớp tọa độ với `SO_ID.csv`; cập nhật bổ sung `gid=16` và `gid=17` vào `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `TEAM.md`, `SO_ID.csv` (bổ sung `gid` 16–17), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành đúng tiến độ cả Phase 1 và Phase 2 cho khúc được giao, giữ nguyên bản gốc trong thư mục `goc/` theo quy định và chủ động rà soát khớp nối với khúc kế tiếp (STT 5).
- Bài học rút ra: khi làm tracking theo nhóm chia khúc, việc đối chiếu tọa độ theo trục `y` ở các nhóm đối tượng đứng gần nhau (như 3 người đi bộ `gid` 9–10–11) rất dễ bị đảo thứ tự ID nếu chỉ nhìn nhanh trên 3D view; kiểm tra đối chiếu tọa độ và bật `Color by -> Instance` trước khi xuất file giúp phát hiện sớm lỗi tráo ID trước khi ghép chuỗi chung.
