# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## 1. Prompt thiết kế cho Antigravity (Đọc code & Cập nhật đặc tả)

```text
Hãy đóng vai trò là một System Analyst kiêm Technical Lead. Đọc đoạn code CartService.java dưới đây và thực hiện đồng thời 2 nhiệm vụ:

[Mã nguồn đầu vào]
@Service
public class CartService {
    @Autowired
    private CartRepository cartRepository;
    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
        
        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }
        cartRepository.save(item);
    }
}

Nhiệm vụ:
1. Phân tích và chỉ ra các lỗ hổng logic nghiêm trọng (Logic Flaws & Security Risks) trong đoạn code trên (gợi ý: kiểm tra số lượng mua âm, tồn kho sản phẩm...).
2. Xuất ra danh sách "Quy tắc nghiệp vụ (Business Rules)" chi tiết theo chuẩn SRS để đội ngũ Developer có căn cứ thực hiện bản vá logic này.
```

## 2. Kết quả phân tích và Danh sách Quy tắc nghiệp vụ (Business Rules) từ AI

### 2.1. Phân tích lỗ hổng logic trong code
Đoạn code hiện tại có 3 lỗ hổng logic nghiêm trọng có thể phá vỡ hệ thống:
1. **Thiếu kiểm tra số lượng mua âm (`quantity <= 0`)**: Người dùng có thể truyền tham số `quantity` là một số âm (ví dụ: `-5`). Khi đó, biểu thức `item.getQuantity() + quantity` sẽ làm giảm số lượng giỏ hàng bất hợp pháp, thậm chí đưa tổng số lượng trong giỏ hàng về số âm.
2. **Thiếu kiểm tra số lượng tồn kho (Inventory Check)**: Hệ thống tìm thấy `Product` nhưng hoàn toàn không kiểm tra xem số lượng yêu cầu thêm (`quantity`) cộng với số lượng hiện có trong giỏ hàng có vượt quá số lượng hàng tồn kho còn lại của sản phẩm đó hay không. Điều này dẫn tới việc người dùng có thể đặt mua nhiều hơn số lượng cửa hàng thực tế đang có.
3. **Race Condition khi cập nhật giỏ hàng**: Nếu người dùng nhấn nút thêm giỏ hàng liên tục (gửi nhiều request đồng thời), phương thức `addToCart` không có cơ chế lock (như Optimistic Locking hoặc Pessimistic Locking) sẽ dẫn đến việc ghi đè số lượng không chính xác (lost update).

### 2.2. Danh sách Quy tắc nghiệp vụ (Business Rules) chuẩn SRS
Dưới đây là các quy tắc nghiệp vụ cần áp dụng cho chức năng Thêm vào giỏ hàng (Add to Cart):

| ID | Quy tắc nghiệp vụ (Business Rule) | Mô tả chi tiết | Hành động khi vi phạm (Exception) |
|---|---|---|---|
| **BR-CART-01** | Kiểm tra số lượng hợp lệ | Số lượng sản phẩm thêm mới hoặc cập nhật vào giỏ hàng (`quantity`) phải là số nguyên dương lớn hơn 0. | Trả về lỗi `400 Bad Request`. Ném ngoại lệ `InvalidQuantityException("Số lượng sản phẩm phải lớn hơn 0")`. |
| **BR-CART-02** | Giới hạn tồn kho tối đa | Tổng số lượng của một mặt hàng trong giỏ hàng (Số lượng hiện tại + Số lượng thêm mới) không được vượt quá số lượng tồn kho khả dụng (`stock`) của sản phẩm đó. | Trả về lỗi `400 Bad Request`. Ném ngoại lệ `InsufficientStockException("Số lượng trong giỏ hàng vượt quá số lượng tồn kho còn lại")`. |
| **BR-CART-03** | Giới hạn tối đa một loại sản phẩm | Mỗi tài khoản người dùng chỉ được phép thêm tối đa 99 đơn vị đối với cùng một sản phẩm trong giỏ hàng để tránh spam hoặc hành vi gom hàng bất thường. | Ném ngoại lệ `CartLimitExceededException("Bạn chỉ được mua tối đa 99 sản phẩm thuộc loại này")`. |
