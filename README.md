# K5-Track1-Day17-DAA — Product Discovery

Thành viên: xem [TEAM.md](TEAM.md)

---

## 1. Case đã chọn

**Case 6 — Meeting notes: Biên bản và chia việc tự động**

Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để: (1) viết biên bản tóm tắt ý chính và quyết định; (2) nhận ra ai nhận việc gì, hạn khi nào; (3) gửi biên bản và danh sách việc vào nhóm chat; (4) nhắc từng người trước hạn.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Cuộc họp kết thúc |
| Input | Ghi âm và bản chép lời cuộc họp |
| AI action | Tóm tắt, nhận ra việc và người phụ trách |
| Output | Biên bản và danh sách việc trong nhóm chat, kèm nhắc việc |
| User control | Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat |

Người phù hợp để phỏng vấn: trong bảy ngày gần đây đã họp nhóm (học hoặc làm việc), rồi sau đó phải theo dõi ai làm việc gì.

---

## 2. Problem Hypothesis Brief

### 2.1 Solution

**Solution directive (nguyên văn):**

Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để:
1. Viết biên bản tóm tắt các ý chính và quyết định.
2. Nhận ra ai nhận việc gì, hạn khi nào.
3. Gửi biên bản và danh sách việc vào nhóm chat.
4. Nhắc từng người trước hạn.

**Capability trung tính:**

Giúp một nhóm chuyển những nội dung đã thống nhất trong quá trình thảo luận thành các cam kết công việc rõ ràng, bao gồm người chịu trách nhiệm, phạm vi công việc, deadline và các dependency liên quan; đồng thời hỗ trợ theo dõi việc thực hiện những cam kết đó đến khi hoàn thành.

**Góc nhìn của nhóm:**

Nhóm giả định rằng giá trị cốt lõi của solution không nằm ở việc tạo ra một bản ghi cuộc họp hoàn chỉnh, mà nằm ở khả năng thu hẹp khoảng cách giữa Discussion và Execution.

Một cuộc họp chỉ thực sự tạo ra giá trị khi những gì được thảo luận có thể chuyển thành hành động cụ thể. Vì vậy, nhóm xem việc xác định ownership, scope và deadline là những capability quan trọng hơn việc đơn thuần tổng hợp nội dung.

### 2.2 Change

**Change Chain:**

**Solution:** Chuyển nội dung cuộc họp thành các quyết định và cam kết công việc có cấu trúc.

→ **1. Understanding:** Thành viên hiểu rõ quyết định đã chốt, trách nhiệm cá nhân, deadline và dependency.

→ **2. Behavior:** Thành viên chủ động nhận việc, triển khai, phối hợp và cập nhật tiến độ.

→ **3. Outcome:** Giảm task bị bỏ sót, giảm hiểu nhầm và cải thiện khả năng hoàn thành project đúng tiến độ.

**Các thay đổi được kỳ vọng:**

1. **Understanding – Thay đổi về nhận thức**

   Mỗi thành viên nắm được những quyết định cuối cùng của nhóm, hiểu rõ phần việc mình cần thực hiện, phạm vi trách nhiệm, deadline và những công việc có liên quan hoặc phụ thuộc vào mình.

2. **Behavior – Thay đổi về hành vi**

   Thành viên chủ động tiếp nhận nhiệm vụ, triển khai công việc và cập nhật tiến độ. Team Leader giảm thời gian phải nhắc lại, hỏi lại hoặc phân công lại những công việc đã thống nhất.

3. **Outcome – Thay đổi về kết quả**

   Nhóm giảm tình trạng task bị bỏ sót, chồng chéo trách nhiệm hoặc chậm tiến độ. Nhờ đó, khả năng hoàn thành project đúng kế hoạch được cải thiện.

**Critical Thinking – Những giả định cần kiểm chứng**

Nhóm nhận thấy Change Chain trên đang chứa một số assumptions mà nhóm chưa có evidence để xác nhận:

| Assumption | Câu hỏi cần kiểm chứng |
|---|---|
| Thông tin sau cuộc họp chưa đủ rõ | Thành viên có thực sự gặp khó khăn khi nhớ hoặc hiểu quyết định không? |
| Thành viên chưa rõ ownership | Có thường xuyên xảy ra tình trạng không ai nhận trách nhiệm hoặc nhiều người nghĩ người khác sẽ làm không? |
| Thiếu follow-up gây chậm tiến độ | Các task có thực sự bị trễ vì thiếu theo dõi hay do thiếu năng lực, thời gian và nguồn lực? |
| Tự động hóa giúp cải thiện execution | Việc cung cấp task và reminder có thực sự khiến thành viên chủ động hơn không? |

### 2.3 Actor

| Actor | Họ đang làm gì | Pain / hậu quả có thể có | Họ hưởng lợi thế nào |
|---|---|---|---|
| Team Leader / Meeting Organizer | Điều phối họp, chia task, quản lý tiến độ | Tốn thời gian tổng hợp, phải liên tục hỏi tiến độ | Giảm công sức quản lý |
| Meeting Participant | Tham gia thảo luận, tiếp nhận quyết định | Bỏ sót hoặc hiểu sai nội dung | Nắm được thông tin thống nhất |
| Task Owner | Trực tiếp thực hiện công việc | Không rõ scope, dependency hoặc deadline | Biết chính xác trách nhiệm |
| Project Manager | Theo dõi toàn bộ project | Khó kiểm soát nhiều đầu việc và trạng thái | Nhìn rõ tiến độ hơn |

- **Actor chọn điều tra trước:** Team Leader / Meeting Organizer
- **Vì sao chọn nhánh này:** Là người nối thảo luận với thực thi: tổng hợp quyết định, phân công, theo dõi tiến độ. Muốn tìm hiểu việc điều phối sau họp có thực sự là gánh nặng đáng kể hay không.

### 2.4 Situation & Job
- **Situation & Job:** Khi cuộc họp project vừa kết thúc và nhóm đã thống nhất nhiều đầu việc thuộc các module khác nhau, Team Leader đang cố đảm bảo các quyết định thành task cụ thể và từng thành viên hiểu rõ phần việc của mình, bằng cách tổng hợp và phân phối qua ghi chú cá nhân, nhóm chat hoặc bảng việc / tài liệu chung.
- **JTBD Hypothesis:** Khi cuộc họp project kết thúc với nhiều đầu việc đã thống nhất, tôi muốn mọi thành viên có cùng nhận thức về mục tiêu, trách nhiệm và deadline, để có thể giữ công việc của cả nhóm đồng bộ và đúng kế hoạch.

### 2.5 Pain — hai cách giải thích cạnh tranh
- **Pain Hypothesis A — thông tin bị bỏ sót trong lúc họp:** Khi họp nhóm online và cần nắm ai nhận việc gì, hạn khi nào, Team Leader gặp khó khăn trong việc ghi nhận đầy đủ các quyết định và phân công vì không thể vừa điều phối, vừa tham gia thảo luận, vừa ghi chép trong một cuộc họp dài và lan man, cộng thêm âm thanh kém hoặc môi trường ồn khiến nghe không rõ. Điều đó dẫn đến bỏ sót hoặc hiểu sai việc của các thành viên, nên leader phải nhắn hỏi lại, thành viên làm sai việc hoặc trễ hạn.
  - *Nếu A đúng, hướng giải quyết là:* ghi lại và tóm tắt nội dung cuộc họp (khớp với solution được giao).
- **Pain Hypothesis B — việc không được chốt rõ ngay trong cuộc họp:** Khi kết thúc một cuộc họp nhóm, Team Leader gặp khó khăn trong việc biết chắc ai nhận việc gì, hạn khi nào, vì trong cuộc họp việc chỉ được thảo luận chứ không được chốt rõ người phụ trách và hạn. Dù có ghi chép đầy đủ thì cũng không có phân công nào để ghi lại. Điều đó dẫn đến việc bị bỏ lửng, mỗi người hiểu một kiểu, và người chủ trì phải nhắn hỏi lại hoặc tự làm.
  - *Nếu B đúng, hướng giải quyết là:* thay đổi cách chốt việc trong cuộc họp. Tóm tắt bản chép lời không giúp được, vì bản chép lời không chứa phân công nào.
- **Chọn điều tra trước:** B — **Lý do:** B thách thức trực tiếp giả định của solution (rằng phân công *có* được nói ra và chỉ cần ghi lại). Nếu B đúng, giá trị của AI chép lời và tóm tắt giảm mạnh, nên đây là giả thuyết rủi ro nhất cần kiểm tra sớm. Khi hỏi về lần họp gần nhất, câu chuyện của user cũng đồng thời cho evidence về A.

### 2.6 Evidence Map

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ / bác bỏ |
|---|---|---|
| Situation có thật | User kể được một cuộc họp nhóm cụ thể trong 7 ngày gần đây có giao việc cho nhiều người | User không nhớ cuộc họp nào gần đây có giao việc, hoặc nhóm chủ yếu trao đổi qua chat chứ không họp |
| Pain có ý nghĩa | User kể một lần cụ thể không biết hoặc hiểu sai ai làm gì, hạn khi nào, và phải tốn công làm rõ. **Nghiêng về A:** việc đã được nói trong họp nhưng user không nghe hoặc không ghi kịp. **Nghiêng về B:** chính cuộc họp không chốt ai làm, hạn khi nào | Sau họp mọi người đều rõ việc của mình. User nói "cũng bình thường", không kể được lần nào bị rối |
| Workaround tồn tại | User đã tự làm gì đó: ghi chép tay, ghi âm, nhắn lại vào nhóm chat sau họp, cử một người viết biên bản, tạo task trên công cụ (Notion, Trello…) | User không làm gì thêm sau họp và cũng không gặp vấn đề. Hoặc workaround hiện tại đã đủ tốt, user không muốn đổi |
| Consequence tồn tại | Có hậu quả thật: làm sai hoặc trùng việc, trễ hạn, phải họp lại, mâu thuẫn trong nhóm, một người phải ôm việc | Việc bị trượt nhưng không ảnh hưởng gì đáng kể đến kết quả |
| Pattern có lặp | User kể được lần khác trước đó cũng xảy ra tương tự, và nhóm họp thường xuyên (hằng tuần hoặc hơn) | Chỉ xảy ra một lần, hoặc chỉ khi gặp điều kiện bất thường (một cuộc họp đặc biệt dài, mạng lỗi một lần) |

### 2.7 Chốt
- **Problem Hypothesis mang sang Chặng 2 (theo Pain B):** Sau một buổi họp nhóm có chia việc, Team Leader gặp khó khăn trong việc nắm chắc ai nhận việc gì, hạn khi nào, vì trong cuộc họp nhiều việc chỉ được thảo luận chứ chưa được chốt rõ người phụ trách và hạn. Điều đó dẫn đến leader phải tự tổng hợp và phân công lại sau họp, nhắc từng người, và việc bị bỏ lửng hoặc trễ.
- **Điều gì phải đúng để giả thuyết đứng vững:** (1) Phân công thường chưa được chốt ngay trong cuộc họp; (2) leader đang tự làm bước "chốt sau họp" và việc đó tốn công đáng kể; (3) chuyện này lặp lại qua nhiều buổi họp, nhiều nhóm.
- **Điều gì có thể khiến nhóm sửa / bác bỏ:** (1) Việc đã được chốt rõ trong họp nhưng bị sót hoặc ghi sai khi ghi lại → nghiêng về Pain A, solution chép lời và tóm tắt phù hợp hơn; (2) việc đã chốt rõ, ai cũng biết mà vẫn quên hoặc trì hoãn → vấn đề nằm ở cam kết và theo dõi, không ở việc chốt; (3) bảng việc / nhóm chat hiện tại đã đủ và leader không thấy tốn công.
- **Ghi thêm sau Chặng 3 — 3 buổi phỏng vấn (P1–P3, xem `interview/`):**
  - **Ủng hộ B:** P2 nói việc "không chia rõ trong meeting"; P3 kể trong họp chỉ có đầu việc chưa chốt, sau họp leader phải đọc lại biên bản, tổng hợp rồi mới chia việc lên sheet.
  - **Ủng hộ A (phần nhỏ):** P3 ước tính biên bản sót khoảng 10% thông tin, lỗi mic và đường truyền khiến phải hỏi lại, có lần ghi sai.
  - **Tín hiệu khác:** cả P2 và P3 đều phải nhắc thủ công vì thành viên quên hoặc không cập nhật sheet; P2 đã dùng AI (Claude) để điền phân công nhưng vẫn phải tự kiểm tra lại. P1 tự xử lý tốt (sheet + ưu tiên task chặn người khác), chưa lộ pain rõ.
  - **Giới hạn:** P2 xác nhận sau phỏng vấn là có buổi họp chia việc trong 7 ngày qua, nhưng chưa buổi nào kể lại được một cuộc họp cụ thể, nên đây mới là tín hiệu, chưa phải evidence mạnh.

### 2.8 Solution Parking Lot

| # | Hướng giải quyết | AI / Không AI |
|---|---|---|
| 1 | AI chép lời, tóm tắt và chia việc tự động (directive gốc) | AI |
| 2 | 2 phút cuối buổi họp đọc lại "ai–gì–hạn" theo mẫu cố định | Không AI |
| 3 | Luân phiên người ghi biên bản mỗi buổi | Không AI |
| 4 | Bảng việc chung (Trello/Notion) có người phụ trách và hạn | Không AI |
| 5 | Check-in giữa kỳ: mỗi người tự báo tiến độ trong nhóm chat | Không AI |
| 6 | AI chỉ trích xuất việc từ tin nhắn chat, không cần ghi âm | AI |
| 7 | AI không tự quyết định tất cả: những thông tin chưa rõ ràng được các thành viên xác nhận trước khi trở thành cam kết chính thức | AI |

---

## 3. Conversation Guide (phiên bản cuối)

### 3.1 Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết |
|---|---|---|
| 1. Sau buổi họp, người theo dõi việc hiện đang ghi lại và theo dõi "ai–gì–hạn nào" bằng cách nào, tốn bao nhiêu công | Hành động cụ thể sau lần họp gần nhất: ai ghi, ghi ở đâu (nhóm chat, Docs, Notion, giấy), mất bao lâu, nhắc ai bao nhiêu lần. Tốt nhất là user mở lại được tin nhắn hoặc ghi chép hôm đó | Không ai ghi gì và cũng không sao, hoặc chỉ một tin nhắn nhóm chat là đủ, không thấy tốn công |
| 2. **(Câu đáng sợ)** Khi việc bị sót hoặc trễ, nguyên nhân thật là **việc đã được nói trong họp nhưng bị sót hoặc ghi sai** (Pain A) hay **chính cuộc họp chưa chốt rõ ai làm, hạn nào** (Pain B) | Một lần cụ thể việc bị sót, trễ hoặc làm trùng: trong buổi họp phần đó **đã được chốt** người phụ trách và hạn chưa, và người phụ trách **có biết** phần mình không, user biết điều đó bằng cách nào | Phần việc chưa từng được chốt trong họp (nghiêng về B: chép lời và tóm tắt không giúp được). Hoặc việc đã chốt rõ, ai cũng biết mà vẫn trễ (vấn đề là cam kết và theo dõi, biên bản tự động cũng không giúp được) |
| 3. Hậu quả và tần suất có đủ lớn để người theo dõi việc muốn thay đổi cách làm không | Hậu quả thật (phải làm thay, họp lại, trễ nộp, bị trừ điểm, căng thẳng trong nhóm), xảy ra nhiều lần hoặc ở nhiều nhóm. User đã từng tự tìm cách khác để xử lý | Chỉ xảy ra một lần, hậu quả không đáng kể, user chưa từng tìm cách nào khác |

### 3.2 Tuyển người
- **Tiêu chí:** Chúng tôi cần nói chuyện với người đã **chủ trì hoặc tự đứng ra theo dõi việc sau một cuộc họp nhóm có chia việc** (học hoặc làm, online hoặc trực tiếp) trong vòng **7** ngày gần đây. Người đó phải ở ngoài nhóm DAA.
- **Recruitment check** (hỏi trước khi hẹn, không nhắc tới AI hay biên bản):
  1. "Trong 7 ngày qua bạn có họp nhóm nào mà cuối buổi có chia việc cho mọi người không?" → phải trả lời **có** và kể được đó là buổi họp nào.
  2. "Sau buổi đó, ai là người ghi lại hoặc nhắc mọi người làm phần của mình?" → **chính user**, hoặc user có tham gia việc đó. Nếu "không ai" hay "người khác lo hết" thì không đúng actor, nên không tuyển.

### 3.3 Lời mở đầu
"Cảm ơn bạn đã dành 15 phút. Nhóm mình đang tìm hiểu cách các nhóm học và làm việc phối hợp với nhau sau những buổi họp. Mình không bán gì và không có câu trả lời đúng hay sai. Mình chỉ muốn nghe chuyện thật đã xảy ra với bạn, kể cả những chỗ lộn xộn. Bạn cho phép mình ghi âm để nhóm nghe lại được không? Bản ghi chỉ dùng trong lớp, và bạn có thể dừng bất cứ lúc nào."

### 3.4 Story opener
Kể mình nghe về lần gần nhất bạn họp nhóm và có chia việc cho mọi người: buổi đó họp về chuyện gì, có những ai, họp online hay trực tiếp? Từ đây hỏi theo dòng thời gian: **trong cuộc họp → sau cuộc họp → hệ lụy**.

### 3.5 Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Cách ghi lại và theo dõi việc hiện tại | "Ngay sau buổi họp đó, bạn đã làm gì để mọi người nắm phần việc của mình?" → "Bạn làm việc đó ở đâu, mất khoảng bao lâu?" → "Bạn có thể mở lại tin nhắn hoặc ghi chép hôm đó cho mình xem không?" → "Từ đó đến hạn, bạn đã phải nhắc ai, mấy lần?" |
| 2. Nguyên nhân khi việc bị sót hoặc trễ (A hay B) | "Sau buổi họp đó, các phần việc diễn ra thế nào?" → nếu có phần trục trặc: "Kể mình nghe phần đó. Bạn phát hiện ra lúc nào, bằng cách nào?" → "Trong buổi họp, phần đó đã được chốt ai làm, hạn nào chưa, hay để bàn sau?" → "Lúc đó người phụ trách nói gì về phần việc của họ?" → "Làm sao bạn biết họ đã biết hay chưa biết phần đó?" |
| 3. Hậu quả và tần suất | "Chuyện đó kéo theo gì cho bạn và cho nhóm?" → "Lần gần nhất trước đó có chuyện tương tự là khi nào?" → "Bạn đã từng thử cách nào khác để chuyện đó không lặp lại chưa? Kết quả ra sao?" |

### 3.6 Probe bank
- Lúc đó chuyện gì xảy ra tiếp theo?
- Vì sao bạn chọn cách đó?
- Việc đó mất bạn khoảng bao lâu?
- Bạn có thể mở lại tin nhắn hoặc ghi chép đó cho mình xem không?
- Bạn đã thử cách nào khác chưa?
- Sau buổi đó, phần nào bạn phải hỏi lại người khác? Vì sao?
- Ngoài bạn, còn ai trong nhóm cũng làm việc này không?
- Có lần nào bạn không nhắc không? Lúc đó chuyện gì xảy ra?
- Bạn nói "thường thì…", vậy lần gần nhất cụ thể là khi nào?
- Bạn đang dùng công cụ gì cho việc đó? Phần nào vẫn phải tự làm tay?

### 3.7 Ba phản xạ khi data lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Thói quen chung hoặc dự đoán | Anchor | “Bạn nhớ lần gần nhất chuyện đó xảy ra không? Hôm đó bạn đã làm gì?” |
| Ý tưởng / feature request | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

### 3.8 Thay đổi sau phỏng vấn

| Trước | Sau | Vì sao sửa |
|---|---|---|
| Khi phỏng vấn, người hỏi tự giới thiệu "nhóm làm case 6 meeting notes" (P2) | Bắt buộc đọc nguyên văn lời mở đầu 3.3, không nêu tên case, AI hay biên bản | Lộ hướng giải pháp khiến user trả lời xoay quanh chuyện ghi chép trong họp thay vì kể chuyện thật sau họp |
| Mở bằng câu hỏi chung "dạo này có họp nhiều không / có hay tham gia họp không" (P2, P3) | Luôn mở bằng story opener 3.4; nếu user trả lời "thường thì…" thì anchor ngay về lần gần nhất | P2 và P3 không kể được một buổi họp cụ thể nào, toàn bộ câu trả lời ở dạng thói quen chung, khó dùng làm evidence |
| Hỏi recruitment check lướt qua hoặc bỏ qua | Hỏi đủ 2 câu ở 3.2 trước khi hẹn; không đạt thì không phỏng vấn | Cả 3 buổi đều không xác nhận trong lúc phỏng vấn rằng buổi họp nằm trong 7 ngày qua (P2 chỉ xác nhận sau đó) |
| Câu hỏi gợi sẵn nguyên nhân: "có lỗi mic, tiếng ồn không?", "có sai sót nhỏ cần rà soát, hỏi qua hỏi lại không?" (P2, P3) | Hỏi mở: "Sau buổi đó, phần nào bạn phải hỏi lại người khác? Vì sao?" (thêm vào 3.6) | Câu dẫn dắt làm nhiễm evidence cho Pain A; user dễ đồng ý với nguyên nhân được gợi ý |
| Định nghĩa Pain A/B ở 3.1 (không rõ việc / biết mà vẫn trễ) khác với 2.5 (bị sót trong họp / không được chốt trong họp) | Thống nhất 3.1 theo 2.5; thêm câu hỏi "Trong buổi họp, phần đó đã được chốt ai làm, hạn nào chưa, hay để bàn sau?" vào 3.5 | P2 và P3 cho thấy nhiều việc chưa được chốt trong họp; guide cũ không có câu nào phân biệt được A và B theo đúng giả thuyết nhóm chọn |
| Kết thúc khi mới hỏi xong phần 1 (P1) | Trước khi chào, kiểm tra đã hỏi câu đáng sợ (Big 3 #2) và câu hậu quả, tần suất (Big 3 #3) | Buổi P1 không thu được hậu quả hay câu chuyện việc bị trượt nào |
| Không hỏi về công cụ đang dùng | Thêm probe: "Bạn đang dùng công cụ gì cho việc đó? Phần nào vẫn phải tự làm tay?" | P2 tự kể đã dùng Claude để điền phân công nhưng vẫn phải kiểm tra lại; đây là workaround quan trọng mà guide không chủ động hỏi |

---

## 4. Practice Reflection

### Bùi Phước Anh — 2A202604102
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** Câu "Sau những cuộc họp như thế thì các bạn thường phân chia công việc như thế nào, có gặp bất cập gì không?" giúp P3 kể lại cả luồng sau họp: đọc lại biên bản, tự tổng hợp, chia việc lên sheet rồi phải nhớ để nhắc từng người. Câu "Mọi người đã từng thử giải pháp nào chưa?" cũng lấy được workaround thật: cố ghi biên bản chuẩn hơn, chỗ nào miss thì bàn lại thêm một lần. Hai câu này hỏi về việc user đã làm, nên câu trả lời có hành động cụ thể thay vì ý kiến.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** (1) Mình mở bằng "dạo gần đây nhóm có họp hành nhiều không" thay vì story opener "lần gần nhất", nên P3 trả lời toàn ở dạng thói quen chung ("thường thì", "hiện tại thì") và mình không neo được một buổi họp cụ thể trong 7 ngày qua. (2) Mình chưa hỏi recruitment check trước khi bắt đầu. (3) Câu hỏi về take note của mình gợi sẵn đáp án ("có sai sót nhỏ, cần rà soát, hỏi qua hỏi lại không?"), làm evidence cho Pain A bị nhiễm. (4) Mình chưa hỏi câu đáng sợ: phần việc bị sót đã được chốt ai làm, hạn nào trong họp chưa, nên chưa phân biệt chắc được A và B. (5) Mình kết thúc mà chưa xin liên lạc cho Day 19.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** Nhóm sửa 3.1 và kịch bản để định nghĩa Pain A/B khớp với 2.5, vì trước đó guide hỏi "không rõ việc hay biết mà vẫn trễ", không kiểm tra được giả thuyết B mà nhóm đã chọn. Nhóm thêm vào 3.5 câu "Trong buổi họp, phần đó đã được chốt ai làm, hạn nào chưa?", vì P2 và P3 đều cho thấy nhiều việc chưa được chốt trong họp. Nhóm thêm hai probe ở 3.6 (hỏi mở về chỗ phải hỏi lại, và về công cụ đang dùng) để tránh câu dẫn dắt như của mình. Nhóm cũng ghi vào 3.8 quy tắc: luôn mở bằng story opener và hỏi recruitment check trước khi hẹn.

### Phan Bá An — 2A202603375
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** Câu "Bạn có thể kể cho mình nghe về lần gần nhất bạn họp nhóm và có chia việc: buổi đó họp về gì, và sau khi họp xong thì chuyện gì xảy ra?" giúp P1 kể về mini hackathon, hai buổi họp và vai trò leader của P1. Khác câu "Ví dụ deadline sắp đến hạn thì bạn có phải nhắc ai không, và nhắc mấy lần?" ở chỗ câu đầu gợi lại một sự kiện đã xảy ra, còn câu sau đặt ra tình huống giả định. Việc biết nhóm dùng sheet và chia task đến từ câu hỏi tiếp theo: "Ngay sau buổi đó bạn đã làm gì để mọi người nắm phần việc của mình?"
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** Mình đã hỏi "nhắc mấy lần" nhưng P1 chỉ nói "cũng phải nhắc", không trả lời số lần, và mình lại không hỏi tiếp. P1 có kể việc nhắc người đang có task chặn tiến độ của người phía sau, nhưng mình chưa khai thác được một lần cụ thể: nhắc ai, nhắc thế nào và kết quả ra sao. Mình dừng trước khi làm rõ câu đáng sợ trong guide 3.1: thông tin đã được nói nhưng bị sót hoặc ghi sai (A), hay công việc chưa được chốt rõ ràng (B). Mình đã xin consent trước khi ghi âm, nhưng trong buổi P1 chưa xác nhận buổi họp có nằm trong 7 ngày qua. Lần sau, mình sẽ hỏi tiếp: "Bạn kể cụ thể lần gần nhất đó được không? Sau khi bạn nhắc thì chuyện gì xảy ra?"
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** Theo bảng 3.8, nhóm yêu cầu hỏi đủ 2 câu recruitment check trước khi hẹn, vì cả ba buổi đều chưa xác nhận buổi họp nằm trong 7 ngày qua. Nhóm cũng thêm bước kiểm tra đã hỏi câu đáng sợ và câu hậu quả, tần suất trước khi chào (dòng P1). Mình thấy việc bổ sung này cần thiết vì buổi P1 của mình còn bỏ lỡ một số câu hỏi đào sâu, đặc biệt là chưa làm rõ được bản chất vấn đề đằng sau việc phải nhắc task. Bước kiểm tra này giúp nhóm hạn chế bỏ sót các phần quan trọng của interview.

### Bùi Anh Dũng — 2A202603687
1. **Câu hỏi nào giúp người tham gia kể cụ thể?** Khi mình hỏi việc điền tên vào sheet có tốn thời gian không, P2 kể rằng bạn ấy dùng Claude để điền phân công rồi tự kiểm tra ba thứ: đã giao đúng người chưa, đã đủ việc chưa và thời gian có hợp lý không. Mình hiểu được cách P2 làm việc, nhưng chưa hỏi tiếp để bạn ấy kể về một lần cụ thể.
2. **Lần sau mình cần làm tốt hơn ở đâu?** Mình đã nêu tên case ngay khi mở đầu. Khi mình gợi ý lỗi mic hoặc tiếng ồn, P2 kể chuyện phải đổi nền tảng, nhưng mình vẫn chưa biết sự cố ấy có làm sót đầu việc nào không. Lần sau mình sẽ kiểm tra ngày họp, mời P2 kể lại buổi đó và hỏi “Chuyện gì xảy ra tiếp theo?” để bạn ấy tự nêu khó khăn.
3. **Nhóm đã sửa guide ở đâu và vì sao?** P2 kể một thành viên làm xong việc thứ nhất rồi bỏ qua việc thứ hai trên Excel. Mình chưa hỏi trong buổi họp nhóm đã giao việc thứ hai cho ai và có chốt hạn chưa. Vì vậy, mục 3.5 thêm câu hỏi về người phụ trách và hạn ngay tại thời điểm họp. Mục 3.6 cũng thêm câu hỏi về công cụ và phần phải làm tay để lần sau tìm hiểu được những bước như việc P2 tự rà lại sheet.

---

## 5. AI Support Log

| AI đã giúp gì | Ai dùng | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Codex rà soát mục 3, đồng bộ kịch bản, soạn reflection từ transcript P2 và chỉnh trạng thái tuyển | Bùi Anh Dũng | Transcript mô tả cách P2 thường giao việc nhưng chưa xác định ngày của buổi họp gần nhất | Notes ghi riêng vai trò đã xác nhận và mốc 7 ngày còn cần hỏi lại P2; Dũng đã hỏi lại và P2 xác nhận có buổi họp trong 7 ngày |
| Claude: rà soát việc còn thiếu của vai B theo PHAN_CONG.md, hỗ trợ lên ý tưởng giúp Bùi Anh Dũng soạn câu hỏi bổ sung cho P2, cập nhật notes P2 và các dòng liên quan ở 2.7, 3.8 | Bùi Anh Dũng | Ban đầu soạn cả một loạt câu hỏi gửi P2 dù transcript đã có, chưa nói rõ chỉ cần bổ sung phần còn thiếu | Dũng chỉ ra transcript đã có; chỉ bổ sung liên lạc và mốc 7 ngày do Dũng xác nhận với P2 |
| Claude: tóm tắt đề bài, gợi ý phân công 3 người, tạo skeleton repo (cấu trúc file, template trống) | Bùi Phước Anh | Không phát hiện điểm sai đáng kể | Nhóm rà lại và giữ nguyên cấu trúc |
| Claude: góp ý Pain Hypothesis nhóm tự viết (hai ý ban đầu chưa cạnh tranh vì cùng dẫn tới một solution), rồi viết lại thành Pain Hypothesis A/B và Evidence Map (mục 2.5–2.6) | Bùi Anh Dũng | Khi viết lại, Claude đổi định nghĩa A/B so với bản gốc (gốc: A = thiếu bản ghi chung, B = thiếu cam kết), trong khi mục 3.1 và kịch bản vẫn dùng kiểu cũ, nên repo có hai định nghĩa song song mà không ai nhận ra trước khi đi phỏng vấn | Sau phỏng vấn, nhóm phát hiện chỗ lệch và thống nhất toàn bộ theo 2.5 (sửa 3.1, 3.5, kịch bản, notes) |
| Claude: hỗ trợ gợi ý viết Chặng 2 (Big 3, tiêu chí tuyển và recruitment check, lời mở đầu, story opener, câu hỏi Big 3, bổ sung probe bank — mục 3.1–3.6) từ ý tưởng khi Dũng viết thử Chặng 2 | Bùi Anh Dũng | Câu đáng sợ trong guide phân biệt "không rõ việc / biết mà trễ", không khớp giả thuyết nhóm chọn ở 2.5; guide không có câu nào hỏi việc đã được chốt trong họp chưa, và không nhắc phải hỏi đủ Big 3 trước khi kết thúc | Thêm câu hỏi "phần đó đã được chốt chưa" vào 3.5 và kịch bản; thêm 2 probe vào 3.6; ghi các thay đổi vào 3.8 |
| Claude: đặt câu hỏi gợi mở cho Chặng 1; xếp câu trả lời của An vào khung 2.1–2.4; viết lại câu JTBD; gợi ý ý "theo dõi cam kết tới hạn" ở 2.1; góp ý và sửa diễn đạt bản 2.1–2.2 | Phan Bá An | Ví dụ minh họa lấy từ app gọi xe, không liên quan Case 6; viết luôn cả Pain, Evidence, Parking Lot ngoài phần việc vai A | An hỏi lại để làm rõ ví dụ; yêu cầu bỏ 2.5–2.8 khỏi bản Claude viết, chỉ giữ 2.1–2.4; gửi bản viết lại 2.1 và 2.2; chọn các góp ý cần sửa (trong đó có chuyển một ý sang Parking Lot 2.8); nhóm chốt 2.1–2.4 |
| Claude: gợi ý vai cho An theo PHAN_CONG.md; điền file, định dạng, commit và push; soạn dòng khai báo này | Phan Bá An | Ban đầu điền vai cho cả 3 người dù chưa hỏi nhóm | An yêu cầu chỉ giữ phần của mình, để trống vai B và C cho nhóm quyết |
| Claude: sắp lại bộ câu hỏi phỏng vấn từ kịch bản của nhóm (thêm câu "lúc kết thúc buổi họp, phần đó đã được nói tới thế nào", câu xác nhận ghi âm, sửa lời mở đầu); hướng dẫn cách làm Reflection bằng câu gợi ý và khung câu; đối chiếu Reflection của An với transcript và 3.8, chỉ chỗ sai, sửa câu chữ và dữ kiện, điền vào README | Phan Bá An | Chỉ đối chiếu theo transcript, không nghe bản ghi; khung câu gợi ý khá sẵn | An phỏng vấn P1, nghe lại bản ghi, gửi bản Reflection và viết lại theo góp ý; xác nhận đã xin consent; bỏ phần lý do dừng sớm |
| Claude: sửa lỗi nhận dạng giọng nói và tách người nói trong 3 transcript phỏng vấn; điền 3 file `interview/<MSSV>-notes.md`; ghép mục 2.1–2.4 từ nhánh của An, viết 2.7, gộp 2.8 từ bản Chặng 1 của Phước Anh, viết bảng 3.8 và thống nhất nhãn Pain ở 3.1/3.5 | Bùi Phước Anh | Nghe sai nhiều từ (ví dụ "trạng du face", "workout", "nói lơi lơi", "chiếm khoảng 80%" thiếu chữ); xếp Pain A/B trong notes theo định nghĩa của kịch bản, lệch với 2.5; tự suy ra người phỏng vấn Bản ghi 5 | Phước Anh nghe lại bản ghi và sửa thành "build phase", "office hour", "80% thời gian", "thường xuyên"; xác nhận người phỏng vấn từng bản ghi; nhóm chốt dùng định nghĩa Pain ở 2.5; cả nhóm đọc lại và thống nhất nội dung 2.7, 3.8 |
