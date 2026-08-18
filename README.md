# NEX Syncro — kênh phát hành

Repo này **không chứa source code**. Nó chỉ là nơi đặt file cập nhật cho app
NEX Syncro (macOS) tự tải về:

- `version.json` — bản mới nhất, app đọc file này để biết có cập nhật hay không
- `releases/NEXSync_vX.Y.Z.dmg` — file cài đặt

## Tải bản mới nhất

Xem `downloadUrl` trong [version.json](version.json), hoặc vào thư mục
[releases/](releases/).

Cài lần đầu (app chưa được Apple notarize) thì sau khi kéo vào Applications
cần chạy một lần:

```bash
xattr -dr com.apple.quarantine "/Applications/NEX Syncro.app"
```

Từ bản sau trở đi app tự cập nhật, không phải làm lại bước này.

## Phát hành bản mới (dành cho người bảo trì)

Trong thư mục source, chạy:

```bash
cd NEXSyncV3Swift
./release.sh 3.9.12 "- Mô tả thay đổi"
```

Script tự bump version trong code, build universal .dmg, copy vào
`release_feed/releases/` và ghi lại `version.json` kèm SHA-256 đúng. Sau đó:

```bash
cd ../release_feed
git add -A && git commit -m "Release v3.9.12" && git push
```

`version.json` sai SHA-256 sẽ làm app **từ chối cài** — nên đừng sửa tay, để
`release.sh` sinh ra.
