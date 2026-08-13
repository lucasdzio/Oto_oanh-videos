# Oto_oanh-videos

120 video mô phỏng tình huống giao thông, dùng cho web ôn thi bằng lái
[Oto Oh](https://github.com/lucasdzio/Oto_oanh).

Repo này **chỉ chứa video**, không có mã nguồn. Video nằm trong
[Releases](https://github.com/lucasdzio/Oto_oanh-videos/releases) chứ không nằm
trong lịch sử git, để repo không phình lên mỗi lần cập nhật.

## Bản hiện tại — [v1](https://github.com/lucasdzio/Oto_oanh-videos/releases/tag/v1)

| | |
|---|---|
| Số file | 120 (`th001.mp4` … `th120.mp4`) |
| Đánh số | theo đúng thứ tự chính thức 1–120 |
| Định dạng | MP4 · H.264 · 1280×720 · 24 fps · không tiếng |
| Dung lượng | 419 MB (bản gốc HLS 1080p là 1,83 GB) |
| Thời lượng | 23–41 giây mỗi video |

Địa chỉ tải trực tiếp, không cần đăng nhập:

```
https://github.com/lucasdzio/Oto_oanh-videos/releases/download/v1/th001.mp4
```

Có hỗ trợ HTTP Range nên tua video vẫn mượt.

## Cách tạo lại

Video được nén bằng `scripts/build-videos.mjs` trong repo chính: tải bản gốc,
kiểm tra SHA-256, nén `libx264 -crf 27 -preset medium -vf scale=-2:720` kèm
`-movflags +faststart`, rồi đối chiếu thời lượng từng file với mốc chấm điểm
trong dữ liệu để chắc chắn không lệch.

## Nguồn gốc và bản quyền

Bộ 120 tình huống mô phỏng do **Cục Đường bộ Việt Nam** phát hành miễn phí, lấy
qua repo mã nguồn mở [kamedev02/ontapmophong](https://github.com/kamedev02/ontapmophong)
(giấy phép MIT).

Từ 01/07/2026, Thông tư 108/2026/TT-BCA đã bỏ phần sát hạch mô phỏng khỏi kỳ thi
cấp giấy phép lái xe, nhưng nội dung này vẫn nằm trong chương trình đào tạo và
bài thi tốt nghiệp tại cơ sở đào tạo.

Dùng cho mục đích học tập.
