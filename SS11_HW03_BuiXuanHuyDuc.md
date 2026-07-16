1. Lý do thất bại của prompt cũ
Prompt cũ thất bại vì thiếu ngữ cảnh nghiệp vụ (Business Rule). AI chỉ kiểm tra được lỗi cú pháp (Syntax error) chứ không thể biết được logic kinh doanh của doanh nghiệp. Do đó, AI hiểu sai ý định của lập trình viên, giữ nguyên lỗi so sánh lớn hơn (>) và chỉ tập trung tối ưu bề nổi bằng cách rút gọn cú pháp.

2. Nội dung Prompt nâng cao đã thiết kế
Markdown
Bạn là một Senior Java Developer. Hãy đóng vai trò một chuyên gia Code Review để tìm lỗi logic nghiệp vụ và tái cấu trúc đoạn code kiểm tra Freeship dưới đây.

Luật nghiệp vụ (Business Rule): Đơn hàng từ 500.000 VNĐ trở lên (>=) mới được freeship.

Yêu cầu:
1. Phát hiện và chỉ ra lỗi sai toán tử logic dựa trên Luật nghiệp vụ đã cung cấp.
2. Tái cấu trúc (Refactor) lại hàm theo tiêu chuẩn Clean Code: sửa lại toán tử đúng, đồng thời loại bỏ các khối if-else thừa để hàm trả về kết quả trực tiếp dưới dạng boolean.
3. Chỉ xuất ra khối code Java hoàn chỉnh sau khi refactor, không giải thích dông dài.

Đoạn mã nguồn hiện tại:
public boolean checkFreeship(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
3. Đoạn code kết quả sau khi Refactor của AI
Java
/**
 * Kiểm tra điều kiện miễn phí vận chuyển cho đơn hàng.
 * Điều kiện: Tổng giá trị đơn hàng đạt từ 500.000 VNĐ trở lên (>= 500000).
 *
 * @param order Đơn hàng cần kiểm tra
 * @return boolean true nếu đủ điều kiện freeship, ngược lại trả về false
 */
public boolean checkFreeship(Order order) {
    return order != null && order.getTotalAmount() >= 500000;
}