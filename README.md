# Nora Presence

**Miễn phí · Windows 10/11 x64 · v1.4.2**

Tạo thẻ trạng thái Discord với GIF Mimi, nội dung và nút liên kết của bạn. Xem trước thẻ trong Nora trước khi chia sẻ với bạn bè.

## [Tải bản chạy trực tiếp v1.4.2 cho Windows (3,93 MB)](https://github.com/minl1604/nora-presence-releases/releases/download/v1.4.2/NoraPresence-1.4.2.exe)

Chỉ cần một tệp EXE, không cần cài đặt hay chạy với quyền quản trị. **Nora không yêu cầu mật khẩu, mã đăng nhập hay token Discord.**

[Tất cả phiên bản](https://github.com/minl1604/nora-presence-releases/releases) · [Xem ảnh và tính năng](https://norastore.cv/products/nora-presence) · [Hướng dẫn sử dụng](https://norastore.cv/guide/nora-presence)

> **Trước khi mở tệp**  
> Bản 1.4.2 chưa có chữ ký số, nên Windows có thể hiển thị nhà phát hành không xác định. Bạn có thể kiểm tra tệp mà không cần chạy nó. Nếu phần mềm bảo mật phát hiện mối đe dọa, hãy dừng lại và báo cho Nora Store.

<details>
<summary><strong>Cách kiểm tra tệp tải về bằng Microsoft Defender và SHA-256</strong></summary>

1. Kiểm tra tên tệp **`NoraPresence-1.4.2.exe`** trên [trang phát hành v1.4.2](https://github.com/minl1604/nora-presence-releases/releases/tag/v1.4.2).
2. Nhấp chuột phải vào tệp và chọn **Scan with Microsoft Defender**. Trên Windows 11, có thể cần chọn **Show more options** trước. [Hướng dẫn của Microsoft](https://support.microsoft.com/en-us/windows/experience/scan-an-item-with-windows-security).
3. Để đối chiếu bản tải về, mở PowerShell trong thư mục chứa tệp rồi chạy lệnh sau. Lệnh này chỉ đọc tệp để tính mã SHA-256.

```powershell
(Get-FileHash -LiteralPath '.\NoraPresence-1.4.2.exe' -Algorithm SHA256).Hash
```

Mã SHA-256 của bản 1.4.2 trên GitHub Releases

```text
021A4A0DC370D9472365794FC7F503170C09EF1E2C60B206481ADD4EBCF84A34
```

Nếu mã khác, **đừng mở tệp**. Kiểm tra lại phiên bản và tải lại từ GitHub Releases. Mã trùng khớp cho biết tệp giống bản phát hành, nhưng riêng phép kiểm tra này không chứng minh phần mềm an toàn.

</details>

![Cửa sổ chỉnh sửa và xem trước thẻ trạng thái Discord trong Nora Presence](https://norastore.cv/brand/demos/nora-presence-142-window-1830.png)

## Nora kết nối Discord như thế nào?

Nora gửi trạng thái tới ứng dụng Discord đang mở trên cùng máy qua kết nối cục bộ. Bạn đăng nhập trong **Discord**. Nếu dùng ID riêng, chỉ nhập **Application ID** công khai.

1. Mở Discord trên Windows rồi mở Nora Presence.
2. Chọn mẫu, sửa nội dung và kiểm tra các liên kết. Trong **Liên kết**, chọn **Bạn bè** để xem trước những gì người khác có thể thấy.
3. Nhấn **Hiển thị trên Discord** khi đã sẵn sàng. Discord có thể ẩn các nút khi bạn tự xem hồ sơ của mình.

| Thắc mắc | Điều bạn cần biết |
|---|---|
| Vì sao đóng cửa sổ mà Nora vẫn chạy? | Tiến trình ở khay hệ thống giữ kết nối Discord. Muốn dừng hẳn, nhấp chuột phải vào biểu tượng Nora ở khay và chọn thoát. |
| Vì sao có thể thấy hai tiến trình Nora? | Một tiến trình giữ kết nối và quản lý khay hệ thống, tiến trình còn lại hiển thị cửa sổ chỉnh sửa. |
| Nora dùng mạng khi nào? | Nora kiểm tra cập nhật từ Nora Store, tải GIF Mimi khi hồ sơ dùng ảnh này và tải ảnh từ liên kết ngoài khi bạn yêu cầu xem ảnh. |
| Hồ sơ nằm ở đâu? | Hồ sơ được lưu trên máy trong `%LocalAppData%\Nora Presence`. |

**Khi nâng cấp**, thoát hẳn bản cũ ở khay hệ thống rồi mở tệp mới. Nếu đổi vị trí tệp, hãy bật lại tùy chọn khởi động cùng Windows nếu bạn dùng tính năng đó.

## Hỗ trợ

[Báo lỗi trên GitHub](https://github.com/minl1604/nora-presence-releases/issues/new) · [Discord Nora Store](https://discord.gg/MWQeDwkSkU)

Khi báo lỗi, hãy gửi phiên bản Windows, tên tệp và nội dung cảnh báo. Che thông tin cá nhân trước khi đăng ảnh. Kho này dùng để phân phối bản Windows và ghi chú phát hành.
