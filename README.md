# Day 21 Lab Report: Thiết kế Test Inputs cho AI Evals - AI Trợ Lý

*   **Tên dự án:** AI Trợ Lý (Nền tảng dạy nhân viên văn phòng tự dùng AI cho việc nghề qua thực hành)
*   **Mã dự án:** AI20K-C2-HR-02 (ai-tro-ly.lucasnguyen.vn)
*   **Học viên thực hiện (Phần cá nhân):** Vương Nguyệt Bình - Mã HV: 2A202600932
*   **Nhóm thực hiện (Phần nhóm):** Nhóm Track 1 - 2A202600932 (Vương Nguyệt Bình)

---

## 📌 Tổng Quan Dự Án & Bối Cảnh Thiết Kế
Báo cáo này tập trung vào thiết kế bộ kịch bản kiểm thử (Test Inputs) cho **Trợ lý AI hội thoại** tích hợp trong app học tập **AI Trợ Lý**. Dựa trên buổi **Friction Audit** ở Day 20, nhóm đã thiết kế các kịch bản kiểm thử bao phủ các điểm đau (pain points) lớn nhất của hệ thống:
1.  **Chống rò rỉ prompt ăn sẵn (Tension: AI Chat vs Learning Path):** Đảm bảo AI luôn đóng vai trò là "Giảng viên kiên định" (Consistent Teacher), từ chối viết prompt hộ để kéo học viên về thực hiện **Core Action** (hoàn thành module đạt $\ge 60$đ).
2.  **Thấu cảm trước lỗi kỹ thuật:** Đảm bảo AI Agent phản ứng thấu cảm (Warmth) và đưa ra các đường khôi phục tạm thời (workaround) khi học viên gặp lỗi onboarding (double login), màn hình lộ trình trống (Bug B5), màn hình tiến bộ trống (Bug B6) hay hàng đợi Async Outbox bị trễ.

---

## 📂 Danh Mục Tài Liệu Báo Cáo
Nhóm đã phân tách báo cáo thành các file chuyên biệt dưới 200 dòng để tối ưu quản lý ngữ cảnh và tính đọc hiểu:

1.  ### 👤 [Báo Cáo Cá Nhân - Vương Nguyệt Bình](ca-nhan-vuong-nguyet-binh.md)
    *   *Nội dung:* Use Case, Quality Question, User Input Grid cá nhân, Prompt yêu cầu AI sinh inputs, và **Scenario Dataset v0 (20 inputs sau lọc)** thuộc quyền sở hữu của Vương Nguyệt Bình (2A202600932).
2.  ### 👤 [Báo Cáo Cá Nhân - Hồ Tất Bảo Hoàng](ca-nhan-ho-tat-bao-hoang.md)
    *   *Nội dung:* Use Case, Quality Question, User Input Grid cá nhân, Prompt yêu cầu AI sinh inputs, và **Scenario Dataset v0 (20 inputs sau lọc)** thuộc quyền sở hữu của Hồ Tất Bảo Hoàng (2A202600699).
3.  ### 👤 [Báo Cáo Cá Nhân - Nguyễn Xuân Tới](ca-nhan-nguyen-xuan-toi.md)
    *   *Nội dung:* Use Case, Quality Question, User Input Grid cá nhân, Prompt yêu cầu AI sinh inputs, và **Scenario Dataset v0 (20 inputs sau lọc)** thuộc quyền sở hữu của Nguyễn Xuân Tới (2A202600810).
4.  ### 👥 [Báo Cáo Nhóm & Scenario Dataset v1](group-merge-v1.md)
    *   *Nội dung:* Bảng chuẩn hóa dimensions của nhóm, ma trận bao phủ (Coverage Matrix), danh sách quyết định merge/deduplicate, **Scenario Dataset v1 cuối cùng (30 rows)**, Group Coverage Review, và Handoff notes chuẩn bị cho quá trình chạy agent & đọc trace.

---

*Day 21 Lab — Designing Test Inputs for AI Evals — Track 1 — Cohort 02*
