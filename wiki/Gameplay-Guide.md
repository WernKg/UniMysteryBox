# 🎮 Cẩm Nang Hộp Quà Bí Ẩn — UniTuTien-MysteryBox

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Thao Tác & Cơ Chế Mở Hộp

- **Chuột Phải:** Mở hộp (`SELECT` chọn 1 món, `ALL` nhận toàn bộ, hoặc `RANDOM` quay Roulette).
- **Chuột Trái (`left-click-to-preview: True`):** Xem trước danh sách phần thưởng bên trong hộp.
- **`Shift + Chuột Phải` (`allow-bulk-open: True`):** Mở nhanh cả stack hộp cùng lúc.
- **Chống spam & dupe:** Cooldown **`2.0 giây`** giữa các lần mở, chặn đặt khối ra đất (`prevent-block-place: True`).

---

## 2. Chi Tiết Toàn Bộ 8 Loại Hộp Quà (`boxes.yml`)

### `starter_weapon_box` — ✦ Túi Trữ Vật Tân Thủ Khởi Đầu ✦
- **Vật liệu:** `CHEST` | **Chế độ mở:** `SELECT` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `kiem_tu` | Thanh Phong Bảo Kiếm (Kiếm Tu) | COMMON | Tự chọn 1 | Không | MMOItem `SWORD:RECRUIT_SWORD` |
| `ma_tu` | Huyết Nhận Quỷ Đao (Ma Tu) | COMMON | Tự chọn 1 | Không | MMOItem `DAGGER:BANDIT_DAGGER` |
| `loi_tu` | Lôi Kích Mộc Kiếm (Lôi Tu) | COMMON | Tự chọn 1 | Không | MMOItem `SWORD:ACOLYTE_HAMMER` |
| `phap_tu` | Hư Không Tụ Khí Trượng (Pháp Tu) | COMMON | Tự chọn 1 | Không | MMOItem `STAFF:NOVICE_STAFF` |
| `the_tu` | Thần Bộc Thiết Quyền (Thể Tu) | COMMON | Tự chọn 1 | Không | MMOItem `BOW:SCOUT_BOW` |
### `rare_weapon_box` — Rương Vũ Khí Tinh Anh Tự Chọn
- **Vật liệu:** `ENDER_CHEST` | **Chế độ mở:** `SELECT` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `warrior_sword` | Huyết Đao Cuồng Nộ | RARE | Tự chọn 1 | Không | MMOItem `SWORD:BERSERKER_GREATSWORD` |
| `mage_staff` | Quyền Trượng Băng Hà | RARE | Tự chọn 1 | Không | MMOItem `STAFF:FROST_STAFF` |
| `archer_bow` | Thần Cung Ưng Nhãn | RARE | Tự chọn 1 | Không | MMOItem `BOW:HAWKEYE_BOW` |
| `assassin_dagger` | Kịch Độc Song Trâm | RARE | Tự chọn 1 | Không | MMOItem `DAGGER:VENOM_DAGGER` |
| `paladin_hammer` | Thánh Quang Chiến Chùy | RARE | Tự chọn 1 | Không | MMOItem `HAMMER:RADIANT_HAMMER` |
### `epic_weapon_box` — Rương Vũ Khí Sử Thi Tự Chọn
- **Vật liệu:** `CHEST` | **Chế độ mở:** `SELECT` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `warrior_sword` | Long Lân Trảm Kiếm | EPIC | Tự chọn 1 | Không | MMOItem `SWORD:DRAGONSCALE_SWORD` |
| `mage_staff` | Trượng Ma Hỏa Long | EPIC | Tự chọn 1 | Không | MMOItem `STAFF:INFERNO_STAFF` |
| `archer_bow` | Phong Thần Tuyệt Cung | EPIC | Tự chọn 1 | Không | MMOItem `BOW:TEMPEST_BOW` |
| `assassin_dagger` | Tử Thần Dạ Trâm | EPIC | Tự chọn 1 | Không | MMOItem `DAGGER:NIGHTSHADE_DAGGER` |
| `paladin_hammer` | Thánh Hoàng Khải Hoàn Búa | EPIC | Tự chọn 1 | Không | MMOItem `HAMMER:TEMPLAR_HAMMER` |
### `legendary_weapon_box` — Rương Vũ Khí Huyền Thoại Tự Chọn
- **Vật liệu:** `BARREL` | **Chế độ mở:** `SELECT` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `warrior_sword` | Vô Cực Thần Kiếm | LEGENDARY | Tự chọn 1 | Không | MMOItem `SWORD:WARLORD_GREATSWORD` |
| `mage_staff` | Quyền Trượng Tinh Hà | LEGENDARY | Tự chọn 1 | Không | MMOItem `STAFF:ASTRAL_STAFF` |
| `archer_bow` | Thiên Lôi Thần Cung | LEGENDARY | Tự chọn 1 | Không | MMOItem `BOW:THUNDERLORD_BOW` |
| `assassin_dagger` | U Minh Huyết Đoản Đao | LEGENDARY | Tự chọn 1 | Không | MMOItem `DAGGER:BLOODSHADE_KATANA` |
| `paladin_hammer` | Thần Hoàng Seraph Búa | LEGENDARY | Tự chọn 1 | Không | MMOItem `HAMMER:SERAPH_HAMMER` |
### `mythic_weapon_box` — Rương Vũ Khí Thần Thoại Tự Chọn
- **Vật liệu:** `RESPAWN_ANCHOR` | **Chế độ mở:** `SELECT` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `warrior_sword` | Trảm Thần Kiếm Sáng Thế | MYTHIC | Tự chọn 1 | Không | MMOItem `SWORD:GENESIS_SWORD` |
| `mage_staff` | Hỗn Nguyên Ma Trượng | MYTHIC | Tự chọn 1 | Không | MMOItem `STAFF:CHAOS_STAFF` |
| `archer_bow` | Tinh Vân Thần Cung | MYTHIC | Tự chọn 1 | Không | MMOItem `BOW:NEBULA_BOW` |
| `assassin_dagger` | Vô Cực Hắc Ám Đao | MYTHIC | Tự chọn 1 | Không | MMOItem `DAGGER:ABYSSAL_DAGGER` |
| `paladin_hammer` | Bất Diệt Thánh Vương Chùy | MYTHIC | Tự chọn 1 | Không | MMOItem `HAMMER:ETERNAL_HAMMER` |
### `starter_bundle` — Gói Quà Tân Thủ Nhập Môn
- **Vật liệu:** `CHEST_MINECART` | **Chế độ mở:** `ALL` | **Số món nhận:** `4`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `item_sword` | Kiếm Tân Binh Khởi Đầu | COMMON | Nhận tất cả (100%) | Không | MMOItem `SWORD:RECRUIT_SWORD` |
| `item_armor` | Giáp Tân Binh Khởi Đầu | COMMON | Nhận tất cả (100%) | Không | MMOItem `ARMOR:RECRUIT_CHESTPLATE` |
| `coin_reward` | 50,000 Coin Khởi Nghiệp | UNCOMMON | Nhận tất cả (100%) | Không | `eco give %player% 50000` |
| `gacha_ticket` | 3x Vé Gacha Hoàng Gia | RARE | Nhận tất cả (100%) | Không | `gacha give %player% royal_ticket 3` |
### `dungeon_mystery_box` — Hộp Hầm Ngục Huyền Bí
- **Vật liệu:** `ENDER_CHEST` | **Chế độ mở:** `RANDOM` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `reward_common_1` | 25,000 Coin Ngục Tối | COMMON | Trọng số `40` (40.0%) | Không | `eco give %player% 25000` |
| `reward_uncommon_1` | 75,000 Coin & Bình Máu Lớn | UNCOMMON | Trọng số `30` (30.0%) | Không | `eco give %player% 75000` |
| `reward_rare_key` | Chìa Khóa Bạc Hầm Ngục (Khó) | RARE | Trọng số `15` (15.0%) | Không | `ud give %player% dungeon_key_silver 1` |
| `reward_epic_ticket` | 5x Vé Gacha Hoàng Gia | EPIC | Trọng số `10` (10.0%) | Không | `gacha give %player% royal_ticket 5` |
| `reward_legendary_box` | Rương Vũ Khí Huyền Thoại Tự Chọn | LEGENDARY | Trọng số `4` (4.0%) | ✔ Có | `mbox give %player% legendary_weapon_box 1`, `eco give %player% 200000` |
| `reward_mythic_box` | Rương Vũ Khí Thần Thoại Tự Chọn & Danh Hiệu | MYTHIC | Trọng số `1` (1.0%) | ✔ Có | `mbox give %player% mythic_weapon_box 1`, `lp user %player% permission set uniadventurertags.tag.dragon_slayer`, `eco give %player% 500000` |
### `tien_dan_than_hop` — ✦ Linh Đan Thần Hộp ✦
- **Vật liệu:** `PUFFERFISH` | **Chế độ mở:** `RANDOM` | **Số món nhận:** `1`

| ID | Phần Thưởng | Bậc | Tỉ Lệ / Kiểu | Broadcast | Vật Phẩm / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `reward_tu_khi` | Tụ Khí Đan x3 | COMMON | Trọng số `45` (45.0%) | Không | `ttadmin givepill %player% tu_khi_dan 3` |
| `reward_thanh_doc` | Thanh Độc Tẩy Tủy Đan x2 | UNCOMMON | Trọng số `25` (25.0%) | Không | `ttadmin givepill %player% thanh_doc_dan 2` |
| `reward_truc_co` | Trúc Cơ Đan x1 | RARE | Trọng số `15` (15.0%) | ✔ Có | `ttadmin givepill %player% truc_co_dan 1` |
| `reward_linh_khi` | 10,000 Linh Khí Tinh Thuần | EPIC | Trọng số `10` (10.0%) | ✔ Có | `ttadmin addlinhkhi %player% 10000` |
| `reward_nguyen_anh` | Nguyên Anh Đan x1 | LEGENDARY | Trọng số `5` (5.0%) | ✔ Có | `ttadmin givepill %player% nguyen_anh_dan 1` |
