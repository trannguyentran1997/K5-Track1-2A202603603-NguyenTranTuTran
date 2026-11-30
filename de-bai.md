# Lab Ngày 16 · Teardown sản phẩm AI: lớp bọc mỏng hay dày?

**120 phút · Làm cá nhân · Nộp link repo GitHub trước 23:59 cùng ngày học**

> Chỉ dùng nguồn công khai, không cần API key. Được dùng AI thoải mái, miễn là khai trong AI log.

## Mục lục

| Mục | Nội dung | Thời lượng gợi ý |
| --- | --- | --- |
| [Đề bài](#đề-bài) | Mục tiêu & cấu trúc 5 phần chấm điểm | — |
| [Thuật ngữ cần nhớ](#thuật-ngữ-cần-nhớ-từ-video-0109) | Các khái niệm cốt lõi từ video 01–09 | — |
| [Bước 0 · Chọn sản phẩm](#bước-0--chọn-sản-phẩm-10-phút) | Tiêu chí chọn & gợi ý theo nhóm | 10 phút |
| [Bước 1 · Timeline](#bước-1--timeline-ít-nhất-3-nước-đi-lớn-20-phút) | Ít nhất 3 nước đi lớn kèm nguồn | 20 phút |
| [Bước 2 · JTBD và bốn lực](#bước-2--jtbd-và-bốn-lực-20-phút) | Việc cần làm & lực đẩy/kéo/giữ | 20 phút |
| [Bước 3 · Wrapper hay moat](#bước-3--wrapper-hay-moat-lớp-bọc-dày-tới-đâu-45-phút) | Phân tích 4 bậc để kết luận độ dày | 45 phút |
| [Bước 4 · Dự đoán](#bước-4--dự-đoán-10-phút) | Dự đoán 6–12 tháng tới dựa trên lớp ở §3 | 10 phút |
| [Bước 5 · AI log và nộp bài](#bước-5--ai-log-và-nộp-bài-5-phút) | Ghi nhận vai trò AI và kiểm chứng | 5 phút |
| [Cách nộp](#cách-nộp) | Quy tắc repo, `memo.md` và hạn nộp | — |
| [Chấm điểm](#chấm-điểm-100-điểm) | Rubric chi tiết 100 điểm | — |
| [Gợi ý chia thời gian](#gợi-ý-chia-thời-gian-120-phút) | Phân bổ 120 phút trên lớp | 120 phút |

---

## Đề bài

Bạn chọn một sản phẩm AI thật và trả lời một câu hỏi:

> **Khi model mạnh lên, sản phẩm này còn đứng được ở đâu? Lớp bọc của nó quanh model mỏng hay dày?**

Bạn đi qua 5 phần theo thứ tự: chọn sản phẩm → timeline → JTBD và bốn lực → wrapper hay moat → dự đoán → AI log và nộp bài.

| Phần | Bạn làm gì | Điểm |
| --- | --- | --- |
| **§1 Timeline** | Ít nhất 3 nước đi lớn của sản phẩm, có link | 10 |
| **§2 JTBD và bốn lực** | Người dùng thuê sản phẩm để làm gì; lực nào kéo họ đến, lực nào giữ họ lại | 30 |
| **§3 Wrapper hay moat** | Bóc từng lớp, thử hai câu hỏi, kết luận lớp bọc mỏng, vừa hay dày | 40 |
| **§4 Dự đoán** | Ít nhất một dự đoán cho 6–12 tháng tới, dựa trên một lớp ở §3 | 10 |
| **§5 AI log** | Việc AI làm, việc bạn tự phán đoán, bạn đã kiểm lại thế nào | 10 |

> Bài chấm lập luận, không chấm đoán trúng. Điều gì bạn khẳng định cũng cần có link, hoặc ghi rõ là “giả định”.

---

## Thuật ngữ cần nhớ (từ video 01–09)

| Thuật ngữ | Nghĩa | Video |
| --- | --- | --- |
| **JTBD** | Việc người dùng “thuê” sản phẩm để làm xong. Viết theo việc cần làm, không theo tính năng | 02 |
| **Bốn lực** | Đẩy và kéo đưa người dùng sang cách mới; thói quen và nỗi lo giữ họ ở cách cũ | 02 |
| **Wrapper** | Lớp bọc giao diện và quy trình quanh model của người khác. Chỉ có giao diện thì lớp bọc rất mỏng | 03 |
| **Moat** | Lợi thế khó sao chép. Với sản phẩm AI, đó thường là nhiều lớp ghép khớp với nhau | 03 |
| **Giá trị loại một** | Có được vì model còn yếu, nên co lại khi model mạnh lên | 05 |
| **Giá trị loại hai** | Đến từ những thứ ngoài model: quy trình, dữ liệu riêng, cách đánh giá chất lượng, kênh, lòng tin | 05 |
| **“Model làm được thì model sẽ làm”** | Phần việc nào model nền làm được thì hãng model sẽ tự làm | 01 |

---

## Bước 0 · Chọn sản phẩm (10 phút)

Chọn một sản phẩm thoả cả 3 điều:

1. AI đóng vai trò lớn trong trải nghiệm.
2. Tìm được ít nhất 3 nước đi lớn có nguồn công khai: changelog, blog công ty, Product Hunt, báo.
3. Bạn dùng thử được, hoặc đọc được review của người dùng thật.

> **Lưu ý:** Không chọn sản phẩm của các hãng làm model nền: ChatGPT, Claude, Gemini, NotebookLM, Grok, Meta AI, DeepSeek, Mistral, Microsoft Copilot. Bài này hỏi về sản phẩm đứng trên model của người khác, nên các hãng này đóng vai “hãng model” trong bài.

### Gợi ý theo nhóm (được chọn sản phẩm khác nếu đủ 3 điều)

| Nhóm | Sản phẩm gợi ý | Câu hỏi đáng đào |
| --- | --- | --- |
| **Ghi chép, cuộc họp** | Otter.ai, Granola, Fireflies, tl;dv | Hãng model nào cũng đã có công cụ ghi chép họp: lớp nào còn đứng? |
| **Tìm kiếm, nghiên cứu** | Perplexity, Elicit, Consensus | Trả lời có nguồn còn là lợi thế khi ô chat nào cũng làm được? |
| **Viết, dịch** | Grammarly, QuillBot, DeepL | Viết lại câu là việc model làm tốt: còn lại gì? |
| **Thiết kế, trình bày** | Canva, Gamma, Figma | Sản phẩm sẵn có thêm AI, so với sản phẩm sinh ra từ AI |
| **Học tập** | Duolingo, ELSA Speak, Khanmigo | Thói quen, nội dung, chuyên môn dạy học có giữ được người học? |
| **Lập trình, dựng app** | Cursor, Lovable, Replit, v0 | Dựng app ngày càng rẻ: sản phẩm đứng ở lớp nào? |
| **Âm thanh, video** | ElevenLabs, Suno, Descript, CapCut, HeyGen | Model sinh giọng, sinh video mạnh lên rất nhanh |
| **Công việc văn phòng** | Notion, Zoom, Slack | AI gắn vào nơi người dùng đã có dữ liệu |
| **AI cho một ngành** | Harvey (luật), Abridge (y tế) | Chuyên môn ngành có phải là moat? Chỉ chọn khi đọc được đủ nguồn |

**Xong khi:** đã ghi tên sản phẩm ở đầu memo và mở được ít nhất 3 nguồn có mốc thời gian.

---

## Bước 1 · Timeline: ít nhất 3 nước đi lớn (20 phút)

Chọn ít nhất 3 nước đi lớn nhất của sản phẩm: ra mắt, đổi hướng, thêm tính năng lớn, đổi giá, đổi nhóm khách. Bản vá lỗi không tính.

Mỗi nước đi ghi đủ 5 cột: **Thời điểm · Nước đi · Bối cảnh lúc đó · Vì sao đây là nước đi lớn · Link**.

- **Bối cảnh lúc đó:** đối thủ vừa ra gì, model nào vừa mạnh lên, công ty đang ở giai đoạn nào.
- **Vì sao đây là nước đi lớn:** một câu, nó đổi điều gì cho người dùng hay cho công ty.

### Ví dụ một hàng

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn |
| --- | --- | --- | --- |
| 11/2022 | Notion ra Notion AI (danh sách chờ) | ChatGPT vừa ra, cả ngành tài liệu đang hoang mang | Đưa AI vào đúng chỗ người dùng đã có sẵn tài liệu |

*(Trong bài làm thật, nhớ bổ sung cột **Link** dẫn tới nguồn công khai).*

- **Tránh:** bảng dài toàn cập nhật nhỏ, hoặc thiếu link.
- **Xong khi:** có ít nhất 3 hàng, đủ 5 cột, link mở được.

---

## Bước 2 · JTBD và bốn lực (20 phút)

- **JTBD chính:** Viết theo mẫu: `“Khi …, tôi muốn …, để …”`. Ghi thêm: trước đây người dùng làm việc này bằng cách nào?
- **Bốn lực:** Điền cho sản phẩm bạn chọn:

| Lực | Câu hỏi |
| --- | --- |
| **Đẩy** | Cách cũ có điều gì phiền? |
| **Kéo** | Sản phẩm này hút người dùng ở điểm nào? |
| **Thói quen** | Điều gì giữ người dùng ở cách cũ? |
| **Nỗi lo** | Người dùng lo gì khi đổi sang sản phẩm này? |

Sau đó viết một câu: **lực nào mạnh nhất, vì sao.**

### Ví dụ từ video 02 (Chegg)

- **JTBD:** “Khi bí bài lúc nửa đêm, tôi muốn có lời giải từng bước ngay, để kịp nộp bài và hiểu cách làm.” Trước đây: hỏi bạn, hoặc chờ sáng hỏi thầy.
- **Bốn lực:** Đẩy: phải trả phí thuê bao. Kéo: ô chat miễn phí, trả lời ngay. Thói quen: gần như không có. Nỗi lo: AI giải sai.
- **Lực mạnh nhất:** lực kéo, nên ChatGPT thành đối thủ thật của Chegg.

> **Mẹo tìm nguồn:** đọc review trên App Store, G2, Reddit, nhất là review 1–2 sao, vì đó là chỗ lộ ra việc sản phẩm chưa làm được.

- **Tránh:** JTBD viết theo tính năng (“cần chatbot AI”); nhóm người dùng chung chung (“dân văn phòng”).
- **Xong khi:** có câu JTBD theo mẫu, cách cũ người dùng từng làm, bảng bốn lực, và lực mạnh nhất.

---

## Bước 3 · Wrapper hay moat: lớp bọc dày tới đâu? (45 phút)

Đừng dán nhãn “wrapper” hay “moat” theo cảm giác. Đi qua 4 bậc, bậc nào cũng cần bằng chứng. Dành 10 phút cuối để soát chéo nhãn với bạn cùng bàn.

### Bậc 1 · Bóc lớp

Với từng lớp dưới đây, ghi sản phẩm **có hay không**, kèm một dòng bằng chứng: link, ảnh màn hình, hay điều bạn thấy khi dùng thử.

| Lớp | Câu hỏi để kiểm | Video |
| --- | --- | --- |
| **Model nền** | Dùng model của ai? Tự làm hay đi thuê? | 01, 03 |
| **Giao diện và prompt** | Lớp bọc trực tiếp quanh model | 03 |
| **Quy trình** | Sản phẩm có gắn với cách khách làm việc, nhiều bước, nhiều người không? | 03, 05 |
| **Tích hợp vào việc hằng ngày** | Nó nằm trong công cụ khách dùng mỗi ngày (lịch, email, kho tài liệu) không? | 03 |
| **Dữ liệu riêng của khách** | Có dữ liệu chỉ khách này có, bên khác khó lấy không? | 05 |
| **Cách đánh giá chất lượng** | Ai định nghĩa thế nào là “tốt”? Có người trong ngành chấm không? | 05, 06 |
| **Kênh và lòng tin** | Khách đến từ đâu? Vì sao khách tin? | 05 |
| **Phụ thuộc model** | Đổi sang model hãng khác có dễ không? | 03 |

> **Nối với Bước 2:** lớp nào giúp người dùng làm JTBD tốt hơn? Lớp nào tạo ra lực giữ mạnh nhất?

### Bậc 2 · Thử “model ngày mai”

Với mỗi lớp sản phẩm có, hỏi câu của video 05:

> *Nếu model nền ngày mai tự làm được tính năng chính, lớp này còn giúp khách tốt hơn ở điểm nào?*

Gắn nhãn **bù model yếu** (giá trị loại một) hoặc **bền** (giá trị loại hai), kèm một câu vì sao.

### Bậc 3 · Thử “chép trong 6 tháng”

Với mỗi lớp bền, hỏi:

- Đối thủ hay một hãng model muốn chép lớp này thì cần gì: dữ liệu, người trong ngành, quan hệ với khách, thời gian?
- Đã có hãng model nào bước vào mảng này chưa? Nếu có, ghi một nước đi thật kèm link.
- Lớp này có ghép khớp với lớp khác không? Chép từng lớp thì dễ, chép cả cách chúng ghép với nhau thì khó (video 03).

### Bậc 4 · Kết luận: lớp bọc dày tới đâu?

| Độ dày | Dấu hiệu |
| --- | --- |
| **Mỏng** | Giá trị chủ yếu ở giao diện và prompt; phần lớn các lớp là “bù model yếu” |
| **Vừa** | Có lớp bền (quy trình, tích hợp) nhưng chép được trong vài tháng; các lớp chưa ghép chặt |
| **Dày** | Nhiều lớp bền ghép khớp: dữ liệu riêng, chuyên môn ngành, chỗ đứng trong việc hằng ngày, lòng tin |

Rồi viết đúng một câu:

> “Lớp bọc của [sản phẩm] [mỏng / vừa / dày], vì [lý do]. Kết luận này sai nếu [điều gì xảy ra].”

Vế “sai nếu” buộc bạn nói ra điều gì sẽ chứng minh mình nhầm. Thiếu vế này thì kết luận không kiểm được (video 08).

#### Ví dụ: một ứng dụng ghi chép cuộc họp

| Lớp | Có? | Model ngày mai | Chép trong 6 tháng |
| --- | --- | --- | --- |
| Gửi bản ghi âm cho model, trả về bản tóm tắt | Có | Bù model yếu: model đã tự tóm tắt được | Chép ngay |
| Biết lịch của cả nhóm, ai được xem gì | Có | Bền: model không tự có lịch và quyền xem | Cần tích hợp và lòng tin của khách |
| Tự giao việc cho từng người sau họp | Có | Bền: gắn với quy trình của nhóm | Khó chép rời vì ghép với lịch và quyền xem |

> **Kết luận mẫu:** “Lớp bọc của ứng dụng này vừa tới dày, vì phần tóm tắt thì model làm được, nhưng lịch, quyền xem và việc giao sau họp ghép với nhau. Kết luận này sai nếu hãng model cũng tự nối được lịch và quyền xem của khách.”

#### Đọc Jasper và Harvey bằng cùng câu hỏi (video 05)

- **Jasper:** giá trị ban đầu chủ yếu là viết nội dung, việc model nền đã làm được, nên lớp bọc mỏng.
- **Harvey:** có luật sư trong đội đánh giá bản phân tích pháp lý do model viết. Phần này gắn với chuyên môn và quy trình ngành luật, nên lớp bọc dày hơn.

- **Tránh:** chỉ ghi “dùng GPT nên là wrapper”; lớp nào cũng “bền”; ghi “không ai chép được” mà không có lý do; thiếu vế “sai nếu”.
- **Xong khi:** bảng lớp có bằng chứng; mỗi lớp có nhãn kèm lý do; có độ dày và câu kết luận có vế “sai nếu”.

---

## Bước 4 · Dự đoán (10 phút)

Viết ít nhất 1 dự đoán cho 6–12 tháng tới. Mỗi dự đoán gồm:

- **Dự đoán:** sản phẩm sẽ làm gì: mở rộng tính năng, sang nhóm khách mới, đổi cách thu tiền, hoặc phản ứng với một hãng model.
- **Dựa trên lớp nào ở Bước 3:** đầu tư thêm vào lớp bền nào, hay bỏ lớp nào đang bị model làm thay.
- **Lập luận:** trỏ về ít nhất một nước đi ở Bước 1 hoặc một lực ở Bước 2.

> **Ví dụ:** “Ứng dụng ghi chép sẽ bán gói cho cả đội, nối sâu vào lịch và công cụ quản lý việc (dựa trên lớp quy trình), vì phần tóm tắt đã bị model nền làm được, còn hai nước đi gần nhất ở Bước 1 đều là tích hợp.”

- **Tránh:** dự đoán chung chung (“sẽ thêm nhiều tính năng AI”), hoặc không trỏ về lớp nào.

---

## Bước 5 · AI log và nộp bài (5 phút)

Ghi lại việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ví dụ:

| Việc | AI hay bạn? | Kiểm lại thế nào |
| --- | --- | --- |
| Tổng hợp các nước đi từ changelog | AI | Mở lại link gốc, loại 1 mốc AI bịa |
| Gắn nhãn bền hay bù model yếu | Bạn | Tự hỏi câu “model ngày mai” cho từng lớp |

> Không trừ điểm vì dùng AI nhiều. Chỉ trừ khi khai thiếu, hoặc không kiểm lại kết quả AI đưa ra.

---

## Cách nộp

### Repo của bạn

- **Tên repo:** `K5-Track1-MãHọcViên-HọVàTên`, viết không dấu, không cách. Ví dụ: học viên Nguyễn Văn An, mã `2501234`, đặt tên repo là `K5-Track1-2501234-NguyenVanAn`.
- **Chế độ:** Để **Public**, để giảng viên mở được.
- **Vị trí file:** Trong repo có file `memo.md` ở thư mục gốc (cùng chỗ với `README`, không để trong thư mục con).

### `memo.md` gồm các phần, theo thứ tự

1. **Đầu file:** tên sản phẩm, họ tên, mã học viên, vì sao chọn sản phẩm này.
2. **§1 Timeline:** ít nhất 3 nước đi lớn, mỗi nước đi có link.
3. **§2 JTBD và bốn lực:** câu JTBD, cách cũ, bốn lực, lực mạnh nhất.
4. **§3 Wrapper hay moat:** các lớp và bằng chứng, nhãn bền hay bù model yếu, độ dày lớp bọc, câu kết luận có vế “sai nếu”.
5. **§4 Dự đoán:** ít nhất 1 dự đoán.
6. **§5 AI log:** việc AI làm, việc bạn làm, cách bạn kiểm lại.

> Muốn có sẵn khung các tiêu đề: tải file `memo-template.md` ở biểu tượng kẹp giấy góc trên bên phải trang này, đổi tên thành `memo.md` rồi viết vào. Trình bày bằng đoạn văn, gạch đầu dòng hay bảng đều được.

- **Nộp bài:** dán link repo vào bài Lab Submission ngay sau bài này. Link có dạng `https://github.com/ten-github-cua-ban/K5-Track1-2501234-NguyenVanAn`.
- **Hạn nộp:** 23:59 cùng ngày học.

---

## Chấm điểm (100 điểm)

| Phần | Điểm | Đạt khi | Không có điểm khi |
| --- | --- | --- | --- |
| **§1 Timeline** | 10 | Ít nhất 3 nước đi là quyết định thật, đủ bối cảnh, lý do, link | Liệt kê cập nhật nhỏ; thiếu link |
| **§2 JTBD và bốn lực** | 30 | JTBD theo việc, có cách cũ; bốn lực cụ thể; chỉ ra lực mạnh nhất có lý do | JTBD theo tính năng; nhóm khách chung chung |
| **§3 Wrapper hay moat** | 40 | Bóc lớp có bằng chứng (10); nhãn có lý do (14); bậc 3 có lý do (8); độ dày và câu “sai nếu” (8) | Chỉ ghi “là wrapper”; lớp nào cũng “bền”; thiếu “sai nếu” |
| **§4 Dự đoán** | 10 | Ít nhất một dự đoán cụ thể, trỏ về một lớp ở §3 và một nước đi hay một lực | Chung chung; không trỏ về lớp nào |
| **§5 AI log** | 10 | Khai đủ, ranh giới AI và bạn rõ, có kiểm lại | Một dòng “dùng ChatGPT” |

---

## Gợi ý chia thời gian (120 phút)

| Phút | Việc |
| --- | --- |
| 0–10 | Giảng viên làm mẫu Bước 3 với một ứng dụng ghi chép họp |
| 10–20 | Bước 0 · Chọn sản phẩm |
| 20–40 | Bước 1 · Timeline |
| 40–60 | Bước 2 · JTBD và bốn lực |
| 60–105 | Bước 3 · Wrapper hay moat (10 phút cuối soát chéo trong bàn) |
| 105–115 | Bước 4 · Dự đoán |
| 115–120 | Bước 5 · AI log và nộp |
