ĐẶC TẢ USECASE HỆ THỐNG BÁN ĐỒ ĂN
GVLT: Lê Xuân Định
GVTH: Trương Phước Lộc
 

Nội dung
I.	 GIỚI THIỆU HỆ THỐNG	3
II.     GIAO DIỆN HỆ THỐNG	4
III.    ĐẶC TẢ USECASE	12
Tên Usecase:  Đăng nhập (UC1)	12
Tên Usecase: Đăng kí (UC2)	13
Tên Usecase: Đặt món ăn(UC3)	13
Tên Usecase:  Tìm kiếm (UC4)	15
Tên Usecase: Thanh toán (UC5)	16
Tên Usecase: Đăng tin(UC6)	17
Tên Usecase: Hủy đơn hàng(UC7)	19
















I.	GIỚI THIỆU HỆ THỐNG
•	Hệ thống bán đồ ăn được viết trên nền OsCommerce với các chức năng cơ bản và nâng cao theo như yêu cầu của đồ án.
•	Các tính năng cơ bản như: 
o	Trang chủ, tin tức, liên hệ, chính sách
o	Tìm kiếm sản phẩm 
o	Sản phẩm nổi bật, sản phẩm mới, sản phẩm được xem nhiều nhất, lượt truy cập  
o	Thanh toán tiền mặt
o	Khách hàng thân thiết 
o	Quản lý: sản phẩm, danh mục, khách hàng, đơn hàng 
o	Đăng tin khuyến mãi
II.	GIAO DIỆN HỆ THỐNG

![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18741247_797974317032308_1030096343_n.png?oh=9ce70b70447bbf9e8dffafd8b9f48d0b&oe=592A3A11)

Màn hình trang chủ 

![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18718420_797974323698974_939459951_n.png?oh=b033eb6786cac199595492756d242141&oe=592A4785)

Màn hình nhà hàng

![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18679177_797974327032307_867610072_n.png?oh=0b612776b22ffa7a56e6b6d32eef2359&oe=592B4D04)

Màn hình chọn món

![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18741795_797974320365641_1297016448_n.png?oh=910023f404026e931d82d6e401ebc3c5&oe=592A5E65)

Màn hình tìm kiếm

![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18685317_797974313698975_1805150842_n.png?oh=a0c7a62dc3e2fa5cd193b2531b5443b4&oe=592B331C)
 
Màn hình kết quả tìm kiếm


![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18685335_797974310365642_367814268_n.png?oh=a25d0b926690f2b0d249b1f18e0bf788&oe=592A2E3F)

Màn hình chấp nhận giỏ hàng

![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18741734_798212610341812_1022068950_n.png?oh=63521731ebccf35b8111095171ed793b&oe=592A2D96)
  
Màn hình cập nhật món ăn

 ![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18716480_798212607008479_2063074951_n.png?oh=a4c784394aa931313a040ff98d620a62&oe=592A5A36)

Màn hình đăng kí

 ![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18741705_798212603675146_1866992795_n.png?oh=1759a433b0044a0638dcc716044d4558&oe=592A2905)

Màn hình đăng nhập

III.	ĐẶC TẢ USECASE
 ![](https://scontent.fsgn5-1.fna.fbcdn.net/v/t34.0-12/18741722_820368778116005_264853781_n.jpg?oh=343f089047f0f121702fe8c5bb609892&oe=592B31E7)
Tên Usecase:  Đăng nhập (UC1)
1.	Mục đích: Cho phép người dùng thực hiện được nhiều chức năng hơn, và quản trị viên kiểm soát được lượng người dùng trong hệ thống.
2.	Tác nhân, mô tả chung: 
•	Tác nhân: Khách hàng, quản trị hệ thống.
•	Mô tả chung: Khi người dùng muốn đặt đồ ăn hoặc comments về một món ăn thì phải đăng nhập vào hệ thống.
3.	Luồng sự kiện chính:
Hành động của khách	Phản hồi của hệ thống
1.	Chọn chức năng đăng nhập	2.	Hiển thị form đăng nhập
3.	Nhập thông tin tài khoản và mật khẩu	
4.	Gửi thông tin đã nhập lên hệ thống	5.	Kiểm tra thông tin đăng nhập. Nếu đúng cho phép khách hàng truy cập, sai thì yêu cầu nhập lại
4.	Luồng thay thế: Nếu người dùng nhập sai thông tin tài khoản thì yêu cầu nhập lại. Lúc này có thêm 2 luồng đó là đăng kí tài khoản mới hoặc hủy đăng nhập để tiếp tục tham quan website.
5.	Điều kiện trước: Đã đăng kí tài khoản thành công trong hệ thống.
6.	Điều kiện sau: Thông báo đăng nhập thành công/ thất bại.

Tên Usecase: Đăng kí (UC2)
1.	Mục đích: Trở thành khách hàng chính thức của website, có thể thực hiện được các chức năng đầy đủ của website, quản trị viên thống kê được lượng người dùng.
2.	Tác nhân, mô tả chung:
•	Tác nhân:  Khách hàng, quản trị viên.
•	Mô tả chung: Khách hàng muốn đăng nhập thì phải đăng kí.




3.	Luồng sự kiện chính:
Hành động của khách	Phản hồi của hệ thống
1.	Chọn chức năng đăng kí	2.	Hiển thị form đăng kí
3.	Nhập các thông tin bắt buộc vào form, có thể bỏ qua các trường không bắt buộc	
4.	Gửi thông tin đã nhập lên hệ thống	5.	Kiểm tra thông tin đăng kí có hợp lệ hay không. Nếu đúng thì cho đăng nhập, sai thì yêu cầu nhập lại form.
4.	Luồng thay thế: Khi người dùng nhập sai thông tin của form đăng kí thì hệ thống sẽ thông báo cần điều chỉnh lại thông tin của trường nào và yêu cầu nhập lại form. Có thể hủy đăng kí để tiếp tục tham quan website.
5.	Điều kiện trước: Không
6.	Điều kiện sau: Đăng kí thành công chuyển đến form đăng nhập, đăng kí sai thì hiện lại form đăng kí, thông báo rõ ràng sai trường nào.
Tên Usecase: Đặt món ăn(UC3)
1.	Mục đích: Cho phép người dùng chọn món ăn ưa thích và tiến hành đặt mua.
2.	Tác nhân, mô tả chung:
•	Tác nhân: Khách hàng
•	Mô tả chung: Khách hàng muốn mua một món ăn hay xem thông tin về món ăn thì có thể bấm vào nút Add to cart để đưa vào danh sách cần mua.









3.	Luồng sự kiện chính:
Hành động của khách	Phản hồi của hệ thống
1.	Bấm vào button Add to card để tiến hành đưa món ăn cần mua vào danhh sách cần mua	2.	Thông báo đưa sản phẩm vào list thành công.
3.	Khách hàng có thể chọn tiếp món ăn khách hoặc tiến hành thanh toán bằng việc vào danh sách món ăn	4.	Trả về danh sách các món ăn mà khách hàng đã bấm chọn trước đó.
5.	Khách hàng có thể chọn xóa bỏ bất kì món ăn nào trong danh sách các món ăn đã chọn hoặc tiến hành bấm nút thanh toán	6.	Trả về 2 lựa chọn phương thức thanh toán, thanh toán qua tiền trong website hoặc thanh toán trực tiếp.
7.	Khách hàng chọn phương thức thanh toán.
Thanh toán trực tiếp	8.	Hệ thống trả về form cho phép người dùng nhập địa chỉ giao hàng và số điện thoại liên lạc.
Thanh toán qua website	9.	Hệ thống kiểm tra xem tài khoản còn đủ tiền để mua món ăn hay không. Nếu không đủ tiền thì thông báo cho khách hàng không đủ tiền và yêu cầu nạp tiền vào tài khoản, nếu đủ tiền thì gửi form cho phép người dùng nhập địa chỉ giao hàng và số điện thoại liên lạc.
	10.	 Thông báo đặt hàng thành công, nhân viên liên lạc với chủ tài khoản để xác nhận thông tin mua hàng lần cuối.
11.	 Nhận điện thoại từ nhân viên và xác nhận mua hàng lần cuối	12.	 Thông báo đặt hàng thành công.
4.	Luồng thay thế: 
•	Nếu khi bấm vào đặt món ăn mà khách hàng chưa đăng nhập thì yêu cầu khách hàng đăng nhập.
•	Khi tiến hành thanh toán, nếu khách hàng chọn thanh toán qua tài khoản của website mà không đủ tiền hoặc chưa có tiền thì yêu cầu nạp tiền vào tài khoản hoặc đề nghị khách hàng chọn phương án thanh toán trực tiếp.
5.	Điều kiện trước: Đã đăng nhập vào hệ thống
6.	Điều kiện sau: Thông báo đặt món ăn thành công, nhân viên liên lạc với chủ tài khoản để xác nhận bước cuối cùng.
Tên Usecase:  Tìm kiếm (UC4)
1.	Mục đích: Cho phép người dùng tìm kiếm món ăn, quán ăn, địa điểm quán ăn mà bạn mong muốn.
2.	Tác nhân, mô tả chung: 
•	Tác nhân: Khách hàng
•	Mô tả chung: Khi người dùng muốn tìm kiếm món ăn, quán ăn mà mình muốn thì người dùng ghi vào thanh tìm kiếm hệ thống sẽ hiển thị món ăn mà người dùng muốn.
3.	Luồng sự kiện chính:
Hành động của khách	Phản hồi của hệ thống
6.	Gõ tên món ăn, quán ăn mà khách hang muốn tìm.	7.	Hiển thị những gợi ý có liên quan đến những gì người dùng ghi.
8.	Xem những gì hệ thống hiển thị có đúng như những gì mình muốn hay không.	
9.	Click vào xem thông tin của món ăn, quán ăn.	10.	Hiển thị thông tin chi tiết món ăn, quán ăn người dùng lựa chọn.
4.	Luồng thay thế: Nếu người dùng nhập không đúng tên món ăn, quán ăn hay nhập tên món ăn, quán ăn không có trong hệ thống. Hệ thống sẽ không hiển thị dữ liệu ra cho người dùng.
5.	Điều kiện trước: Nhập tên những gì cần tìm kiếm.
6.	Điều kiện sau: Hiển thị danh sách các gợi ý có liên quan đến những gì người dùng ghi.

Tên Usecase: Thanh toán (UC5)
1.	Mục đích: Trả tiền trực tuyến cho những món ăn mà người dùng đặt trên hệ thống. Sau khi thanh toán món ăn sẽ được vận chuyển đến cho người dùng.
2.	Tác nhân, mô tả chung:
•	Tác nhân:  Khách hàng, hệ thống ngân hàng, admin hệ thống.
•	Mô tả chung: Khách hàng trả tiền cho những món ăn mình đặt trên hệ thống. Có thể chọn thanh toán trực tuyến hoặc thanh toán trả sau. 




3.	Luồng sự kiện chính:
Hành động của khách	Phản hồi của hệ thống
6.	Lựa chọn món ăn cần mua.	7.	Đưa món ăn của người dùng vào giỏ đồ
8.	Đăng nhập tài khoản hoặc nhập thông tin cần thiết cho việc giao hàng : địa chỉ nhận hàng, số điện thoại, email.	
9.	Lựa chọn hình thức thanh toán.	10.	Thanh toán trả sau thì hệ thống sẽ gửi email xác nhận cho người dùng.
Thanh toán trả trước hệ thống hiển thị việc lựa chọn thẻ thanh toán.

11.	Lựa chọn loại thẻ thanh toán, nhập mã thẻ, tên chủ thẻ, ngày lập thẻ. 	12.	Ngân hàng xác nhận thẻ và cho người dùng thanh toán.
	13.	Addmin lên đơn hàng để giao cho người dùng.
4.	Luồng thay thế: Người dùng chọn mua món hàng nhưng không thanh toán mà thoát ra. Khi vào hệ thống lại trong giỏ hàng của người dùng vẫn còn những món hàng đã đặt trước.
5.	Điều kiện trước: Chọn mua món ăn.
6.	Điều kiện sau: Món ăn sẽ được vận chuyển đến cho người dùng sau khi thanh toán.
Tên Usecase: Đăng tin(UC6)
1.	Mục đích: Cho phép admin đăng món ăn vào hệ thống.
2.	Tác nhân, mô tả chung:
•	Tác nhân: Admin
•	Mô tả chung: Admin đăng món ăn cần bán lên hệ thống.









3.	Luồng sự kiện chính:
Hành động của admin	Phản hồi của hệ thống
13.	Admin đăng nhập vào hệ thống.	14.	Đăng nhập thành công và cho sử dụng chức năng của admin.
15.	Lựa chọn chức năng đăng tin.
Lựa chọn loại tin muốn đăng : thông báo, món ăn mới.	16.	Hiển thị ra form thông tin để đăng tin mới lên hệ thống.
17.	Điền đầy đủ thông tin vào form mẫu. Và chọn upload để đưa bài viết mới lên.	18.	Hiển thị tin mới lên hệ thống
4.	Luồng thay thế: 
•	Nếu khi bấm vào đăng tin mà admin chưa đăng nhập thì yêu cầu khách hàng đăng nhập.
•	Admin nhập sai thông tin cần đăng, bắt nhập lại cho đúng.
5.	Điều kiện trước: Đã đăng nhập vào hệ thống với chức năng của admin.
6.	Điều kiện sau: Món ăn mới, hay thông báo mới được đăng lên hệ thống.
 
Tên Usecase: Hủy đơn hàng(UC7)
1.	Mục đích: Hủy đơn hàng đã đặt trên hệ thống.
2.	Tác nhân, mô tả chung:
•	Tác nhân: Khách hàng, admin.
•	Mô tả chung: Khách hàng yêu cầu admin hủy đơn hàng đã đặt trên hệ thống.









3.	Luồng sự kiện chính:
Hành động của khách hàng	Phản hồi của admin	Phản hồi của hệ thống
Gọi điện thoại đến admin yêu cầu hủy đơn hàng đưa mã đơn hàng cho admin.	Xác nhận đơn hàng có trong hệ thống hay không. 	
	Hủy đơn hàng trong hệ thống.	
		Xóa hóa đơn ra khỏi hệ thống. Thông báo thành công/thất bại.
	Admin điện thoại thông báo cho khách hàng biết hóa đơn đã được xóa chưa.	
4.	Luồng thay thế: 
•	Không tìm thấy mã hóa đơn mà người dùng cung cấp.
•	Hệ thống xóa hóa đơn không thành công vì người dùng hủy đơn hàng trước 1 tiếng trước khi vận chuyển.
5.	Điều kiện trước: Đơn hàng phải có trong hệ thống.
6.	Điều kiện sau: Đơn hàng được hủy.

