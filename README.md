# tikke-ledger-anchors

Merkle roots công bố hằng ngày cho sổ giao dịch của Tikke. Các root này chứng minh lịch sử giao dịch không bị sửa sau khi đã được neo.

- Mỗi file là **neo** của một ngày, do tikke-monitor (Cloudflare Worker) commit.
- File chỉ chứa ngày, Merkle root và hash của neo trước đó. **Không có dữ liệu người dùng.**
- Nhánh `prod`: production. Nhánh `local`: môi trường phát triển.
- Lịch sử nhánh `prod` không được viết lại: nhánh có protection chặn force-push và xóa. Ai cũng có thể clone repo để giữ một bản đối chứng.

Định dạng file sẽ được chốt trong thiết kế lưu trữ (cuongnq93/tikke-app, sổ giao dịch chống giả mạo).
