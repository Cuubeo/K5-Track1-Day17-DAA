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
- **Solution directive (nguyên văn):** …
- **Capability trung tính:** …

### 2.2 Change
Solution → … → … → Outcome

Các thay đổi được kỳ vọng:
1. …
2. …
3. …

### 2.3 Actor

| Actor | Họ đang làm gì | Pain / hậu quả có thể có | Họ hưởng lợi thế nào |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

- **Actor chọn điều tra trước:** …
- **Vì sao chọn nhánh này:** …

### 2.4 Situation & Job
- **Situation & Job:** Khi [tình huống], [actor] đang cố [việc cần hoàn thành] bằng cách [cách hiện tại]. …
- **JTBD Hypothesis:** Khi [situation], tôi muốn [progress], để có thể [desired outcome]. …

### 2.5 Pain — hai cách giải thích cạnh tranh
- **Pain Hypothesis A — thông tin bị bỏ sót trong lúc họp:** Khi họp nhóm online và cần nắm ai nhận việc gì, hạn khi nào, thành viên nhóm gặp khó khăn trong việc ghi nhận đầy đủ các quyết định và phân công vì họ không thể vừa theo dõi, vừa tham gia thảo luận, vừa ghi chép trong một cuộc họp dài và lan man, cộng thêm âm thanh kém hoặc môi trường ồn khiến nghe không rõ. Điều đó dẫn đến bỏ sót hoặc hiểu sai việc của mình và của người khác, nên phải nhắn hỏi lại, làm sai việc hoặc trễ hạn.
  - *Nếu A đúng, hướng giải quyết là:* ghi lại và tóm tắt nội dung cuộc họp (khớp với solution được giao).
- **Pain Hypothesis B — việc không được chốt rõ ngay trong cuộc họp:** Khi kết thúc một cuộc họp nhóm, thành viên gặp khó khăn trong việc biết chắc ai nhận việc gì, hạn khi nào, vì trong cuộc họp việc chỉ được thảo luận chứ không được chốt rõ người phụ trách và hạn. Dù có ghi chép đầy đủ thì cũng không có phân công nào để ghi lại. Điều đó dẫn đến việc bị bỏ lửng, mỗi người hiểu một kiểu, và người chủ trì phải nhắn hỏi lại hoặc tự làm.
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
- **Problem Hypothesis mang sang Chặng 2:** …
- **Điều gì phải đúng để giả thuyết đứng vững:** …
- **Điều gì có thể khiến nhóm sửa / bác bỏ:** …

### 2.8 Solution Parking Lot

| # | Hướng giải quyết | AI / Không AI |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

---

## 3. Conversation Guide (phiên bản cuối)

### 3.1 Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết |
|---|---|---|
| 1. Sau buổi họp, người theo dõi việc hiện đang ghi lại và theo dõi "ai–gì–hạn nào" bằng cách nào, tốn bao nhiêu công | Hành động cụ thể sau lần họp gần nhất: ai ghi, ghi ở đâu (nhóm chat, Docs, Notion, giấy), mất bao lâu, nhắc ai bao nhiêu lần. Tốt nhất là user mở lại được tin nhắn hoặc ghi chép hôm đó | Không ai ghi gì và cũng không sao, hoặc chỉ một tin nhắn nhóm chat là đủ, không thấy tốn công |
| 2. **(Câu đáng sợ)** Khi việc bị sót hoặc trễ, nguyên nhân thật là **không rõ ai làm gì, hạn nào** (Pain A) hay **biết rõ nhưng vẫn trì hoãn hoặc ngại báo khó** (Pain B) | Một lần cụ thể việc bị sót, trễ hoặc làm trùng, và lúc đó người phụ trách **có biết** phần mình và hạn không, user biết điều đó bằng cách nào | Người phụ trách biết rõ phần mình và hạn nhưng vẫn trễ. Khi đó nghiêng về B, và biên bản tự động gần như không giúp được |
| 3. Hậu quả và tần suất có đủ lớn để người theo dõi việc muốn thay đổi cách làm không | Hậu quả thật (phải làm thay, họp lại, trễ nộp, bị trừ điểm, căng thẳng trong nhóm), xảy ra nhiều lần hoặc ở nhiều nhóm. User đã từng tự tìm cách khác để xử lý | Chỉ xảy ra một lần, hậu quả không đáng kể, user chưa từng tìm cách nào khác |

### 3.2 Tuyển người
- **Tiêu chí:** Chúng tôi cần nói chuyện với người đã **chủ trì hoặc tự đứng ra theo dõi việc sau một cuộc họp nhóm có chia việc** (học hoặc làm, online hoặc trực tiếp) trong vòng **7** ngày gần đây. Người đó phải ở ngoài nhóm DAA.
- **Recruitment check** (hỏi trước khi hẹn, không nhắc tới AI hay biên bản):
  1. "Trong 7 ngày qua bạn có họp nhóm nào mà cuối buổi có chia việc cho mọi người không?" → phải trả lời **có** và kể được đó là buổi họp nào.
  2. "Sau buổi đó, ai là người ghi lại hoặc nhắc mọi người làm phần của mình?" → **chính user**, hoặc user có tham gia việc đó. Nếu "không ai" hay "người khác lo hết" thì không đúng actor, nên không tuyển.

### 3.3 Lời mở đầu
"Cảm ơn bạn đã dành 15 phút. Nhóm mình đang tìm hiểu cách các nhóm học và làm việc phối hợp với nhau sau những buổi họp. Mình không bán gì và không có câu trả lời đúng hay sai. Mình chỉ muốn nghe chuyện thật đã xảy ra với bạn, kể cả những chỗ lộn xộn. Bạn cho phép mình ghi âm để nhóm nghe lại được không? Bản ghi chỉ dùng trong lớp, và bạn có thể dừng bất cứ lúc nào."

### 3.4 Story opener
Kể mình nghe về lần gần nhất bạn họp nhóm và có chia việc cho mọi người: buổi đó họp về gì, và **sau khi họp xong thì chuyện gì xảy ra**?

### 3.5 Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Cách ghi lại và theo dõi việc hiện tại | "Ngay sau buổi họp đó, bạn đã làm gì để mọi người nắm phần việc của mình?" → "Bạn làm việc đó ở đâu, mất khoảng bao lâu?" → "Bạn có thể mở lại tin nhắn hoặc ghi chép hôm đó cho mình xem không?" → "Từ đó đến hạn, bạn đã phải nhắc ai, mấy lần?" |
| 2. Nguyên nhân khi việc bị sót hoặc trễ (A hay B) | "Sau buổi họp đó, các phần việc diễn ra thế nào?" → nếu có phần trục trặc: "Kể mình nghe phần đó. Bạn phát hiện ra lúc nào, bằng cách nào?" → "Lúc đó người phụ trách nói gì về phần việc của họ?" → "Làm sao bạn biết họ đã biết hay chưa biết phần đó?" |
| 3. Hậu quả và tần suất | "Chuyện đó kéo theo gì cho bạn và cho nhóm?" → "Lần gần nhất trước đó có chuyện tương tự là khi nào?" → "Bạn đã từng thử cách nào khác để chuyện đó không lặp lại chưa? Kết quả ra sao?" |

### 3.6 Probe bank
- Lúc đó chuyện gì xảy ra tiếp theo?
- Bạn đã làm gì?
- Vì sao bạn chọn cách đó?
- Phần nào khó nhất?
- Bạn đã thử cách nào khác chưa?
- Việc đó kéo theo hậu quả gì?
- Lần gần nhất trước đó là khi nào?
- Bạn có thể mở lại tin nhắn hoặc ghi chép đó cho mình xem không?
- Ngoài bạn, còn ai trong nhóm cũng làm việc này không?
- Có lần nào bạn không nhắc không? Lúc đó chuyện gì xảy ra?
- Bạn nói "thường thì…", vậy lần gần nhất cụ thể là khi nào?

### 3.7 Ba phản xạ khi data lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Câu chung chung / hứa tương lai | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng / feature request | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

### 3.8 Thay đổi sau phỏng vấn

| Trước | Sau | Vì sao sửa |
|---|---|---|
| | | |

---

## 4. Practice Reflection

### Bùi Phước Anh — 2A202604102
1. Câu hỏi nào đã giúp user kể một tình huống cụ thể? …
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật? …
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao? …

### Phan Bá An — 2A202603375
1. …
2. …
3. …

### Bùi Anh Dũng — 2A202603687
1. …
2. …
3. …

---

## 5. AI Support Log

| AI đã giúp gì | Ai dùng | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Claude: tóm tắt đề bài, gợi ý phân công 3 người, tạo skeleton repo (cấu trúc file, template trống) | Bùi Phước Anh | | |
| Claude: góp ý bản nháp Pain Hypothesis tự viết (hai ý ban đầu chưa cạnh tranh vì cùng dẫn tới một solution), rồi viết lại thành Pain Hypothesis A/B và Evidence Map (mục 2.5–2.6) | | | |
| Claude: viết nháp Chặng 2 (Big 3, tiêu chí tuyển và recruitment check, lời mở đầu, story opener, câu hỏi Big 3, bổ sung probe bank — mục 3.1–3.6) dựa trên nháp Chặng 1 của Bùi Phước Anh | | | |
