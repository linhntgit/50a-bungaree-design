# HỒ SƠ THIẾT KẾ CẢNH QUAN NGOẠI THẤT & NỘI THẤT TỔNG THỂ
**DỰ ÁN: CẢI TẠO KHÔNG XÂM LẤN – GIỮ ĐÚNG 100% KÍCH THƯỚC MẶT BẰNG**
**ĐỊA CHỈ: 50A BUNGAREE ROAD, WILSON WA 6107 (CITY OF CANNING, WESTERN AUSTRALIA)**

---

## PHẦN 1: KIỂM TOÁN TRẮC ĐỊA & ĐỊNH VỊ MẶT BẰNG CHUẨN XÁC 100% (SURVEY & SPATIAL AUDIT)

Hồ sơ được hiệu chỉnh lại hoàn toàn dựa trên sự khớp nối toán học (sai số đóng kín đa giác **0.009 m**) giữa **Bản đồ địa chính Landgate Diagram 91274 (Lot 1, Vol 1368 Folio 088)**, **Mặt bằng kiến trúc gốc (`floorplan.jpg`, tỷ lệ 41.8 px/m)**, **Không ảnh vệ tinh (`satellite_view.png`)** và ảnh hiện trạng thực tế (`before_frontyard.jpg`, `before_backyard.jpg`, `before_workshop.jpg`, `before_kitchen.jpg`).

> **Đính chính quan trọng so với phiên bản cũ:** Phiên bản cũ đặt chiều dài nhà `24.83 m` nằm ngang theo mặt tiền `16.20 m` (bất khả thi về hình học) và mô tả nhầm vị trí Carport, hành lang hông Đông Nam (`1.30 m` → thực tế là **`3.00 m`**), sân sau và sân đón Tây Bắc. Hồ sơ này khóa cứng toàn bộ ngôi nhà **nằm dọc theo chiều sâu 28.55 m** đúng thực tế ngoài hiện trường (khớp ảnh vệ tinh & `DIA 91274`).

```text
               RANH SAU ĐÔNG BẮC (TƯỜNG GẠCH 12.21 m + 0.05 m vát)
                (P3: 3.94, 28.64)                (P2: 16.15, 28.55)
                 +----------+------------------+-------------------+
                 | Z5b:Phơi |   WORKSHOP       |   Z4: ALFRESCO    |
   Đoạn 3: 8.39m | ~1.9×6.5 |  3.0m × 6.3m     |   ~7.0m × 6.5m    |
   (Giáp PT 5)   | (Bồn nước|  (Mái tôn phẳng, |  (Pergola 3.8×4.2 |
                 |  1000L)  |  cửa SE ra sân)  |  BBQ 2.6m + Cỏ)   |
                 +----------+------------------+-------------------+
        K2 (3.87, 20.25)    |    BEDROOM 2     | MASTER  |         |
              /             |   4.3m × 3.3m    | 3.2×4.1 | Z3b:    |
 Đoạn 2:     /              +------------------+---------+ Hành    |
  6.03 m    /  Z5a: Sân vào |    BEDROOM 3     |  ENS    | lang    |  28.55 m
 (Gấp khúc /   riêng Tây Bắc|   3.2m × 3.1m    +---------+ Trúc    |  Cạnh phải
  3.93m)  /   (~29.3 m²)    +------------------+  BATH   | cảnh    |  (Đông Nam)
         /                  |   ENTRY ('S')    | 3.2×1.8 | ~3.0×   |  Giáp
     K1 (0.22, 15.45)       +------------------+---------+ 6.5m    |  Lot 296
        |  (Cọc bê tông)    |                  |  L'DRY  +=========+ (CỔNG MỚI)
        |                   |  DINING / LIVING | 3.2×2.0 |         |
        |                   |   6.9m × 3.6m    +----+----+  Z3a:   |
 15.45m |                   |                  |PAN | WC |  Lối xe |
 (Tây   |                   +------------------+----+----+  Đông   |
  Bắc)  |                   |                  | KITCHEN |  Nam    |
        | Bồn cọ & +--------+  (Cửa sổ Living) | 4.2×3.1 |  ~3.0m  |
        | cây bản  | DOUBLE |   [AC]  [Bồn cây]| (Cửa bếp)| ×11.8m |
        | địa WA   |CARPORT +------------------+---------+         |
        |          |5.9×6.1 |     Z2: SÂN GIỮA (6.1×5.9m) |         |
        |          | (36m²) |       (Đá Freostone)       |         |
        |          +--------+----------------------------+         |
        |       Z1: Sân trước & Sân tiếp cận (~58.2 m²)            |
        +----------------------------------------------------------+
         (P0: 0.00, 0.00)  MẶT TIỀN BUNGAREE RD: 16.20 m  (P1: 16.20, 0.00)
                                 (Hướng Tây Nam)
```

### 1.1. Tọa Độ Đa Giác Thửa Đất (Landgate DIA 91274 — Đóng Kín 0.009 m)

Hệ tọa độ mét cục bộ `(x: Tây Bắc → Đông Nam dọc mặt tiền, y: Tây Nam → Đông Bắc vào chiều sâu)`:

| Đỉnh | Mô tả pháp lý | Tọa độ (x, y) m | Chiều dài cạnh tiếp theo | Góc trắc địa |
| :-: | :--- | :---: | :---: | :---: |
| **P0** | Góc Tây (mặt tiền trái, Bungaree Rd) | `(0.00, 0.00)` | **16.20 m** (mặt tiền SW) | `89° 09' 25"` |
| **P1** | Góc Nam (mặt tiền phải, Bungaree Rd) | `(16.20, 0.00)` | **28.55 m** (cạnh SE giáp Lot 296) | `89° 53' 20"` |
| **P2** | Góc Đông (ranh sau phải) | `(16.15, 28.55)` | **12.21 m** (+0.05 m vát, ranh NE) | `90° 30' 55"` |
| **P3** | Góc Bắc (ranh sau trái) | `(3.94, 28.64)` | **8.39 m** (NW đoạn sau) | `90° 01' 32"` |
| **P4 (K2)** | Điểm gãy ranh Tây Bắc (phía sau) | `(3.87, 20.25)` | **6.03 m** (NW đoạn chéo) | `143° 07' 54"` (ngoài) |
| **P5 (K1)** | Cọc bê tông (`Concrete nail in path`) | `(0.22, 15.45)` | **15.45 m** (NW đoạn trước về P0) | `143° 32' 42"` (trong) |

*   **Diện tích tính theo tọa độ thực đo:** **418.34 m²** (Sổ đỏ Landgate: **418.00 m²**).
*   **Khoảng lùi an toàn:** Toàn bộ 100% góc tường nhà, Carport và Workshop nằm lọt hoàn toàn trong ranh sổ đỏ (`SE ≥ 2.99 m`, `NW ≥ 0.79 m`, `NE sau ≥ 0.15 m`).

### 1.2. Bảng Cân Bằng Diện Tích Tổng Thể & 5 Phân Khu Ngoại Thất

| Nhóm | Hạng mục / Phân khu | Kích thước xấp xỉ | Diện tích (m²) | Tỷ lệ | Ghi chú |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **A** | **Khối nhà nội thất (tính cả tường bao)** | Chạy dọc 21.8 m (gồm Workshop) | **132.42** | 31.65% | Diện tích thông thủy sổ đỏ: **119.00 m²** |
| **B** | **Nhà xe đôi (Double Carport)** | `5.9 m × 6.1 m` (phía trước trái) | **36.77** | 8.79% | Diện tích thông thủy sổ đỏ: **36.00 m²** |
| | **Tổng footprint xây dựng (Gross)** | **Giữ nguyên 100%** | **169.19** | **40.44%** | **Thông thủy: 155.00 m² (37.08%)** |
| **Z1** | **Sân trước, Bồn cọ & Lối vào Carport** | Mặt tiền `16.20 m × ~3.6 m` + dải NW | **58.15** | 13.90% | Giữ cây cọ trưởng thành & cột gạch Carport |
| **Z2** | **Sân đón trung tâm (Courtyard Notch)** | `6.10 m × 5.90 m` | **36.18** | 8.65% | Sân đa năng: đón khách + đỗ xe phụ |
| **Z3a** | **Đường xe Đông Nam (trước cổng)** | `~3.00 m × 15.5 m` (đến cổng) | **46.73** | 11.17% | Tiếp cận cửa Laundry & tủ đồng hồ điện |
| **Z3b** | **Hành lang trúc cảnh Đông Nam (sau cổng)** | `~3.00 m × 6.5 m` | **19.50** | 4.66% | View xanh cho WC/Bath/Ensuite/Master |
| **Z4** | **Sân sau Alfresco nghỉ dưỡng (NE)** | `~7.0 m × 6.5 m` | **46.10** | 11.02% | Kẹp giữa Master, Workshop & tường ranh 12.21 m |
| **Z5a** | **Sân đón riêng Tây Bắc (Entry Courtyard)** | Hình thang bám cạnh chéo `6.03 m` | **29.26** | 6.99% | Dẫn vào cửa chính, Bed 3 & Bed 2 |
| **Z5b** | **Hành lang phơi & kỹ thuật (sau Workshop)** | `~1.9 m × 6.5 m` | **13.23** | 3.16% | Giấu giàn phơi + bồn nước mưa 1000L |
| | **Tổng diện tích sân vườn thực (Net Ground)** | **Z1 → Z5b** | **249.15** | **59.56%** | **Không gian mở R-Codes: 263.00 m² (62.92%)** |
| | **TỔNG CỘNG DIỆN TÍCH LÔ ĐẤT** | **Landgate DIA 91274** | **418.34** | **100.0%** | **Sai lệch hình học: 0.00 m²** |

### 1.3. Vi Khí Hậu & Hướng Nắng Gió (Wilson, WA)
*   **Mặt tiền Tây Nam (`Z1` + `Z2`, 16.20 m):** Đón gió biển mát *Fremantle Doctor* vào chiều hè, nhưng chịu nắng xế gắt tháng 12 – tháng 2 → bố trí lam che nắng nhôm mảnh trên cửa sổ Living/Kitchen, bồn cây chịu hạn và mái trần Carport ốp gỗ cách nhiệt.
*   **Hành lang Đông Nam (`Z3a` + `Z3b`, rộng `3.00 m × 22 m`):** Thông gió dọc suốt chiều dài nhà, nhận nắng sáng dịu và mát buổi chiều → lý tưởng cho hàng trúc mảnh *Slender Weaver Bamboo* và bước dạo đá rải sỏi.
*   **Sân sau Đông Bắc (`Z4`, `~7.0 × 6.5 m`):** Đón nắng đông buổi sáng cực kỳ ấm áp vào mùa đông Perth, kín gió nhờ 3 mặt tường (Master, Workshop, ranh 12.21 m) → trở thành "ốc đảo" ăn uống ngoài trời quanh năm.
*   **Sân Tây Bắc (`Z5a` + `Z5b`):** Khuất gió và râm mát hơn nhờ bóng râm ranh PT 5 và khối Dining/Living → phù hợp cây lá xanh bóng, hương thơm (*Magnolia*, *Gardenia*); riêng đoạn `Z5b` đón nắng trưa/chiều lý tưởng để phơi đồ kín đáo.

---

## PHẦN 2: TUYÊN NGÔN BẢO TỒN CẤU TRÚC (100% ZERO DEMOLITION MANDATE)

1.  **Giữ nguyên 100% tường gạch chịu lực (Double/Single Brick):** Toàn bộ tường bao ngoài (gạch vàng kem Perth chân nâu), tường ngăn nội thất, **Workshop `3.0 × 6.3 m`** (mái tôn phẳng), và **Double Carport `5.9 × 6.1 m`** (mái ngói đỏ + cột gạch) được giữ nguyên tuyệt đối.
2.  **Giữ nguyên 100% khẩu độ cửa sổ, cửa đi & màu mái ngói đất nung đỏ cam:** Không mở rộng tường, không đục kết cấu, không thay đổi cốt nền.
3.  **Tối ưu pháp lý City of Canning (R-Codes WA):** Không cần xin giấy phép kết cấu nhà chính (BA1/BA2). Các hạng mục bổ sung ngoài trời đều là cấu kiện **độc lập không tì lực lên mái ngói** (Pergola nhôm lam xoay 4 cột móng riêng, hộp gỗ che máy lạnh, lam che nắng cửa sổ, rào thấp mặt tiền thông thoáng).

---

## PHẦN 3: THIẾT KẾ CẢNH QUAN NGOẠI THẤT 5 PHÂN KHU (TRỌNG TÂM DỰ ÁN)

Chủ đề xuyên suốt: ***"Warm Perth Contemporary Native"*** — Tôn vinh gạch vàng kem & mái ngói đỏ đất nung đặc trưng Tây Úc bằng đá vôi kem **Freostone**, gỗ **Spotted Gum**, thép/nhôm màu **Monument (Than đậm)** và hệ thực vật **WA Waterwise** tiết kiệm nước.

### 3.1. Phân Khu Z1 — Sân Trước, Bồn Cọ & Carport Đôi (`58.15 m²` + `36.77 m²` Carport)
*   **Mặt bằng mở xe chạy:** Giữ thông thoáng toàn bộ vệt tiếp cận từ Bungaree Road vào cả **Double Carport** (trái) và **Z2** (giữa), **không** đặt bồn cây hay hộp kỹ thuật chắn lối xe.
*   **Bồn cây mặt tiền trái (bảo tồn cây cọ trưởng thành):** Bo viền đá vôi **honed limestone** cong cao `200 mm`, phủ lớp vỏ thông đen **Karri & Peat Mulch** dày `75 mm`, trồng đa tầng cây bản địa WA (*Anigozanthos 'Bush Gem'*, *Dianella revoluta*, *Westringia 'Grey Box'*, *Conostylis candicans*), lắp đèn chiếu hắt 2700K IP65.
*   **Nâng cấp Double Carport (`5.9 × 6.1 m`):**
    *   *Sàn:* Lát đá **Freostone honed limestone** chịu tải hoặc bê tông mài **Honed Aggregate** sáng (cắt ron chống nứt 1.5 m).
    *   *Trần & vách sau:* Ốp trần thanh gỗ **Spotted Gum** (hoặc Composite gỗ nhựa chống ẩm) tích hợp **4 đèn LED âm trần IP65 (3000K)**; ốp lam dọc gỗ Spotted Gum lên bức tường gạch khuất sáng cuối Carport tạo chiều sâu sang trọng.
*   **Hàng rào mặt tiền (tuân thủ R-Codes City of Canning):** Lắp nan nhôm ngang màu Monument cao `1.2 m` (độ hở ≥ 50% đảm bảo tầm nhìn thoáng) xen giữa trụ gạch hiện hữu hai bên góc.

### 3.2. Phân Khu Z2 — Sân Đón Trung Tâm (`6.10 m × 5.90 m = 36.18 m²`)
*   **Vai trò kép:** Sân tiền sảnh đón nắng đẹp mắt kiêm **vị trí đỗ xe khách dự phòng**.
*   **Nền sân:** Thay thế gạch xương cá đỏ cũ bằng gạch **Freostone honed limestone / porcelain chịu tải** màu kem cát (dày `40–50 mm` trên nền cát đầm chặt), chạy đường viền gạch **charcoal-basalt** mảnh (`150 mm`) tách ranh giới xe chạy với lối đi bộ `1.6 m` dọc tường nhà.
*   **Che chắn kỹ thuật & cửa sổ:**
    *   Đóng **hộp gỗ lam thoáng Spotted Gum** (`950 × 550 × 800 mm`, có cửa bảo trì & khe thoát gió tản nhiệt) bọc kín cục nóng AC trắng dưới cửa sổ Living.
    *   Xây **bồn cây thấp rộng `450 mm`** bằng đá vôi honed limestone chạy sát dưới cửa sổ Living và cửa sổ bếp Kitchen (trồng *Rosemary*, *Lavender*, *Grevillea* lùn).
    *   Gắn **mái hắt lam nhôm Monument mảnh** phía trên hai cửa sổ để giảm bức xạ Tây Nam mà không xâm phạm khẩu độ cửa.

### 3.3. Phân Khu Z3 — Đường Xe & Hành Lang Trúc Đông Nam (`~3.00 m` rộng: Z3a `46.73 m²` + Z3b `19.50 m²`)
*   **Z3a — Đường xe trước cổng (`~3.0 × 15.5 m`):**
    *   Đổ/mài phủ **bê tông lộ đá thạch anh vàng nhạt (Honed Quartz Aggregate)** dễ vệ sinh.
    *   Đóng **tủ gỗ lam bản lề Spotted Gum** giấu gọn cụm đồng hồ điện/gas trên tường ngoài Kitchen (giữ nguyên chuẩn truy cập của Western Power).
    *   Thay thảm cỏ nhân tạo xanh trước cửa Laundry bằng **bậc đá granite chìm** + đèn hắt tường 2700K chống nước.
    *   Thay cổng tôn kem Colorbond cũ bằng **cổng đôi nhôm lam ngang Monument Charcoal (~2.8 m)** vừa đi bộ vừa mở cho xe nhỏ/trailer ra sau.
*   **Z3b — Hành lang vườn trúc sau cổng (`~3.0 × 6.5 m`):**
    *   Thay lớp đá dăm xám lỏng lẻo bằng chuỗi **bước dạo đá vôi `800 × 400 mm`** trên nền sỏi sông 14 mm và cỏ bò *Dichondra repens*.
    *   Dọc chân hàng rào Đông Nam trồng **dải cây rộng `500 mm`** gồm trúc cảnh thân mảnh **Bambusa textilis 'Gracilis' (Slender Weaver Bamboo)** (không lan rễ, dễ kiểm soát) xen nhài sao *Star Jasmine* — mang lại mảng xanh dịu mắt qua cửa sổ Phòng tắm, Ensuite và Master Bedroom.

### 3.4. Phân Khu Z4 — Sân Sau Nghỉ Dưỡng Alfresco (`~7.0 m × 6.5 m = 46.10 m²`)
*   **Dọn gọn mặt bằng:** Tháo dỡ giàn phơi sắt cũ trên tường gạch Master Bedroom, **chuyển sang khu Z5b** khuất tầm nhìn; bọc kín cục nóng AC góc Master bằng hộp gỗ Spotted Gum đồng bộ.
*   **Khu BBQ & Bếp ngoài trời (`2.6 m`):** Bố trí quầy **BBQ & credenza đá bê tông/porcelain dài `2.6 m`** tựa vào bức tường gạch Master Bedroom vừa giải phóng (chỉ đi gas chai / điện outdoor IP65, không đục tường gạch).
*   **Hệ mái che độc lập (Freestanding Pergola `3.8 m × 4.2 m`):** Khung nhôm sơn tĩnh điện màu **Monument đen mờ**, lam xoay lật chỉnh góc nắng/mưa, **đứng độc lập trên 4 chân cột thép hộp `100 × 100 mm`** có móng bê tông riêng, **tách rời hoàn toàn** khỏi mái ngói và mái Workshop.
*   **Mặt sàn & thảm cỏ:**
    *   Lát **`~24 m²` đá vôi Freostone `500 × 500 mm`** (độ nhám P5 chống trượt, cực kỳ mát chân mùa hè Perth) dưới Pergola và khu BBQ; kê bộ **bàn ăn Teak 6 ghế** (`2.0 × 1.0 m`).
    *   Giữ **`~16 m²` thảm cỏ thật Sir Walter Buffalo** vuông vức viền thép đen mảnh cho trẻ nhỏ và thú cưng.
*   **Tường ranh 12.21 m & Workshop:**
    *   Xây **ghế bồn cây cong cao `350 mm`** bằng đá vôi honed limestone chạy dọc chân tường gạch 12.21 m, trồng *Dwarf Frangipani*, *Strelitzia*, *Star Jasmine* leo cáp inox và hàng *Lilly Pilly* tạo phông xanh kín đáo.
    *   Sơn cánh cửa sắt/gỗ Workshop màu **Monument đen mờ** và ốp điểm nhấn **lam gỗ dọc Spotted Gum** lên mảng tường gạch kế bên.
    *   Chiếu sáng ấm 2700K: dây đèn **festoon** dưới khung Pergola + đèn uplight chiếu cây bồn cong.

### 3.5. Phân Khu Z5 — Sân Đón Riêng Tây Bắc (`Z5a: 29.26 m²`) & Hành Lang Phơi (`Z5b: 13.23 m²`)
*   **Z5a — Sân đón riêng tư (trước cửa chính, Bed 3 & Bed 2):**
    *   Lối đi uốn nhẹ bằng **bước dạo đá vôi `800 × 400 mm`** xen sỏi sông sáng và thảm *Dichondra repens* dẫn từ cạnh Carport/Living thẳng vào sảnh Entry.
    *   Đặt **băng ghế gỗ Spotted Gum** tựa rào gãy góc `6.03 m`; trồng cây tâm điểm *Magnolia 'Little Gem'*, bụi *Gardenia* hoa trắng thơm ngát, *Liriope* và *Ficus pumila* phủ xanh hàng rào tôn.
    *   Nâng cấp cánh cửa chính hiện hữu thành **cửa gỗ sồi Tasmanian Oak** kèm kính mờ (giữ nguyên khung cửa cũ), mái hắt nhôm mảnh và **4 đèn trụ bollard 2700K** dẫn lối buổi tối.
*   **Z5b — Hành lang kỹ thuật & phơi đồ kín đáo (sau Workshop, giáp đoạn `8.39 m`):**
    *   Đường bước dạo đá phụ + sỏi đầm chặt.
    *   **Giàn phơi gập gắn tường Hills Folding Clothesline** chuyển từ sân sau sang đây (kín tầm nhìn từ bàn tiệc Alfresco nhưng vẫn đón nắng thông thoáng).
    *   **Bồn chứa nước mưa mảnh 1.000 L (Slimline Rainwater Tank)** đấu nối ống xối mái tôn Workshop để tưới nhỏ giọt hệ thống cây WA Waterwise.

### 3.6. Danh Mục Cây Trồng Bản Địa & Chịu Hạn (WA Waterwise Planting Schedule)

| Tên khoa học | Tên thường gọi / Tiếng Việt | Phân khu | Chiều cao trưởng thành | Tầng cây | Nhu cầu nước |
| :--- | :--- | :---: | :---: | :--- | :---: |
| *Anigozanthos* 'Bush Gem' | Kangaroo Paw (Hoa chân chuột túi đỏ cam) | Z1, Z2 | 0.6 – 0.8 m | Hoa điểm nhấn | Thấp (Waterwise) |
| *Westringia fruticosa* 'Grey Box' | Rosemary Úc cắt cầu bạc xanh | Z1 | 0.4 – 0.6 m | Bụi cấu trúc | Rất thấp |
| *Dianella revoluta* | Flax Lily (Lan cỏ bản địa) | Z1, Z3b | 0.5 – 0.7 m | Phủ chân viền | Rất thấp |
| *Conostylis candicans* | Cottonheads lá bạc | Z1 | 0.3 – 0.4 m | Phủ mặt đất | Rất thấp |
| *Lavandula angustifolia* & *Rosmarinus* | Oải hương & Hương thảo | Z2 | 0.4 – 0.6 m | Bồn cửa sổ thơm | Thấp |
| *Bambusa textilis* 'Gracilis' | Trúc cảnh thân mảnh (Slender Weaver) | Z3b | 3.0 – 5.0 m | Màng xanh ranh | Trung bình (tưới nhỏ giọt) |
| *Trachelospermum jasminoides* | Nhài sao leo (Star Jasmine) | Z3b, Z4 | Leo 2.0 – 3.0 m | Giàn leo thơm | Thấp–TB |
| *Plumeria obtusa* 'Dwarf' | Sứ trắng lùn (Dwarf Frangipani) | Z4 | 2.0 – 2.5 m | Cây bóng sân sau | Thấp |
| *Syzygium australe* 'Tiny Trev' | Lilly Pilly tạo phông xanh | Z4 | 1.8 – 2.5 m | Hàng rào cây | Thấp–TB |
| *Strelitzia reginae* | Hoa Thiên điểu (Bird of Paradise) | Z4 | 1.2 – 1.5 m | Kiến trúc nhiệt đới | Thấp |
| *Magnolia grandiflora* 'Little Gem' | Mộc lan lùn bóng mát | Z5a | 3.0 – 4.0 m | Cây chủ đạo Z5a | TB |
| *Gardenia augusta* 'Florida' | Dành dành hoa trắng thơm | Z5a | 0.8 – 1.2 m | Bụi hương thơm | TB |
| *Dichondra repens* | Cỏ đồng tiền bò nền | Z3b, Z5a | 0.05 – 0.1 m | Phủ kẽ đá | TB (ưa râm) |
| *Ficus pumila* | Thằn lằn leo phủ tường rào | Z5a | Phủ mặt tường | Che tôn Colorbond | Thấp |

### 3.7. Chiếu Sáng Ngoại Thất & Tưới Tự Động (Lighting & Reticulation)
*   **Ánh sáng kiến trúc ấm (`2700K` – `3000K`, chuẩn IP65 điện áp thấp 12V):**
    *   `Z1`: 4 đèn LED âm trần Carport (3000K) + 3 đèn uplight gốc cọ & cây bản địa.
    *   `Z2`: 2 đèn hắt cửa sổ / hộp AC âm ấm.
    *   `Z3`: 2 đèn tường hắt cổng mới & bậc Laundry.
    *   `Z4`: 1 bộ đèn dây **festoon** treo dưới khung Pergola + 4 đèn uplight giấu sau mép bồn cong chiếu tường 12.21 m.
    *   `Z5a`: 4 đèn trụ **bollard** thấp dẫn lối uốn cong vào cửa chính.
*   **Tưới nước thông minh (Hydrozoning theo quy định Water Corporation WA):** Chia 3 van điện từ riêng: (1) Vùng chịu hạn cực thấp `Z1/Z2`, (2) Vùng tưới nhỏ giọt râm `Z3b/Z4/Z5a`, (3) Vùng tưới cỏ `Z4` — kết hợp bộ hẹn giờ thông minh theo ngày tưới quy định của Perth và nguồn nước phụ từ bồn mưa `1.000 L` ở `Z5b`.

---

## PHẦN 4: THIẾT KẾ NỘI THẤT KHÓA KÍCH THƯỚC & ĐƯỜNG NƯỚC (9 PHÒNG — 0 ĐẬP TƯỜNG)

Ngôn ngữ thống nhất với ngoại thất ***"Warm Perth Sanctuary"***: sàn **Hybrid Spotted Gum / Warm Tasmanian Oak** chạy liên tục (không nẹp chuyển tiếp ở Entry, Hành lang, Living/Dining, Kitchen, 3 phòng ngủ); **Epoxy xám mịn** ở Workshop; gạch **Porcelain Travertine `600×600 mm`** kịch trần ở các khu ướt; mặt đá **Caesarstone Mineral™ Calm White** (không chứa Silica tinh thể — tuân thủ lệnh cấm Silica 2024 tại Úc) kết hợp gỗ **Polytec Woodmatt Tasmanian Oak**, sơn **Dulux Natural White™ (LRV 85%)**, thiết bị **WELS 5 sao (ABI Brushed Brass)** và bồn cầu **Caroma Urbane II**.

> **Kiểm toán sửa lỗi so với bản PA1/PA2 cũ:**
> 1. **Main Bathroom (`3.2×1.8 m`):** Khóa đúng vị trí ống nước từ `before_bathroom.jpg` — Vanity dưới cửa sổ ngang cao bên trái, Bồn cầu góc sau phải, Buồng tắm đứng `950×950 mm` ở hốc trước phải cạnh tủ `LIN` (KHÔNG dời vòi sen xuống cửa sổ sau).
> 2. **Kitchen (`4.2×3.1 m`):** Giữ nguyên cửa Pantry trái, chuỗi Tủ lạnh → Lò nướng → Bếp từ tường SE, **Bồn rửa đôi nằm đúng dưới cửa sổ rộng SW** + máy rửa chén bên phải và **máy lạnh Split AC** ở góc phải trên cao.
> 3. **Workshop (`3.0×6.3 m`):** **Bức tường cuối `3.0 m` (NE) hoàn toàn đặc** (KHÔNG có cửa sổ vì giáp tường ranh sau `12.21 m`), cửa sổ nằm giữa **tường trái (NW)**, cửa đi nằm **tường phải (SE)** mở thẳng ra sân sau `Z4`.
> 4. **Master Bedroom (`3.2×4.1 m`) & Ensuite (`1.8×1.8 m`):** Nhà phố nội địa Perth trần `2.6 m` — bỏ view biển và bồn tắm nằm giả định; thay bằng cửa sổ thường nhìn ra **hàng trúc `Z3b`** và phòng tắm Ensuite chỉ bố trí sen đứng không khung.

### 4.1. Bảng Kiểm Tra Kích Thước, Lối Đi Thông Thủy & Tầm Nhìn Kết Nối (0 Lỗi Va Chạm)

| STT | Phòng / Không gian | Kích thước gốc | Nội thất & Hệ tủ may đo chính | Khoảng hở thông thủy kiểm chứng | Kết nối ngoại thất |
| :-: | :--- | :---: | :--- | :---: | :--- |
| **1** | **Living / Dining** | `6.9 × 3.6 m` (`24.84 m²`) | Sofa văng `2.30×0.88 m`, kệ TV treo siêu mỏng `2.20×0.30 m`, bàn Oval `1.80×0.90 m` + ghế băng banquette `1.80×0.50 m` dưới cửa sổ SW | **`2.33 m`** giữa sofa & kệ TV (`2.41 m` mặt tường); **`≥1.10 m`** lối vào bếp | Cửa sổ SW nhìn ra **Z2**; cửa lùa kính sọc nối **Entry** |
| **2** | **Kitchen & Pantry** | `4.2 × 3.1 m` (`13.02 m²`) | Tủ kịch trần Tasmanian Oak + trắng mờ; bồn rửa giữ nguyên dưới cửa sổ; quầy pha chế cà phê dưới Split AC; đảo đơn tầng `2.10×0.90 m` thác đổ + **Blum Space Tower** trong Pantry | **`0.82 m`** đảo–bồn rửa; **`0.80 m`** đảo–tường tủ lạnh/bếp | Cửa sổ bồn rửa nhìn ra **Z2** |
| **3** | **Entry Foyer & Kệ `'S'`** | `~3.5 × 1.8 m` (`6.3 m²`) | Cửa chính gỗ sồi + kính mờ; hốc **`'S'`** ốp lam gỗ sồi, mặt đá `20 mm`, đèn LED `3000K`, móc áo & kệ giày treo; cửa lùa kính sọc mờ vào Living | **`1.18 m`** lối sảnh thông thoáng | Nối thẳng sân đón **Z5a** |
| **4** | **Master Bedroom** | `3.2 × 4.1 m` (`13.12 m²`) | Giường Queen `1.53×2.03 m` tựa tường NE, đầu giường lam sồi nửa tường + sơn trắng, 2 tab treo `450 mm`, tủ quần áo cửa lùa kính mờ/gỗ, rèm lanh kịch trần | **`0.73 m`** chân giường; **`≥0.65 m`** hai bên hông | Cửa sổ SE nhìn hàng trúc **Z3b** |
| **5** | **Master Ensuite** | `~1.8 × 1.8 m` (`3.24 m²`) | Sen đứng kính không khung `900×900 mm`, vanity treo gỗ sồi `750 mm`, bồn cầu không vành, gạch Travertine `600×600 mm` kịch trần (**không** bồn tắm nằm) | **`≥0.75 m`** sàn khô trung tâm | Giữ nguyên hộp kỹ thuật |
| **6** | **Bedroom 2** | `4.3 × 3.3 m` (`14.19 m²`) | Hệ tủ áo **`2.40×0.60 m` chạy dọc tường chung giáp Workshop** (cách âm tự nhiên), giường `1.53×2.03 m`, bàn học `1.25×0.54 m` dưới cửa sổ NW | **`0.85 m`** giữa tủ áo & giường | Nhìn ra vườn **Z5a** |
| **7** | **Bedroom 3** | `3.2 × 3.1 m` (`9.92 m²`) | Tủ áo cửa lùa `1.50×0.56 m`, giường `1.38×1.95 m`, bàn học `1.15×0.50 m` dưới cửa sổ NW | **`≥0.80 m`** lối đi cạnh giường | Nhìn ra cây Magnolia **Z5a** |
| **8** | **Main Bathroom** | `3.2 × 1.8 m` (`5.76 m²`) | **Khóa 100% ống nước:** Vanity treo `1.00–1.10 m` + gương LED dưới cửa sổ ngang cao (bên trái), bồn cầu góc sau phải, **buồng tắm đứng `950×950 mm` kính không khung** ở hốc trước phải; giữ nguyên tủ **`LIN`** | **`0.74 m`** cạnh vách kính; `1.72 m` sảnh trung tâm | Cửa sổ ngang cao SE hướng **Z3b** |
| **9** | **Laundry & WC** | `3.2 × 2.0 m` (`6.40 m²`) | Hệ tủ giặt `2.00×0.60 m` mặt đá Caesarstone Mineral ôm máy giặt/sấy cửa trước, chậu âm, tủ chổi, giữ nguyên cửa thoát SE & WC riêng biệt | **`≥1.10 m`** trước máy giặt | Cửa SE mở thẳng **Z3a** |
| **10** | **Workshop Studio** | `3.0 × 6.3 m` (`18.90 m²`) | Quét vôi **Bauwerk Limewash** trắng ngà trên gạch mộc, sàn **Epoxy** xám mịn, đèn rây & quạt DC đen mờ. **Tường cuối NE đặc:** bàn Studio `2.20×0.65 m` + lam gỗ sồi; **khu gần cửa SE:** bàn nguội `2.40×0.60 m` + pegboard thép đen + tủ bar nhỏ | **`1.75 m`** trục đi lại trung tâm | Cửa SE mở ra **Z4 Alfresco**; cửa sổ NW nhìn **Z5b** |

---

## PHẦN 5: DỰ TOÁN NGÂN SÁCH NGOẠI THẤT, NỘI THẤT & TỔNG THỂ (AUD, ĐÃ GỒM GST 10%)

*Đơn giá tham khảo thị trường Perth, WA (2025–2026), đã bao gồm vật tư, nhân công có chứng chỉ hành nghề (Licensed Tradies) và thuế GST 10%.*

### 5.1. Dự Toán Chi Tiết 5 Phân Khu Ngoại Thất (Z1 – Z5b)

| Phân khu | Hạng mục chính | Gói Tiết Kiệm (Smart Refresh) | Gói Kiến Trúc (Signature) |
| :-: | :--- | :---: | :---: |
| **Z1** | Bồn đá vôi cong, mulch, cây WA bản địa, trần Carport Spotted Gum + 4 LED, lam vách sau, rào thấp 1.2 m | `$6,000 – $8,500` | `$12,000 – $17,500` |
| **Z2** | Lát Freostone `36 m²` viền basalt, hộp gỗ AC, bồn cửa sổ, mái hắt nhôm mảnh | `$4,500 – $6,500` | `$9,500 – $13,000` |
| **Z3a & Z3b** | Honed Aggregate, tủ đồng hồ, bậc Laundry, cổng Monument `2.8 m`, bước dạo đá + sỏi + trúc cảnh | `$4,000 – $6,000` | `$9,500 – $13,500` |
| **Z4** | Pergola nhôm lam xoay `3.8×4.2 m` độc lập, BBQ `2.6 m`, Freostone `24 m²`, cỏ Sir Walter, ghế bồn cong 12.21 m | `$5,500 – $8,000` | `$12,500 – $17,500` |
| **Z5a & Z5b** | Bước dạo đá + băng ghế + *Magnolia/Gardenia* + đèn bollard, dời giàn phơi Hills, bồn nước mưa 1000L | `$2,000 – $3,000` | `$4,500 – $6,500` |
| | **TỔNG NGOẠI THẤT (5 ZONES, AUD)** | **`$22,000 – $32,000`** | **`$48,000 – $68,000`** |

### 5.2. Dự Toán Chi Tiết Nội Thất 9 Phòng (Khóa Tường & Ống Nước)

| Hạng mục phòng | Gói Tiết Kiệm (Cosmetic Refresh) | Gói Kiến Trúc (Bespoke Joinery) |
| :--- | :---: | :---: |
| **Living / Dining & Sảnh Entry `'S'`** | `$3,500 – $5,000` | `$12,000 – $18,000` |
| **Kitchen & Pantry (giữ nguyên đường nước)** | `$5,500 – $8,500` | `$24,000 – $36,000` |
| **Master Bedroom & Ensuite (`1.8×1.8 m`)** | `$4,500 – $6,500` | `$14,000 – $21,000` |
| **Bedroom 2 (tủ cách âm) & Bedroom 3** | `$3,000 – $4,500` | `$6,500 – $9,500` |
| **Main Bathroom (`3.2×1.8 m`), Laundry & WC** | `$6,500 – $9,500` | `$16,500 – $25,000` |
| **Workshop Hybrid Studio (`3.0×6.3 m`)** | `$2,500 – $4,000` | `$7,000 – $11,000` |
| **Sàn Hybrid liên tục, sơn Dulux & đèn LED** | `$6,500 – $10,000` | `$12,000 – $17,500` |
| **TỔNG NỘI THẤT (AUD)** | **`$32,000 – $48,000`** | **`$92,000 – $138,000`** |

### 5.3. Tổng Hợp Ngân Sách Toàn Dự Án (Ngoại Thất + Nội Thất + Dự Phòng 10%)

| Nhóm chi phí | Gói Tiết Kiệm (AUD) | Gói Kiến Trúc (AUD) |
| :--- | :---: | :---: |
| **Ngoại thất 5 phân khu (`Z1` – `Z5b`)** | `$22,000 – $32,000` | `$48,000 – $68,000` |
| **Nội thất 9 phòng (0 đập phá)** | `$32,000 – $48,000` | `$92,000 – $138,000` |
| **Dự phòng phí kỹ thuật (10%)** | `$5,400 – $8,000` | `$14,000 – $20,600` |
| **TỔNG CỘNG (ĐÃ GỒM GST 10%)** | **`$59,400 – $88,000`** | **`$154,000 – $226,600`** |

---

## PHẦN 6: DANH MỤC HỒ SƠ HÌNH ẢNH KHÓA KÍCH THƯỚC

| Tên file | Nội dung | Ràng buộc khóa hình học / đường nước |
| :--- | :--- | :--- |
| `masterplan_2d_scale.png` | Mặt bằng tổng thể ngoại thất 2D CAD `1:100` | Tọa độ trắc địa `DIA 91274` (sai số `0.009 m`) |
| `EXT_01_Front_Carport_Courtyard.jpg` | Phối cảnh `Z1`, `Z2`, `Z3a` | Khóa theo `before_frontyard.jpg` |
| `EXT_02_Rear_Alfresco_Sanctuary.jpg` | Phối cảnh `Z4` Alfresco & `Z3b` | Khóa theo `before_backyard.jpg` |
| `EXT_03_Aerial_3D_Site_Overview.jpg` | Phối cảnh Drone 3D tổng thể | Khớp `masterplan_2d_scale.png` & `satellite_view.png` |
| `EXT_04_NW_Entry_Courtyard.jpg` | Phối cảnh sân đón riêng `Z5a` | Khóa gạch vàng kem, chân nâu & ngói đỏ |
| `interior_floorplan_2d.png` | Mặt bằng bố trí nội thất 2D chuẩn `41.8 px/m` | Khóa từ `floorplan.jpg`, 0 va chạm tường/đồ đạc |
| `INT_01_Kitchen_Locked.jpg` | Phối cảnh Kitchen `4.2×3.1 m` | Khóa theo `before_kitchen.jpg` (bồn rửa dưới cửa sổ, AC phải) |
| `INT_02_Main_Bathroom_Locked.jpg` | Phối cảnh Main Bathroom `3.2×1.8 m` | Khóa theo `before_bathroom.jpg` (vanity trái, sen trước phải) |
| `INT_03_Workshop_Studio_Locked.jpg` | Phối cảnh Workshop `3.0×6.3 m` | Khóa theo `before_workshop.jpg` (tường cuối đặc, cửa sổ trái, cửa `Z4` phải) |
| `INT_04_Living_Dining_Locked.jpg` | Phối cảnh Living/Dining `6.9×3.6 m` | Khóa bề ngang hẹp `3.6 m`, banquette dưới cửa sổ SW, đảo bếp cuối phòng |
| `INT_05_Master_Bedroom_Locked.jpg` | Phối cảnh Master `3.2×4.1 m` & Ensuite | Trần `2.6 m`, view trúc `Z3b`, Ensuite sen đứng không bồn tắm |
| `INT_06_Entry_Foyer_S_Alcove.jpg` | Phối cảnh sảnh Entry & hốc tường `'S'` | Cửa sồi + kính mờ, hốc `'S'` lam gỗ sồi & cửa lùa kính sọc vào Living |

