# yn-qc

Công cụ cho role QC, phủ cả quy trình từ requirement tới release: phân tích requirement, dựng checklist + RTM bằng Excel, quản lý Open Questions, viết ticket Jira, chạy vòng retest UI-only và tóm tắt kết quả chạy test.

## Cài đặt

```
/plugin marketplace add metafoxapp/claude-tools
/plugin install yn-qc@yn-tools
```

## Yêu cầu

`checklist-gen`, `checklist-import` và `retest-run` chạy script Python nên cần `python3` và thư viện `openpyxl`:

```
python3 -m pip install openpyxl
```

Nếu máy không cho cài thẳng, dùng venv: `python3 -m venv .venv && . .venv/bin/activate && python3 -m pip install openpyxl`. Thiếu `openpyxl` thì script in một dòng `ERROR: openpyxl is required: …` và thoát với mã 2.

## Quy trình QC

Một feature đi qua tám bước. Mỗi bước có một skill phụ trách và tạo ra đầu vào cho bước sau.

```
requirement → scenario → checklist → chạy test → ghi kết quả → log lỗi → quyết định release
                              ▲                                    │
                              └──────── xử lý thay đổi ◄───────────┘
```

| # | Bước | Đầu vào | Skill | Kết quả |
|---|---|---|---|---|
| 1 | Hiểu requirement | PRD, spec, user story, design | `requirement-review` | Danh sách mục đã gắn nhãn (đã xác nhận, Conflict, Gap, Assumption…) và các câu hỏi cần hỏi PM |
| 2 | Thiết kế scenario | Kết quả bước 1 | `requirement-review` | Bảng scenario đúng các cột của checklist, có Type và Priority; bảng độ phủ |
| 3 | Dựng checklist | Bảng scenario, hoặc cả bộ tài liệu | `checklist-gen` (một feature), `checklist-import` (cả bộ tài liệu) | File dữ liệu, workbook Checklist + RTM, file Open Questions |
| 4 | Chạy test | Workbook | Tester chạy tay; `retest-run` (qua UI); `testrun-report` (bộ test tự động) | Kết quả từng test case, bản tóm tắt lần chạy |
| 5 | Ghi kết quả | Kết quả bước 4 | `checklist-gen` | Workbook dựng lại, số đếm PASS/FAIL theo priority |
| 6 | Log lỗi | Test case FAIL, lỗi quan sát được | `ticket-review` | Nội dung ticket Jira, dòng trong Issue Log |
| 7 | Xử lý thay đổi | PRD đổi, decision mới, bản fix, build mới | `checklist-gen` hoặc `checklist-import` (scope), `release-review` (cần test lại gì) | Checklist đã cập nhật, danh sách regression |
| 8 | Quyết định release | Số liệu checklist, bug đang mở, câu hỏi chưa trả lời | `release-review` | GO / GO WITH RISK / NO-GO kèm số liệu; estimate; báo cáo trạng thái |

Vài điểm cần nhớ:

- **Các bước lặp lại.** Bước 4 → 5 → 6 chạy một lần cho mỗi vòng test. Bước 7 chỉ đưa phần bị thay đổi quay về bước 1 hoặc 2, không làm lại từ đầu.
- **Câu hỏi về requirement và lỗi đi hai đường khác nhau.** Câu hỏi (Conflict, Gap) chỉ ghi vào file Open Questions với ID `Q-<PREFIX>-NN`. Lỗi tìm thấy khi test ghi vào Issue Log và ticket. Scenario phụ thuộc một câu hỏi chưa trả lời thì ghi "(pending Q-…)" ở kết quả mong đợi.
- **Một file dữ liệu là nguồn duy nhất của checklist.** Workbook luôn được dựng lại từ file dữ liệu. Tester chỉ điền ba cột Status, Tester và Notes; ở bước 5 các thay đổi đó được đưa về file dữ liệu rồi dựng lại workbook. Sửa tay chỗ khác trong workbook sẽ mất ở lần dựng sau.
- **Priority quyết định release.** Scenario Critical là cổng release: còn một scenario Critical FAIL, BLOCKED hoặc NOT TESTED thì kết luận là NO-GO.

### Dùng `copilot-run` để đi hết quy trình

Không cần nhớ skill nào ứng với bước nào. `/yn-qc:copilot-run` xem bạn đang có gì, xác định feature đang ở bước nào rồi chạy skill tương ứng, kể cả các skill ghi file. Trước mỗi bước ghi file nó nói rõ sẽ tạo hoặc sửa gì.

```
/yn-qc:copilot-run <đường dẫn PRD>          # bắt đầu từ bước 1
/yn-qc:copilot-run từ PRD này ra checklist  # chạy liền bước 1 → 3
/yn-qc:copilot-run next                     # đang ở đâu, làm gì tiếp
/yn-qc:copilot-run đã release được chưa?    # bước 8
```

Khi đã biết rõ việc cần làm (ví dụ chỉ review một ticket), gọi thẳng skill của việc đó trong bảng lệnh bên dưới.

## Lệnh

| Lệnh | Việc |
|---|---|
| `/yn-qc:copilot-run` | Điểm vào chung: xác định đang ở bước nào của vòng đời QC, chọn skill cho bước tiếp theo và chuyển kết quả sang bước sau |
| `/yn-qc:requirement-review` | Phân tích requirement, tìm gap, thiết kế scenario, kiểm tra độ phủ (trước khi test) |
| `/yn-qc:release-review` | Release go/no-go, regression impact, estimate, báo cáo QC (từ kết quả test) |
| `/yn-qc:checklist-gen` | Dựng/cập nhật file Checklist + RTM Excel và Open Questions |
| `/yn-qc:checklist-import` | Sinh test case từ PRD/decisions/permission, đồng bộ khi tài liệu đổi |
| `/yn-qc:ticket-review` | Viết và review ticket Jira |
| `/yn-qc:retest-run` | Chạy một vòng retest UI-only bằng Playwright, cập nhật checklist |
| `/yn-qc:testrun-report` | Chạy test tách khỏi agent, chỉ đưa bản tóm tắt cho Claude |

## Dùng trên claude.ai

Đóng gói mỗi skill thành một file zip tự chứa (kèm script, template, hướng dẫn mà skill cần):

```
bash scripts/build-zips.sh
```

Kết quả nằm ở `dist/yn-qc/<skill>.zip`. Trên claude.ai, vào Settings → Capabilities/Skills và tải từng file zip lên. `retest-run` và `checklist-import` dùng skill `checklist-gen` (script, định dạng dữ liệu, quy tắc ghi kết quả), nên khi tải lên claude.ai phải tải cả `checklist-gen.zip`. `copilot-run` chỉ điều phối, nên phải tải kèm các skill mà bạn muốn nó gọi. Thư mục `dist/` không được commit.

## Template

- Mẫu file checklist và dữ liệu mẫu: `templates/checklist/`.
- Bộ test tự động: `scripts/checklist/tcs_json.py export` sinh `tcs.json` từ file dữ liệu; `tcs_json.py results` đưa kết quả chạy về lại checklist.
- Hướng dẫn điền cho tester (Status, Tester, Notes, Issue Log, Open Questions): [`docs/checklist-guide.md`](docs/checklist-guide.md).
