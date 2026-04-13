Tên cửa hàng bị null vì cơ chế Data Binding của Spring dựa vào việc khớp tên thuộc tính (attribute name) của thẻ input với tên biến trong Class Java.

Trong Java, biến được đặt là name. Tuy nhiên, ở HTML, thẻ input lại đặt name="restaurantName". Vì hai tên này không khớp nhau, Spring không biết lấy dữ liệu từ restaurantName để đổ vào name, dẫn đến giá trị mặc định là null

ô Checkbox active bị lỗi logic vì Kiểu dữ liệu boolean trong Java mong đợi nhận về giá trị mang tính logic (true/false hoặc on/off)

Fresher đã đặt value="MỞ_CỬA". Khi người dùng tích chọn, trình duyệt sẽ gửi chuỗi "MỞ_CỬA" về Backend. Java không thể ép kiểu (cast) chuỗi "MỞ_CỬA" sang kiểu boolean (true/false) được, dẫn đến lỗi Type Mismatch (Sai kiểu dữ liệu)