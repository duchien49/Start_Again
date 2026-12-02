# ASSET REGISTRY / MANIFEST — START AGAIN

## Thông tin tài liệu

| Thuộc tính | Nội dung |
| :--- | :--- |
| Phiên bản | 1.0 |
| Trạng thái | Registry MVP đã khởi tạo; production assets chưa có |
| Ngày cập nhật | 01/12/2026 |
| Quy tắc tên | sa_[nhóm]_[id]_[biến thể]_[trạng thái].ext |
| Cập nhật cùng | Art Vision, Scope, Character/NPC, Location/Level, Tech Art |

## 1. Trạng thái hiện tại

Các thư mục assets/characters, assets/environment và assets/ui hiện chỉ có temp.txt rỗng. Không có asset sản xuất nào đạt nghiệm thu. Prototype Godot đi kèm tài liệu vẽ hình bằng GDScript; đây là công cụ kiểm tra bố cục, không được coi là art asset final.

## 2. Registry MVP

| Asset ID | Tên/đầu ra | Nhóm | Ưu tiên | Đích dự kiến | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ART-PROT-001 | Scene kiểm tra Camera A và pixel scale | Prototype | MUST | Art & Assets/Prototype/GodotArtStyle | Source prepared; runtime untested |
| CHR-MINH-001 | Minh world sprite, 4 hướng idle/walk | Character | MUST | assets/characters | Planned |
| CHR-THU-001 | Thu world sprite, idle/talking | Character | MUST | assets/characters | Planned |
| CHR-CUST-001 | Archetype khách dùng lại | Character | MUST | assets/characters | Planned |
| ANM-MINH-001 | Minh idle/walk/interact | Animation | MUST | assets/characters | Planned |
| ANM-THU-001 | Thu idle/talk, không có lịch di chuyển | Animation | MUST | assets/characters | Planned |
| ENV-TILE-001 | Bộ tile nền/lối đi tối thiểu | Environment | MUST | assets/environment | Planned |
| ENV-STALL-001 | Quầy đồ uống: mặt quầy/canopy/điểm tương tác | Environment | MUST | assets/environment | Planned |
| ENV-HOME-001 | Landmark điểm bắt đầu | Environment | MUST | assets/environment | Planned |
| ENV-COMMUNITY-001 | Góc gặp cộng đồng và ghế/băng | Environment | MUST | assets/environment | Planned |
| ENV-PROP-001 | Props nguyên liệu/thùng nhận hàng | Environment | MUST | assets/environment | Planned |
| ENV-CLUE-001 | Phiếu giao nhận tương tác | Environment/Narrative | MUST | assets/environment | Planned |
| UI-HUD-001 | HUD objective/trạng thái ca | UI | MUST | assets/ui | Planned |
| UI-ORDER-001 | Panel order/recipe | UI | MUST | assets/ui | Planned |
| UI-DIALOGUE-001 | Dialogue/choice panel | UI | MUST | assets/ui | Planned |
| UI-SUMMARY-001 | Shift summary | UI | MUST | assets/ui | Planned |
| UI-MENU-001 | Main/pause/save status | UI | MUST | assets/ui | Planned |
| UI-ICON-001 | Icon set tương tác/trạng thái | UI | SHOULD | assets/ui | Planned |
| VFX-001 | VFX độc lập | VFX | Không sản xuất MVP | — | Deferred; UI feedback đủ |
| CHR-HANH-001 | Cô Hạnh | Character | SHOULD/ngoài MVP bắt buộc | assets/characters | Backlog |
| CHR-BINH-001 | Bình | Character | OUT OF SCOPE slice đầu | assets/characters | Backlog |
| CHR-LAM-001 | Lâm | Character | OUT OF SCOPE slice đầu | assets/characters | Backlog |

## 3. Quy tắc trạng thái

- Planned: có yêu cầu, chưa bắt đầu.
- WIP: đang sản xuất, có owner và phiên bản nguồn.
- Review: đủ file, chờ art/in-game QA.
- Approved: đạt checklist, tích hợp được và có reviewer.
- Rework: có lỗi hoặc lệch brief; ghi lý do và phiên bản cần sửa.
- Deferred/Out of scope: không tính vào MVP và không được đưa vào build thay placeholder.

Mỗi lần cập nhật một dòng, điền thêm owner, source file, export file, dependency, reviewer, ngày và acceptance note. Không tự đổi ID khi đổi tên hiển thị.

## 4. Bằng chứng bàn giao

Asset Approved cần có nguồn chỉnh sửa, export, ảnh/screenshot trong scene, thông tin palette/frame/anchor cần thiết và checklist hoàn tất. Asset placeholder, ảnh ref hoặc hình prototype không có trạng thái Approved.

---

*Hết Asset Registry.*
