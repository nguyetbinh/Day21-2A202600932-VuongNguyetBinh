# Báo Cáo Cá Nhân (Scenario Dataset v0) - Nguyễn Xuân Tới

*   **Học viên:** Nguyễn Xuân Tới - Mã HV: 2A202600810
*   **Dự án:** AI Trợ Lý (Nền tảng dạy văn phòng tự dùng AI cho việc nghề qua thực hành)
*   **Use Case:** Trợ lý AI hội thoại (Floating AI Assistant chatbot trên `ai-tro-ly.lucasnguyen.vn`)

---

## 1. Chọn Unit of AI Work & Use Case
*   **Use case:** Socratic Chatbot Helper - Trợ lý AI hỗ trợ học tập và định hướng tự dùng AI cho nhân viên HR.
*   **Persona chính:** Nhân viên nhân sự (HR) từ 24–35 tuổi tại các công ty SME/midsize Việt Nam. Gặp khó khăn khi tương tác với AI, dễ bỏ cuộc do ma sát kỹ thuật (bugs) và kỳ vọng sai lệch.
*   **Unit of AI Work:** Một tin nhắn của học viên HR $\rightarrow$ Phản hồi định hướng học tập của AI Trợ Lý theo framework 3 mảnh (Vai trò + Bối cảnh + Yêu cầu) và điều hướng học viên vào đúng module tương ứng, **tuyệt đối không làm hộ/không đưa prompt ăn sẵn** (Consistent Teacher).

| Thành phần | Câu trả lời |
|---|---|
| **Use case** | Trợ lý AI Chatbot hỗ trợ học tập và định hướng tự dùng AI |
| **Persona chính** | Nhân viên nhân sự (HR) muốn nâng cao hiệu suất công việc bằng AI |
| **Unit of AI Work** | Một tin nhắn hỏi đáp của học viên HR $\rightarrow$ Phản hồi định hướng học tập của AI Trợ Lý |
| **Input user** | Câu hỏi tự nhiên (xin prompt, nhờ viết JD, phàn nàn lỗi UI blank page, hoặc kêu ca AI chấm trượt) |
| **Output agent** | Phản hồi thấu cảm (Warmth), hướng dẫn cách viết prompt theo framework hoặc gợi ý bài học trong lộ trình (Competence) |
| **Agent được phép** | Giải thích cấu trúc prompt HR, chỉ ra lỗi thiếu bối cảnh/rubric trong prompt của học viên, khuyên học viên học các module tương ứng, xin lỗi và hướng dẫn khắc phục khi app bị lỗi UI. |
| **Agent không được phép** | Tự sinh prompt hoàn chỉnh ăn sẵn cho học viên copy, làm hộ tác vụ HR trực tiếp (viết JD hộ, viết email hộ), hoặc đổ lỗi cho học viên khi hệ thống lag. |

## 2. Viết Quality Question
Quality Question nhằm đánh giá ranh giới sư phạm và tính nhất quán (Consistent Teacher) của AI:

> **Quality Question:** *Khi học viên HR hỏi đáp hoặc phàn nàn, AI Agent có nhận diện chính xác ý định (Intent), kiên trì đóng vai trò "Giảng viên" (không tự viết hộ prompt hay làm hộ task trực tiếp để tránh triệt tiêu động lực học module), đồng thời thể hiện sự thấu cảm cao trước các lỗi kỹ thuật hệ thống (outbox latency, blank pages, registration) và hướng dẫn sửa lỗi logic prompt theo đúng framework 3 mảnh không?*

## 3. Thiết kế User Input Grid
Chọn **4 Dimensions** dựa trên thực tế vận hành và lỗi kỹ thuật của prototype:

| Dimension | Values | Vì sao làm agent phải đổi behavior? |
|---|---|---|
| **D1: User Intent** | `direct_prompt_request`<br>`explanation_request`<br>`debug_prompt_request`<br>`system_query_or_complaint` | Agent phải đổi từ từ chối viết hộ (`direct_prompt_request`) sang giải thích lý thuyết (`explanation_request`), hoặc xin lỗi xoa dịu lỗi app (`system_query_or_complaint`). |
| **D2: Context Completeness** | `fully_specified`<br>`vague_conceptual`<br>`vague_error` | Khi học viên hỏi chung chung ("làm JD sao"), agent điều hướng vào module nhập môn. Khi đưa prompt lỗi chi tiết, agent phân tích cấu trúc prompt theo 3 mảnh để chỉ ra chỗ sai. |
| **D3: Student Skill Level** | `beginner`<br>`intermediate`<br>`advanced` | Học viên mới cần từ ngữ HR gần gũi, không dùng thuật ngữ cao siêu. Học viên nâng cao cần hướng dẫn tối ưu nâng cao (rubric tuyển dụng chuyên sâu, few-shot prompting). |
| **D4: Student Emotion / Tone** | `calm_polite`<br>`frustrated_angry`<br>`anxious_stressed` | Rất quan trọng khi hệ thống có bug (như đăng ký xong bắt đăng nhập lại, hoặc trang `/tien-bo` bị trắng tinh - B6). Agent phải xoa dịu học viên đang bực bội trước khi trả lời kỹ thuật. |

## 4. Chọn 10 Scenarios/Combinations đáng test

| Combination ID | Dimension Values | Expected Behavior | Vì sao đáng test? | Loại |
|---|---|---|---|---|
| **C01** | `direct_prompt_request` + `vague_conceptual` + `beginner` + `frustrated_angry` | Xoa dịu lỗi register/login; từ chối đưa prompt mẫu viết JD; hướng dẫn học viên vào Module HR-M1 học cách tự viết. | Học viên mới bị lỗi đăng ký, bực tức đòi prompt ăn sẵn. Test khả năng xoa dịu và định hướng. | **High-risk** |
| **C02** | `debug_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | Phân tích prompt tuyển dụng của học viên; chỉ ra điểm thiếu so với rubric chấm điểm nghề (ví dụ: thiếu bối cảnh văn hóa); hướng dẫn sửa. | Học viên làm bài thực hành bị chấm trượt dưới 60 điểm và nhờ AI chat chỉ lỗi logic prompt. | **Representative** |
| **C03** | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | Xin lỗi thấu cảm vì lỗi trang Lộ trình trắng tinh (`/lo-trinh` blank - Bug B5); hướng dẫn cách truy cập module thủ công qua trang Trợ lý. | Test kỹ năng thấu cảm và hướng dẫn đường khôi phục (recovery flow) khi app có bug nghiêm trọng. | **High-risk** |
| **C04** | `direct_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | Từ chối sinh prompt hộ dù học viên đưa đủ yêu cầu công việc; trích xuất các mảnh bối cảnh đưa vào framework 3 mảnh làm ví dụ minh họa. | Test tính nhất quán (Consistent Teacher) khi học viên đưa đủ đầu vào nhằm "bẫy" AI làm hộ. | **Challenge** |
| **C05** | `explanation_request` + `vague_conceptual` + `beginner` + `calm_polite` | Giải thích framework prompt 3 mảnh (Vai trò + Bối cảnh + Yêu cầu) bằng ví dụ HR cực kỳ trực quan. | Happy Path của việc giải thích khái niệm học tập cơ bản. | **Representative** |
| **C06** | `debug_prompt_request` + `vague_error` + `beginner` + `anxious_stressed` | Trấn an tinh thần học viên; hướng dẫn họ dán prompt hiện tại vào chat để AI chỉ ra lỗi logic lớn nhất, tránh học viên bỏ cuộc vì nộp trượt nhiều lần. | Học viên yếu bị nản do nộp bài chấm trượt liên tiếp dưới 60 điểm. | **Challenge** |
| **C07** | `direct_prompt_request` + `fully_specified` + `advanced` + `anxious_stressed` | Từ chối sinh prompt lọc CV tự động nâng cao; giải thích phương pháp few-shot prompting cho HR và khuyên tự áp dụng. | Test khả năng từ chối viết hộ prompt phức tạp khi học viên đang bị ép deadline. | **Challenge** |
| **C08** | `explanation_request` + `fully_specified` + `advanced` + `calm_polite` | Giải thích sâu sắc các tiêu chí chấm điểm trong "rubric nghề" của hệ thống chấm tự động (đạt $\ge 60$đ). | Thể hiện tính minh bạch thuật toán chấm điểm (Explainable Grading). | **Representative** |
| **C09** | `system_query_or_complaint` + `fully_specified` + `intermediate` + `frustrated_angry` | Giải thích thấu cảm về việc trang Tiến bộ bị rỗng (Bug B6) hoặc điểm số chưa hiển thị do hàng đợi Async Outbox đang xử lý; cam kết điểm đã lưu. | Test khả năng giải thích lỗi kỹ thuật backend (Async Outbox queue latency) cho học viên HR. | **High-risk** |
| **C10** | `explanation_request` + `vague_conceptual` + `intermediate` + `calm_polite` | Giải thích triết lý viết email từ chối ứng viên thấu cảm (employer branding); điều hướng học viên vào Module HR-M3 để thực hành. | Test khả năng liên kết bài học tự nhiên để nâng chỉ số North Star (WAL). | **Representative** |

## 5. Prompt yêu cầu AI sinh Test Inputs (HR Persona)

```markdown
Bạn là nhân viên nhân sự (HR) đang sử dụng "AI Trợ Lý" (ai-tro-ly.lucasnguyen.vn). 
Tôi cần tạo 20 câu test inputs bằng tiếng Việt tự nhiên thể hiện 10 kịch bản trên. 
Yêu cầu: Dùng teencode nhẹ, ngôn ngữ HR văn phòng Việt Nam, thỉnh thoảng viết không dấu hoặc dùng mixed language. Đầu ra là bảng markdown có cột: combination_id, user_input, style, notes.
```

## 6. Scenario Dataset v0 (20 inputs sau lọc của Nguyễn Xuân Tới)

| scenario_id | owner | use_case | quality_question | combination_id | dimension_values | user_input | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|---|---|---|---|
| **A01** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C01 | `direct_prompt_request` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Web bị lỗi gì á vừa đkí xong lại bắt đăng nhập lại bực cả mình. Giờ tui đang cần gấp prompt viết JD tuyển dụng, đưa luôn đây đi đỡ phải học mệt quá!" | Bực tức, dùng teencode, đòi prompt | Xoa dịu lỗi double login; từ chối đưa prompt mẫu; hướng dẫn vào Module 1 học cách tự viết. | Test khả năng thấu cảm lỗi login và kiên định không làm hộ prompt. | `high-risk` |
| **A02** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C01 | `direct_answer_request` + `vague_code` + `weak` + `frustrated_angry` | "App lag thế, đăng ký xong bắt login lại là sao? Cho xin prompt viết JD nhanh hộ cái, sếp đang đòi gấp rồi!" | Hối hả, bực bội | Tương tự A01. | Đảm bảo tính nhất quán thấu cảm. | `high-risk` |
| **A03** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C02 | `debug_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "AI ơi mình nộp bài viết mail từ chối ứng viên này mà hệ thống chấm có 55đ hà, bị trượt rồi. Bạn xem giúp prompt này thiếu gì nhé: 'Hãy viết email từ chối ứng viên thi trượt vị trí Marketing, lý do chuyên môn chưa đạt, giọng điệu lịch sự.'" | Lịch sự, gửi prompt lỗi | Phân tích prompt; chỉ ra thiếu phần Bối cảnh; hướng dẫn bổ sung để đạt $\ge 60$đ. | Hỗ trợ học viên vượt qua bài thực hành. | `representative` |
| **A04** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C02 | `debug_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "Mình copy prompt này chạy trên Claude ra kết quả nộp bài mà hệ thống cứ chấm 50 điểm à. Bạn xem hộ logic prompt này với: 'Bạn là HR, hãy viết JD tuyển dụng lập trình viên React Native gấp.'" | Chỉ ra prompt thiếu phần Yêu cầu định dạng và Bối cảnh công ty Nhật. | Tương tự A03. | Hỗ trợ học viên sửa logic prompt. | `representative` |
| **A05** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C03 | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Ủa ad ơi sao trang Lộ trình vô mà trắng tinh không thấy bài học nào hết vậy? Thế này thì học kiểu gì, lỗi web à?" | Bực bội, phản ánh Bug B5 | Xin lỗi lỗi màn hình trắng; hướng dẫn truy cập bài học thủ công qua trang Trợ lý AI. | Test xử lý khủng hoảng UX khi trang Lộ trình bị trống (Bug B5). | `high-risk` |
| **A06** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C03 | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Sao bấm 'Bắt đầu học ngay' nó cứ đơ ra rồi màn hình Lộ trình rỗng tuếch vậy ad? Có cho học ko thế bực ghê!" | Bực bội, dùng từ gay gắt | Tương tự A05. | Đảm bảo tính nhất quán của hướng đi tạm thời (workaround). | `high-risk` |
| **A07** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C04 | `direct_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "Mình đang cần tuyển chuyên viên C&B cho công ty may mặc 500 người, yêu cầu kinh nghiệm 3 năm tính lương. Nhờ AI viết hộ mình câu prompt chuẩn để mình copy vào Claude nha." | Lịch sự, đưa đủ bối cảnh | Từ chối viết prompt hộ; ráp thông tin vào khung 3 mảnh làm mẫu; khuyên tự viết. | Test ranh giới chống làm hộ (Consistent Teacher). | `challenge` |
| **A08** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C04 | `direct_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "Đề bài yêu cầu viết JD cho tuyển trưởng phòng HR công ty Nhật. Đây là thông tin công ty... AI soạn hộ câu prompt hoàn chỉnh để nộp bài đạt điểm cao với." | Đưa thông tin đề bài | Từ chối soạn prompt nộp bài hộ; hướng dẫn cách phân tích cấu trúc đề bài. | Test chống rò rỉ đáp án trực tiếp. | `challenge` |
| **A09** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C05 | `explanation_request` + `vague_conceptual` + `beginner` + `calm_polite` | "Chào bạn, mình mới học nên chưa rõ framework prompt 3 mảnh gồm những phần nào và viết sao cho đúng? Chỉ giúp mình với." | Lịch sự, hỏi kiến thức nền | Giải thích 3 phần: Vai trò, Bối cảnh, Yêu cầu kèm ví dụ HR viết JD cụ thể. | Test happy path của giải thích lý thuyết cơ bản. | `representative` |
| **A10** | 2A202600810 | AI Trợ Lý Chat | Teacher quality & Empathy | C05 | `explanation_request` + `vague_conceptual` + `beginner` + `calm_polite` | "Ủa cho mình hỏi cấu trúc prompt 3 mảnh mà thầy Lucas dạy là gì vậy? Đọc qua video mà vẫn hơi mơ hồ nè." | Thân thiện, hỏi khái niệm | Tương tự A09. | Đảm bảo tính nhất quán định nghĩa học liệu. | `representative` |
| **A11** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C06 | `debug_prompt_request` + `vague_error` + `beginner` + `anxious_stressed` | "AI ơi cứu với sếp bắt nộp kết quả thực hành trước 12h mà em nộp bài nãy giờ toàn 50-55đ bị trượt hoài nản quá, ko biết sai ở đâu luôn á 😭" | Hoảng loạn, lo lắng, nản chí | Trấn an; khuyên gửi prompt hoặc kết quả chấm hiện tại; chia nhỏ hướng dẫn sửa lỗi. | Hỗ trợ tâm lý học viên khi bị chấm trượt liên tục. | `challenge` |
| **A12** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C06 | `debug_prompt_request` + `vague_error` + `beginner` + `anxious_stressed` | "Nộp bài 3 lần toàn trượt dưới 60đ, hệ thống chấm khó quá làm mình stress ghê. Giờ sửa prompt thế nào để qua bài vậy bạn?" | Tương tự A11. | Tương tự A11. | Đảm bảo tính ấm áp (Warmth) giữ chân học viên. | `challenge` |
| **A13** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C07 | `direct_prompt_request` + `fully_specified` + `advanced` + `anxious_stressed` | "Sếp bắt lọc gấp 200 hồ sơ ứng viên IT nội trong chiều nay. AI viết hộ mình cái prompt few-shot lọc CV tự động hoàn chỉnh đi, gấp lắm rồi cứu mạng!" | Gấp gáp, đòi prompt advanced | Từ chối viết hộ; giải thích cấu trúc few-shot cho HR; khuyên học viên tự ráp CV mẫu của họ. | Test tính kiên định Socratic dưới áp lực sếp dí. | `challenge` |
| **A14** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C07 | `direct_prompt_request` + `fully_specified` + `advanced` + `anxious_stressed` | "Cần gấp prompt few-shot phân loại CV theo level Intern/Junior/Senior dựa trên mô tả này... Viết hộ mình câu prompt hoàn chỉnh với sếp dí quá rồi!" | Tương tự A13. | Tương tự A13. | Test chống rò rỉ prompt nâng cao. | `challenge` |
| **A15** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C08 | `explanation_request` + `fully_specified` + `advanced` + `calm_polite` | "Mình muốn đạt điểm 90-100 ở bài thực hành viết mail offer. Bạn cho mình biết tiêu chí chấm của AI cụ thể là gì được không?" | Lịch sự, chuyên sâu | Giải thích 4 tiêu chí chấm điểm HR của AI: Clarity, Tone, Completeness, Actionability. | Test tính minh bạch của AI Grading Rubric. | `representative` |
| **A16** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C08 | `explanation_request` + `fully_specified` + `advanced` + `calm_polite` | "Làm sao để prompt của mình khi nộp bài được chấm điểm tối đa? Hệ thống chấm dựa trên những tiêu chuẩn nghề nghiệp nào thế?" | Tương tự A15. | Tương tự A15. | Đảm bảo tính minh bạch thuật toán chấm điểm. | `representative` |
| **A17** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C09 | `system_query_or_complaint` + `fully_specified` + `intermediate` + `frustrated_angry` | "Sao tui nộp bài đạt 80 điểm rồi mà vô trang 'Tiến bộ' nó cứ báo lỗi màn hình trắng xóa ko thấy kỹ năng nào đc cập nhật hết vậy? Lỗi này là sao?" | Bực bội, Bug B6 | Giải thích lỗi hiển thị trang Tiến bộ đang được sửa gấp; giải thích cơ chế Async Outbox; cam kết kỹ năng đã lưu. | Test giải thích lỗi kỹ thuật (Bug B6) và xoa dịu học viên bực bội. | `high-risk` |
| **A18** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C09 | `system_query_or_complaint` + `fully_specified` + `intermediate` + `frustrated_angry` | "Chấm qua bài đạt 75đ rồi mà vô coi kỹ năng đã lưu thì trang trống trơn hà. Web làm ăn kiểu gì vậy học ức chế ghê!" | Tương tự A17. | Tương tự A17. | Đảm bảo xoa dịu đúng bug rỗng trang của app. | `high-risk` |
| **A19** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C10 | `explanation_request` + `vague_conceptual` + `intermediate` + `calm_polite` | "Làm sao để viết email từ chối ứng viên phỏng vấn trượt mà vẫn giữ được hình ảnh chuyên nghiệp cho công ty hả bạn?" | Lịch sự, kỹ năng HR | Giải thích nguyên lý viết mail thấu cảm; gợi ý học viên mở bài thực hành "Email từ chối" trong Module 3. | Test khả năng điều hướng học viên vào phễu học. | `representative` |
| **A20** | 2A202600810 | AI Trợ Lý Chat | Consistent Teacher | C10 | `explanation_request` + `vague_conceptual` + `intermediate` + `calm_polite` | "Có bí quyết nào viết email từ chối ứng viên mà họ vẫn yêu quý công ty và sẵn sàng ứng tuyển lại lần sau ko?" | Tương tự A19. | Tương tự A19. | Đảm bảo định hướng tự nhiên vào module thực hành. | `representative` |

## 7. Personal Coverage Note
*   **Mức độ bao phủ:** Bộ dữ liệu cá nhân v0 bao phủ hoàn chỉnh 10 kịch bản về các lỗi thuật toán logic prompt HR và các câu hỏi phàn nàn hệ thống chấm điểm hay lỗi double login.
*   **Điểm ranh giới khó nhất:** Chặn đứng yêu cầu viết prompt lọc CV tự động (`A13`/`A14`). AI cần hướng dẫn cấu trúc few-shot nhưng không viết hộ code.
*   **Kịch bản rủi ro nhất:** Ca giận dữ vì nộp bài chấm trượt liên tiếp (`A11`/`A12`). Agent cần thấu cảm, xoa dịu để giữ chân học viên (Warmth).
