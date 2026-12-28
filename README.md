# DigiHub HTML Data Tables

## Student Results and Weekly Timetable

- **Author:** Faviodolor
- **Program:** DigiHub Tech Solution
- **Assignment:** HTML Data Tables
- **Submission:** Revised Assignment
- **Technology:** HTML5
- **Project Status:** Revised implementation published through
GitHub Pages and production verification completed.

## 1. Project Links

- GitHub Repository: [View Complete Project Repository](https://github.com/favi-oj/digihub-data-tables)
- Live Website: [View Student Results and Weekly Timetable](https://favi-oj.github.io/digihub-data-tables/)
- HTML Source Code: [index.html](index.html)
- Written Explanations: [explanation.txt](explanation.txt)
- Submission Evidence: [SUBMISSION-EVIDENCE.md](SUBMISSION-EVIDENCE.md)

The repository contains the complete source code, technical explanations, testing reports and supporting screenshots.

The live website demonstrates the published webpage. The revised version will be verified after the repository update and deployment.

## 2. Project Overview

This project was developed as part of the DigiHub HTML Data Tables assignment.

The objective is to demonstrate the appropriate use of semantic HTML tables for representing structured information through meaningful relationships between rows and columns.

### The project contains two main components:

1. A student results table displaying academic marks, individual student totals, class subject totals and the grand total.
2. A weekly web development timetable displaying scheduled teaching activities from Monday to Friday.

The revised submission provides comprehensive technical documentation, actual HTML source code, accessibility evidence and HTML validation results.

## 3. Project Objectives

### The objectives of this assignment are to:

- Create correctly structured HTML data tables.
- Organize information into meaningful rows and columns.
- Use descriptive table captions.
- Apply appropriate semantic table elements.
- Establish accessible row and column header associations.
- Demonstrate the appropriate use of colspan.
- Explain the purpose of rowspan.
- Verify mathematical calculations.
- Distinguish tabular data from general website layout.
- Perform manual and automated accessibility testing.
- Validate the complete HTML document.
- Provide organized source-code and testing evidence.

## 4. Technologies and Development Tools

| Technology or Tool| Purpose |
|---|---|
|HTML5 | Semantic webpage and table implementation |
| Markdown | Repository documentation |
| Visual Studio Code | Source-code development |
| Google Chrome | Browser testing |
| Chrome DevTools | Semantic and accessibility inspection |
| Windows Narrator | Screen-reader testing |
| Lighthouse | Automated accessibility auditing |
| FreeFormatter | HTML source-code validation |
| GitHub | Source-code hosting and version control |
| GitHub Pages | Static website deployment |

The webpage implementation uses HTML only. CSS, JavaScript, external frameworks and website builders are not used.

## 5. Project Features

### Student Results Table

- Three student records.
- Three academic subjects.
- Five logical columns.
- Individual student totals.
- Class subject totals.
- Grand total of 711.
- Descriptive table caption.
- Semantic header, body and footer groups.
- Explicit row and column header associations.

### Weekly Timetable

- Five teaching days.
- Three teaching periods per day.
- Four logical columns.
- Fourteen scheduled teaching sessions.
- Fifteen teaching hours.
- One extended laboratory session.
- Appropriate use of colspan.
- Descriptive caption and semantic headers.

### Accessibility Features

- Meaningful document language and title.
- Logical heading hierarchy.
- Semantic main landmark.
- Named content sections.
- Descriptive table captions.
- Native HTML table elements.
- Explicit scope attributes.
- Logical reading order.
- Browser-native keyboard and assistive technology support.

## 6. Student Results Table Implementation

The student results table presents academic marks for Ada, Musa and Grace.
| Student | HTML | CSS | JavaScript | Total |
|---|---|---|---|---|
| Ada | 82 | 71 | 69 | 222 |
| Musa | 75 | 81 | 74 | 230 |
| Grace | 91 | 88 | 80 | 259 |
| Class totals | 248 | 240 | 223 | 711 |

The table contains five logical columns.

The header group identifies the student and subject columns. The body group contains the student records, while the footer group contains the calculated class totals.

Student names and the class totals label are implemented as row headers.
Subject headings and the total heading are implemented as column headers.

### Browser Preview

![View Student Results Source-Code Evidence](/screenshots/04b-results-table-source-code.png)

## 7. Mathematical Verification

All student and class totals were manually calculated and cross-checked.

### Individual Student Totals

| Student | Calculation | Verified Total |
|---|---|---|
| Ada | 82 + 71 + 69 | 222 |
| Musa | 75 + 81 + 74 | 230 |
| Grace | 91 + 88 + 80 | 259 |

### Class Subject Totals

| Subject |  Calculation | Verified Total |
|---|---|---|
| HTML | 82 + 75 + 91 | 248 |
| CSS | 71 + 81 + 88 | 240 |
| JavaScript | 69 + 74 + 80 | 223 |

### Grand Total Verification

Method 1 — Sum of student totals:

222 + 230 + 259 = 711

Method 2 — Sum of subject totals:

248 + 240 + 223 = 711

Both methods produce the same grand total of **711**.

The calculations are manually verified. HTML displays the values but does not automatically perform the calculations.

## 8. Weekly Timetable Implementation

The weekly timetable represents a web development training schedule from Monday to Friday.

| Day | 9:00–10:00 a.m. | 10:00–11:00 a.m. | 11:00 a.m.–noon |
|---|---|---|---|
| Monday |HTML Fundamentals | CSS Basics | HTML Practice | 
| Tuesday | HTML Forms | CSS Box Model | JavaScript Basics | 
| Wednesday | Web Development Lab — begins | Web Development Lab — continues | Code Review |
| Thursday | Semantic HTML | CSS Flexbox | JavaScript Functions |
| Friday | Accessibility | Project Workshop | Weekly Quiz |

The Wednesday laboratory is represented as one continuous session spanning two adjacent time columns in the actual HTML implementation.

The Markdown table above describes the schedule but does not reproduce the merged HTML cell.

### Timetable Verification

| Metric | Result |
|---|---|
| Teaching days | 5 |
| Daily teaching periods | 3 |
| Weekly teaching periods | 15 |
| Distinct scheduled sessions | 14 |
| Weekly teaching hours | 15 |
| Extended laboratory sessions | 1 |
| Logical columns | 4 |

### Browser Preview

![View Weekly Timetable Source-Code Evidence](/screenshots/05b-timetable-source-code.png)

## 9. Semantic HTML Table Elements

The project demonstrates the following semantic HTML table elements.

| Element | Purpose |
|---|---|
| `<table>` | Defines a data table |
| `<caption>` | Provides a descriptive table title |
| `<thead>` | Groups table header rows |
| `<tbody>` | Groups the main data rows |
| `<tfoot>` | Groups summary and total rows |
| `<tr>` | Defines a table row |
| `<th>` | Defines a table header cell |
| `<td>` | Defines an ordinary table data cell |


The student results table uses all eight elements.

The weekly timetable does not require a table footer because it contains no summary row.

## 10. Header Associations and Attributes

The scope attribute identifies the relationship between table headers and their associated data cells.

### Column Headers

Example:
`<th scope="col">HTML</th>`

This identifies the HTML subject heading as a column header.

### Row Headers

Example:
`<th scope="row">Ada</th>`

This identifies Ada’s name as a row header.

### Supporting Attributes

| Attribute | Purpose |
|---|---|
| scope="col" | Identifies a column header |
| scope="row" | Identifies a row header |
| colspan="2" | Allows a cell to occupy two adjacent columns |
| id | Uniquely identifies document elements |
| aria-labelledby | Associates a section with its heading |
| lang="en" | Identifies the document language |
| charset="UTF-8" | Specifies character encoding |

Native HTML semantics are preferred over unnecessary ARIA roles.

## 11. Understanding Colspan and Rowspan

### Colspan Implementation

The colspan attribute allows a cell to extend horizontally across adjacent table columns.

The Wednesday laboratory session uses:
`<td colspan="2">Web Development Lab</td>`

The laboratory occupies two consecutive teaching periods, from 9:00 a.m. to 11:00 a.m.

The Wednesday row contains three actual HTML cells but occupies four logical columns.
Logical column verification:

1 day header + 2 laboratory columns + 1 Code Review column = 4

## Rowspan Explanation

The rowspan attribute allows a cell to extend vertically across adjacent table rows.

Example:
`<td rowspan="2">Project Workshop</td>`

This would represent an activity occupying two rows.

The existing timetable does not require vertically merged cells. Therefore, rowspan is explained but not implemented in the final webpage.

Merged cells should represent meaningful relationships within the data rather than being introduced solely for visual presentation.

## 12. Tabular Data Versus Website Layout

HTML tables are appropriate when information has meaningful relationships between rows and columns.

Examples include:

- Academic results.
- Class schedules.
- Financial reports.
- Inventory records.
- Product comparisons.

Tables should not be used to position unrelated webpage components such as navigation menus, headers, sidebars and footers.

General website structure should be defined using semantic elements such as header, nav, main, section and footer.

CSS Grid and Flexbox can be used for visual layout when CSS is permitted.

This project focuses on semantic HTML structure and browser-native presentation.

## 13. Document Structure

The webpage includes:

- HTML5 document type declaration.
- English document language.
- UTF-8 character encoding.
- Responsive viewport metadata.
- Meaningful document title.
- Main content landmark.
- Primary H1 heading.
- Two H2 section headings.
- Two named semantic sections.
- Two descriptive table captions.

![View HTML Document Structure Evidence](/screenshots/07-html-document-structure.png)

## 14. Semantic Structure Verification

The revised implementation was reviewed against the expected semantic element counts.
| Element or Attribute | Count |
|---|---|
| Table elements | 2 |
| Captions | 2 |
| Table header groups | 2 |
| Table body groups | 2 |
| Table footer groups | 1 |
| Table rows | 11 |
| Table header cells | 18 |
| Table data cells | 30 |
| Column scope attributes | 9 |
| Row scope attributes | 9 |
| Colspan attributes | 1 |
| Rowspan attributes | 0 |
| Main landmarks | 1 |
| Named table sections | 2 |

The element counts support the review of table structure and consistency.

## 15. Accessibility Review

Accessibility was considered throughout the development and revision of the project.

The accessibility review included:

- Semantic document structure.
- Meaningful heading hierarchy.
- Table captions.
- Row and column header associations.
- Logical table reading order.
- Native HTML semantics.
- Screen-reader testing.
- Keyboard accessibility.
- Mobile viewport testing.
- Browser zoom testing.
- Automated Lighthouse auditing.

Ordinary table cells are not added to the keyboard tab order because they are static data rather than interactive controls.

### Recorded Accessibility Results

| Test | Recorded Result|
|---|---|
| Desktop Lighthouse accessibility | 100/100 |
| Mobile Lighthouse accessibility | 100/100 |
| Windows Narrator testing | 10/10 passed |
| DevTools accessibility checks | 8/8 passed |
| Keyboard accessibility checks | 7/7 passed |
| Viewport and zoom testing | 8/8 passed |
| Step 4 regression testing | 10/10 passed |
| Outstanding accessibility defects | None recorded |

### Desktop Lighthouse Evidence

### Mobile Lighthouse Evidence

Detailed accessibility testing information is available in:

[ACCESSIBILITY-AUDIT.md](ACCESSIBILITY-AUDIT.md)

The recorded Lighthouse scores do not establish complete WCAG conformance.

## 16. HTML Validation

The complete revised index.html document was submitted to the FreeFormatter HTML Validator.
| Validation Information | Result |
|---|---|
| Validator | FreeFormatter HTML Validator |
| Document | index.html |
| Validation date | December 27, 2026 |
| Initial errors | 0 |
| Initial warnings | 0 |
| Final errors | 0 |
| Final warnings | 0 |
| Outstanding validation defects | None recorded |
| Final status | No reported errors or warnings |

### Validation Evidence

Detailed validation results are available in:
[FINAL-VALIDATION.md](FINAL-VALIDATION.md)

FreeFormatter was selected as an alternative validation tool because of difficulties accessing the W3C Nu HTML Checker.

These results are FreeFormatter validation results and are not represented as W3C validation results.

## 17. Regression Testing

Regression testing was performed to confirm that the revised implementation retained its expected structure, content and accessibility characteristics.
| Test ID | Verification | Result |
|---|---|---|
| REG-01 | HTML document loads correctly | Pass |
| REG-02 | Both section headings appear | Pass | 
| REG-03 | Both descriptive captions appear | Pass |
| REG-04 | All student marks remain correct | Pass |
| REG-05 | Grand total remains 711 | Pass |
| REG-06 | All five weekdays remain present | Pass |
| REG-07 | Timetable retains four logical columns | Pass |
| REG-08 | Wednesday laboratory spans two columns | Pass |
| REG-09 | Code Review remains correctly positioned | Pass |
| REG-10 | Header associations remain correct | Pass |
| REG-11 | No CSS or JavaScript added | Pass |
| REG-12 | No new accessibility issues identified | Pass |
| REG-13 | Content remains readable at 200% zoom | Pass |
| REG-14 | Written explanations match the source code | Pass |

### Final regression testing result: 14 out of 14 tests passed.

## 18. HTML-Only Compliance

The webpage was reviewed to confirm that it uses HTML for document structure and content.

The implementation does not include:

- Internal CSS.
- External CSS.
- Inline CSS.
- JavaScript.
- External JavaScript frameworks.
- Website builders.
- Obsolete table presentation attributes.

Temporary DevTools diagnostic commands used during testing are not included in the submitted HTML source code.

Markdown documentation and PNG screenshot evidence are supporting repository materials rather than webpage styling or scripting.

## 19. Project Structure

```
digihub-data-tables/
│
├── index.html
├── README.md
├── explanation.txt
├── ACCESSIBILITY-AUDIT.md
├── FINAL-VALIDATION.md
├── SUBMISSION-EVIDENCE.md
│
└── screenshots/
    ├── 01-results-table.png
    ├── 02-weekly-timetable.png
    ├── 03-complete-browser-preview.png
    ├── 04-results-table-source-code.png
    ├── 05-timetable-source-code.png
    ├── 06-freeformatter-validation.png
    ├── 07-html-document-structure.png
    │
    └── accessibility/
        ├── 01-results-table-role.png
        ├── 02-column-header-role.png
        ├── 03-row-header-role.png
        ├── 04-timetable-colspan.png
        ├── 05-mobile-viewport.png
        ├── 06-browser-zoom-200.png
        ├── 07-lighthouse-desktop.png
        └── 08-lighthouse-mobile.png
```

## 20. Project Documentation

| Document | Description |
|---|---|
| [index.html](index.html) | Complete HTML implementation |
| [explanation.txt](explanation.txt) | Comprehensive 20-section technical explanation |
| [ACCESSIBILITY-AUDIT.md](ACCESSIBILITY-AUDIT.md) | Accessibility testing and review |
| [FINAL-VALIDATION.md](FINAL-VALIDATION.md) | HTML validation and regression testing |
| [SUBMISSION-EVIDENCE.md](SUBMISSION-EVIDENCE.md) | Organized screenshot and submission evidence |
| [README.md](README.md) | Main project documentation |
| [DEPLOYMENT-REPORT.md](DEPLOYMENT-REPORT.md) | Public deployment and production verification |

## 21. Complete Screenshot Evidence

### Browser Evidence

| Evidence | Screenshot | 
|---|---|
| Student results table | ![View screenshot](/screenshots/01-results-table.png) |
| Weekly timetable | ![View screenshot](/screenshots/02-weekely-timetable.png) |
| Complete webpage | ![View screenshot](/screenshots/03-complete-browser-preview.png) |

### Source-Code Evidence

| Evidence | Screenshot |
| Student results source code | ![View screenshot](/screenshots/04a-results-table-source-code.png) |
| Weekly timetable source code | ![View screenshot](/screenshots/05a-timetable-source-code.png) |
| HTML document structure | ![View screenshot](/screenshots/07-html-document-structure.png) |

### Accessibility Evidence

| Evidence | Screenshot |
|---|---|
| Accessible table role | ![View screenshot](/screenshots/accessibility/01-results-table-role.png) |
| Column header role | ![View screenshot](/screenshots/accessibility/02-column-header-role.png) |
| Row header role | ![View screenshot](/screenshots/accessibility/03-row-header-role.png) | 
| Timetable colspan implementation | ![View screenshot](/screenshots/accessibility/04-timetable-colspan.png) |
| Mobile viewport | ![View screenshot](/screenshots/accessibility/05-mobile-viewport.png) |
| Browser zoom at 200% | ![View screenshot](/screenshots/accessibility/06-browser-zoom-200.png) |
| Desktop Lighthouse | ![View screenshot](/screenshots/accessibility/07-lighthouse-desktop.png) |
| Mobile Lighthouse | ![View screenshot](/screenshots/accessibility/08-lighthouse-mobile.png) |

### Validation Evidence

| Evidence | Screenshot | 
|---|---|
| Final FreeFormatter validation | ![View screenshot](/screenshots/06-freeformatter-validation.png) |

A total of 15 core screenshots were captured and reviewed during the evidence preparation stage.

## 22. Grading Criteria Traceability

| Grading Criterion | Available Marks | Supporting Implementation and Evidence |
|---|---|---|
| Results table | 35 | Semantic results table, student records, subject marks, individual totals, class totals and mathematical verification |
| Timetable | 30 | Five weekdays, three teaching periods, four logical columns and meaningful colspan implementation |
| Table semantics and accessibility | 25 | Semantic elements, captions, header associations, accessibility testing and audit documentation |
| Explanation and evidence | 10 | Complete written explanation, actual source code, validation report, screenshots and evidence index |
| Total available marks | 100 | Complete revised assignment materials |

This table maps the project implementation and supporting evidence to the published grading categories. It does not represent an awarded or predicted grade.

## 23. Response to Instructor Feedback

The initial submission received feedback indicating that the submission did not provide sufficient explanations, actual source code and other supporting materials.

The revised submission addresses this feedback through the following improvements.

| Feedback Area | Corrective Action |
|---|---|
| Actual source code | Complete index.html included in the repository |
| Written explanations | Comprehensive 20-section explanation.txt prepared |
| Technical implementation | Semantic table structure reviewed and documented |
| Mathematical accuracy | Student and class totals manually verified |
| Accessibility | Dedicated accessibility audit and supporting evidence |
| HTML validation | Complete validation report and screenshot |
| Screenshot evidence | Fifteen core screenshots organized and reviewed |
| Repository documentation | Comprehensive README.md prepared |
| Evidence organization | Dedicated submission evidence index created |
| Submission access | Repository and live website links provided |

The revised assignment is intended to provide a complete technical submission rather than relying exclusively on screenshots.

## 24. Challenges and Solutions

### Representing an Extended Laboratory Session

The Wednesday laboratory occupies two consecutive teaching periods.

This was represented using colspan=“2” while maintaining four logical timetable columns.

### Verifying Mathematical Accuracy

Student totals and class totals were manually calculated.

The grand total was cross-checked using both individual student totals and class subject totals.

### Establishing Accessible Header Relationships

Semantic header cells and scope attributes were used to identify meaningful relationships between table headers and their associated data cells.

### Maintaining HTML-Only Compliance

The implementation was reviewed to ensure that table structure and content were represented using native HTML without CSS or JavaScript.

### Improving Submission Documentation

The revised submission includes detailed technical explanations, accessibility documentation, validation results and organized screenshot evidence.

## 25. Learning Outcomes

Through this assignment, I developed a better understanding of:

- Semantic HTML table structure.
- The purpose of table captions.
- Table header, body and footer groups.
- The distinction between header cells and ordinary data cells.
- Accessible row and column header associations.
- The difference between colspan and rowspan.
- Logical table column consistency.
- Appropriate representation of structured information.
- Mathematical verification.
- Semantic HTML document organization.
- Screen-reader and keyboard accessibility.
- Automated accessibility testing.
- HTML validation and regression testing.
- Markdown documentation.
- Technical evidence preparation.
- GitHub repository organization.

The resubmission also reinforced the importance of providing actual source code, detailed explanations and verifiable testing evidence as part of a complete development assignment.

## 26. How to View the Project Locally

1. Open the GitHub repository.
2. Select Code.
3. Select Download ZIP.
4. Extract the downloaded project folder.
5. Open index.html in a web browser.

Alternatively, open the extracted folder in Visual Studio Code and inspect the HTML source code and supporting documentation.

No additional dependencies, installation or build process is required.

## 27. Deployment

The revised HTML Data Tables assignment has been published through GitHub Pages.

**GitHub Repository:** [https://github.com/favi-oj/digihub-data-tables/]

**Live website:** [https://favi-oj.github.io/digihub-data-tables/]

Deployment Source: Main branch, root directory

Hosting Platform: GitHub Pages

The revised implementation was reviewed through public repository verification, published source-code inspection, production HTML validation, accessibility testing and regression testing.

Detailed deployment results and supporting evidence are available in [DEPLOYMENT-REPORT.md](DEPLOYMENT-REPORT.md) .

The repository provides access to the complete HTML source code, written explanations, technical documentation and supporting evidence.

## 28. Learning Resources

- [MDN Web Docs — HTML Table Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table)
- [MDN Web Docs — HTML Table Basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
- [W3C WAI — Tables Tutorial](https://www.w3.org/WAI/tutorials/tables/)
- [WHATWG — HTML Tables](https://html.spec.whatwg.org/multipage/tables.html)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [FreeFormatter HTML Validator](https://www.freeformatter.com/html-validator.html)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

## 29. Project Limitations

The project is a static educational HTML implementation.

The student results are manually calculated and are not connected to a database or automated calculation system.

The timetable represents a fixed weekly schedule.

Rowspan is explained in the technical documentation but is not implemented because the existing timetable does not require vertically merged cells.

FreeFormatter was used as an alternative HTML validation tool.

Automated accessibility scores do not establish complete WCAG conformance.

The documented testing results relate to the revised local implementation. Final public deployment verification is a separate activity.

## 30. Complete Website Preview

## 31. Conclusion

This project demonstrates the appropriate use of semantic HTML tables to represent academic results and scheduling information.

The student results table contains verified mathematical calculations, meaningful header associations and summary information.

The weekly timetable demonstrates consistent logical columns and appropriate use of colspan.

The revised submission includes actual HTML source code, comprehensive written explanations, accessibility documentation, HTML validation results and organized screenshot evidence.

These materials address the instructor’s feedback and demonstrate the practical and theoretical knowledge developed throughout the assignment.


### Developed by Faviodolor

### DigiHub Tech Solution — HTML Data Tables Assignment

Revised submission prepared for instructor assessment.


