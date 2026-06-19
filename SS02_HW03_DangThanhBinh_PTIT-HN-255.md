# BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (PHÁT HIỆN ẢO GIÁC AI - HALLUCINATION)

## 1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination)

### Hallucination là gì?

Hallucination (ảo giác AI) là hiện tượng mô hình AI tạo ra thông tin có vẻ hợp lý nhưng thực tế không đúng hoặc không tồn tại.

Trong lập trình, hiện tượng này thường xuất hiện khi AI:

- Tự bịa ra tên hàm.
- Tự bịa ra lớp hoặc thư viện.
- Sử dụng API không tồn tại.
- Trả lời với độ tự tin cao mặc dù thông tin sai.

### Tại sao prompt ban đầu dễ gây hallucination?

Prompt ban đầu yêu cầu:

> "Hãy viết code Java sử dụng StringUtils.hasSpecialCharacters()"

Vấn đề là lớp `StringUtils` của Apache Commons Lang không hề có phương thức `hasSpecialCharacters()`.

Khi gặp yêu cầu này, AI thường suy luận theo hướng:

- Apache Commons Lang là thư viện nổi tiếng.
- StringUtils là lớp có thật.
- Tên phương thức nghe rất hợp lý với chức năng kiểm tra ký tự đặc biệt.

Do đó AI có thể cho rằng phương thức đó tồn tại và sinh ra mã nguồn như:

```java
return StringUtils.hasSpecialCharacters(input);
```

Mặc dù đoạn code trông hoàn toàn hợp lý nhưng sẽ gây lỗi biên dịch vì phương thức này không có trong thư viện thật.

### Nguyên nhân cốt lõi

AI không tra cứu tài liệu API theo thời gian thực mà chủ yếu dựa trên:

- Mẫu dữ liệu đã học.
- Xác suất dự đoán từ tiếp theo.
- Suy luận ngôn ngữ.

Nếu prompt chứa thông tin sai nhưng có vẻ hợp lý, AI dễ bị "mớm mồi" và tiếp tục xây dựng câu trả lời dựa trên giả định sai đó.

Vì vậy, khi làm việc với AI trong lập trình, lập trình viên phải luôn:

- Kiểm tra tài liệu chính thức.
- Xác minh API được sử dụng.
- Không tin tưởng tuyệt đối vào mã nguồn do AI sinh ra.

---

## 2. Prompt tối ưu mới

Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Các yêu cầu bắt buộc:

1. Chỉ sử dụng các API chính thức của Java Standard Library hoặc thư viện phổ biến có tài liệu chính thức.
2. Không được tự tạo hoặc sử dụng phương thức chưa được kiểm chứng.
3. Trước khi viết mã nguồn, hãy nêu rõ API hoặc lớp được sử dụng và giải thích tại sao nó phù hợp.
4. Chỉ sử dụng các lớp thực sự tồn tại trong Java hoặc thư viện được đề cập.
5. Hãy chỉ ra nguồn tài liệu chính thức (ví dụ: Oracle Java Documentation hoặc tài liệu chính thức của thư viện).
6. Nếu không chắc chắn phương thức có tồn tại hay không, hãy nói rõ thay vì tự suy đoán.
7. Trả về mã nguồn Java hoàn chỉnh trong khối code markdown.

---

## 3. Mã nguồn Java do AI sinh ra sau khi chạy prompt mới

### API được sử dụng

Mã nguồn dưới đây sử dụng:

- `java.util.regex.Pattern`
- `java.util.regex.Matcher`

Đây là các lớp chính thức thuộc Java Standard Library.

Tài liệu chính thức:

- Oracle Java Documentation:
  https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html

Ý tưởng:

- Ký tự đặc biệt được định nghĩa là ký tự không phải chữ cái (a-z, A-Z), không phải số (0-9) và không phải khoảng trắng.
- Sử dụng biểu thức chính quy để tìm các ký tự đó.

### Mã nguồn

```java
import java.util.regex.Pattern;

public class StringValidator {

    // Tìm ký tự không phải chữ, số hoặc khoảng trắng
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9\\s]");

    public static boolean hasSpecialCharacters(String input) {

        if (input == null) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN
                .matcher(input)
                .find();
    }

    public static void main(String[] args) {

        System.out.println(
                hasSpecialCharacters("HelloWorld")
        ); // false

        System.out.println(
                hasSpecialCharacters("Hello@World")
        ); // true

        System.out.println(
                hasSpecialCharacters("Java 2025")
        ); // false

        System.out.println(
                hasSpecialCharacters("#Java")
        ); // true
    }
}
```

---

## Kết luận

Lỗi hallucination xảy ra khi AI bị dẫn dắt bởi một giả định sai nhưng có vẻ hợp lý, chẳng hạn như một phương thức không tồn tại. Để hạn chế rủi ro này, prompt cần yêu cầu AI chỉ sử dụng API đã được kiểm chứng, giải thích cơ sở lựa chọn và dẫn nguồn tài liệu chính thức. Đây là một trong những cách hiệu quả nhất để nâng cao độ tin cậy của mã nguồn do AI sinh ra.
