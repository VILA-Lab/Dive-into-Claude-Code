# Tìm hiểu sâu về Claude Code

<p align="center">
  <a href="../../README.md">English</a> | <a href="../../README_zh.md">中文</a> | <a href="./README_ko.md">한국어</a> | <a href="./README_ja.md">日本語</a> | <a href="./README_ru.md">Русский</a> | <b>Tiếng Việt</b> | <a href="./README_ar.md">العربية</a>
</p>

Kho mã này phân tích mã nguồn của Claude Code v2.1.88 để giải thích cách tác nhân AI này hoạt động. Mô hình chọn hành động tiếp theo. Lớp điều phối (harness) gọi công cụ, kiểm tra quyền, quản lý ngữ cảnh và khôi phục phiên bị gián đoạn.

Đây là bản tóm tắt tiếng Việt. Bản tiếng Anh và tiếng Trung có phần phân tích kiến trúc và danh mục tài liệu đầy đủ.

## Bắt đầu từ đâu?

- [Bài nghiên cứu, bản v3](https://arxiv.org/abs/2604.14228v3): kiến trúc phân lớp, vòng lặp của tác nhân, quyền truy cập và cách khôi phục phiên.
- [Hướng dẫn thiết kế tác nhân](../build-your-own-agent.md) ([tiếng Trung](../build-your-own-agent_zh.md)): đặt logic suy luận ở đâu, giới hạn quyền thế nào và quản lý ngữ cảnh, phần mở rộng, tác nhân con và phiên làm việc ra sao.
- [Ghi chú về các nguồn ngày 27 tháng 11](../agent-design-space-source-notes.md#refresh-2026-11-27) ([tiếng Trung](../agent-design-space-source-notes_zh.md#refresh-2026-11-27)): liên kết đến các tài liệu gốc kèm ghi chú về phạm vi áp dụng.

## Những cập nhật đáng chú ý trong tháng 11 năm 2026

- [Code Mode](https://code.claude.com/docs/en/code-mode) xuất hiện trong Claude Code v2.1.323 dưới dạng tính năng thử nghiệm cần bật thủ công. Một đoạn mã JavaScript có thể gọi nhiều công cụ rồi trả về cho mô hình những kết quả cần thiết. Quy tắc cấp quyền và hook vẫn áp dụng cho từng lần gọi công cụ.
- [Skills over MCP](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) đang ở giai đoạn beta công khai. Máy chủ tương thích cung cấp kỹ năng cùng với công cụ; Claude chỉ tải kỹ năng khi cần. Khi công bố, tính năng tải tệp lên vẫn chưa được phát hành.
- [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) tách việc rà soát, sửa và phê duyệt pull request trên GitHub. PR Steward và Claude Approvals đang ở giai đoạn beta. Các quy tắc bảo vệ nhánh và kiểm tra bắt buộc vẫn áp dụng.
- [Managed Agents tự triển khai](https://claude.com/resources/articles/self-hosted-claude-managed-agents) đang ở giai đoạn beta giới hạn. Lớp điều phối, lịch sử phiên và kho thông tin xác thực nằm ngoài sandbox thực thi. Trong [các nguyên mẫu sandbox bên ngoài](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/), ứng dụng tác nhân chạy trên máy chủ, còn các lệnh được thực thi trong một môi trường Linux riêng.
- [FrontierHarness Eval v1.1](https://runta.com/blog/introducing-frontierharness-eval-v1-1/) dùng cùng một tập tác vụ dòng lệnh để so sánh tỷ lệ tác vụ vượt qua kiểm tra, chi phí và thời gian chạy của các cặp mô hình và lớp điều phối. Kết quả phụ thuộc vào cấu hình được thử nghiệm.
- [Satya Nadella](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes) bàn về cách kiểm chứng độc lập mã do mô hình sinh ra. [Thariq Shihipar](https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/) trình bày cách để mô hình chọn trong số các hành động do người thiết kế định nghĩa.

Bài nghiên cứu phân tích kiến trúc Claude Code v2.1.88. Các cập nhật và tài liệu trên xuất hiện sau phiên bản này.
