# Đóng lệnh theo MA – [CTR+8]
Đây là cách Kazan tối ưu hóa lợi nhuận bằng cách chốt lời theo đường MA động.      
**Nguyên lí**: Khi giá đóng cửa qua đường MA được Set sẵn, Kazan sẽ tự động đóng lệnh. Đây là tính năng phù hợp để thả nổi Profit gồng lời hoặc không cài đặt Stoploss nhưng vẫn an toàn tài khoản hoặc lo ngại sợ quét Stoploss. 

Nếu giá đóng cửa dưới MA: đóng lệnh Buy và      
Nếu giá đóng cửa trên MA: đóng lệnh Sell.     
Tính năng này sẽ tối ưu hơn tính năng Trailing Stop    
![close config](https://i.imgur.com/vhrqFjv.png)

**MAnum**: Chỉ số MA mong muốn, mặc định Kazan sẽ cài đặt là MA(50)
**Ma_method**: Cài đặt theo đường MA mong muốn: Exponential (EMA), Simple (SMA), Smoothed, Linear weighted   

Nhấn button "CLOSE BY MA" để active chế độ này
