Đầu tiên: Để có kho chứa GitHub bạn cần tạo tài khoản [GitHub](https://github.com/)
## 1. Tạo repository trên GitHub
- Đăng nhập vào GitHub sau khi bạn đã có tài khoản
- Một số tùy chọn để tạo một repository mới trên GitHub
![Screenshot 2024-11-25 104732](https://github.com/user-attachments/assets/29783ae4-0105-477a-be9c-0d4770cbecc7)
- Nhập thông tin về repo như `repository name`, `public or private` repo này, ... Cuối cùng là bấm `Create repository` để tạo

![Screenshot 2024-11-25 105014](https://github.com/user-attachments/assets/75aaf3e5-cee8-4eb1-921a-8851daf1c946)


## 2. Kết nối repository với local
Sau khi mình đã tạo xong repo mới, lúc này repo hoàn toàn trống rỗng

![Screenshot 2024-11-25 105457](https://github.com/user-attachments/assets/b1aec9c2-1310-43e3-bfd4-66bdc32a7645)

Để kết nối repository trên GitHub (remote) với thư mục dự án tại máy tính của bạn (local) có thể làm theo các cách sau

### Cách 1: 
Clone trực tiếp repo vừa tạo về máy
- Mở terminal tại thư mục dự bạn muốn đặt dự án và chạy lệnh
```
git clone <url>
```
Lúc này bạn đã clone repo trên GitHub về máy tính của bạn.

### Cách 2: 
- Nếu bạn đã có thử mục dự án, tại thư mục này mở terminal và chạy lệnh
```
git init
```
Bây giờ tại thư mục dự án sẽ xuất hiện một file `.git` (hiểu đơn giản là file này dùng để liên kết giữa remote và local, có nên nếu xóa thì sẽ mất liên kết)

- Kết nối remote và local bằng lệnh
```
git remote add <remote_name> <url>
```

## 3. Thao tác bằng một số lệnh cơ bản
### Kiểm tra phiên bản git
```
git --version
// or
git --v
```
### Định cấu hình
```
git config --g user.name "name"
git config --g user.email "email"

```
### Kiểm tra trạng thái kho lưu trữ
```
git status
```
### Thêm những thay đổi để thực hiện commit
- chỉ định tệp cụ thể
```
git add <tên tệp>
```
Ví dụ: Bạn vừa thêm index.html vào dự án thì lệnh sẽ là `git add index.html`
- Thêm tất cả những thay đổi
```
git add .
// or
git add --all
```
### Commit (Cam kết)
```
git commit -m "nội dung commit"
```
### Push (đẩy các thay đổi lên remote)
- Đẩy toàn bộ thay đổi lên remote
```
git push
```
- Đẩy branch vào remote
```
git push -u origin branch_name
```
- Xóa một branch trên remote
```
git push -d origin branch_mane
```

## 4. Một số công cụ hỗ trợ việc sử dụng git thay cho lệnh