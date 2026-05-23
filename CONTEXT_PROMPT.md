# Context Prompt — Dự Án Quản Lý Dòng Họ

> Paste toàn bộ nội dung file này vào đầu cuộc chat mới để AI hiểu đầy đủ dự án.

---

## 🎯 Bối cảnh

Tôi đang xây dựng **trang web quản lý dòng họ** như một đồ án tốt nghiệp. Chúng ta đã hoàn thành giai đoạn thảo luận thiết kế. Bây giờ bắt đầu **giai đoạn 1 — Nền tảng**.

File đặc tả đầy đủ nằm tại: `d:\family_tree\project_spec.md`

---

## 🛠️ Stack công nghệ đã chốt

| Tầng | Công nghệ |
|---|---|
| Framework | **Next.js 14+** (App Router, full-stack) |
| Database | **PostgreSQL** |
| ORM | **Prisma** |
| Auth | **NextAuth.js** |
| Cây gia phả | **React Flow** |
| Upload ảnh | **Cloudinary** |
| Styling | **Tailwind CSS** |
| Deploy | **Vercel** + **Supabase/Neon** (PostgreSQL free tier) |

---

## 📁 Workspace

- Project folder: `d:\family_tree`
- File đặc tả: `d:\family_tree\project_spec.md`

---

## 🗂️ Tóm tắt các quyết định thiết kế quan trọng

### Quy mô
- Tối đa **500 thành viên / dòng họ**, demo **50–100 người**
- **4–6 thế hệ**, **3–5 nhánh**

### Mô hình người dùng (Multi-tenant)
- Nhiều dòng họ độc lập trên cùng nền tảng
- 4 vai trò: **Admin** / **Editor** / **Viewer** / Super Admin
- Mời thành viên qua **invite link** (có thể đặt thời hạn)
- Tham gia qua link → mặc định là **Viewer**

### Hôn nhân — Full Remarriage
- Một người có thể có **nhiều cuộc hôn nhân** tuần tự
- Con cái gắn với **từng cuộc hôn nhân** cụ thể
- Bảng `marriages`: `person1_id`, `person2_id`, `status (current/divorced/widowed)`, `married_at`, `ended_at`
- Con ngoài giá thú: `marriage_id = null`

### Hồ sơ thành viên
- **Bắt buộc:** Họ tên, tên thường gọi, giới tính, ngày sinh, ngày mất, ảnh
- **Tùy chọn:** Nơi sinh, nơi ở, nghề nghiệp, học vấn, SĐT, email, tiểu sử
- Thông tin liên hệ: **public với mọi thành viên** trong dòng họ

### Cây gia phả (React Flow) — 16 tính năng
- **Layout:** Top-down, tự động căn chỉnh, ảnh trong node, năm sinh/mất, nhiều hôn nhân
- **Tương tác:** Zoom, pan, click xem hồ sơ, collapse/expand nhánh, highlight nhánh, mini-map, fit-to-screen
- **Chỉnh sửa:** Thêm/xóa thành viên trực tiếp, kéo thả node
- **Chế độ xem:** Focus mode (1 người làm trung tâm), Export layout cho PDF

### Sự kiện dòng họ
- 3 loại: cá nhân (1 người) / cặp đôi (2 người) / dòng họ (tất cả)
- Thông tin: tên, loại, ngày, địa điểm, mô tả, ảnh
- Thông báo **trong app** (icon chuông), nhắc trước **7 ngày**

### Xuất PDF
- Xuất **cây gia phả** (A4 ngang) hoặc **danh sách thành viên** (A4 đứng)
- Header: tên dòng họ + ngày xuất
- Chú thích: người xuất tự nhập

### Không làm
- ❌ Thống kê / Dashboard
- ❌ Audit log
- ❌ Đa ngôn ngữ
- ❌ Push notification
- ❌ Mời qua email

---

## 📋 Danh sách 11 tính năng (theo dõi tiến độ)

| # | Tính năng | Trạng thái |
|---|---|---|
| 1 | Đăng ký / Đăng nhập | ⬜ Chưa làm |
| 2 | Tạo & quản lý dòng họ | ⬜ Chưa làm |
| 3 | Thêm / Sửa / Xóa thành viên | ⬜ Chưa làm |
| 4 | Cây gia phả đồ họa | ⬜ Chưa làm |
| 5 | Hồ sơ chi tiết thành viên | ⬜ Chưa làm |
| 6 | Mời thành viên qua link | ⬜ Chưa làm |
| 7 | Phân quyền Admin/Editor/Viewer | ⬜ Chưa làm |
| 8 | Tìm kiếm thành viên | ⬜ Chưa làm |
| 9 | Sự kiện dòng họ + Thông báo | ⬜ Chưa làm |
| 10 | Upload ảnh | ⬜ Chưa làm |
| 11 | Xuất PDF | ⬜ Chưa làm |

---

## 🚀 Nhiệm vụ ngay bây giờ — Giai đoạn 1: Nền tảng

Hãy thực hiện theo thứ tự:

1. **Khởi tạo project Next.js 14** trong folder `d:\family_tree`
   - App Router, TypeScript, Tailwind CSS
   - Cài đặt các dependency: Prisma, NextAuth, React Flow, Cloudinary SDK

2. **Thiết kế Database Schema** với Prisma
   - Các model: `User`, `Clan`, `ClanMember`, `Person`, `Marriage`, `Event`, `InviteLink`

3. **Cài đặt Auth** với NextAuth.js
   - Đăng ký bằng email + password
   - Đăng nhập
   - Session management

**Bắt đầu từ bước 1 — Khởi tạo project.**
