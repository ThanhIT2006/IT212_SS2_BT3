BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

1. Phần giải thích nguyên lý sinh lỗi ảo giác của AI.
AI tạo câu trả lời dựa trên các mẫu dữ liệu đã học chứ không thực sự kiểm tra thư viện hoặc biên dịch mã nguồn. 
Khi người dùng đưa vào prompt một phương thức có vẻ hợp lý như StringUtils.hasSpecialCharacters(), AI có thể cho rằng 
phương thức đó tồn tại và sinh ra mã nguồn sử dụng nó. Kết quả là code bị lỗi biên dịch vì phương thức thực tế không có trong 
thư viện Apache Commons Lang. Đây là hiện tượng Hallucination (ảo giác AI) – AI tạo ra thông tin hoặc mã nguồn nghe có vẻ đúng nhưng không tồn tại trong thực tế.


2. Prompt tối ưu mới do em thiết kế.
- Không sử dụng bất kỳ phương thức nào nếu không chắc chắn nó tồn tại.
- Trả về mã nguồn Java hoàn chỉnh nằm trong khối code markdown.
- Trước khi viết code, hãy nêu rõ lớp và phương thức sẽ sử dụng.
- Giải thích ngắn gọn cơ sở hoạt động của phương thức đó.


3. Đoạn mã nguồn Java do AI sinh ra sau khi chạy thử prompt mới (nằm trong khối code markdown).\
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    // Ký tự đặc biệt: mọi ký tự không phải chữ cái hoặc chữ số
    private static final Pattern SPECIAL_CHAR_PATTERN =
            Pattern.compile("[^a-zA-Z0-9]");

    public static boolean hasSpecialCharacters(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHAR_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        String text1 = "HelloWorld123";
        String text2 = "Hello@World";

        System.out.println(hasSpecialCharacters(text1)); // false
        System.out.println(hasSpecialCharacters(text2)); // true
    }
}