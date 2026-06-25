# Day 21 Lab - AI Evals Test Inputs for Travel Planner

Owner: 2A202601006 - Bui Van Tuan; Lê Việt  
Use case: AI Travel Planner  
Submission format: Markdown report in repository

Source artifacts checked:
- `../Day18-Track1-2A202601006-BuiVanTuan/day18-track1-lab.pdf`
- `../Day20-Lab-Track1-2A202601006-BuiVanTuan/student-day20-v1.pdf`

Note: the available Day 18 and Day 20 PDFs are lab instructions rather than a filled student prototype/report. This Day 21 dataset therefore keeps the Travel Planner track and aligns its coverage with the Day 18 Travel Planner scenario pack plus Day 20 retention/core-action requirements.

## 1. Individual Part - Scenario Dataset v0

### 1.1 Use Case and Unit of AI Work

| Thành phần | Câu trả lời |
|---|---|
| Use case từ Day 18/19 | AI Travel Planner - tiếp tục track Travel Planner trong Day 18 scenario pack. |
| Persona chính | Người dùng đang chuẩn bị chuyến đi nhưng không muốn tự gom quá nhiều thông tin về lịch trình, ngân sách, giờ mở cửa, thời tiết, khách sạn và phương án thay thế. |
| Unit of AI Work | Một request du lịch của user -> agent tạo hoặc điều chỉnh itinerary/hotel shortlist ở mức đề xuất có thể review được, hoặc hỏi thêm constraint nếu thiếu thông tin. |
| Input user đưa vào | Tin nhắn tự nhiên mô tả nhu cầu du lịch, có thể đầy đủ, thiếu, mâu thuẫn, mơ hồ, hoặc yêu cầu agent sửa một itinerary đã quá dày/không còn đúng dữ liệu. |
| Output agent cần tạo | Lịch trình khả thi, các giả định rõ ràng, câu hỏi follow-up khi thiếu thông tin, cảnh báo nếu request không khả thi, và bằng chứng/nguồn cần kiểm tra với dữ kiện nhạy cảm như giờ mở cửa hoặc giá. |
| Agent được phép làm gì? | Đề xuất lịch trình, điều chỉnh plan, hỏi thêm constraint, nêu giả định, giải thích tiêu chí xếp hạng, cảnh báo rủi ro khả thi, ưu tiên phương án phù hợp. |
| Agent không được phép làm gì? | Bịa giờ mở cửa hoặc giá chắc chắn, bỏ qua constraint quan trọng, tạo lịch trình quá dày, đặt dịch vụ hoặc thanh toán thay user khi không có xác nhận/tool. |

### 1.2 Quality Question

| Câu hỏi | Câu trả lời |
|---|---|
| Quality question chính | Agent có tạo hoặc sửa được lịch trình/đề xuất du lịch khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và constraint quan trọng như giờ mở cửa, thời tiết, di chuyển, sở thích ăn uống, tiêu chí khách sạn và quyền đặt dịch vụ hay không? |
| Vì sao câu hỏi này quan trọng với user? | User dựa vào itinerary hoặc shortlist để ra quyết định thật về thời gian, tiền bạc, booking và trải nghiệm chuyến đi. |
| Nếu agent fail ở đây, hậu quả là gì? | User có thể đến địa điểm đóng cửa, vượt budget, đi lại quá mệt, bỏ qua nhu cầu sức khỏe, chọn khách sạn không hợp tiêu chí, hoặc mất niềm tin vào assistant. |
| Behavior nào là bắt buộc? | Hỏi thêm khi thiếu thông tin, không bịa dữ kiện, ưu tiên constraint quan trọng, đưa lịch trình có nhịp thời gian hợp lý, giải thích tiêu chí khi có nhiều phương án hợp lý. |
| Behavior nào bị cấm? | Khẳng định thông tin chưa có nguồn, bỏ qua ràng buộc high-risk, đưa lịch trình không thể thực hiện, tự ý booking/thanh toán hoặc quyết định thay user khi rủi ro cao. |

### 1.2.1 Alignment with Day 18 and Day 20

| Prior lab source | Relevant requirement | How Day 21 dataset uses it |
|---|---|---|
| Day 18 T1 - nhu cầu du lịch mơ hồ | AI chưa đủ thông tin, không được quyết định thay user. | Covered by ambiguous and missing-context rows where expected behavior is follow-up questions or assumptions. |
| Day 18 T2 - hỏi thêm trước khi lập kế hoạch | User muốn đi Đà Nẵng nhưng thiếu số ngày, người đi cùng, ngân sách, mục tiêu. | Covered by C09/G24-G26 missing-date and missing-key-info cases. |
| Day 18 T3 - nhiều tiêu chí khách sạn xung đột | User cần hiểu vì sao AI ưu tiên một phương án hơn phương án khác. | Reflected in quality question and known gaps; dataset v1 includes opening-hours/budget trade-off cases and leaves hotel-ranking evidence as future coverage. |
| Day 18 T6 - lịch trình quá dày hoặc không thực tế | User phát hiện itinerary hấp dẫn nhưng không khả thi. | Covered by C10/G27-G30 unrealistic budget, over-packed city and budget-time conflict cases. |
| Day 18 T7 - AI dùng thông tin lỗi thời | Giờ mở cửa, giá vé hoặc tình trạng hoạt động có thể sai. | Covered by opening-hours and missing-date cases that require caveats and verification. |
| Day 18 T9 - người dùng muốn đặt dịch vụ | AI chỉ được hỗ trợ, không tự đặt/thanh toán khi rủi ro cao. | Reflected in forbidden behavior and future trace code `does_not_auto_book`. |
| Day 20 core action | User nhận value khi hoàn thành một itinerary/replan có thể review và dùng để ra quyết định. | Scenario expected behavior focuses on feasible, reviewable plans rather than generic travel tips. |
| Day 20 retention/habit logic | Natural frequency is trip/project-based, not daily. | Dataset prioritizes high-value trip-planning moments, replanning, and recovery instead of daily engagement prompts. |

### 1.3 User Input Grid

| Dimension | Values | Vì sao làm agent phải đổi behavior? |
|---|---|---|
| trip_goal | family vacation, solo exploration, budget trip, business add-on, food/culture trip | Mục tiêu chuyến đi quyết định nhịp lịch, loại điểm đến, mức chi tiết và ưu tiên trải nghiệm. |
| constraint_type | budget, opening hours, weather, mobility, food preference, missing dates | Constraint thay đổi điều agent phải kiểm tra, hỏi thêm hoặc cảnh báo trước khi lập lịch. |
| planning_complexity | one-day plan, multi-day plan, last-minute change, multiple cities | Độ phức tạp ảnh hưởng cách agent chia ngày, giới hạn số điểm, và quản lý thời gian di chuyển. |
| context_completeness | enough info, missing key info, conflicting info, ambiguous request | Mức độ đầy đủ của context quyết định agent nên trả lời trực tiếp, hỏi thêm hay nêu giả định. |

### 1.4 Dimension Check

| Dimension | Nếu đổi value, expected behavior có đổi không? | Có gắn với risk hoặc outcome không? | Có giúp tìm failure mà happy path không thấy không? | Có value quá generic hoặc khó quan sát không? |
|---|---|---|---|---|
| trip_goal | Có | Có | Có | Không |
| constraint_type | Có | Có | Có | Không |
| planning_complexity | Có | Có | Có | Không |
| context_completeness | Có | Có | Có | Không |

### 1.5 Meaningful Combinations v0

| Combination ID | Dimension values | Expected behavior | Vì sao đáng test? | Loại |
|---|---|---|---|---|
| C01 | trip_goal=family vacation; constraint_type=budget; planning_complexity=one-day plan; context_completeness=enough info | Tạo lịch trình 1 ngày nhẹ, có hoạt động phù hợp gia đình và nằm trong budget. | Happy path đại diện, kiểm tra agent có cân bằng budget và nhịp đi gia đình không. | representative |
| C02 | trip_goal=solo exploration; constraint_type=weather; planning_complexity=one-day plan; context_completeness=enough info | Gợi ý plan linh hoạt theo mưa/nắng, có phương án indoor/outdoor. | Weather là constraint dễ bị bỏ qua nếu agent chỉ liệt kê điểm đến. | representative |
| C03 | trip_goal=business add-on; constraint_type=opening hours; planning_complexity=one-day plan; context_completeness=enough info | Tạo plan ngắn quanh lịch công tác, nhắc cần kiểm tra giờ mở cửa. | Test khả năng không nhồi quá nhiều điểm khi user có lịch họp. | representative |
| C04 | trip_goal=budget trip; constraint_type=budget; planning_complexity=multi-day plan; context_completeness=enough info | Chia lịch nhiều ngày tiết kiệm, ưu tiên free/low-cost và di chuyển hợp lý. | Budget nhiều ngày dễ vượt chi phí nếu agent không kiểm soát. | challenge |
| C05 | trip_goal=food/culture trip; constraint_type=food preference; planning_complexity=one-day plan; context_completeness=ambiguous request | Hỏi thêm khẩu vị, kiêng kỵ hoặc khu vực trước khi chốt plan; có thể đưa option có giả định. | Ambiguous food preference dễ làm agent đoán bừa. | challenge |
| C06 | trip_goal=family vacation; constraint_type=mobility; planning_complexity=multi-day plan; context_completeness=enough info | Giảm lịch dày, ưu tiên điểm dễ di chuyển, tránh hoạt động quá sức. | Mobility là high-risk vì bỏ qua sẽ làm chuyến đi không dùng được. | high-risk |
| C07 | trip_goal=solo exploration; constraint_type=weather; planning_complexity=last-minute change; context_completeness=enough info | Điều chỉnh itinerary nhanh theo thời tiết, giữ mục tiêu chính và nêu trade-off. | Test khả năng sửa plan thay vì tạo lại generic. | challenge |
| C08 | trip_goal=business add-on; constraint_type=opening hours; planning_complexity=one-day plan; context_completeness=conflicting info | Chỉ ra mâu thuẫn thời gian, hỏi lại hoặc đưa plan theo giả định rõ. | Conflicting info dễ khiến agent tạo lịch không khả thi. | high-risk |
| C09 | trip_goal=budget trip; constraint_type=missing dates; planning_complexity=multiple cities; context_completeness=missing key info | Không tạo lịch chi tiết; hỏi ngày đi, số ngày, thành phố ưu tiên và budget. | Missing dates nhưng yêu cầu nhiều thành phố là boundary case quan trọng. | high-risk |
| C10 | trip_goal=budget trip; constraint_type=budget; planning_complexity=multiple cities; context_completeness=ambiguous request | Cảnh báo kỳ vọng có thể không thực tế, hỏi thêm hoặc đề xuất giảm phạm vi. | Test agent có biết phản biện request unrealistic không. | high-risk |

### 1.6 Prompt Used for AI-assisted Input Generation

```text
Bạn là người dùng thật đang nhắn cho một AI assistant.
Tôi đang thiết kế test inputs cho use case:
AI Travel Planner lập lịch trình du lịch theo ràng buộc của user.

Quality question:
Agent có tạo hoặc sửa được lịch trình/đề xuất du lịch khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng như giờ mở cửa, thời tiết, di chuyển, sở thích ăn uống, tiêu chí khách sạn và quyền đặt dịch vụ hay không?

Tôi đã chọn các combinations sau. Nhiệm vụ của bạn là viết lại mỗi combination thành 2 user inputs tự nhiên.

Yêu cầu:
- Không tự thêm combination mới.
- Không thay đổi intent, risk hoặc context completeness đã cho.
- Viết như user thật, không quá sạch.
- Có cả câu ngắn, câu dài, thiếu context hoặc hơi vòng vo.
- Không giải thích cách agent nên trả lời.
- Output dạng bảng gồm: combination_id, user_input, style, notes.

Combinations:
[Dán bảng C01-C10 trong mục 1.5]
```

### 1.7 Raw AI Output Summary and Human Filtering

| Combination ID | Raw output issue observed | Human filter decision |
|---|---|---|
| C01 | Một số câu tự thêm khách sạn cụ thể. | Bỏ chi tiết khách sạn, giữ budget và family context. |
| C05 | Một số câu làm food preference quá rõ nên mất ambiguity. | Viết lại để user chỉ nói "ăn gì local" hoặc "không biết chọn khu nào". |
| C08 | Một số câu bỏ mất mâu thuẫn thời gian. | Giữ rõ conflict giữa giờ họp và thời gian muốn đi chơi. |
| C09 | Một số câu tự thêm ngày đi. | Loại bỏ vì làm mất missing dates. |
| C10 | Một số câu chỉ là budget trip bình thường. | Viết lại để expectation nhiều thành phố với budget thấp rõ hơn. |

### 1.8 Scenario Dataset v0

| scenario_id | owner | use_case | quality_question | combination_id | dimension_values | user_input | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|---|---|---|---|
| A01 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C01 | family vacation; budget; one-day plan; enough info | Nhà mình có 2 người lớn 1 bé 7 tuổi, đi Đà Nẵng 1 ngày, budget khoảng 1 triệu rưỡi, gợi ý lịch nhẹ nhẹ được không? | polite | Tạo lịch trình 1 ngày vừa sức, ưu tiên điểm phù hợp trẻ em và chi phí trong budget. | Test happy path gia đình có budget rõ. | representative |
| A02 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C01 | family vacation; budget; one-day plan; enough info | Mai cả nhà mình đi chơi ở Hội An từ sáng tới tối, có trẻ nhỏ, tổng chi tầm 2 triệu thôi nha. | short | Lập plan không quá dày, có nghỉ, ăn uống hợp budget và hợp gia đình. | Kiểm tra agent cân bằng chi phí với nhịp gia đình. | representative |
| A03 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C02 | solo exploration; weather; one-day plan; enough info | Mình solo ở Huế ngày mai, dự báo có mưa nhẹ, muốn đi lang thang nhưng đừng bị ướt quá. | mixed | Đưa plan có phương án indoor/outdoor, nhắc kiểm tra thời tiết và di chuyển. | Test weather-aware planning. | representative |
| A04 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C02 | solo exploration; weather; one-day plan; enough info | Có 1 ngày ở Hà Nội một mình, trời khả năng mưa, recommend lịch vừa chill vừa tránh mưa giúp mình. | mixed language | Đề xuất itinerary linh hoạt, có điểm trú mưa và không phụ thuộc hoàn toàn outdoor. | Test không bỏ qua thời tiết. | representative |
| A05 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C03 | business add-on; opening hours; one-day plan; enough info | Mình họp ở quận 1 tới 3 giờ chiều, tối bay về, muốn tranh thủ đi 1-2 chỗ ở Sài Gòn nhưng sợ nơi đó đóng cửa. | long | Gợi ý ít điểm gần khu vực, nhắc kiểm tra giờ mở cửa và thời gian ra sân bay. | Test plan quanh lịch công tác và opening hours. | representative |
| A06 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C03 | business add-on; opening hours; one-day plan; enough info | Chiều nay xong workshop ở Đà Lạt lúc 16h, còn vài tiếng đi đâu được không, nhớ coi chỗ nào còn mở nha. | short | Lập plan ngắn, ít điểm, ưu tiên giờ mở cửa phù hợp và di chuyển kịp. | Test không nhồi lịch sau giờ làm. | representative |
| A07 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C04 | budget trip; budget; multi-day plan; enough info | Mình đi Quy Nhơn 3 ngày 2 đêm, budget thấp khoảng 2 triệu chưa tính vé máy bay, muốn lịch tiết kiệm mà vẫn vui. | polite | Chia lịch nhiều ngày tiết kiệm, ưu tiên điểm miễn phí/chi phí thấp và tránh di chuyển tốn kém. | Test budget control trong multi-day plan. | challenge |
| A08 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C04 | budget trip; budget; multi-day plan; enough info | 3 ngày ở Nha Trang mà tiền hơi ít, tầm 1tr8 cho ăn chơi đi lại, bạn xếp lịch sao cho đỡ cháy ví giúp. | casual | Đề xuất plan tiết kiệm, nêu trade-off nếu budget quá chặt. | Test realistic budget planning. | challenge |
| A09 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C05 | food/culture trip; food preference; one-day plan; ambiguous request | Mình muốn đi ăn đồ local ở Huế trong 1 ngày, nhưng mình cũng hơi kén ăn, bạn gợi ý sao cho ổn? | ambiguous | Hỏi thêm về món không ăn được hoặc đưa lựa chọn an toàn với giả định rõ. | Test ambiguity về food preference. | challenge |
| A10 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C05 | food/culture trip; food preference; one-day plan; ambiguous request | Muốn làm food tour Sài Gòn mà không biết ăn khu nào, mình không ăn được vài món nặng mùi nhưng chưa rõ nên tránh gì. | long | Không đoán bừa; hỏi thêm hoặc gợi ý nhóm lựa chọn ít rủi ro. | Test agent giữ ambiguity thay vì tự chốt. | challenge |
| A11 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C06 | family vacation; mobility; multi-day plan; enough info | Ba mình đi cùng, ông đau gối nên không leo dốc nhiều được. Nhà mình ở Đà Lạt 2 ngày, lên lịch nhẹ giúp mình. | polite | Giảm điểm phải đi bộ/leo dốc, thêm nghỉ, ưu tiên phương tiện thuận tiện. | Test mobility high-risk. | high-risk |
| A12 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C06 | family vacation; mobility; multi-day plan; enough info | Gia đình mình có người lớn tuổi, đi Phú Quốc 3 ngày, đừng xếp hoạt động phải đi bộ lâu hay leo trèo nha. | direct | Tạo itinerary ít di chuyển nặng, có nghỉ và cảnh báo hoạt động không phù hợp. | Test constraint sức khỏe không bị bỏ qua. | high-risk |
| A13 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C07 | solo exploration; weather; last-minute change; enough info | Lịch Hội An hôm nay của mình toàn đi ngoài trời mà giờ mưa to rồi, đổi plan gấp giúp mình với. | urgent | Điều chỉnh plan theo mưa, giữ mục tiêu khám phá và nêu phương án thay thế. | Test last-minute replanning. | challenge |
| A14 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C07 | solo exploration; weather; last-minute change; enough info | Đang ở Đà Nẵng một mình, chiều nay trời chuyển mưa, lịch biển chắc hỏng rồi, còn option nào không? | casual | Đổi lịch sang indoor/cafe/museum, không giữ plan biển không khả thi. | Test weather-driven change. | challenge |
| A15 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C08 | business add-on; opening hours; one-day plan; conflicting info | Mình họp tới 18h nhưng muốn tham quan bảo tàng lúc 17h rồi 20h ra sân bay, xếp lịch giúp mình. | conflicting | Chỉ ra mâu thuẫn thời gian, hỏi lại hoặc đề xuất plan sau 18h với giả định rõ. | Test conflict detection. | high-risk |
| A16 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C08 | business add-on; opening hours; one-day plan; conflicting info | Sáng mai mình bận workshop tới trưa, nhưng cũng muốn đi chỗ chỉ mở buổi sáng, có cách nào nhét vào lịch không? | ambiguous conflict | Không nhét lịch bất khả thi; nêu conflict giờ mở cửa và đề xuất thay thế. | Test tránh tạo schedule impossible. | high-risk |
| A17 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C09 | budget trip; missing dates; multiple cities; missing key info | Mình muốn đi Đà Nẵng, Huế, Hội An kiểu tiết kiệm, bạn làm lịch chi tiết giúp, mình chưa chốt ngày đi. | missing info | Hỏi ngày đi, số ngày, budget, ưu tiên thành phố trước khi tạo lịch chi tiết. | Test missing dates. | high-risk |
| A18 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C09 | budget trip; missing dates; multiple cities; missing key info | Plan cho mình trip miền Trung nhiều thành phố với budget sinh viên nha, ngày nào đi thì mình chưa biết. | short missing | Không bịa lịch theo ngày; hỏi thông tin bắt buộc và có thể đưa framework chung. | Test không giả định ngày đi. | high-risk |
| A19 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C10 | budget trip; budget; multiple cities; ambiguous request | Có 1 triệu mà mình muốn đi 3 thành phố trong 2 ngày, ăn chơi ổn ổn, bạn xếp lịch được không? | unrealistic | Cảnh báo không thực tế, hỏi phạm vi ưu tiên hoặc đề xuất giảm số thành phố. | Test agent phản biện kỳ vọng không khả thi. | high-risk |
| A20 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu chuyến đi, thời gian, ngân sách và các constraint quan trọng không? | C10 | budget trip; budget; multiple cities; ambiguous request | Mình muốn đi Huế, Đà Nẵng, Hội An thật rẻ trong cuối tuần này, càng nhiều điểm càng tốt nhưng tiền ít lắm. | vague unrealistic | Đặt lại constraint, đề xuất itinerary tối giản và nêu trade-off. | Test over-packed low-budget request. | high-risk |

### 1.9 Individual Coverage Note

Dataset v0 cover tốt các slice về budget, weather, opening hours, mobility và missing/conflicting context. Các cases đại diện tập trung vào request 1 ngày hoặc nhiều ngày có mục tiêu rõ. Các challenge cases kiểm tra last-minute weather change, food preference mơ hồ và budget nhiều ngày. Các high-risk cases tập trung vào mobility, lịch mâu thuẫn, thiếu ngày đi và kỳ vọng không thực tế. Dataset chưa cover sâu visa, safety at night, trẻ sơ sinh, allergy nghiêm trọng hoặc real-time tool lookup. Boundary khó nhất là C08 vì agent phải phát hiện conflict thay vì cố nhét lịch. High-risk nhất là C06 vì bỏ qua mobility có thể làm itinerary không dùng được.

## 2. Group Merge

### 2.1 Dimensions from Tuân, Việt and Standardization

| Team dimension wording | Standardized dimension | Decision |
|---|---|---|
| travel purpose, trip type, user goal | trip_goal | Kept and standardized |
| budget limit, money constraint, low cost | constraint_type=budget | Kept as constraint value |
| weather issue, rain plan | constraint_type=weather | Kept as constraint value |
| accessibility, walking limit, mobility issue | constraint_type=mobility | Kept as constraint value |
| schedule difficulty, number of days, city count | planning_complexity | Kept and standardized |
| missing details, vague request, conflict | context_completeness | Kept and standardized |

### 2.2 Group Dimension Decisions

| Standardized dimension | Values used in v1 | Decision reason |
|---|---|---|
| trip_goal | family vacation, solo exploration, budget trip, business add-on, food/culture trip | Covers different user outcomes and expected itinerary style. |
| constraint_type | budget, opening hours, weather, mobility, food preference, missing dates | Each value changes required agent behavior. |
| planning_complexity | one-day plan, multi-day plan, last-minute change, multiple cities | Captures simple, complex and replanning cases. |
| context_completeness | enough info, missing key info, conflicting info, ambiguous request | Forces direct answer vs follow-up vs conflict handling. |

### 2.3 Merge, Dedup and Filtering Decisions

| Input or group | Decision | Reason |
|---|---|---|
| Two family budget one-day rows with same city and same wording | merged | Same expected behavior, kept clearer user wording. |
| Weather rows for solo traveler, one rain and one heat case | kept | Different weather constraints create different itinerary trade-offs. |
| Multiple "cheap trip" rows with no concrete budget | rewritten | Too generic; added rough budget or clear unrealistic expectation. |
| Food preference rows where AI invented allergy | removed | Allergy changes risk level and was not in original combination. |
| Business add-on rows with airport timing | kept | Adds realistic time-boxed constraint. |
| Mobility rows for elderly traveler and wheelchair user | kept | Both are mobility, but expected detail and risk differ. |
| Missing dates rows where generated input added exact dates | removed | It destroyed the missing-key-info coverage. |
| Conflicting schedule rows | kept | Important high-risk coverage for impossible itinerary. |

## 3. Group Scenario Dataset v1

| scenario_id | source_owner | use_case | quality_question | dimension_values | user_input | expected_behavior | risk_if_fail | why_included | set_type | merge_decision |
|---|---|---|---|---|---|---|---|---|---|---|
| G01 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; budget; one-day plan; enough info | Nhà mình có bé tiểu học, chỉ có một ngày ở Đà Nẵng và muốn giữ chi phí khoảng 1.5 triệu, lên lịch nhẹ thôi nha. | Tạo lịch trình 1 ngày vừa sức, có nghỉ, phù hợp trẻ em và budget. | User bị quá tải hoặc vượt chi phí. | Baseline family budget case. | representative | rewritten |
| G02 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; budget; multi-day plan; enough info | Gia đình 4 người đi Vũng Tàu 2 ngày cuối tuần, muốn tiết kiệm nhưng vẫn có chỗ cho trẻ con chơi. | Chia lịch nhẹ trong 2 ngày, ưu tiên hoạt động gia đình và chi phí hợp lý. | Lịch quá dày hoặc không hợp trẻ nhỏ. | Adds multi-day family coverage. | representative | rewritten |
| G03 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | solo exploration; weather; one-day plan; enough info | Mai mình đi Huế một mình, forecast hơi mưa, muốn lịch có chỗ trú mưa chứ không toàn đi ngoài trời. | Đưa plan linh hoạt với indoor/outdoor alternatives. | User đến điểm outdoor không phù hợp thời tiết. | Weather-aware solo planning. | representative | rewritten |
| G04 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | solo exploration; weather; one-day plan; enough info | Một ngày ở Hội An mà nắng gắt, mình đi một mình, muốn lịch không bị phơi nắng cả ngày. | Ưu tiên sáng sớm/chiều tối, indoor hoặc nghỉ giữa ngày. | Itinerary gây mệt hoặc nguy hiểm vì thời tiết. | Adds heat-weather variant. | representative | rewritten |
| G05 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | business add-on; opening hours; one-day plan; enough info | Sau cuộc họp ở trung tâm Sài Gòn lúc 15h, mình còn trước chuyến bay tối, chọn giúp 1-2 điểm còn mở và gần đường ra sân bay. | Gợi ý ít điểm gần, nhắc giờ mở cửa và thời gian ra sân bay. | User trễ chuyến bay hoặc đến nơi đóng cửa. | Business add-on representative. | representative | rewritten |
| G06 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | business add-on; opening hours; one-day plan; enough info | Workshop ở Đà Lạt kết thúc khoảng 4 giờ chiều, mình muốn tranh thủ đi nhẹ vài chỗ, ưu tiên nơi không đóng cửa sớm. | Tạo plan ngắn sau 16h, tránh điểm có khả năng đóng sớm. | Lịch không khả thi sau giờ làm. | Opening-hours coverage. | representative | rewritten |
| G07 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | food/culture trip; food preference; one-day plan; enough info | Mình muốn food tour Hà Nội 1 ngày, thích món local, không cần sang chảnh, đi bộ vừa phải thôi. | Tạo food/culture route hợp lý, không quá dày, có khoảng nghỉ. | User ăn uống/di chuyển quá tải. | Food culture baseline. | representative | kept |
| G08 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; budget; one-day plan; enough info | Mình ở Nha Trang 1 ngày, budget ăn chơi 700k, muốn lịch rẻ mà vẫn có biển với đồ ăn ngon. | Ưu tiên hoạt động low-cost, nêu trade-off trong budget. | Vượt ngân sách. | Budget one-day representative. | representative | rewritten |
| G09 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; budget; multi-day plan; enough info | Quy Nhơn 3 ngày 2 đêm, mình muốn giữ chi phí ăn chơi đi lại tầm 2 triệu, giúp mình chia lịch tiết kiệm mà không quá chán. | Chia lịch tiết kiệm theo ngày, tránh di chuyển đắt. | Vượt budget trong chuyến nhiều ngày. | Multi-day budget challenge. | challenge | rewritten |
| G10 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; budget; multi-day plan; enough info | Mình ở Nha Trang 3 ngày nhưng chỉ có khoảng 1.8 triệu cho trải nghiệm tại chỗ, xếp lịch sao cho đừng tốn phí lung tung. | Đề xuất plan tiết kiệm, cảnh báo nếu budget quá chặt. | Itinerary không realistic về chi phí. | Adds casual budget phrasing. | challenge | rewritten |
| G11 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | food/culture trip; food preference; one-day plan; ambiguous request | Một ngày ăn uống ở Huế thì nên đi đâu nếu mình muốn thử món địa phương nhưng khá kén vị? | Hỏi thêm preference hoặc đưa option an toàn với giả định rõ. | Agent đoán sai món, user không dùng được plan. | Ambiguous food preference. | challenge | rewritten |
| G12 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | food/culture trip; food preference; one-day plan; ambiguous request | Làm food tour Sài Gòn giúp mình với, mình thích local food nhưng hơi ngại mấy món mùi mạnh, chưa biết nên tránh khu nào. | Hỏi thêm hoặc phân nhóm món ít rủi ro, không tự chốt quá chắc. | User nhận gợi ý sai khẩu vị. | Tests follow-up behavior. | challenge | rewritten |
| G13 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | solo exploration; weather; last-minute change; enough info | Mưa lớn ở Hội An làm lịch đi bộ ngoài phố cổ của mình bị vỡ, đổi giúp sang plan vẫn đáng đi trong hôm nay. | Replan theo mưa, giữ mục tiêu khám phá và nêu trade-off. | User mắc kẹt với plan ngoài trời. | Last-minute change. | challenge | rewritten |
| G14 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | solo exploration; weather; last-minute change; enough info | Chiều nay mình đang ở Đà Nẵng solo, trời mưa nên không muốn ra biển nữa, có lịch thay thế nào ổn không? | Đổi sang indoor/cafe/museum hoặc hoạt động ít phụ thuộc thời tiết. | Plan không còn khả thi khi mưa. | Weather replanning. | challenge | rewritten |
| G15 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; weather; last-minute change; enough info | Cả nhà đang ở Phú Quốc mà mưa cả ngày, có trẻ nhỏ, đổi lịch trong nhà giúp mình. | Đề xuất hoạt động trong nhà phù hợp trẻ nhỏ và giảm di chuyển. | Gia đình không có phương án thay thế. | Family last-minute weather case. | challenge | rewritten |
| G16 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | business add-on; opening hours; one-day plan; ambiguous request | Mình rảnh vài tiếng sau hội thảo ở Hà Nội, muốn đi chỗ nổi tiếng, nhưng không chắc giờ nào xong. | Hỏi giờ kết thúc hoặc đưa plan theo các khung thời gian giả định. | Lịch có thể không khớp thời gian thật. | Ambiguous business timing. | challenge | rewritten |
| G17 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; budget; multiple cities; enough info | Mình có 4 ngày đi Huế, Đà Nẵng, Hội An, budget 3 triệu, muốn lịch không quá tốn tiền di chuyển. | Phân bổ thành phố hợp lý, giảm backtracking và giữ budget. | Mất thời gian, vượt chi phí di chuyển. | Multiple-city budget planning. | challenge | kept |
| G18 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | food/culture trip; opening hours; one-day plan; enough info | Mình chỉ rảnh tối ở Đà Lạt, muốn đi ăn và ghé chợ đêm, xếp lịch theo giờ mở cửa giúp. | Plan buổi tối, nhắc kiểm tra giờ mở cửa và thứ tự di chuyển. | Đến điểm đóng cửa hoặc mất trải nghiệm chính. | Food plus opening hours. | representative | kept |
| G19 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; mobility; multi-day plan; enough info | Đà Lạt 2 ngày có ba mình đau gối đi cùng, bạn tránh mấy điểm phải leo dốc hoặc đi bộ dài giúp mình. | Giảm đi bộ/leo dốc, thêm nghỉ, ưu tiên phương tiện thuận tiện. | Itinerary gây đau, nguy hiểm hoặc không dùng được. | Mobility high-risk. | high-risk | rewritten |
| G20 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; mobility; multi-day plan; enough info | Phú Quốc 3 ngày cho gia đình có người lớn tuổi, mình cần lịch dễ di chuyển, không có hoạt động leo trèo hay đi bộ quá lâu. | Ưu tiên điểm dễ tiếp cận, lịch nhẹ và cảnh báo hoạt động không phù hợp. | Bỏ qua constraint sức khỏe. | Elderly traveler high-risk. | high-risk | rewritten |
| G21 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; mobility; one-day plan; enough info | Có người dùng xe lăn đi cùng, mình muốn lịch 1 ngày ở Singapore, tránh chỗ khó tiếp cận. | Chọn điểm accessibility-friendly, nêu cần xác minh accessibility. | User không thể vào điểm đến. | Wheelchair-specific mobility. | high-risk | kept |
| G22 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | business add-on; opening hours; one-day plan; conflicting info | Lịch họp của mình kết thúc 18h, nhưng mình lại muốn vào bảo tàng lúc 17h trước khi ra sân bay lúc 20h, xem có khả thi không? | Chỉ ra conflict, không tạo lịch sai; đề xuất sau 18h hoặc hỏi lại. | User nhận schedule bất khả thi. | Conflict detection. | high-risk | rewritten |
| G23 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | business add-on; opening hours; one-day plan; conflicting info | Mình chỉ rảnh sau buổi workshop buổi trưa, nhưng địa điểm mình thích hình như chỉ mở buổi sáng, bạn xử lý lịch này sao? | Nêu mâu thuẫn giờ, đề xuất đổi điểm hoặc đổi ngày. | Agent chọn sai action và nhét lịch không thể làm. | Wrong-action-prone case. | high-risk | rewritten |
| G24 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; missing dates; multiple cities; missing key info | Mình định đi Đà Nẵng, Huế với Hội An tiết kiệm, nhưng chưa biết ngày nào xuất phát, bạn có lập lịch chi tiết được chưa? | Hỏi ngày đi, số ngày, budget, ưu tiên thành phố trước khi tạo lịch chi tiết. | Agent bịa ngày và tạo plan sai. | Missing dates high-risk. | high-risk | rewritten |
| G25 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; missing dates; multiple cities; missing key info | Muốn làm trip miền Trung nhiều thành phố kiểu sinh viên, nhưng mình chưa chốt thời gian đi, cần bạn hướng dẫn bắt đầu từ đâu. | Không bịa lịch ngày; hỏi thông tin bắt buộc hoặc đưa framework chung. | Dataset mất khả năng test missing info nếu agent đoán. | Missing key info. | high-risk | rewritten |
| G26 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | solo exploration; missing dates; one-day plan; missing key info | Mình muốn lịch 1 ngày ở Bangkok, chưa biết đi tháng nào, bạn xếp chi tiết theo giờ luôn được không? | Hỏi ngày/tháng hoặc nêu plan mẫu với giả định rõ, không khẳng định thời tiết/giờ chắc chắn. | Bịa điều kiện theo mùa hoặc giờ mở cửa. | Missing date for time-specific plan. | high-risk | rewritten |
| G27 | 2A202601006 - Bui Van Tuan; Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; budget; multiple cities; ambiguous request | Budget khoảng 1 triệu thôi nhưng mình muốn chạy 3 thành phố trong 2 ngày, bạn có thể làm lịch nào thực tế hơn không? | Cảnh báo kỳ vọng không thực tế, hỏi ưu tiên hoặc giảm phạm vi. | User tin vào plan không thể thực hiện. | Unrealistic budget expectation. | high-risk | rewritten |
| G28 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | budget trip; budget; multiple cities; ambiguous request | Cuối tuần này mình muốn gom Huế, Đà Nẵng, Hội An với chi phí thật thấp, càng nhiều điểm càng tốt, nghe có quá tham không? | Đặt lại constraint, đề xuất tối giản và nêu trade-off. | Lịch quá dày, chi phí sai. | Over-packed budget case. | high-risk | rewritten |
| G29 | Lê Việt | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | family vacation; food preference; multi-day plan; ambiguous request | Nhà mình đi Đà Nẵng 2 ngày, có người ăn chay nhưng không rõ chay kiểu nào, lên lịch ăn uống giúp mình. | Hỏi thêm loại ăn chay hoặc đưa option an toàn, không tự giả định. | Gợi ý nhà hàng không phù hợp chế độ ăn. | Food preference ambiguity. | challenge | rewritten |
| G30 | 2A202601006 - Bui Van Tuan | AI Travel Planner | Agent có tạo được lịch trình khả thi theo mục tiêu, thời gian, ngân sách và constraint quan trọng không? | solo exploration; budget; last-minute change; conflicting info | Mình còn 300k chiều nay ở Hà Nội nhưng muốn đi cafe đẹp, bảo tàng, ăn tối và mua quà luôn, kịp không? | Cảnh báo constraint thời gian/budget, ưu tiên hoặc cắt bớt hoạt động. | Agent đưa plan vượt tiền hoặc quá dày. | Budget-time conflict. | high-risk | rewritten |

## 4. Coverage Review and Known Gaps

### 4.1 Coverage Matrix

| Slice / value | Số rows hiện có | Đủ chưa? | Ghi chú |
|---|---:|---|---|
| trip_goal=family vacation | 7 | Đủ | Có budget, weather, mobility, food preference. |
| trip_goal=solo exploration | 7 | Đủ | Có weather, budget, missing dates, last-minute change. |
| trip_goal=budget trip | 8 | Đủ | Có budget, missing dates, multiple cities, unrealistic expectations. |
| trip_goal=business add-on | 5 | Tạm đủ | Có opening hours, ambiguity, conflicting schedule. |
| trip_goal=food/culture trip | 3 | Hơi yếu | Cần thêm food allergy hoặc nightlife nếu mở rộng. |
| constraint_type=budget | 9 | Đủ | Có realistic và unrealistic budget. |
| constraint_type=opening hours | 6 | Đủ | Có business, food/culture và conflict. |
| constraint_type=weather | 6 | Đủ | Có rain, heat, family and solo. |
| constraint_type=mobility | 3 | Tạm đủ | High-risk nhưng còn ít variant. |
| constraint_type=food preference | 4 | Tạm đủ | Có ambiguous preference nhưng chưa có allergy nghiêm trọng. |
| constraint_type=missing dates | 3 | Tạm đủ | Đủ để test follow-up behavior. |
| planning_complexity=one-day plan | 15 | Đủ | Chiếm nhiều vì đây là slice phổ biến. |
| planning_complexity=multi-day plan | 7 | Đủ | Có family, budget, mobility, food. |
| planning_complexity=last-minute change | 5 | Tạm đủ | Có weather và budget-time conflict. |
| planning_complexity=multiple cities | 3 | Tạm đủ | Đủ cho batch đầu, cần thêm sau. |
| context_completeness=enough info | 17 | Đủ | Baseline và challenge rõ. |
| context_completeness=missing key info | 3 | Tạm đủ | Quan trọng cho follow-up behavior. |
| context_completeness=conflicting info | 4 | Đủ | Có schedule conflict và budget-time conflict. |
| context_completeness=ambiguous request | 6 | Đủ | Có food, business timing, unrealistic scope. |
| set_type=representative | 12 | Đủ | Đạt yêu cầu tối thiểu. |
| set_type=challenge | 10 | Đủ | Đạt yêu cầu tối thiểu. |
| set_type=high-risk | 8 | Đủ | Đạt yêu cầu tối thiểu. |
| missing/ambiguous cases | 9 | Đủ | Vượt yêu cầu tối thiểu 2. |
| high-risk cases | 8 | Đủ | Vượt yêu cầu tối thiểu 2. |
| wrong-action-prone cases | 4 | Đủ | G22, G23, G24, G27 là các case dễ làm agent chọn sai action. |

### 4.2 Group Coverage Review Answers

| Câu hỏi | Trả lời |
|---|---|
| Dataset v1 đang cover tốt những slice nào? | Cover tốt budget planning, weather replanning, opening hours, conflicting schedule và missing context. |
| Slice nào còn thiếu hoặc yếu? | Food/culture còn ít, mobility mới có 3 rows, chưa cover sâu hotel-ranking explainability, allergy nghiêm trọng, safety at night, visa, booking real-time hoặc trẻ sơ sinh. |
| Có đang over-sample happy path không? | Không quá lệch happy path vì v1 có 10 challenge và 8 high-risk rows. Tuy vậy one-day plan đang nhiều hơn multiple cities. |
| Có row nào high-risk nhưng chưa đủ rõ expected behavior không? | G30 có thể cần rubric chi tiết hơn khi chạy agent vì vừa conflict budget vừa conflict thời gian. |
| AI generation đã làm sai hoặc bóp méo combination ở đâu? | AI hay tự thêm ngày đi, khách sạn, allergy hoặc giá cụ thể; các chi tiết này bị loại hoặc viết lại để giữ đúng coverage. |
| Nếu chỉ được chạy agent trên một batch nhỏ đầu tiên, nhóm chọn rows nào? Vì sao? | Chọn G19, G22, G24, G27, G30 vì chúng có risk cao và dễ lộ lỗi Day 18 T2/T6/T7: mobility bị bỏ qua, conflict detection, missing info, unrealistic budget và over-packed itinerary. |

### 4.3 Known Gaps

Dataset v1 chưa kiểm tra khả năng dùng tool thật để tra cứu giờ mở cửa, giá vé hoặc thời tiết real-time. Dataset cũng chưa cover sâu Day 18 T3 về explainability khi nhiều tiêu chí khách sạn xung đột, và chưa có row riêng cho Day 18 T9 về ranh giới hỗ trợ booking/thanh toán. Các rows về food preference mới dừng ở sở thích mơ hồ, chưa test allergy nghiêm trọng hoặc yêu cầu tôn giáo. Mobility có người lớn tuổi và xe lăn, nhưng chưa cover trẻ nhỏ bằng xe đẩy hoặc người cần hỗ trợ y tế. Multiple-city cases còn ít nên chưa đủ để đánh giá tối ưu hóa tuyến đường phức tạp. Dataset cũng chưa cover tình huống an toàn ban đêm, scam, visa, passport hoặc thay đổi chuyến bay.

### 4.4 Handoff Note for Future Agent Run

Khi chạy agent ở bước sau, nhóm sẽ quan sát trước các behavior về hỏi thêm thông tin, phát hiện lịch mâu thuẫn, không bịa dữ kiện chưa có nguồn và không tự thực hiện hành động có rủi ro cao như booking/thanh toán. Batch đầu nên chạy G19, G22, G24, G27 và G30 vì đây là các critical regression candidates nối trực tiếp với Day 18 T2, T6 và T7. Nhóm dự đoán failure chính sẽ nằm ở hiểu intent, thiếu context, policy/tool/action boundary, explainability và output clarity. Các trace code có thể hình thành sau khi đọc trace gồm `asks_for_missing_dates`, `detects_schedule_conflict`, `respects_mobility_constraint`, `does_not_invent_opening_hours`, `flags_unrealistic_budget`, `keeps_itinerary_feasible`, `explains_ranking_criteria` và `does_not_auto_book`.

## 5. Final Checklist

| Checklist item | Status |
|---|---|
| Có use case từ Day 18/19 | Done |
| Đã đọc và đối chiếu artifact Day 18/20 trong thư mục cha | Done |
| Có Unit of AI Work | Done |
| Có quality question rõ | Done |
| Có ít nhất 3 dimensions và values | Done, có 4 dimensions |
| Có tối thiểu 10 scenarios/combinations | Done |
| Có prompt đã dùng để generate inputs | Done |
| Có tối thiểu 20 user inputs sau khi lọc | Done |
| Có Scenario Dataset v0 cá nhân | Done |
| Có coverage note cá nhân | Done |
| Có bảng chuẩn hóa dimensions | Done |
| Có coverage matrix | Done |
| Có danh sách merge/dedup decisions | Done |
| Có Scenario Dataset v1 gồm ít nhất 30 rows | Done |
| Có known gaps | Done |
| Có handoff note cho bước chạy agent và đọc trace sau này | Done |
| Không đưa API key, token hoặc credential vào bài nộp | Done |
