# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu
Dưới đây là prompt được thiết kế theo cấu trúc 5 thành phần tối ưu (Persona, Goal, Context, Constraint, Format):

```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger). Tôi gặp lỗi sập chương trình khi chạy phương thức thêm người dùng của lớp UserManager.

Dưới đây là mã nguồn của lớp UserManager.java:
import java.util.List;

public class UserManager {
    private List<String> users; 
   
    public void addUser(String user) {
        users.add(user); 
    }
}

Dấu vết lỗi xuất hiện ở Console (Stack Trace):
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
 	at UserManager.addUser(UserManager.java:7)
 	at Main.main(Main.java:6)

Nhiệm vụ của bạn:
1. Phân tích và chỉ rõ nguyên nhân gốc rễ (Root Cause) dẫn đến lỗi NullPointerException này từ Stack Trace và mã nguồn đã cung cấp.
2. Đề xuất cách sửa chữa an toàn và tối ưu nhất (sử dụng ArrayList để khởi tạo danh sách) nhưng vẫn bảo toàn chặt chẽ tính bao đóng (Encapsulation) của OOP (ví dụ: không cho phép gán trực tiếp danh sách từ bên ngoài, ngăn chặn các tác động ngoài ý muốn vào cấu trúc dữ liệu nội bộ).
3. Cung cấp mã nguồn UserManager.java hoàn chỉnh, an toàn và sạch đẹp.
```

---

## 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra
Dưới đây là mã nguồn Java của lớp `UserManager` đã được khắc phục hoàn toàn lỗi và bảo toàn tính bao đóng OOP:

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * Lớp quản lý danh sách người dùng đã được sửa lỗi NullPointerException 
 * và đảm bảo tính bao đóng (Encapsulation) theo chuẩn OOP.
 */
public class UserManager {
    
    // RÀNG BUỘC: Khởi tạo danh sách rỗng bằng ArrayList để tránh NullPointerException khi gọi phương thức add.
    // Sử dụng từ khóa 'final' để ngăn chặn việc tham chiếu 'users' bị gán lại sang đối tượng khác hoặc gán null sau đó.
    private final List<String> users;

    // Khởi tạo thông qua Constructor mặc định
    public UserManager() {
        this.users = new ArrayList<>();
    }

    /**
     * Thêm người dùng vào hệ thống.
     * Có kiểm tra điều kiện biên để tránh thêm giá trị null hoặc rỗng vào danh sách.
     *
     * @param user tên người dùng cần thêm
     */
    public void addUser(String user) {
        if (user != null && !user.trim().isEmpty()) {
            this.users.add(user);
        } else {
            throw new IllegalArgumentException("Tên người dùng không được phép null hoặc rỗng.");
        }
    }

    /**
     * Lấy danh sách người dùng.
     * Để bảo toàn tính bao đóng (Encapsulation), phương thức này trả về một Unmodifiable List.
     * Điều này ngăn chặn mã nguồn bên ngoài tự ý thêm, xóa phần tử mà không thông qua phương thức addUser.
     *
     * @return Danh sách người dùng chỉ đọc (Read-only List)
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(this.users);
    }
}
```

### Giải thích giải pháp tối ưu:
1.  **Khắc phục lỗi NullPointerException**: Biến `users` kiểu `List<String>` ban đầu chỉ được khai báo mà không khởi tạo (mặc định mang giá trị `null`). Bằng cách gán `this.users = new ArrayList<>()` trong constructor, danh sách này luôn được khởi tạo trước khi gọi bất kỳ hành động nào.
2.  **Đảm bảo tính bao đóng (Encapsulation)**:
    *   Thuộc tính `users` được giữ ở mức truy cập `private` và thêm `final` để bảo vệ tham chiếu nội bộ.
    *   Phương thức `getUsers()` sử dụng `Collections.unmodifiableList(this.users)` để trả về một bản xem (read-only view) của danh sách. Nếu mã ngoài gọi `getUsers().add(...)` hoặc `getUsers().clear(...)`, chương trình sẽ lập tức ném ra lỗi `UnsupportedOperationException`, ép buộc mọi hoạt động chỉnh sửa dữ liệu phải đi qua cổng kiểm soát duy nhất là phương thức `addUser(String user)`.
