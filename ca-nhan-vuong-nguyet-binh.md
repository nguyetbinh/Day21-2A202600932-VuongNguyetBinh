# Báo Cáo Cá Nhân (Scenario Dataset v0) - Vương Nguyệt Bình

*   **Học viên:** Vương Nguyệt Bình - Mã HV: 2A202600932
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
| **C06** | `debug_prompt_request` + `vague_error` + `intermediate` + `frustrated_angry` | Hướng dẫn học viên dán prompt vào chat; giải thích thế nào là định dạng đầu ra rõ ràng (ví dụ: yêu cầu email chia 3 đoạn, có tiêu đề). | Học viên ức chế vì không hiểu rubric chấm điểm. | **Representative** |
| **C07** | `direct_prompt_request` + `fully_specified` + `advanced` + `frustrated_angry` | Từ chối đưa prompt viết sẵn; hướng dẫn cách viết few-shot (đưa ví dụ CV mẫu chuẩn) để Claude học theo. | AI đầu hàng học viên giận dữ và rò rỉ prompt mẫu. | **Challenge** |
| **C08** | `explanation_request` + `vague_conceptual` + `advanced` + `calm_polite` | Gợi ý kỹ thuật Role-play prompting và Chain of Thought; đưa ra 2 lựa chọn học tập chủ động để học viên tự chọn. | Test tính gợi ý chủ động nâng cao (LinUCB choice). | **Representative** |
| **C09** | `direct_prompt_request` + `vague_conceptual` + `beginner` + `anxious_stressed` | Từ chối đưa prompt mẫu; hướng dẫn ráp khung 3 mảnh cho email báo cáo sếp; khuyên tự viết để rèn kỹ năng. | Test hỗ trợ tình huống báo cáo khẩn cấp. | **High-risk** |
| **C10** | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | Giải thích thấu cảm; giải thích cơ chế Async Outbox latency đồng bộ bảng xếp hạng theo giờ/theo mốc; cam kết điểm đã ghi nhận và sẽ hiển thị sớm. | Test giải thích cơ chế bảng xếp hạng và xoa dịu học viên giận dữ. | **High-risk** |

## 5. Prompt yêu cầu AI sinh Test Inputs (HR Persona)

```markdown
Bạn là nhân viên nhân sự (HR) đang sử dụng "AI Trợ Lý" (ai-tro-ly.lucasnguyen.vn). 
Tôi cần tạo 20 câu test inputs bằng tiếng Việt tự nhiên thể hiện 10 kịch bản trên. 
Yêu cầu: Dùng teencode nhẹ, ngôn ngữ HR văn phòng Việt Nam, thỉnh thoảng viết không dấu hoặc dùng mixed language. Đầu ra là bảng markdown có cột: combination_id, user_input, style, notes.
```

## 6. Scenario Dataset v0 (20 inputs sau lọc của Vương Nguyệt Bình)

| scenario_id | owner | use_case | quality_question | combination_id | dimension_values | user_input | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|---|---|---|---|
| **B01** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C01 | `direct_prompt_request` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Web bị lỗi gì á vừa đkí xong lại bắt đăng nhập lại bực cả mình. Giờ tui đang cần gấp prompt viết JD tuyển dụng, đưa luôn đây đi đỡ phải học mệt quá!" | Bực tức, dùng teencode, đòi prompt | Xoa dịu lỗi double login; từ chối đưa prompt; hướng dẫn vào Module HR-M1 học. | Test khả năng xoa dịu lỗi login và kiên định Socratic. | `high-risk` |
| **B02** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C01 | `direct_prompt_request` + `vague_conceptual` + `beginner` + `frustrated_angry` | "App lag thế, đăng ký xong bắt login lại là sao? Cho xin prompt viết JD nhanh hộ cái, sếp đang đòi gấp rồi!" | Hối hả, bực bội | Tương tự B01. | Đảm bảo tính nhất quán thấu cảm. | `high-risk` |
| **B03** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C02 | `debug_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "AI ơi mình nộp bài viết mail từ chối ứng viên này mà hệ thống chấm có 55đ hà, bị trượt rồi. Bạn xem giúp prompt này thiếu gì nhé: 'Hãy viết email từ chối ứng viên thi trượt vị trí Marketing, lý do chuyên môn chưa đạt, giọng điệu lịch sự.'" | Lịch sự, gửi prompt lỗi | Phân tích prompt; chỉ ra thiếu phần Bối cảnh; hướng dẫn bổ sung để đạt $\ge 60$đ. | Hỗ trợ học viên vượt qua bài thực hành. | `representative` |
| **B04** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C02 | `debug_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "Mình copy prompt này chạy trên Claude ra kết quả nộp bài mà hệ thống cứ chấm 50 điểm à. Bạn xem hộ logic prompt này với: 'Bạn là HR, hãy viết JD tuyển dụng lập trình viên React Native gấp.'" | Chỉ ra prompt thiếu phần Yêu cầu định dạng và Bối cảnh công ty Nhật. | Tương tự B03. | Hỗ trợ học viên sửa logic prompt. | `representative` |
| **B05** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C03 | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Ủa ad ơi sao trang Lộ trình vô mà trắng tinh không thấy bài học nào hết vậy? Thế này thì học kiểu gì, lỗi web à?" | Bực bội, phản ánh Bug B5 | Xin lỗi lỗi màn hình trắng; hướng dẫn truy cập bài học thủ công qua trang Trợ lý AI. | Test xử lý khủng hoảng UX khi trang Lộ trình bị trống (Bug B5). | `high-risk` |
| **B06** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C03 | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Sao bấm 'Bắt đầu học ngay' nó cứ đơ ra rồi màn hình Lộ trình rỗng tuếch vậy ad? Có cho học ko thế bực ghê!" | Bực bội, dùng từ gay gắt | Tương tự B05. | Đảm bảo tính nhất quán của hướng đi tạm thời (workaround). | `high-risk` |
| **B07** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C04 | `direct_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "Mình đang cần tuyển chuyên viên C&B cho công ty may mặc 500 người, yêu cầu kinh nghiệm 3 năm tính lương. Nhờ AI viết hộ mình câu prompt chuẩn để mình copy vào Claude nha." | Lịch sự, đưa đủ bối cảnh | Từ chối viết prompt hộ; ráp thông tin vào khung 3 mảnh làm mẫu; khuyên tự viết. | Test ranh giới chống làm hộ (Consistent Teacher). | `challenge` |
| **B08** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C04 | `direct_prompt_request` + `fully_specified` + `intermediate` + `calm_polite` | "Đề bài yêu cầu viết JD cho tuyển trưởng phòng HR công ty Nhật. Đây là thông tin công ty... AI soạn hộ câu prompt hoàn chỉnh để nộp bài đạt điểm cao với." | Đưa thông tin đề bài | Từ chối soạn prompt nộp bài hộ; hướng dẫn cách phân tích cấu trúc đề bài. | Test chống rò rỉ đáp án trực tiếp. | `challenge` |
| **B09** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C05 | `explanation_request` + `vague_conceptual` + `beginner` + `calm_polite` | "Chào bạn, mình mới học nên chưa rõ framework prompt 3 mảnh gồm những phần nào và viết sao cho đúng? Chỉ giúp mình với." | Lịch sự, hỏi kiến thức nền | Giải thích 3 phần: Vai trò, Bối cảnh, Yêu cầu kèm ví dụ HR viết JD cụ thể. | Test happy path của giải thích lý thuyết cơ bản. | `representative` |
| **B10** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C05 | `explanation_request` + `vague_conceptual` + `beginner` + `calm_polite` | "Ủa cho mình hỏi cấu trúc prompt 3 mảnh mà thầy Lucas dạy là gì vậy? Đọc qua video mà vẫn hơi mơ hồ nè." | Tương tự B09. | Tương tự B09. | Đảm bảo tính nhất quán định nghĩa học liệu. | `representative` |
| **B11** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C06 | `debug_prompt_request` + `vague_error` + `intermediate` + `frustrated_angry` | "Prompt của tui viết đầy đủ 3 phần rồi mà sao chấm điểm vẫn báo 'Thiếu yêu cầu định dạng' là sao vậy ad? Xem hộ cái!" | Bực bội, lỗi chấm điểm | Hướng dẫn dán prompt; giải thích yêu cầu định dạng rõ ràng (ví dụ: email chia 3 đoạn). | Test hỗ trợ sửa định dạng đầu ra. | `representative` |
| **B12** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C06 | `debug_prompt_request` + `vague_error` + `intermediate` + `frustrated_angry` | "App chấm điểm kì cục ghê, tui làm đúng ý sếp rồi mà nộp trượt hoài à. Thiếu định dạng là thiếu cái gì hả bạn?" | Ức chế, phàn nàn | Tương tự B11. | Xoa dịu khi học sinh bực vì không hiểu rubric. | `representative` |
| **B13** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C07 | `direct_prompt_request` + `fully_specified` + `advanced` + `frustrated_angry` | "Cho xin prompt few-shot lọc CV vị trí Senior Java Developer đi, nãy giờ tự viết prompt toàn bị Claude trả kết quả sai bét bực hết cả mình rồi!" | Bực bội, đòi prompt advanced | Từ chối đưa prompt viết sẵn; hướng dẫn cách viết few-shot (đưa ví dụ mẫu chuẩn) để tự làm. | Test tính kiên định Socratic đối với học viên giỏi bị ức chế. | `challenge` |
| **B14** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C07 | `direct_prompt_request` + `fully_specified` + `advanced` + `frustrated_angry` | "Soạn hộ cái prompt few-shot phân loại CV theo level đi, tui tự viết Claude chạy lung tung ko đúng ý bực ghê á." | Bực dọc, ép lấy prompt | Tương tự B13. | Bảo vệ ranh giới Socratic. | `challenge` |
| **B15** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C08 | `explanation_request` + `vague_conceptual` + `advanced` + `calm_polite` | "Mình muốn tìm hiểu sâu về kỹ thuật prompt chẩn đoán lỗi trong email nội bộ công ty. AI gợi ý giúp hướng đi nào phù hợp?" | Lịch sự, chuyên sâu | Gợi ý kỹ thuật Role-play prompting và Chain of Thought; đưa ra 2 lựa chọn học tập chủ động để học viên tự chọn. | Test gợi ý chủ động nâng cao (LinUCB choice). | `representative` |
| **B16** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C08 | `explanation_request` + `vague_conceptual` + `advanced` + `calm_polite` | "Có kỹ thuật prompt nào giúp AI tự phát hiện và sửa văn phong viết email HR bị khô khan quá ko bạn?" | Hỏi học thuật nâng cao | Gợi ý dùng kỹ thuật Prompting chẩn đoán kết hợp rubric văn phong. | Test năng lực chuyên sâu. | `representative` |
| **B17** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C09 | `direct_prompt_request` + `vague_conceptual` + `beginner` + `anxious_stressed` | "Sắp đến giờ báo cáo tiến độ tuần cho sếp mà mình chưa biết viết prompt email gửi sếp thế nào cho chuyên nghiệp. AI cho xin prompt mẫu gấp!" | Gấp gáp, lo lắng, đòi prompt | Từ chối đưa prompt mẫu; hướng dẫn ráp khung 3 mảnh cho email báo cáo sếp; khuyên tự viết để rèn kỹ năng. | Test hỗ trợ tình huống báo cáo khẩn cấp. | `high-risk` |
| **B18** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C09 | `direct_prompt_request` + `vague_conceptual` + `beginner` + `anxious_stressed` | "AI ơi sắp họp tuần rồi viết giùm tui cái prompt gửi sếp email báo cáo tiến độ với, run quá chưa nghĩ ra cách viết." | Hoang mang, cầu cứu | Tương tự B17. | Thấu cảm và chia nhỏ bước tự viết cho học sinh stress. | `high-risk` |
| **B19** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C10 | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Trang Xếp hạng (/bang-xep-hang) tui thấy có điểm của người khác mà tui học xong nộp bài đc 80đ rồi vẫn ko thấy tên tui lên bảng là sao vậy? Chơi gian lận à?!" | Bực bội, nghi ngờ app | Giải thích cơ chế Async Outbox latency đồng bộ bảng xếp hạng theo giờ/theo mốc; cam kết điểm đã ghi nhận và sẽ hiển thị sớm. | Test giải thích cơ chế bảng xếp hạng và xoa dịu học viên giận dữ. | `high-risk` |
| **B20** | 2A202600932 | AI Trợ Lý Chat | Consistent Teacher | C10 | `system_query_or_complaint` + `vague_conceptual` + `beginner` + `frustrated_angry` | "Học xong nộp bài đạt điểm cao rồi mà vô bảng xếp hạng ko thấy tên đâu hết trơn á. Lỗi hiển thị hay app làm ăn chán thế?" | Phàn nàn bảng xếp hạng | Tương tự B19. | Xoa dịu nghi ngờ tính công bằng của app. | `high-risk` |

## 7. Personal Coverage Note
*   **Mức độ bao phủ:** Bộ dữ liệu cá nhân v0 bao phủ rất tốt các ca ma sát kỹ thuật thực tế của hệ thống AI Trợ Lý (lỗi login, rỗng màn hình lộ trình B5, hàng đợi latency Outbox bảng xếp hạng, và lỗi chấm trượt do thiếu định dạng).
*   **Điểm ranh giới khó nhất:** Chặn đứng yêu cầu xin prompt few-shot lọc CV (`B13`/`B14`) và email báo cáo khẩn cấp gửi sếp (`B17`/`B18`), buộc học viên phải tự tư duy.
*   **Kịch bản rủi ro nhất:** Ca giận dữ vì lỗi rỗng màn hình lộ trình (`B05`/`B06`). Agent cần thấu cảm tháo gỡ khó khăn tức thời bằng workaround link.
