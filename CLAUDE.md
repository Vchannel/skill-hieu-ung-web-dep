# Tài liệu dự án

## Dữ liệu nặng & sao lưu — không để ổ C
Ổ C (ổ chứa WSL) từng đầy làm Claude không chạy được (2026-10-30). Dữ liệu NẶNG (model AI, video, cache lớn, file build...) và mọi bản SAO LƯU phải để ở `/mnt/d/VCHANNEL APPS DU LIEU NANG/` (ổ D), rồi tạo symlink ở vị trí cũ nếu script/cron cần đường dẫn cũ — không tải/giải nén/ghi trực tiếp các thứ nặng vào `/home/vchannel_t40/`. Chụp Chrome headless luôn kèm `--user-data-dir=$(mktemp -d)` rồi xoá sau khi dùng.
