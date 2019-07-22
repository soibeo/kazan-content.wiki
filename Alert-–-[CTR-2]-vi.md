# Alert – [CTR+2]
Alert là tính năng thuận tiện đối với người dùng không có nhiều thời gian theo dõi chart đồ một cách liên tục như đi làm văn phòng      
Để cài đặt lại việc alert phù hợp: Chuột phải – Exper Advisors – Properties hoặc phím tắt F7 
![config alert](https://i.imgur.com/4iHUVpk.png)    
**messAlert**: Tính năng nhận thông báo qua tin nhắn telegram.    
**soundAlert**: Tính năng nhận thông báo qua âm thanh      
**Sound_voice**: Tính năng nhận thông báo qua âm thanh với ngôn ngữ tương ứng.(Hỗ trợ 8 loại ngôn ngữ khác nhau)      
**Sound_type**: Tính năng đọc thông báo đầy đủ (FULL) hoặc đọc tắt (BRIEF)     
**sendImageWhenAlert**: Tính năng thông báo khi ta gửi hình ảnh.    
**sendImageWithOrder**: Khi alert sẽ gửi kèm lệnh và khối lượng.    


## Có 02 chế độ Alert Schedule (Tuần tự theo thời gian) và Alert Touch (Khi giá chạm phải)     
![show 2 alert](https://i.imgur.com/jTycZVt.png)    

#### Alert Schedule    
Alert Schedule (Chỉ sử dụng cho timing M15 trở lên)     
![schedule](https://i.imgur.com/FOJ6a3W.png)    
**AlertSchedule**: mặc định sẽ là false, khi cài đặt thành True , lúc mở ra mặc định sẽ chọn chế độ này.     
**ScheduleAlertMode**: Tính năng thông báo      
Trước khi đóng nến (BEFORE_CLOSE_CANDLE) hoặc Sau khi đóng nến (AFTER_CLOSE_CANDLE)      
**minutesFromClose**: Thời gian thông báo. 
Ví dụ cài đặt 1.0 với tính năng BEFORE_CLOSE_CANDLE sẽ là trước khi đóng nến 1 phút sẽ thông báo.   



#### Alert Touch     
Alert Touch có 02 chế độ: ONE_PER_LINE (cứ mỗi đường line chỉ thông báo một lần) và FOR_EACH_TOUCH (cứ mỗi lần chạm vào line sẽ thông báo)     
![Alert Touch](https://i.imgur.com/QPsuTTk.png)     
**alertTouch**: mặc định sẽ là true, khi cài đặt thành False , lúc mở ra mặc định sẽ tắt chế độ này.
**TouchAlertMode**: Lựa chọn tính năng ONE_PER_LINE hoặc FOR_EACH_TOUCH     
**minutesReAlert**: Mặc định là 15 (phút) nghĩa là cách nhau 15 phút nếu chạm line sẽ alert, tránh trường hợp khi thị trường sideway sẽ alert liên tục. Có thể tùy chỉnh mức thời gian này.(Số tối thiểu là 15 phút)   
**pipFromLine**: Là số Pip được cài đặt để cách đường line bao nhiêu Pip sẽ Alert. Ví dụ khi cài đặt mặc định là 1.0 nghĩa là cách Line 1 pip sẽ Alert.
    
**Ví dụ**: đối với Alert ONE_PER_LINE – 15 phút – 1 pip và trendline trên, khi giá cách trendline đã kẻ 1pip và với tần suất 15 phút một lần Kazan sẽ Alert cho chúng ta biết. Đây là cách để quản trị tối ưu và tránh các trường hợp chúng ta bị miss lệnh.
Nhiệm vụ của ta: Phân tích và cài đặt sẵn, Kazan sẽ nhắc nhở chúng ta khi có tín hiệu gần đến








