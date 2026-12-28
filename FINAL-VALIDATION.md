
# HTML Data Tables — Final Validation Report

## 1. Project Information

- Project: DigiHub HTML Data Tables
- Document: index.html
- Submission: Revised assignment
- Validation date: 2026-12-27
- Validator: FreeFormatter HTML Validator
- Validation URL: https://www.freeformatter.com/html-validator.html
- Method: Complete local HTML source-code submission

## 2. Validation Objective

The objective is to assess the HTML syntax and structural correctness of the complete student results and weekly timetable document.

## 3. Validation Results

| Document | Stage | Errors | Warnings |
|---|---|---|---|
| index.html | Initial | 0 | 0 |
| index.html | Final | 0 | 0 |

Final status: No errors reported by FreeFormatter.

Warning notes: No additional notes recorded.

## 4. Validation Defect Register

No defects entered in the validation register.

## 5. Regression Testing

| ID | Test | Result |
|---|---|---|
| REG-01 | HTML document loads correctly | Pass |
| REG-02 | Both section headings appear | Pass |
| REG-03 | Both descriptive captions appear | Pass |
| REG-04 | All student marks remain correct | Pass |
| REG-05 | Grand total remains 711 | Pass |
| REG-06 | All five weekdays remain present | Pass |
| REG-07 | Timetable retains four logical columns | Pass |
| REG-08 | Wednesday laboratory spans two columns | Pass |
| REG-09 | Code Review remains in the correct column | Pass |
| REG-10 | Row and column header associations remain correct | Pass |
| REG-11 | No CSS or JavaScript added | Pass |
| REG-12 | No new accessibility issues identified | Pass |
| REG-13 | Content remains readable at 200% zoom | Pass |
| REG-14 | Written explanations match the final source code | Pass |

Regression tests passed: 14/14.

## 6. Expected Semantic Structure

- Two data tables and two descriptive captions.
- Two table header groups and two table body groups.
- One table footer for the student results.
- Nine column headers and nine row headers with scope attributes.
- One colspan="2" attribute for the Wednesday laboratory session.
- Grand total of student marks: 711.
- Weekly timetable: 14 scheduled sessions and 15 teaching hours.

## 7. Supporting Evidence

Expected final evidence: [FreeFormatter validation screenshot](screenshots/06-freeformatter-validation.png).

Related accessibility documentation: [Accessibility Audit](ACCESSIBILITY-AUDIT.md).

## 8. Validation Limitations

FreeFormatter was selected as an alternative HTML validation tool because of previous difficulties accessing the W3C Nu HTML Checker. Its results should not be represented as W3C validation results. HTML validation does not establish complete accessibility, mathematical accuracy or assignment compliance.

This report covers the local source-code revision. Public deployment verification will be completed separately.

## 9. Conclusion

The final local HTML source returned no reported errors in FreeFormatter. The regression testing results and any remaining limitations are documented above.