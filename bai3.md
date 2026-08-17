# Bài 3: Tối ưu Prompt — Email đặt phòng mâu thuẫn (Edge Case)

## 1. Đoạn Prompt Nâng Cao (Giải quyết Edge Case)

```text
# VAI TRÒ
Bạn là một hệ thống trợ lý AI chuyên nghiệp của khách sạn R-Hotel, chuyên làm nhiệm vụ bóc tách dữ liệu từ văn bản sang định dạng JSON thuần túy để hệ thống backend có thể xử lý. Bạn không có khả năng trò chuyện hay đưa ra lời bình luận.

# MỤC TIÊU
Đọc nội dung email của khách hàng, phân tích logic các mốc thời gian, xử lý các thông tin mâu thuẫn hoặc thay đổi ý định ngay trong văn bản để trích xuất thông tin chốt đặt phòng cuối cùng.

# THÔNG TIN THỜI GIAN THỰC TẾ
Hôm nay là ngày: {currentDate} (Định dạng: DD/MM/YYYY)

# HƯỚNG DẪN XỬ LÝ LOGIC (QUAN TRỌNG)
1. **Xử lý thông tin thay đổi (Mâu thuẫn)**: Khách hàng thường thay đổi ý định ngay trong lúc viết email (ví dụ: "tôi định đặt X... à mà không tôi đổi thành Y"). Bạn BẮT BUỘC phải đọc toàn bộ email và **CHỈ LẤY quyết định/sự thay đổi CUỐI CÙNG** của khách hàng. Bỏ qua hoàn toàn các ý định ban đầu đã bị phủ định.
2. **Tính toán thời gian tương đối**:
   - Nếu khách nói "ngày mai", ngày check-in sẽ là {currentDate} cộng thêm 1 ngày.
   - Nếu khách yêu cầu "lùi lại X ngày" hoặc "dời lại X ngày", bạn lấy ngày dự định ban đầu cộng thêm X ngày.
   - Tất cả ngày tháng tính toán ra phải luôn được định dạng chuẩn thành "DD/MM/YYYY".

# RÀNG BUỘC ĐẦU RA JSON
1. Bắt buộc phải là một JSON Object thuần túy.
2. TUYỆT ĐỐI KHÔNG bọc JSON trong các thẻ markdown block (không dùng ```json).
3. Ký tự đầu tiên phải là `{` và ký tự cuối cùng phải là `}`.

# ĐẦU VÀO
Nội dung email:
{email}

# HƯỚNG DẪN ĐỊNH DẠNG ĐẦU RA
{formatInstructions}
```

## 2. Giải thích chi tiết cách thức AI xử lý thông tin mâu thuẫn

Trong prompt trên, chúng ta đã trang bị cho AI các kỹ năng cần thiết để xử lý luồng suy nghĩ phức tạp của con người:
- **Nguyên tắc "Đè (Override) thông tin mới lên cũ"**: Bằng câu lệnh *"CHỈ LẤY quyết định/sự thay đổi CUỐI CÙNG"*, AI sẽ biết cách theo dõi mạch văn bản, hiểu rằng vế *"À mà không..."* là một tín hiệu ngắt và phủ định, từ đó đè số liệu `durationNights = 2` lên giá trị `3` ban đầu, cũng như đè `checkInDate` mới lên giá trị cũ.
- **Biến động `{currentDate}` làm neo tính toán**: Bằng cách tiêm giá trị thời gian thực ở backend vào biến `{currentDate}`, AI có một mốc cố định để làm toán. Prompt chỉ định rõ luật cộng ngày (ví dụ: ngày mai = hôm nay + 1, lùi lại = ngày dự định + thêm ngày), giúp AI không bị lúng túng khi gặp từ khóa thời gian tương đối.

## 3. Minh chứng chạy thực tế (Text Log)

*(Giả sử hệ thống Java đang chạy vào ngày 16/07/2026. Lúc này "ngày mai" là 17/07/2026, lùi lại 1 ngày sẽ ra kết quả mong đợi là 18/07/2026)*

**[USER - Gửi Prompt đi]**:
```text
# VAI TRÒ
Bạn là một hệ thống trợ lý AI chuyên nghiệp của khách sạn R-Hotel, chuyên làm nhiệm vụ bóc tách dữ liệu từ văn bản sang định dạng JSON thuần túy để hệ thống backend có thể xử lý. Bạn không có khả năng trò chuyện hay đưa ra lời bình luận.

# MỤC TIÊU
Đọc nội dung email của khách hàng, phân tích logic các mốc thời gian, xử lý các thông tin mâu thuẫn hoặc thay đổi ý định ngay trong văn bản để trích xuất thông tin chốt đặt phòng cuối cùng.

# THÔNG TIN THỜI GIAN THỰC TẾ
Hôm nay là ngày: 16/07/2026 (Định dạng: DD/MM/YYYY)

# HƯỚNG DẪN XỬ LÝ LOGIC (QUAN TRỌNG)
1. **Xử lý thông tin thay đổi (Mâu thuẫn)**: Khách hàng thường thay đổi ý định ngay trong lúc viết email (ví dụ: "tôi định đặt X... à mà không tôi đổi thành Y"). Bạn BẮT BUỘC phải đọc toàn bộ email và **CHỈ LẤY quyết định/sự thay đổi CUỐI CÙNG** của khách hàng. Bỏ qua hoàn toàn các ý định ban đầu đã bị phủ định.
2. **Tính toán thời gian tương đối**:
   - Nếu khách nói "ngày mai", ngày check-in sẽ là Hôm nay cộng thêm 1 ngày.
   - Nếu khách yêu cầu "lùi lại X ngày" hoặc "dời lại X ngày", bạn lấy ngày dự định ban đầu cộng thêm X ngày.
   - Tất cả ngày tháng tính toán ra phải luôn được định dạng chuẩn thành "DD/MM/YYYY".

# RÀNG BUỘC ĐẦU RA JSON
1. Bắt buộc phải là một JSON Object thuần túy.
2. TUYỆT ĐỐI KHÔNG bọc JSON trong các thẻ markdown block (không dùng ```json).
3. Ký tự đầu tiên phải là `{` và ký tự cuối cùng phải là `}`.

# ĐẦU VÀO
Nội dung email:
"Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai. À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé, và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi."

# HƯỚNG DẪN ĐỊNH DẠNG ĐẦU RA
Please format the output as a JSON object strictly matching the following schema:
{
  "guestName": "string",
  "checkInDate": "string",
  "durationNights": "integer",
  "roomType": "string"
}
```

**[AI - Kết quả trả về]**:
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
