# SmartBook – Smart Booking & Service Marketplace

IT3120E System Analysis and Design, HUST – Group 13.
Hotel/homestay room booking combined with airport and station car transfers.

## Team

| Member | Role |
|---|---|
| Nguyễn Hoàng Thái | Project Manager |
| Phạm Ngọc Thạch | Business Analyst |
| Nguyễn Hoàng Khôi | Technical Lead |
| Đặng Xuân Đạt | Technical Lead |
| Nguyễn Hoàng Gia Minh | Front-end Lead |
| Phạm Lê Minh Quang | QA Lead |

## Folder structure

```
report/
  SmartBook_Report_EN.docx                 Consolidated report (structure of the sample report)
  SmartBook_Report_EN.pdf                  PDF of the same report
  parts/
    01_Planning_Report_SmartBooking_EN.docx    Planning report (submitted earlier)
    02_Analysis_Report_SmartBooking_EN.docx    Sections 1–3: introduction, planning, analysis
    04_Design_4.1_Architecture_SmartBook.docx  Section 4.1: architecture design
diagrams/                                   draw.io sources of every figure in the report
  use-case/UseCase.drawio                   3.1 Use case diagram
  activity/SmartBook_Activity_Diagrams.drawio   3.3 AD-01 … AD-14
  sequence/Sequence-Diagram-SysAD_1.drawio  3.4 SD-01 … SD-07
  sequence/Sequence-Diagram-SysAD_2.drawio  3.4 SD-08 … SD-14
  design/Architecture-Design-4.1.drawio     4.1 package and class diagrams (Model, View, Controller)
docs/
  Project_Description_SmartBooking_EN.docx  Project proposal
```

Every figure in the report has an editable source in `diagrams/`. If you change a diagram, export the page again and replace the picture in the report.

## Report status

| Section | Content | Owner | Status |
|---|---|---|---|
| 1–3 | Introduction, planning, analysis (UC, AD, SD) | Team | Done |
| 4.1 | Architecture design: package diagram, class diagrams, Table 4.1 (SD objects → classes), Table 4.2 (enumerations) | Khôi | Done |
| 4.4.1 | Interface prototype | Minh | Being revised |
| 4.2.1 + 4.2.3 | Class specifications: Model and Controller | Thạch | Phase 2 |
| 4.2.2 | Class specifications: View | Quang | Phase 2 (needs 4.4.1) |
| 4.3 | Data storage design: ERD and tables | Đạt | Phase 2 |
| 4.4.2 + 4.4.3 | Interface specification and screen flow | Thái | Phase 2 (needs 4.4.1) |
| — | Cross-check: SD messages ↔ class methods, Model ↔ tables, View ↔ wireframes | Thái | Phase 3 |
| 5, References | Conclusion, future work and references | Team | To do |

In the consolidated report, the sections that are not finished yet have their headings and a grey note in italics. Replace the note with the content.

## Design rules for Phase 2

- Class names use the prefixes `M_` (Model), `V_` (View) and `C_` (Controller). Each class comes from a lifeline of SD-01 to SD-14, and its methods are the messages it receives (Table 4.1).
- Status and type attributes use the values in Table 4.2. The class specifications (4.2) and the tables (4.3) must use the same values.
- `M_Hold` is kept in Redis with a time-to-live. All other Model classes are PostgreSQL tables.
- `M_Payout` has `property_id` and `partner_id`, and exactly one of them is set.
- Every screen in 4.4.1 belongs to one `V_` class, and its fields and buttons match that class's attributes and methods.
