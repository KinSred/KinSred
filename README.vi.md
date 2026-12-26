<p align="right">
  <a href="https://github.com/KinSred">English</a> &nbsp;|&nbsp; <strong>Tiếng Việt</strong>
</p>

<a href="https://tribao.site/vi/" target="_blank" rel="noopener noreferrer">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-vi-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-vi-light.svg" />
    <img alt="Nguyễn Giang Tri Bảo — Founder & Product Engineer tại EzManager" src="./assets/hero-vi-dark.svg" width="100%" />
  </picture>
</a>

<p align="center">
  <a href="https://tribao.site/vi/"><strong>Portfolio</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ezmanager.info.vn/vi/"><strong>EzManager</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ezresort.online"><strong>EZResort</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KinSred/ezpos-app"><strong>EzPOS</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KinSred/ez-recon"><strong>EzRecon</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KinSred/ez-quant"><strong>EzQuant</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:tribao.dev@gmail.com"><strong>Email</strong></a>
</p>

---

Tôi là **Nguyễn Giang Tri Bảo**, sáng lập **[EzManager](https://ezmanager.info.vn/vi/)** và trực tiếp phát triển phần mềm cho các cơ sở lưu trú, cửa hàng bán lẻ và đội vận hành đơn hàng. Công việc hằng ngày của tôi đi trọn một vòng: xuống cơ sở nói chuyện với lễ tân và thu ngân, thiết kế dữ liệu, tự code web/desktop, đấu nối máy in nhiệt với máy quét mã vạch, rồi cài máy hỗ trợ chạy thật.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/blueprint-vi-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/blueprint-vi-light.svg" />
  <img alt="Luồng vận hành và nền tảng các sản phẩm EzManager — EZResort, EzPOS, EzRecon, EzQuant" src="./assets/blueprint-vi-dark.svg" width="100%" />
</picture>

---

### Các sản phẩm đang xây & vận hành

| Sản phẩm | Loại | Bài toán giải quyết | Trạng thái | Liên kết |
| :--- | :--- | :--- | :--- | :--- |
| **EZResort** | SaaS | Nối liền tiền sảnh, sơ đồ phòng, POS nhà hàng, báo bếp, trừ kho định lượng và công nợ đối tác cho resort, homestay, glamping. | Đang chạy tại **3 cơ sở thật** | [ezresort.online](https://ezresort.online) |
| **EzPOS** | Desktop (OSS) | Phần mềm bán hàng offline-first cho Windows & macOS: giữ nhiều đơn, quét mã USB/điện thoại, VietQR, công nợ, chốt ca và in bill nhiệt K80. | Bản cài **`v1.0.5`** (`Win` / `macOS`) | [KinSred/ezpos-app](https://github.com/KinSred/ezpos-app) |
| **EzRecon** | Web (OSS) | Đối soát COD và phí vận chuyển cho GHN, GHTK, ViettelPost, J&T, SPX ngay trên trình duyệt bằng Web Worker; file không gửi lên server. | Có demo (`v1.2.0`) | [KinSred/ez-recon](https://github.com/KinSred/ez-recon) · [Demo](https://kinsred.github.io/ez-recon/) |
| **EzQuant** | Python / Web (OSS) | Hệ thống chạy thử và backtest chiến lược Binance Spot dùng số học `Decimal`, giới hạn rủi ro cứng, kill switch và khóa mặc định lệnh thật. | Paper mode & lab (`v1.2.0`) | [KinSred/ez-quant](https://github.com/KinSred/ez-quant) |
| **EzManager** | Trang chính | Giới thiệu sản phẩm, trang tải bộ cài desktop chính thức và tài liệu pháp lý / quyền riêng tư. | Đang hoạt động | [ezmanager.info.vn](https://ezmanager.info.vn/vi/) |

<details>
<summary><strong>Ghi chú kỹ thuật (EZResort, EzPOS, EzRecon, EzQuant)</strong></summary>

<br />

- **EZResort**: Resort vùng xa rớt mạng khá thường xuyên, nên quầy lễ tân không thể đứng hình mỗi lúc Wi-Fi chập chờn. Sơ đồ phòng và danh sách khách lưu trú được giữ sẵn cache trên máy qua Firestore offline persistence và tự đồng bộ khi có mạng lại. Tách dữ liệu theo `tenantId` và phân quyền chặn ngay ở Firestore Security Rules thay vì chỉ ẩn trên giao diện.
- **EzPOS**: Dùng React 19, Electron và IndexedDB (Dexie). Khi thanh toán, tạo hóa đơn, trừ kho, cập nhật công nợ và tích điểm chạy chung trong một transaction IndexedDB để tránh lệch số nếu máy tắt đột ngột. Hóa đơn K80 đẩy thẳng byte ESC/POS ra máy in (USB hoặc mạng LAN nội bộ cổng `9100`), không đi qua hộp thoại in chậm của hệ điều hành.
- **EzRecon**: Đọc file `.csv` và `.xlsx` tới 15 MB trong Web Worker bằng `exceljs` và PapaParse, tự bỏ qua mấy dòng tiêu đề thừa của đơn vị vận chuyển Việt Nam. Phiên làm việc và mẫu ghép cột lưu sẵn trong IndexedDB, bấm một nút để tạo nội dung khiếu nại hoặc xuất file Excel nhiều sheet.
- **EzQuant**: Tính toán chỉ báo (`EMA`, `RSI`, `ATR`), khối lượng lệnh và backtest hoàn toàn bằng `Decimal` của Python (giới hạn `0.25%` rủi ro mỗi lệnh, khóa `1%` lỗ trong ngày, kill switch ở mức `5%` drawdown). Phân quyền kiểm tra ở phía server và có bài test AST chặn gửi lệnh thật trừ khi bật chủ đích.

</details>

---

### Nguyên tắc làm kỹ thuật

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><code>01</code> Không để client tự chọn tenant</strong><br /><br />
      Với phần mềm nhiều cơ sở, trình duyệt không bao giờ được tự quyết định dữ liệu ghi vào cơ sở nào. Phân vùng <code>tenantId</code> và quyền thao tác đều kiểm tra ngay tại Firestore Security Rules.
    </td>
    <td width="50%" valign="top">
      <strong><code>02</code> Coi rớt mạng là chuyện bình thường</strong><br /><br />
      Mạng yếu ở resort xa hay tiệm tạp hóa là điều kiện chạy hằng ngày. Sơ đồ phòng lưu cache cục bộ qua Firestore persistence, còn bán hàng tại quầy chạy hoàn toàn offline trên IndexedDB.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><code>03</code> Phần cứng quyết định kiến trúc</strong><br /><br />
      Đầu đọc mã vạch USB, máy in nhiệt K80 và máy tính cấu hình thấp ở quầy buộc cách tổ chức code phải khác web thường: đẩy thẳng byte ESC/POS, tách bộ đệm quét mã khỏi ô nhập liệu, và sao lưu JSON một chạm.
    </td>
    <td width="50%" valign="top">
      <strong><code>04</code> Ngồi trực tiếp ở quầy trước khi code</strong><br /><br />
      Phần lớn lỗi khó chịu của phần mềm quản lý đến từ việc đoán quy trình trên giấy. Ngồi cạnh lễ tân với thu ngân giờ cao điểm mới thấy phím tắt nào cần làm trước và bấm nhầm chỗ nào dễ lệch tiền.
    </td>
  </tr>
</table>

---

### Công nghệ làm việc hằng ngày

| Mảng | Công nghệ sử dụng thực tế |
| :--- | :--- |
| **Web & Giao diện** | `TypeScript` · `React 19` · `Vite` · `Tailwind CSS` · `Web Workers` · `HTML5 Canvas` |
| **Desktop & Thiết bị** | `Electron` · `Windows / macOS` · `In nhiệt ESC/POS` · `Máy quét mã vạch HID` · `VietQR / SePay` |
| **Backend & Dữ liệu** | `Firestore` · `Firebase Auth` · `Security Rules & RBAC` · `Python / FastAPI` · `PostgreSQL` |
| **Offline & Lưu trữ cục bộ** | `IndexedDB` · `Dexie.js` · `Firestore Offline Cache` · `Transaction cục bộ` · `Sao lưu / Khôi phục JSON` |

---

Mở cho các vị trí Product Engineer và các bài toán xây dựng sản phẩm thực tế.  
Liên hệ: **[tribao.site](https://tribao.site/vi/)** · **[tribao.dev@gmail.com](mailto:tribao.dev@gmail.com)** · **[Zalo](https://zalo.me/0833745633)**
