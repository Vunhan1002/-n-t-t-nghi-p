# 🌳 Quản Lý Dòng Họ — Đặc Tả Dự Án

> Đồ án tốt nghiệp | Cập nhật: 2026-05-19

---

## 1. Tổng Quan

| Hạng mục | Quyết định |
|---|---|
| Loại dự án | Web App – Quản lý dòng họ |
| Mô hình | Multi-tenant (nhiều dòng họ độc lập) |
| Ngôn ngữ giao diện | Tiếng Việt |
| Quy mô hỗ trợ | Tối đa 500 thành viên / dòng họ |
| Dữ liệu demo | 50–100 người, 4–6 thế hệ, 3–5 nhánh |

---

## 2. Công Nghệ

| Tầng | Công nghệ |
|---|---|
| Frontend + Backend | Next.js 14+ (App Router) |
| Database | PostgreSQL |
| ORM | Prisma |
| Auth | NextAuth.js |
| Cây gia phả | React Flow |
| Upload ảnh | Cloudinary |
| Styling | Tailwind CSS |
| Deploy | Vercel + Supabase/Neon (free tier) |

---

## 3. Vai Trò Người Dùng

| Vai trò | Mô tả |
|---|---|
| **Admin** | Tạo dòng họ, toàn quyền quản lý |
| **Editor** | Thêm/sửa thành viên & sự kiện |
| **Viewer** | Chỉ xem |
| **Super Admin** | Quản trị nền tảng (nội bộ) |

- Người tạo dòng họ → mặc định là **Admin**
- Tham gia qua link → mặc định là **Viewer**
- Một người có thể thuộc nhiều dòng họ với quyền khác nhau

---

## 4. Danh Sách Tính Năng (11 tính năng)

| # | Tính năng | Trạng thái |
|---|---|---|
| 1 | Đăng ký / Đăng nhập | ⬜ Chưa làm |
| 2 | Tạo & quản lý dòng họ | ⬜ Chưa làm |
| 3 | Thêm / Sửa / Xóa thành viên | ⬜ Chưa làm |
| 4 | Cây gia phả đồ họa (React Flow) | ⬜ Chưa làm |
| 5 | Hồ sơ chi tiết thành viên | ⬜ Chưa làm |
| 6 | Mời thành viên qua link | ⬜ Chưa làm |
| 7 | Phân quyền Admin / Editor / Viewer | ⬜ Chưa làm |
| 8 | Tìm kiếm thành viên | ⬜ Chưa làm |
| 9 | Sự kiện dòng họ + Thông báo | ⬜ Chưa làm |
| 10 | Upload ảnh thành viên & sự kiện | ⬜ Chưa làm |
| 11 | Xuất PDF (cây + danh sách) | ⬜ Chưa làm |

---

## 5. Chi Tiết Từng Tính Năng

### 5.1 Hồ Sơ Thành Viên

**Thông tin cơ bản (bắt buộc):**

| Trường | Kiểu |
|---|---|
| Họ và tên | String |
| Tên thường gọi | String |
| Giới tính | Enum: Nam / Nữ / Khác |
| Ngày sinh | Date |
| Ngày mất | Date (null nếu còn sống) |
| Ảnh đại diện | URL (Cloudinary) |

**Thông tin mở rộng (tùy chọn):**

| Trường | Kiểu |
|---|---|
| Nơi sinh | String |
| Nơi ở hiện tại | String |
| Nghề nghiệp | String |
| Trình độ học vấn | String |
| Số điện thoại | String |
| Email | String |
| Tiểu sử / Ghi chú | Text |

> Thông tin liên hệ hiển thị với **mọi thành viên** trong cùng dòng họ.

---

### 5.2 Quan Hệ Hôn Nhân

**Mô hình: Full Remarriage** — một người có thể có nhiều cuộc hôn nhân, con cái gắn với từng cuộc hôn nhân cụ thể.

```
Person → [Hôn nhân 1: ly hôn] → [Con A, Con B]
        → [Hôn nhân 2: hiện tại] → [Con C]
```

**Bảng `marriages`:**

| Trường | Mô tả |
|---|---|
| id | PK |
| person1_id | FK → Person |
| person2_id | FK → Person |
| status | Enum: `current` / `divorced` / `widowed` |
| married_at | Date |
| ended_at | Date (null nếu đang kết hôn) |

- Con ngoài giá thú: `marriage_id = null`, chỉ gắn với cha hoặc mẹ

---

### 5.3 Cây Gia Phả Đồ Họa

**Thư viện:** React Flow

#### Layout & Hiển thị
| Mã | Tính năng |
|---|---|
| A1 | Hiển thị Top-down (ông bà → con cháu) |
| A3 | Tự động căn chỉnh layout |
| A4 | Hiển thị ảnh đại diện trong node |
| A5 | Hiển thị năm sinh – năm mất |
| A9 | Hiển thị nhiều cuộc hôn nhân |

#### Tương Tác
| Mã | Tính năng |
|---|---|
| B1 | Zoom in / Zoom out |
| B2 | Kéo thả (pan) di chuyển cây |
| B3 | Click node → mở hồ sơ thành viên |
| B5 | Thu gọn / Mở rộng nhánh (collapse/expand) |
| B6 | Highlight nhánh khi click (tô sáng tổ tiên + con cháu) |
| B7 | Mini-map góc màn hình |
| B8 | Nút "Fit to screen" |

#### Chỉnh Sửa Trực Tiếp
| Mã | Tính năng |
|---|---|
| C1 | Thêm thành viên bằng nút "+" trên node |
| C2 | Xóa thành viên (có xác nhận) |
| C3 | Kéo thả node để sắp xếp vị trí hiển thị |

#### Chế Độ Xem Đặc Biệt
| Mã | Tính năng |
|---|---|
| D1 | Focus mode — chọn 1 người làm trung tâm |
| D3 | Chế độ Export layout (tối ưu cho PDF) |

---

### 5.4 Mời Thành Viên & Phân Quyền

**Cách mời:** Qua **invite link** (có thể đặt thời hạn hết hạn, Admin thu hồi bất cứ lúc nào)

**Bảng phân quyền:**

| Quyền | Admin | Editor | Viewer |
|---|---|---|---|
| Xem cây & hồ sơ | ✅ | ✅ | ✅ |
| Xuất PDF | ✅ | ✅ | ✅ |
| Thêm / Sửa thành viên | ✅ | ✅ | ❌ |
| Quản lý sự kiện | ✅ | ✅ | ❌ |
| Xóa thành viên | ✅ | ❌ | ❌ |
| Tạo / Thu hồi invite link | ✅ | ❌ | ❌ |
| Thay đổi quyền thành viên | ✅ | ❌ | ❌ |
| Xóa / Giải tán dòng họ | ✅ | ❌ | ❌ |

---

### 5.5 Sự Kiện Dòng Họ

**3 loại sự kiện:**

| Loại | Ví dụ | Gắn với |
|---|---|---|
| Cá nhân | Giỗ, sinh nhật | 1 thành viên |
| Cặp đôi | Lễ cưới, kỷ niệm | 2 thành viên |
| Dòng họ | Họp họ, tảo mộ | Toàn dòng họ |

**Thông tin sự kiện:**

| Trường | Bắt buộc? |
|---|---|
| Tên sự kiện | ✅ |
| Loại sự kiện | ✅ |
| Ngày diễn ra (dương lịch) | ✅ |
| Địa điểm | ❌ |
| Mô tả / Ghi chú | ❌ |
| Ảnh sự kiện (nhiều ảnh) | ❌ |

**Thông báo:** Hiển thị notification trong app, nhắc trước **7 ngày**, có icon chuông trên navbar.

---

### 5.6 Xuất PDF

| Loại xuất | Định dạng | Nội dung |
|---|---|---|
| Cây gia phả | A4 nằm ngang | Đồ họa Top-down |
| Danh sách thành viên | A4 đứng | Bảng thông tin |

**Header PDF:** Tên dòng họ + Ngày xuất
**Chú thích:** Người xuất tự nhập (tùy chọn)

---

## 6. Những Thứ Không Làm

- ❌ Thống kê / Dashboard analytics
- ❌ Audit log (nhật ký hoạt động)
- ❌ Đa ngôn ngữ
- ❌ Push notification ra ngoài app
- ❌ Mời qua email
- ❌ Tag thành viên vào sự kiện
- ❌ Thông tin phong tục (tên chữ, tên hiệu, ngày giỗ âm lịch)
