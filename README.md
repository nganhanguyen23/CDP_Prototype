# CDP_Prototype
Kho lưu trữ (repository) các **prototype dạng trang HTML** của dự án QC Auto. Mọi người dùng repo này để đăng tải, chỉnh sửa, bình luận và lưu lịch sử phiên bản của prototype.

> 💡 Bạn **không cần biết code** và **không cần cài phần mềm gì**. Tất cả thao tác đều làm trực tiếp trên trang web GitHub.

## 🌐 Netlify hoạt động thế nào ở repo này

👉 **Trang xem: https://cdp-prototype.netlify.app/cdp_demo_cdp_001_009_v2.8.html**

- Trang chủ hiện **danh sách tất cả prototype** trong `prototypes/`; bấm vào bản nào để xem bản đó.
- Danh sách **tự cập nhật** mỗi khi có prototype mới được push/merge vào `main` — bạn không cần khai báo gì thêm.

> ⚙️ Cơ chế: lúc deploy, script `scripts/build-prototypes-manifest.mjs` quét thư mục `prototypes/` và sinh `prototypes.json` để trang chủ đọc và hiển thị danh sách. Bạn không cần đụng tới script này.
