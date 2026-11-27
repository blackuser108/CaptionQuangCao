# Bàn biên tập · CaptionQuangCao

**Đề 02 — Trình tạo caption quảng cáo bằng AI · Vibe Coding 2026 · Bảng A — Công nghệ**

Bàn biên tập giúp chủ shop và marketer biến thông tin sản phẩm thành **3 caption, 3 headline và 5 hashtag** tiếng Việt để soạn bài bán hàng trên Facebook và Instagram.

[**Mở demo Tạo nội dung**](https://caption-quang-cao.vercel.app/create) · [Trang chủ](https://caption-quang-cao.vercel.app/) · [Bảng kiểm thử](docs/submission/TEST_CASES.md) · [Minh chứng AI](docs/submission/AI_EVIDENCE.md) · [Prompt chọn lọc](docs/submission/PROMPT_EXCERPTS.md) · [Checklist](docs/submission/CHECKLIST.md)

**Thử nhanh.** Chọn **Dùng thông tin mẫu** để điền brief Sổ tay Mây, rồi bấm **Tạo nội dung**. So kết quả với brief, sao chép một mục, bấm **Tạo lại**, rồi mở **Lịch sử** để xem và xóa mục vừa tạo.

**Phiên bản.** Vercel production báo READY tại [`b999328`](https://github.com/blackuser108/CaptionQuangCao/commit/b9993283e367af4b4d2dcdb2b50d8ef8222507c9) ngày 28/11/2026. Bản này chỉ cập nhật tài liệu so với source [`c8099ed`](https://github.com/blackuser108/CaptionQuangCao/commit/c8099ed0bec8425271586810b7334ad46cfac6a2) dùng trong hồ sơ kiểm thử. Hai ca chạy trọn luồng A01/A02 vẫn chờ kiểm. [So sánh hai commit](https://github.com/blackuser108/CaptionQuangCao/compare/c8099ed0bec8425271586810b7334ad46cfac6a2...b9993283e367af4b4d2dcdb2b50d8ef8222507c9)

*Ảnh kết quả Groq thật từ lượt kiểm Sổ tay Mây ngày 08/11/2026, trên bản Single [`0488371`](https://github.com/blackuser108/CaptionQuangCao/commit/0488371b9daf3cb07e6ea5911d1a36e7e9913401). Ảnh minh họa cách hiển thị 3/3/5 và cảnh báo độ dài trên phiên bản đó.*

![Màn desktop với brief Sổ tay Mây, ba caption, ba headline và năm hashtag từ lượt gọi Groq thật ngày 08/11](docs/submission/assets/create-desktop.png)

## Năm tính năng theo đề

| Tính năng | Thao tác |
|---|---|
| Nhập brief | Điền tên sản phẩm, mô tả ngắn, đối tượng khách hàng và chọn một tông **Hài hước**, **Trang trọng** hoặc **Trẻ trung**. |
| Sinh nội dung bằng AI | Nhận 3 caption, 3 headline và 5 hashtag sau khi đầu ra qua bước kiểm cấu trúc. |
| Sao chép và tạo lại | Sao chép riêng từng mục. **Tạo lại** dùng thông tin đang có trong form để yêu cầu bộ mới. |
| Lịch sử | Xem lại và xóa từng lần tạo. Dữ liệu lưu bằng `localStorage` trong trình duyệt. |
| Đếm và nhắc độ dài | Xem số ký tự từng caption, lời nhắc theo khoảng mục tiêu và “Caption hơi dài” khi vượt 280 ký tự. |

[Đề 02 chính thức](https://vibecoding.info.vn/de-bai#de-2) quy định năm tính năng. [Bảng kiểm thử Bảng A](docs/submission/TEST_CASES.md) ghi đầu vào, thao tác và kết quả cần đối chiếu.

## Hệ thống hoạt động ra sao?

```mermaid
flowchart TD
    A["Form bốn trường"] --> B["POST /api/generate"]
    B --> C["Kiểm và chuẩn hóa đầu vào"]
    C -->|Hợp lệ| D["Groq viết ứng viên"]
    C -->|Sai| E["Trả lỗi nhập liệu"]
    D -->|Thành công| G["Kiểm cấu trúc và lọc tập ứng viên"]
    D -->|Đủ điều kiện dự phòng| F["Cloudflare viết dự phòng"]
    D -->|Lỗi khác hoặc thiếu lượt| K["Trả lỗi phù hợp"]
    F -->|Thành công| G
    F -->|Lỗi| K
    G -->|Thiếu bộ hợp lệ| K
    G -->|Đủ bộ| N{"Có nhóm còn hơn 1 ứng viên và canRun cho phép?"}
    N -->|Có| J["Cloudflare Judge chấm"]
    N -->|Không| H["Xếp hạng và chọn kết quả"]
    J -->|Hợp lệ| H
    J -->|Lỗi| K
    H -->|Có bộ kết quả| M["Chuẩn hóa và kiểm đúng 3/3/5"]
    H -->|Thiếu bộ hợp lệ| K
    M -->|Hợp lệ| I["Hiển thị, đếm ký tự và cho sao chép"]
    M -->|Sai| K
    I --> L["Lưu lịch sử vào localStorage"]
```

Cấu hình tham chiếu dùng **Smart**. Groq `openai/gpt-oss-120b` chạy Writer. Sau đó app kiểm và lọc tập ứng viên, kiểm đủ bộ caption khác nhau, headline và hashtag. Cloudflare Workers AI chạy Judge bằng `@cf/qwen/qwen3-30b-a3b-fp8` khi ít nhất một nhóm caption còn hơn một ứng viên và `canRun('judge')` cho phép. Khi có Judge, app kết hợp điểm nội bộ và điểm Cloudflare. Khi bỏ Judge, app dùng điểm nội bộ.

Khi Groq Writer thành công, Smart dùng **2 lượt nếu có Judge** hoặc **1 lượt nếu bỏ Judge**. Sau lỗi HTTP **413, 429, 500, 502 hoặc 503** của Groq Writer, server chỉ chuyển sang Cloudflare nếu còn ít nhất 2 lượt để chạy Writer dự phòng và dành chỗ cho Judge. Khi chuyển, tổng là **2–3 lượt**, tính cả lượt lỗi. Lỗi Writer ngoài điều kiện dự phòng, lỗi trong bước Judge hoặc đầu ra bị từ chối dẫn tới thông báo lỗi. [Luồng Smart](prototype/lib/engine/pipeline.ts#L108) · [Handler và giới hạn lượt](prototype/lib/server/generate.ts#L119) · [Cấu hình mẫu](.env.example)

**Next.js, React và TypeScript** giữ giao diện và API trong cùng repo, kiểm dữ liệu ở cả form và server, giữ khóa AI ở server. `localStorage` đáp ứng lịch sử trên máy đang dùng. Supabase Auth phục vụ đăng nhập tùy chọn. Vercel phục vụ demo công khai.

## Chạy từ source

Cài **Node.js 24** và **npm 11**. Chạy tại thư mục gốc repo, nơi có `package.json` và `package-lock.json`. App nằm trong `prototype/`.

```powershell
npm ci
if (!(Test-Path .env.local)) { Copy-Item .env.example .env.local }
```

Điền cấu hình trong `.env.local` ở gốc repo để chạy AI thật. Các giá trị sau là mẫu.

| Dùng cho | Biến môi trường |
|---|---|
| Luồng Smart | `AI_PROVIDER=groq`, `CAPTION_PIPELINE=smart`, `CAPTION_JUDGE_PROVIDER=cloudflare` |
| Groq Writer | `GROQ_MODEL=openai/gpt-oss-120b`, `GROQ_API_KEY=replace_with_groq_api_key` |
| Cloudflare Judge và dự phòng | `CLOUDFLARE_ACCOUNT_ID=replace_with_cloudflare_account_id`, `CLOUDFLARE_API_TOKEN=replace_with_cloudflare_workers_ai_token` |
| Đăng nhập tùy chọn | `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `AUTH_SITE_URL`, `AUTH_GOOGLE_ENABLED`, `AUTH_EMAIL_ENABLED`. Để dùng chế độ khách, bỏ các giá trị Supabase mẫu. |

```powershell
npm run dev
```

Mở [trang tạo nội dung local](http://127.0.0.1:3000/create). Khi kiểm source hoặc chạy bản build, dùng các script sau tại gốc repo. Dừng dev trước khi chạy `start` trên cùng cổng.

```powershell
npm test
npm run typecheck
npm run build
npm run start
```

Xem [cấu hình mẫu đầy đủ](.env.example) và [các script](package.json). Giữ khóa thật trong file đã được Git bỏ qua.

## Xem bằng chứng

| Nhóm | Kết quả có thể đối chiếu |
|---|---|
| **2 ca bình thường** | A01 **Sổ tay Mây** kiểm nội dung bám brief. A02 **Combo trưa Bếp Nếp** kiểm copy, tạo lại và xem/xóa lịch sử. Cả hai đang ghi **Chưa kiểm** trọn luồng trên bản đối chiếu. |
| **2 ca đầu vào không hợp lệ** | A03/A04 kiểm tên chỉ có khoảng trắng và mô tả vượt 1.000 ký tự. Test handler xác nhận HTTP 422 và số lần gọi nhà cung cấp bằng 0. |
| **2 ca biên hoặc sự cố** | A05 kiểm đếm Unicode và mốc 280 bằng test logic/API. A06 kiểm Groq trả 429 rồi chuyển sang Cloudflare bằng phản hồi giả lập. |

`npm test` chạy **142/142 test đạt** ngày 27/11/2026 trên checkout `1b47f51` có cùng cây source với `c8099ed`. [Bảng kiểm thử](docs/submission/TEST_CASES.md)

### Giới hạn đã biết

- Kiểm cấu trúc **3/3/5** xác nhận số lượng và định dạng. Nội dung vẫn có thể sai dữ kiện. Pilot Smart với Sổ tay Mây từng thêm chi tiết “vừa túi áo” và “không lo rơi giấy”. Hãy đọc lại giá, công dụng và cam kết trước khi đăng. [Minh chứng AI](docs/submission/AI_EVIDENCE.md)
- Hạn mức và độ trễ phụ thuộc nhà cung cấp. Lịch sử gắn với trình duyệt và địa chỉ web đang dùng. Xóa dữ liệu trình duyệt có thể làm mất lịch sử.
- **280 ký tự** là mốc biên tập do đội chọn theo hướng dẫn Đề 02. App đếm Unicode code point sau khi chuẩn hóa NFC và xuống dòng. Caption vượt mốc vẫn sao chép được. [Quy tắc đếm và cảnh báo](prototype/lib/content.ts)

## Nguồn tham khảo

[Đề 02](https://vibecoding.info.vn/de-bai#de-2) · [Rubric Bảng A](https://vibecoding.info.vn/tieu-chi-cham-thi) · [Groq Structured Outputs](https://console.groq.com/docs/structured-outputs) · [Cloudflare Workers AI REST API](https://developers.cloudflare.com/workers-ai/get-started/rest-api/)
