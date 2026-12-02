# CHARACTER DESIGN GUIDE — START AGAIN

## Thông tin tài liệu

| Thuộc tính | Nội dung |
| :--- | :--- |
| Phiên bản | 1.0 |
| Trạng thái | Hướng dẫn sản xuất nhân vật MVP; không thay Character Document |
| Ngày cập nhật | 01/12/2026 |
| Nguồn canon | Character Document, NPC Database, STORY.md, Visual Style Guide |
| Phạm vi | World sprite, silhouette, màu nhận diện, biểu cảm tối thiểu và bàn giao |

## 1. Phạm vi nhân vật

| ID | Tên/vai trò | Yêu cầu MVP |
| :--- | :--- | :--- |
| pc_minh | Nhân vật người chơi | Bắt buộc; sprite điều khiển được |
| npc_thu | Nhà cung cấp, manh mối đầu tiên | Bắt buộc; world sprite và portrait/UI nếu luồng thoại dùng portrait |
| npc_customer_regular | Archetype khách quen | Bắt buộc theo luồng đơn; tái sử dụng một mẫu sprite |
| npc_customer_walk_in | Archetype khách vãng lai | Bắt buộc theo luồng đơn; được phép dùng lại mẫu khách nếu khác biệt nằm ở dữ liệu đơn |
| npc_hanh | Điều phối khu chợ | Ngoài yêu cầu bắt buộc MVP; cameo chỉ khi scope yêu cầu |
| npc_binh, npc_lam | Tuyến truyện dài hạn | Không tạo asset trong MVP |

Minh là playable character, không phải NPC. Danh sách runtime và điều kiện xuất hiện do NPC Database quyết định.

## 2. Nguyên tắc tạo hình

- Nhận diện qua silhouette, tóc/trang phục và tư thế; không dựa riêng vào màu da.
- Trang phục phù hợp đời sống hiện đại Việt Nam nhưng chưa gắn tỉnh, nghề nghiệp hoặc dân tộc chưa được canon xác nhận.
- Quần áo phải đọc được ở canvas 16 × 24 pixel. Không dùng logo thương hiệu thật.
- Mọi khác biệt xã hội thể hiện qua lựa chọn, vai trò và hoàn cảnh; không dùng ngoại hình để báo hiệu tốt/xấu.
- Hạn chế chi tiết trang trí không phục vụ nhận diện hoặc diễn xuất.
- Tư thế chờ phải tự nhiên, không tạo cảm giác mọi NPC đang đứng tạo dáng cho người chơi.

## 3. Brief tạo hình đã duyệt ở mức art direction

### Minh — pc_minh

- Nam, cuối tuổi 20 theo dải thiết kế hiện có; tuổi cụ thể chưa khóa.
- Dáng gọn, hơi căng khi làm việc; hình khối gọn và đứng cân bằng, không phải dáng “anh hùng”.
- Trang phục MVP là đồ thường ngày hiện đại, linh hoạt cho quầy nhỏ. Chưa khóa áo/màu cụ thể ngoài dùng SA-TEAL như màu nhận diện tham chiếu.
- Tóc và phụ kiện cần đơn giản, không dùng laptop làm prop cầm thường trực vì laptop không phải cơ chế bắt buộc MVP.
- Tránh áo vest doanh nhân, huy hiệu công ty, vẻ giàu có hoặc tư thế thám tử.

### Thu — npc_thu

- Cuối tuổi 20 đến đầu tuổi 30 theo Character Document.
- Tạo hình thực tế, nhanh nhẹn do công việc; trang phục lao động/đời thường phù hợp việc giao nhận nông sản.
- Có thể dùng giỏ/thùng hàng làm props cảnh khi cần; không gắn prop vào mọi frame nếu che dáng.
- Không tạo hình “bí ẩn”, đối đầu hoặc buộc tội; sắc thái của cô là thẳng thắn và thực tế.
- Màu nhận diện có thể dùng SA-WOOD/SA-LEAF ở chi tiết nhỏ; không biến cô thành biểu tượng của một vùng miền.

### Khách hàng

- Dùng một hoặc hai silhouette phổ thông, không đặt tên/tiểu sử riêng.
- Archetype có thể dùng lại giữa các đơn; khác biệt ưu tiên qua order UI, không yêu cầu nhiều sprite.
- Không tạo khách thành yếu tố cản đường hoặc gợi manh mối cốt truyện.

## 4. Kích thước, hướng và biểu cảm

- Canvas tham chiếu: 16 × 24 px; giữ tỷ lệ nhất quán giữa Minh và NPC.
- Điểm neo tại chân giữa sprite. Vùng chân là mốc Y-sort.
- Camera A dùng bốn hướng di chuyển nếu gameplay cho phép tự do đi bốn hướng: lên, xuống, trái, phải. Không tạo hướng chéo riêng trong MVP.
- World sprite không cần khẩu hình. Hội thoại mang thông tin bằng UI/portrait hoặc văn bản.
- Biểu cảm cần thiết: trung tính/chờ; tương tác/đang nghe; phản hồi thành công hoặc khách thất vọng nếu trạng thái đơn có thể đọc tốt hơn bằng animation.

Đặc tả frame và ưu tiên nằm trong Animation Guide; bảng trạng thái và số lượng asset nằm trong Asset Registry.

## 5. Portrait

Portrait chỉ làm khi dialogue UI MVP thực sự dùng hình chân dung. Dùng crop đầu/vai, tối đa 3 sắc độ chính cho mỗi mảng lớn, đường viền và nền theo palette. Nếu không có portrait, dialogue vẫn phải nhận diện người nói bằng tên, không dùng hình thay thế làm placeholder nhầm với asset duyệt.

## 6. Quy trình duyệt

1. Silhouette đen trên nền trung tính.
2. Bản màu phẳng theo palette.
3. Test ở 16 × 24, 1× và 2× trong Camera A.
4. Kiểm tra bốn hướng, sorting và frame animation.
5. Duyệt cùng Character Document/NPC Database và checklist.

---

*Hết Character Design Guide.*
