# Book Distiller

[English](README.md) | **Tiếng Việt**

Book Distiller là một skill cho AI agent, dùng để biến một cuốn sách phi hư cấu thành bộ ghi chú nhiều tầng: bản tóm tắt ngắn, tóm tắt từng chương, trích xuất chi tiết và bản đồ liên kết giữa các ý. Skill làm theo phương pháp tên là SIEVE. Ở đây không có chương trình nào để chạy. Repo gồm hướng dẫn và mẫu để agent đọc rồi làm theo, và bạn cũng có thể tự làm theo bằng tay.

Skill dành cho người muốn hiểu nội dung sách kỹ hơn một bản tóm tắt một trang nhưng không có thời gian đọc hết. Skill không dành cho tiểu thuyết, bài đánh giá sách hay tóm tắt thật ngắn.

> **Tình trạng:** phiên bản 1.0.0, bản thử nghiệm dùng được. Phương pháp chưa được thử trọn vẹn trên một cuốn sách thật, nên các con số trong trang này là mục tiêu thiết kế, không phải kết quả đo.

## Vấn đề cần giải quyết

Khi tóm tắt một cuốn sách, bạn khó biết mình đã bỏ sót điều gì. Nếu chỉ đọc một lượt, ta thường giữ được luận điểm chính nhưng đánh mất số liệu, câu chuyện, điều kiện đi kèm và những cảnh báo của chính tác giả.

SIEVE xử lý việc này bằng ba cách:

- Đọc mỗi chương từ năm góc nhìn khác nhau.
- Đối chiếu phần trích xuất với sách gốc và bổ sung chỗ thiếu.
- Trình bày kết quả thành bốn tầng để bạn tự chọn mức độ chi tiết.

## Cách hoạt động

Tên SIEVE lấy từ năm giai đoạn: Structure (cấu trúc), Iterative Extract (trích xuất lặp), Validate (kiểm chứng), Encode (trình bày lại) và Verify (kiểm tra cuối).

```mermaid
flowchart TD
    A[Sách: PDF, EPUB hoặc TXT] --> B[Cấu trúc]
    B --> C[Trích xuất]
    C --> D[Kiểm chứng]
    D -->|còn thiếu| C
    D --> E[Trình bày lại]
    E --> F[Kiểm tra cuối]
    F --> G[Ghi chú bốn tầng]
```

| Giai đoạn | Việc cần làm | Chi tiết |
|---|---|---|
| 1. Cấu trúc | Lập bản đồ chương, luận điểm chính và thuật ngữ | [Giai đoạn 1](sieve-book-distillation/references/01-phase1-structure.md) |
| 2. Trích xuất | Đọc từng chương bằng năm bộ trích xuất | [Giai đoạn 2](sieve-book-distillation/references/02-phase2-extract.md) |
| 3. Kiểm chứng | Đặt câu hỏi để đối chiếu phần trích xuất với sách, ít nhất hai vòng | [Giai đoạn 3](sieve-book-distillation/references/03-phase3-validate.md) |
| 4. Trình bày lại | Viết bốn tầng ghi chú | [Giai đoạn 4](sieve-book-distillation/references/04-phase4-encode.md) |
| 5. Kiểm tra cuối | Rà danh sách chất lượng và nhờ bạn duyệt bản tóm tắt | [Giai đoạn 5](sieve-book-distillation/references/05-phase5-verify.md) |

**Năm bộ trích xuất**

| Bộ trích xuất | Tìm gì |
|---|---|
| Argument (luận điểm) | Luận điểm, bằng chứng, lập luận và điều kiện |
| Data (số liệu) | Con số, thống kê và nghiên cứu |
| Narrative (câu chuyện) | Tình huống thực tế và câu chuyện, kèm kết quả và bài học |
| Concept (khái niệm) | Định nghĩa, mô hình và nguyên tắc |
| Contrarian (phản biện) | Giới hạn, ngoại lệ, cảnh báo và ý kiến phản bác |

**Vòng kiểm chứng.** Phần trích xuất đóng vai "học trò", sách gốc đóng vai "người thầy". Agent đặt câu hỏi dựa trên phần trích xuất, tìm câu trả lời trong sách, ghi lại chỗ thiếu hoặc sai rồi sửa phần trích xuất. Phương pháp yêu cầu ít nhất hai vòng và điểm đầy đủ từ 85% trở lên mới được đi tiếp. Điểm này do chính agent tính từ những chỗ thiếu mà nó tìm thấy.

## Yêu cầu

- Một AI agent đọc được skill, mở được file sách và ghi được file, ví dụ Claude Code.
- File sách dạng PDF, EPUB hoặc TXT mà agent đọc được. Phương pháp không cho phép làm theo trí nhớ của mô hình về cuốn sách.
- Đủ hạn mức sử dụng cho một việc dài. Mỗi lần chạy đầy đủ, agent đọc cả cuốn sách rồi quay lại tra nhiều lần.

## Cài đặt

### Cách 1: chép thư mục

Ví dụ này cài skill cho Claude Code. Với agent khác, hãy dùng thư mục skill của agent đó.

```bash
git clone https://github.com/iamHTV/book-distiller.git
mkdir -p ~/.claude/skills
cp -r book-distiller/sieve-book-distillation ~/.claude/skills/
```

Trên Windows PowerShell:

```powershell
git clone https://github.com/iamHTV/book-distiller.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse book-distiller\sieve-book-distillation "$HOME\.claude\skills\"
```

### Cách 2: dùng skillshare

[skillshare](https://github.com/runkids/skillshare) là một công cụ riêng, giúp đồng bộ skill giữa các agent. Sau khi cài và thiết lập skillshare:

```bash
skillshare install iamHTV/book-distiller --all
skillshare sync
```

## Bắt đầu nhanh

1. Đặt file sách ở nơi agent đọc được.
2. Gọi đúng tên phương pháp:

   > Chưng cất cuốn sách này bằng SIEVE: path/to/book.pdf

3. Xác nhận tên sách, tác giả, năm xuất bản và mức độ chi tiết khi agent hỏi.
4. Đọc lại bản tóm tắt tổng quan ở bước cuối. Phương pháp yêu cầu bạn duyệt xong thì mới coi là hoàn thành.

## Cách dùng

**Chọn mức độ chi tiết.** Các mục tiêu dưới đây tính cho sách 500 trang.

| Mức | Bạn nhận được | Độ dài mục tiêu |
|---|---|---|
| `full` (mặc định) | Đủ bốn tầng | khoảng 50 trang |
| `compact` | Luận điểm chính và số liệu quan trọng | khoảng 25 trang |
| `summary` | Chỉ có tóm tắt tổng quan và tóm tắt từng chương | khoảng 15 trang |

**Ví dụ câu lệnh:**

> Chưng cất path/to/book.epub bằng SIEVE, mức compact.

> Phân tích sách path/to/book.pdf giúp tôi, ưu tiên chương 3 và chương 5.

Ở ví dụ thứ hai, agent được yêu cầu phân tích sách và ưu tiên hai chương cụ thể.

**Tự làm bằng tay.** Bắt đầu từ phần [tổng quan](sieve-book-distillation/references/00-overview.md), làm lần lượt giai đoạn 1 đến 5 và điền vào các [mẫu có sẵn](sieve-book-distillation/assets/).

## Kết quả

Agent được hướng dẫn ghi kết quả vào `books/<ten-sach>/`:

```text
books/<ten-sach>/
├── META.md                       # thông tin sách và số liệu chất lượng
├── TIER-1-EXECUTIVE-SUMMARY.md
├── TIER-2-CHAPTER-SUMMARIES/
├── TIER-3-DETAILED-EXTRACTS/
├── TIER-4-KNOWLEDGE-GRAPH/       # sơ đồ Mermaid, tham chiếu chéo, mâu thuẫn
├── validation/                   # câu hỏi, câu trả lời và chỗ thiếu ở giai đoạn 3
└── raw-extracts/                 # kết quả giai đoạn 2
```

| Tầng | Độ dài mục tiêu | Thời gian đọc mục tiêu | Dùng để |
|---|---|---|---|
| 1. Tóm tắt tổng quan | 2 đến 3 trang | 15 phút | Nắm thông điệp chính |
| 2. Tóm tắt từng chương | 10 đến 15 trang | 1 giờ | Theo mạch lập luận qua từng chương |
| 3. Trích xuất chi tiết | 20 đến 30 trang | 2 đến 3 giờ | Tra số liệu, câu chuyện và trích dẫn |
| 4. Bản đồ kiến thức | 5 đến 10 trang | Khi cần | Xem các ý bổ trợ hay mâu thuẫn nhau ra sao |

Tính chung, thiết kế nhắm tới việc rút ngắn khoảng 90% độ dài sách mà vẫn giữ 85 đến 92% thông tin có giá trị. Cả hai con số này đều chưa được đo.

## Cấu trúc thư mục

```text
book-distiller/
├── README.md                     # tiếng Anh
├── README.vi.md                  # tiếng Việt
├── docs/
│   ├── core-ideas.md             # nguyên tắc đằng sau phương pháp
│   ├── origin-story.md           # quá trình phát triển
│   └── research-notes.md         # câu hỏi còn mở và việc dự kiến làm
└── sieve-book-distillation/      # skill: cài thư mục này
    ├── SKILL.md                  # điểm bắt đầu cho agent
    ├── references/               # mỗi giai đoạn một hướng dẫn, kèm phần tổng quan
    └── assets/                   # bốn mẫu kết quả
```

## Giới hạn

- **Chưa thử trên trọn một cuốn sách.** Repo chưa có kết quả mẫu. Kế hoạch thử nghiệm nằm trong [ghi chú nghiên cứu](docs/research-notes.md).
- **Agent tự chấm điểm cho mình.** Điểm đầy đủ phụ thuộc vào những câu hỏi mà agent nghĩ ra, nên điểm cao không chứng minh được là không bỏ sót gì.
- **Kết quả phụ thuộc vào agent và mô hình.** Skill chỉ là bộ hướng dẫn, không có mã nguồn nào bắt buộc agent làm đúng.
- **Chỉ xử lý chữ.** Biểu đồ và hình vẽ chưa được hỗ trợ, còn sách dạng ảnh quét phải được chuyển thành chữ trước.
- **Skill, mẫu và tài liệu nền đều viết bằng tiếng Việt.** Nếu muốn ghi chú bằng ngôn ngữ khác, hãy nói rõ khi yêu cầu.

Ghi chú có thể chứa trích dẫn từ sách. Hãy dùng sách mà bạn có quyền sử dụng và cân nhắc kỹ trước khi công bố kết quả.

## Ghi công

Dự án do [iamHTV](https://github.com/iamHTV) tạo ra. Phương pháp tham khảo từ:

- [cangjie-skill](https://github.com/kangarooking/cangjie-skill) và quy trình RIA-TV++, điểm khởi đầu của năm bộ trích xuất
- *How to Read a Book* của Mortimer Adler, về cách phân tích cấu trúc sách
- Progressive Summarization của Tiago Forte, về ghi chú nhiều tầng
- Zettelkasten của Niklas Luhmann, về cách liên kết ý tưởng
- Knowledge distillation trong học máy, về ý tưởng người thầy và học trò

Góp ý và kết quả thử nghiệm trên sách thật xin gửi tại [trang issue](https://github.com/iamHTV/book-distiller/issues).
