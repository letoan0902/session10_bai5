# Session 10 - Bài 5: Khởi tạo workflow SRS hoàn chỉnh

## 1. Phân tích và thiết kế luồng nghiệp vụ

### Tên module

Module Gợi ý sản phẩm thông minh cho Shop AI.

### Input

- `userId`: định danh người dùng đang xem sản phẩm.
- `currentProductId`: sản phẩm người dùng đang xem.
- Lịch sử mua hàng của người dùng.
- Danh sách sản phẩm liên quan theo category, brand, tags hoặc hành vi mua chung.
- Trạng thái tồn kho và trạng thái hiển thị của sản phẩm.
- Số lượng gợi ý mong muốn, ví dụ `limit = 5`.

### Output

- Danh sách sản phẩm gợi ý.
- Mỗi sản phẩm gồm: `productId`, `productName`, `category`, `price`, `score`, `reason`.
- Nếu không đủ dữ liệu cá nhân hóa, hệ thống trả về sản phẩm liên quan theo category hoặc sản phẩm bán chạy.

### Luồng xử lý đề xuất

```text
Người dùng mở trang chi tiết sản phẩm
        |
        v
Frontend gửi userId, currentProductId, limit
        |
        v
Backend kiểm tra sản phẩm hiện tại có tồn tại và đang hiển thị
        |
        v
Lấy lịch sử mua hàng của người dùng
        |
        v
Tìm sản phẩm liên quan dựa trên:
- Cùng category
- Được mua chung với sản phẩm hiện tại
- Phù hợp lịch sử mua hàng của người dùng
        |
        v
Loại bỏ sản phẩm hiện tại, sản phẩm hết hàng, sản phẩm bị ẩn
        |
        v
Tính điểm gợi ý và sắp xếp giảm dần
        |
        v
Trả về danh sách sản phẩm gợi ý
```

## 2. Workflow/Mega-Prompt đã sử dụng

```text
Vai trò:
Bạn là System Analyst phụ trách viết tài liệu SRS cho hệ thống thương mại điện tử Shop AI.

Mục tiêu:
Từ yêu cầu thô của khách hàng: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ", hãy phân tích và viết tài liệu SRS hoàn chỉnh cho module AI Product Recommendation.

Ngữ cảnh:
Shop AI có dữ liệu người dùng, sản phẩm, đơn hàng và lịch sử mua hàng. Module mới sẽ hiển thị danh sách sản phẩm gợi ý ở trang chi tiết sản phẩm. Hệ thống cần ưu tiên cá nhân hóa theo lịch sử mua hàng nhưng vẫn có phương án dự phòng khi người dùng mới chưa có lịch sử.

Ràng buộc:
- Không viết code.
- Phải xác định rõ Input và Output.
- Phải có Use Case Description.
- Phải có Functional Requirements với mã FR-REC-xx.
- Phải có Data Dictionary sơ bộ.
- Phải mô tả luồng chính và luồng ngoại lệ.
- Phải nêu cách xử lý khi người dùng chưa đăng nhập, chưa có lịch sử mua hàng, sản phẩm hiện tại hết hàng hoặc không đủ sản phẩm gợi ý.
- Trả lời bằng tiếng Việt có dấu.

Định dạng đầu ra:
1. Tên module.
2. Mục tiêu nghiệp vụ.
3. Input/Output.
4. Use Case Description.
5. Functional Requirements.
6. Data Dictionary sơ bộ.
7. Luồng chính.
8. Luồng ngoại lệ.
9. Ghi chú kiểm thử.
```

## 3. Text log kiểm chứng thực tế

```text
Người dùng:
Vai trò:
Bạn là System Analyst phụ trách viết tài liệu SRS cho hệ thống thương mại điện tử Shop AI.

Mục tiêu:
Từ yêu cầu thô của khách hàng: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ", hãy phân tích và viết tài liệu SRS hoàn chỉnh cho module AI Product Recommendation.

Ngữ cảnh:
Shop AI có dữ liệu người dùng, sản phẩm, đơn hàng và lịch sử mua hàng. Module mới sẽ hiển thị danh sách sản phẩm gợi ý ở trang chi tiết sản phẩm. Hệ thống cần ưu tiên cá nhân hóa theo lịch sử mua hàng nhưng vẫn có phương án dự phòng khi người dùng mới chưa có lịch sử.

Ràng buộc:
- Không viết code.
- Phải xác định rõ Input và Output.
- Phải có Use Case Description.
- Phải có Functional Requirements với mã FR-REC-xx.
- Phải có Data Dictionary sơ bộ.
- Phải mô tả luồng chính và luồng ngoại lệ.
- Phải nêu cách xử lý khi người dùng chưa đăng nhập, chưa có lịch sử mua hàng, sản phẩm hiện tại hết hàng hoặc không đủ sản phẩm gợi ý.
- Trả lời bằng tiếng Việt có dấu.

Định dạng đầu ra:
1. Tên module.
2. Mục tiêu nghiệp vụ.
3. Input/Output.
4. Use Case Description.
5. Functional Requirements.
6. Data Dictionary sơ bộ.
7. Luồng chính.
8. Luồng ngoại lệ.
9. Ghi chú kiểm thử.

AI:
# 1. Tên module

AI Product Recommendation - Gợi ý sản phẩm thông minh.

# 2. Mục tiêu nghiệp vụ

Module giúp Shop AI tự động hiển thị các sản phẩm liên quan khi người dùng đang xem một sản phẩm cụ thể. Mục tiêu là tăng khả năng mua thêm sản phẩm, cải thiện trải nghiệm cá nhân hóa và hỗ trợ người dùng khám phá sản phẩm phù hợp với lịch sử mua hàng của họ.

# 3. Input/Output

## Input

- userId: định danh người dùng. Có thể rỗng nếu người dùng chưa đăng nhập.
- currentProductId: định danh sản phẩm đang được xem.
- limit: số lượng sản phẩm gợi ý cần trả về.
- purchaseHistory: lịch sử mua hàng của người dùng.
- productCatalog: danh sách sản phẩm đang bán.
- inventoryStatus: trạng thái tồn kho.
- productRelationData: dữ liệu sản phẩm liên quan, mua chung hoặc cùng danh mục.

## Output

- recommendedProducts: danh sách sản phẩm gợi ý.
- Mỗi phần tử gồm productId, productName, categoryId, price, thumbnailUrl, score và reason.
- Nếu không có dữ liệu cá nhân hóa, hệ thống trả về sản phẩm cùng danh mục hoặc sản phẩm bán chạy.

# 4. Use Case Description

| Mục | Nội dung |
|---|---|
| Use Case ID | UC-REC-01 |
| Tên Use Case | Hiển thị gợi ý sản phẩm thông minh |
| Actor chính | Người dùng mua hàng |
| Stakeholder | Khách hàng, bộ phận kinh doanh, quản trị hệ thống |
| Trigger | Người dùng mở trang chi tiết sản phẩm |
| Pre-condition | Sản phẩm hiện tại tồn tại trong hệ thống |
| Post-condition | Hệ thống trả về danh sách sản phẩm gợi ý hợp lệ |
| Tần suất sử dụng | Cao, xảy ra mỗi lần người dùng xem chi tiết sản phẩm |

# 5. Functional Requirements

| Mã yêu cầu | Tên yêu cầu | Mô tả |
|---|---|---|
| FR-REC-01 | Nhận yêu cầu gợi ý | Hệ thống phải nhận currentProductId, userId nếu có và limit từ frontend. |
| FR-REC-02 | Kiểm tra sản phẩm hiện tại | Hệ thống phải xác minh sản phẩm hiện tại tồn tại và đang được phép hiển thị. |
| FR-REC-03 | Lấy lịch sử mua hàng | Nếu người dùng đã đăng nhập, hệ thống phải lấy lịch sử mua hàng để phục vụ cá nhân hóa. |
| FR-REC-04 | Gợi ý theo lịch sử mua hàng | Hệ thống ưu tiên sản phẩm phù hợp với danh mục, thương hiệu hoặc hành vi mua trước đó của người dùng. |
| FR-REC-05 | Gợi ý theo sản phẩm đang xem | Hệ thống phải tìm sản phẩm cùng category, cùng tags hoặc thường được mua chung với sản phẩm hiện tại. |
| FR-REC-06 | Loại bỏ sản phẩm không hợp lệ | Hệ thống không được gợi ý sản phẩm hiện tại, sản phẩm hết hàng, sản phẩm bị ẩn hoặc đã ngừng bán. |
| FR-REC-07 | Tính điểm gợi ý | Hệ thống phải tính score cho từng sản phẩm dựa trên mức độ liên quan, lịch sử mua hàng và độ phổ biến. |
| FR-REC-08 | Sắp xếp kết quả | Hệ thống phải sắp xếp sản phẩm theo score giảm dần và giới hạn số lượng theo limit. |
| FR-REC-09 | Xử lý người dùng mới | Nếu người dùng chưa đăng nhập hoặc chưa có lịch sử mua hàng, hệ thống dùng sản phẩm cùng danh mục hoặc bán chạy làm fallback. |
| FR-REC-10 | Trả dữ liệu cho frontend | Hệ thống trả về danh sách sản phẩm gợi ý kèm lý do gợi ý ngắn gọn. |

# 6. Data Dictionary sơ bộ

| Tên dữ liệu | Kiểu dữ liệu | Mô tả |
|---|---|---|
| userId | Long | ID người dùng đang xem sản phẩm. |
| currentProductId | Long | ID sản phẩm hiện tại. |
| limit | Integer | Số lượng sản phẩm gợi ý cần trả về. |
| productId | Long | ID sản phẩm được gợi ý. |
| productName | String | Tên sản phẩm được gợi ý. |
| categoryId | Long | ID danh mục sản phẩm. |
| price | Decimal | Giá bán hiện tại của sản phẩm. |
| score | Decimal | Điểm đánh giá mức độ phù hợp của sản phẩm gợi ý. |
| reason | String | Lý do sản phẩm được gợi ý, ví dụ "Cùng danh mục" hoặc "Phù hợp lịch sử mua hàng". |
| inventoryStatus | String | Trạng thái tồn kho của sản phẩm. |

# 7. Luồng chính

1. Người dùng mở trang chi tiết sản phẩm.
2. Frontend gửi request lấy gợi ý sản phẩm gồm currentProductId, userId nếu có và limit.
3. Hệ thống kiểm tra currentProductId có tồn tại và sản phẩm đang hiển thị.
4. Hệ thống lấy lịch sử mua hàng nếu người dùng đã đăng nhập.
5. Hệ thống tìm danh sách ứng viên gợi ý từ sản phẩm cùng category, cùng tags, sản phẩm thường mua chung và sản phẩm phù hợp lịch sử mua hàng.
6. Hệ thống loại bỏ sản phẩm không hợp lệ.
7. Hệ thống tính score cho từng sản phẩm.
8. Hệ thống sắp xếp giảm dần theo score.
9. Hệ thống trả về danh sách sản phẩm gợi ý cho frontend.

# 8. Luồng ngoại lệ

## Người dùng chưa đăng nhập

- Hệ thống không có userId nên không lấy lịch sử mua hàng cá nhân.
- Hệ thống dùng sản phẩm cùng category, cùng tags hoặc sản phẩm bán chạy làm kết quả gợi ý.

## Người dùng chưa có lịch sử mua hàng

- Hệ thống bỏ qua tiêu chí lịch sử mua hàng.
- Hệ thống ưu tiên sản phẩm liên quan đến currentProductId và sản phẩm phổ biến.

## Sản phẩm hiện tại hết hàng

- Hệ thống vẫn có thể hiển thị sản phẩm liên quan nếu sản phẩm hiện tại còn được phép xem.
- Hệ thống không được đưa chính sản phẩm hiện tại vào danh sách gợi ý.

## Sản phẩm hiện tại không tồn tại hoặc bị ẩn

- Hệ thống trả lỗi PRODUCT_NOT_FOUND hoặc PRODUCT_NOT_AVAILABLE.
- Không sinh danh sách gợi ý.

## Không đủ sản phẩm gợi ý

- Hệ thống trả về số lượng ít hơn limit nếu không đủ sản phẩm hợp lệ.
- Nếu không có sản phẩm nào, trả về danh sách rỗng kèm message phù hợp.

# 9. Ghi chú kiểm thử

- Kiểm thử người dùng đã đăng nhập và có lịch sử mua hàng.
- Kiểm thử người dùng chưa đăng nhập.
- Kiểm thử người dùng mới chưa có đơn hàng.
- Kiểm thử sản phẩm hiện tại không tồn tại.
- Kiểm thử loại bỏ sản phẩm hết hàng và sản phẩm bị ẩn.
- Kiểm thử limit bằng 0, limit âm và limit vượt mức cho phép.
- Kiểm thử kết quả không chứa chính currentProductId.
```
