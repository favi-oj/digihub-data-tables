# HTML Data Tables — Accessibility Audit

# 1. Project Information

Project: DigiHub HTML Data Tables
Document: index.html
Components: Student Results Table and Weekly Timetable
Audit scope: Semantic HTML, table accessibility, keyboard navigation and automated accessibility testing.

## 2. Semantic Table Structure

The student results table uses table, caption, thead, tbody, tfoot, tr, th and td elements to represent student marks and class totals.
The weekly timetable uses table, caption, thead, tbody, tr, th and td elements to represent the relationships between weekdays, teaching periods and scheduled subjects.
Both tables use meaningful captions and explicit row and column header associations.

## 3. Header Associations

The scope=“col” attribute identifies column headers, while scope=“row” identifies row headers.
The Wednesday Web Development Lab uses colspan=“2” to represent a continuous two-hour teaching session.

Rowspan is not used in the current schedule because vertically merged cells are not required by the existing data.
## 4. Document Accessibility 

- The document is designed to include:
- HTML5 document structure.
- English language declaration.
- Meaningful page title.
- Main content landmark.
- Logical heading hierarchy.
- Descriptive table captions.
- Semantic table header cells.
- Explicit row and column header associations.
- Meaningful merged cells.

## 5. Chrome DevTools Accessibility Inspection

Insert the actual accessibility inspection results.

## 6. Screen Reader Testing

Insert the completed screen-reader test matrix and identify the screen reader used.

## 7. Keyboard Accessibility

Record the actual keyboard navigation results.

## 8. Mobile and Viewport Testing

Insert the completed viewport and browser zoom test results.

## 9. Lighthouse Accessibility Results

Insert the actual baseline and final desktop and mobile accessibility scores.

## 10. Accessibility Defect Register

Record identified defects, corrective actions and retest results.

## 11. Technology Compliance

Record whether CSS is permitted by the assignment instructions and the outcome of the HTML source-code inspection.

## 12. Accessibility Limitations

Automated accessibility testing does not establish complete WCAG conformance. Screen-reader behaviour may vary across assistive technologies and browser configurations.

## 13. Conclusion

The project uses native HTML table semantics to represent structured academic results and scheduling information.

The final accessibility assessment is supported by the documented inspection results, manual testing and automated Lighthouse evidence. Any remaining limitations are recorded in this report.

