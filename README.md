# Tam Quốc Chiến Ký — Thiên Mệnh

Game chiến thuật dàn trận phong cách **Ogre Battle: The March of the Black Queen** trong bối cảnh Tam Quốc. Một file HTML duy nhất — mở là chơi, không cần cài đặt.

## Cách chơi

- Mở `index.html` trực tiếp trên trình duyệt, hoặc chơi qua GitHub Pages (link ở phần About của repo).
- Chọn 1 trong 3 chúa công: **Lưu Bị (Thục)**, **Tôn Quyền (Ngô)**, **Tào Tháo (Ngụy)**.
- Trả lời 4 câu hỏi Thiên Mệnh, biên chế đội hình, di chuyển thời gian thực trên bản đồ 17 thành, chiếm cả 3 kinh đô để thống nhất thiên hạ.
- Kết thúc có 3 biến thể theo chỉ số Dân Tâm cuối game: Thánh Quân / Minh Chủ / Bạo Chúa.

## Tính năng

- 60 danh tướng chibi chia 3 phe, phân hạng **SR / S / R / N**, thăng cấp rẽ nhánh từ level 4.
- **30 tướng SR/S có In-Battle Skill Animation**: tướng tự diễn chiêu ngay trên sân đấu (pose tung chiêu + sóng hiệu ứng pixel-art 16-bit), không cut-in.
- 60 lá bài Thiên Mệnh, hệ thống Dân Tâm + Nhân—Bá từng tướng, bonus ngày/đêm.
- Trang bị + cửa hàng (18 bảo vật: Thanh Long Đao, Ngọc Tỷ, ngựa Xích Thố...), 5 hang mãnh thú chiêu mộ được, hồi sinh tướng, kho báu chôn giấu.
- Kỹ năng bị động thật (12 loại + 15 kỹ năng độc quyền hạng SR), né đòn để lại tàn ảnh, hạt vật lý + âm thanh tổng hợp WebAudio.
- Lưu game tự động bằng localStorage.

## Kỹ thuật

- Single-file HTML/CSS/JS (~10 MB, toàn bộ hình ảnh nhúng base64).
- Không phụ thuộc server, không thư viện ngoài.

## Tín dụng

- Âm thanh va chạm trong trận: bộ "Impact Sounds" và "RPG Audio" của Kenney (CC0) — xem `audio-license-kenney.txt`. Tiếng kiếm chém: bộ "20 Sword Sound Effects" của StarNinjas trên OpenGameArt (CC0) — xem `audio-credits-starninjas.txt`.
