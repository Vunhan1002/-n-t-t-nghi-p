# 📋 Decision Log – Trang Web Quản Lý Dòng Họ

> File này ghi lại các quyết định thiết kế được thống nhất trong quá trình thảo luận.
> Cập nhật lần cuối: 2026-05-18

---

## 1. Quy mô hệ thống

| Thuộc tính | Quyết định | Ghi chú |
|---|---|---|
| **Số thành viên tối đa** | 500 người | Đủ để thể hiện kỹ năng xử lý dữ liệu |
| **Số thành viên demo** | 50–100 người | Dữ liệu mẫu cho buổi báo cáo |
| **Số thế hệ** | 4–6 thế hệ | Đủ chiều sâu để cây gia phả trực quan |
| **Số chi/nhánh** | 3–5 nhánh | Thể hiện được cấu trúc phức tạp của dòng họ |

### Lý do lựa chọn

- **Phù hợp thời gian đồ án**: Không quá lớn gây rủi ro không hoàn thành, không quá nhỏ gây thiếu chiều sâu kỹ thuật.
- **Đủ để benchmark hiệu năng**: 500 người đủ để thể hiện tối ưu truy vấn cây, render đồ họa.
- **Dữ liệu demo phong phú**: 50–100 người với 4–6 thế hệ tạo ra cây gia phả đủ trực quan để trình bày.

---

## 2. Đối tượng người dùng

**✅ Quyết định: Phương án B – Multi-tenant (Nhiều dòng họ độc lập)**

| Vai trò | Mô tả |
|---|---|
| **Trưởng nhóm (Admin dòng họ)** | Tạo dòng họ, quản lý toàn bộ cây gia phả, mời thành viên |
| **Thành viên (Member)** | Được mời tham gia, xem và chỉnh sửa theo phân quyền |
| **Khách (Guest)** | Xem thông tin công khai của dòng họ (nếu được bật) |
| **Super Admin** | Quản trị toàn bộ nền tảng (chỉ dùng nội bộ/dev) |

### Nguyên tắc:
- Mỗi dòng họ là một **tenant độc lập**, dữ liệu hoàn toàn tách biệt.
- Một người dùng có thể thuộc **nhiều dòng họ** khác nhau (ví dụ: con dâu, con rể).
- Trưởng nhóm **mời thành viên** qua email hoặc link chia sẻ.

---

## 3. Phạm vi MVP (Phiên bản đầu tiên)

**✅ Quyết định: 11 tính năng, loại bỏ Audit Log, Đa ngôn ngữ & Thống kê**

| # | Tính năng | Nhóm |
|---|---|---|
| 1 | Đăng ký / Đăng nhập | 🔐 Auth |
| 2 | Tạo & quản lý dòng họ | 🏠 Core |
| 3 | Thêm/sửa/xóa thành viên | 🏠 Core |
| 4 | Hiển thị cây gia phả dạng đồ họa | 🌳 Visualization |
| 5 | Hồ sơ chi tiết mỗi thành viên | 👤 Profile |
| 6 | Mời thành viên tham gia | 👥 Collaboration |
| 7 | Phân quyền (xem/sửa) | 🔐 Auth |
| 8 | Tìm kiếm thành viên | 🔍 Search |
| 9 | Sự kiện dòng họ (giỗ, cưới...) | 📅 Events |
| 10 | Upload ảnh thành viên | 🖼️ Media |
| 11 | Xuất PDF / In cây gia phả | 📄 Export |

**Loại bỏ:**
- ~~12. Thống kê dòng họ~~ – Bỏ để tập trung vào các tính năng cốt lõi
- ~~13. Nhật ký hoạt động (audit log)~~ – Không cần cho MVP
- ~~14. Đa ngôn ngữ~~ – Không cần cho đồ án

---

## 4. Ngôn ngữ giao diện

**✅ Quyết định: Tiếng Việt** – Phù hợp đối tượng người dùng và phạm vi đồ án.

---

## 5. Công nghệ sử dụng

**✅ Quyết định: Stack A – Next.js Full-stack**

| Tầng | Công nghệ | Lý do |
|---|---|---|
| **Frontend** | Next.js 14+ (React) | Full-stack trong 1 project, dễ deploy |
| **Backend** | Next.js API Routes | Không cần server riêng |
| **Database** | PostgreSQL | Quan hệ rõ ràng, phù hợp cấu trúc cây gia phả |
| **ORM** | Prisma | Type-safe, dễ migrate schema |
| **Auth** | NextAuth.js | Tích hợp sẵn với Next.js, hỗ trợ OAuth |
| **File Storage** | Cloudinary | Upload ảnh miễn phí, CDN có sẵn |
| **Cây gia phả** | React Flow | Thư viện đồ họa node-based mạnh, dễ tùy chỉnh |
| **Styling** | Tailwind CSS | Nhanh, đẹp, phù hợp Next.js |
| **Deploy** | Vercel (FE+API) + Supabase/Neon (DB) | Miễn phí cho đồ án |

**Lý do chọn Stack A:**
- Chỉ 1 service duy nhất, deploy lên Vercel 1 click
- Toàn bộ JavaScript/TypeScript, không cần học thêm ngôn ngữ mới
- Database free tier từ Supabase hoặc Neon (PostgreSQL cloud)

---

## 6. Chi tiết các chức năng

### 6.1 Hồ sơ thành viên

**✅ Quyết định: Thông tin cơ bản + Mở rộng, loại bỏ phong tục**

**Thông tin cơ bản (bắt buộc):**
| Trường | Kiểu dữ liệu | Ghi chú |
|---|---|---|
| Họ và tên | String | |
| Tên thường gọi | String | Tùy chọn |
| Giới tính | Enum | Nam / Nữ / Khác |
| Ngày sinh | Date | |
| Ngày mất | Date | Null nếu còn sống |
| Ảnh đại diện | URL | Lưu trên Cloudinary |

**Thông tin mở rộng (tùy chọn điền):**
| Trường | Kiểu dữ liệu | Ghi chú |
|---|---|---|
| Nơi sinh | String | |
| Nơi ở hiện tại | String | |
| Nghề nghiệp | String | |
| Trình độ học vấn | String | |
| Số điện thoại | String | Hiển thị với mọi thành viên trong dòng họ |
| Email | String | Hiển thị với mọi thành viên trong dòng họ |
| Tiểu sử / Ghi chú | Text | |

**Loại bỏ:** ~~Thông tin phong tục (tên chữ, tên hiệu, ngày giỗ âm lịch)~~

**Quyền xem thông tin liên hệ:** Public với mọi thành viên trong cùng dòng họ.

---

### 6.2 Quan hệ hôn nhân & Tái hôn

**✅ Quyết định: Option 2 – Full Remarriage**

Một người có thể có nhiều cuộc hôn nhân. Con cái gắn với từng cuộc hôn nhân cụ thể.

**Cấu trúc dữ liệu:**
```
Person → [Marriage 1 (status: divorced)] → children: [con 1, con 2]
        → [Marriage 2 (status: current)]  → children: [con 3]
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

**Con cái gắn với hôn nhân:**
- Mỗi `Person` có `father_marriage_id` hoặc `mother_marriage_id` → xác định con thuộc cuộc hôn nhân nào.
- Con ngoài giá thú: `marriage_id = null`, chỉ gắn với cha hoặc mẹ.

**Lý do chọn Option 2:** Phản ánh đúng thực tế, thể hiện kỹ năng thiết kế DB phức tạp trong báo cáo đồ án.

---

### 6.3 Cây Gia Phả Đồ Họa

**✅ Quyết định: Sử dụng React Flow, tổng cộng 16 tính năng được chọn**

#### 🖼️ A. Hiển thị & Layout
| Mã | Tính năng | Ghi chú |
|---|---|---|
| A1 | Hiển thị dạng **Top-down** | Ông bà trên cùng, con cháu xuống dưới |
| A3 | **Tự động căn chỉnh** layout | Tự sắp xếp lại khi thêm/xóa thành viên |
| A4 | Hiển thị **ảnh đại diện** trong node | Lấy từ Cloudinary |
| A5 | Hiển thị **năm sinh – năm mất** trong node | Null nếu còn sống |
| A9 | Hiển thị **nhiều cuộc hôn nhân** trên cùng 1 cây | Phù hợp với quyết định Full Remarriage |

#### 🖱️ B. Tương tác người dùng
| Mã | Tính năng | Ghi chú |
|---|---|---|
| B1 | **Zoom in / Zoom out** | Bằng chuột hoặc nút |
| B2 | **Kéo thả (pan)** di chuyển cây | |
| B3 | **Click vào node** → mở hồ sơ thành viên | Mở sidebar hoặc modal |
| B5 | **Thu gọn / Mở rộng nhánh** (collapse/expand) | Ẩn con cháu của 1 node để gọn cây |
| B6 | **Highlight toàn bộ nhánh** khi click | Tô sáng tổ tiên + con cháu, mờ phần còn lại |
| B7 | **Mini-map** góc màn hình | Điều hướng khi cây lớn |
| B8 | Nút **"Fit to screen"** | Tự động vừa màn hình |

#### ✏️ C. Chỉnh sửa trực tiếp trên cây
| Mã | Tính năng | Ghi chú |
|---|---|---|
| C1 | **Thêm thành viên** bằng nút "+" trên node | Mở form thêm nhanh |
| C2 | **Xóa thành viên** trực tiếp trên cây | Có xác nhận trước khi xóa |
| C3 | **Kéo thả node** để sắp xếp lại vị trí | Chỉ thay đổi vị trí hiển thị, không đổi quan hệ |

#### 📐 D. Chế độ xem đặc biệt
| Mã | Tính năng | Ghi chú |
|---|---|---|
| D1 | **Focus mode** | Chọn 1 người làm trung tâm, hiện ~15 người xung quanh |
| D3 | **Chế độ in / Export layout** | Layout tối ưu cho xuất PDF (A3 nằm ngang) |

**Loại bỏ:** ~~A2, A6, A7, A8, B4, B9, B10, C4, D2~~

---

### 6.4 Mời Thành Viên & Phân Quyền

#### 🔗 Cách mời thành viên
**✅ Quyết định: Mời qua link chia sẻ**

- Admin tạo **invite link** cho dòng họ (có thể kèm mức quyền mặc định).
- Link có thể **hết hạn** (ví dụ: sau 7 ngày) hoặc dùng vĩnh viễn — Admin quyết định.
- Admin có thể **thu hồi link** bất cứ lúc nào.
- ~~Mời qua email~~ — Không thực hiện.

---

#### 🔐 Hệ thống phân quyền
**✅ Quyết định: 3 mức quyền — Admin / Editor / Viewer**

| Quyền | Admin | Editor | Viewer |
|---|---|---|---|
| Xem cây gia phả | ✅ | ✅ | ✅ |
| Xem hồ sơ thành viên | ✅ | ✅ | ✅ |
| Xuất PDF | ✅ | ✅ | ✅ |
| Thêm / Sửa thành viên | ✅ | ✅ | ❌ |
| Quản lý sự kiện dòng họ | ✅ | ✅ | ❌ |
| Xóa thành viên | ✅ | ❌ | ❌ |
| Tạo / Thu hồi invite link | ✅ | ❌ | ❌ |
| Thay đổi quyền thành viên | ✅ | ❌ | ❌ |
| Xóa / Giải tán dòng họ | ✅ | ❌ | ❌ |

**Nguyên tắc:**
- Người tạo dòng họ mặc định là **Admin**.
- Người dùng tham gia qua link mặc định là **Viewer**, Admin có thể nâng quyền sau.
- Một người dùng có thể có **quyền khác nhau** ở các dòng họ khác nhau.

---

### 6.5 Sự Kiện Dòng Họ

**✅ Quyết định: 3 loại sự kiện, 6 trường thông tin, có thông báo trong app**

#### 📌 Phân loại sự kiện
| Loại | Ví dụ | Gắn với |
|---|---|---|
| Sự kiện cá nhân | Giỗ, sinh nhật | 1 thành viên |
| Sự kiện cặp đôi | Lễ cưới, kỷ niệm hôn nhân | 2 thành viên |
| Sự kiện dòng họ | Họp họ, lễ tảo mộ | Toàn dòng họ |

#### 📋 Thông tin sự kiện
| Trường | Kiểu dữ liệu | Bắt buộc? |
|---|---|---|
| Tên sự kiện | String | ✅ |
| Loại sự kiện | Enum: `Giỗ / Cưới / Sinh nhật / Họp họ / Khác` | ✅ |
| Ngày diễn ra | Date (dương lịch) | ✅ |
| Địa điểm | String | ❌ |
| Mô tả / Ghi chú | Text | ❌ |
| Ảnh sự kiện | Array[URL] (Cloudinary) | ❌ |

**Loại bỏ:** ~~Tag thành viên liên quan vào sự kiện~~

#### 🔔 Thông báo nhắc nhở
- Hiển thị **badge/notification trong app** khi sắp đến ngày sự kiện.
- Ngưỡng nhắc: **trước 7 ngày** (có thể cân nhắc cho Admin tùy chỉnh).
- Thông báo xuất hiện khi **đăng nhập** hoặc ở **icon chuông** trên navbar.
- ~~Push notification ra ngoài app~~ — Không thực hiện.

---

### 6.6 Xuất PDF / In Cây Gia Phả

**✅ Quyết định: Xuất cả 2 loại theo lựa chọn người dùng, khổ A4**

#### 📄 Loại xuất
| Loại | Mô tả | Định dạng |
|---|---|---|
| **Cây gia phả** | Đồ họa dạng cây, layout Top-down | A4 nằm ngang |
| **Danh sách thành viên** | Bảng thông tin từng người | A4 đứng |

#### 🗂️ Nội dung file PDF
| Thành phần | Chi tiết |
|---|---|
| **Header** | Tên dòng họ + Ngày xuất |
| **Chú thích (legend)** | Do người xuất tự nhập (tùy chọn) |
| **Nội dung chính** | Cây đồ họa hoặc bảng danh sách |

**Loại bỏ:** ~~Thống kê dòng họ (tính năng 12)~~ — Bỏ khỏi MVP.

---

*Ghi chú: Mỗi mục sẽ được cập nhật sau khi có quyết định rõ ràng từ buổi thảo luận.*
