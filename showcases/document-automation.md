# Contract Studio: Property Document Automation

**Document workflow · Browser app, PDF generation, private record log**

[Public showcase](https://github.com/DadoCode/tenancy-contract-generator)

## The problem

A letting agency makes the same few documents every day: tenancy agreements, management agreements and invoices. Each starts as details copied from an email into a Word file. The mistakes are quiet ones: a deposit above the legal limit, an amount in figures that disagrees with the amount in words, a missing signature block for a second tenant, an invoice number used twice, and no record of what was sent or when.

## What I built

A private one-page tool with four tabs: **Tenancy**, **Management**, **Invoice** and **Records**.

- **Checks before creation.** Each fact is typed once and checked as it is entered, including the legal deposit cap. A document that fails a check is not produced, and the page says exactly what to fix.
- **The agency's own wording, untouched.** Only the blanks change. Amounts are written in words from the figures so they cannot disagree.
- **Invoices that build live.** The invoice form sits beside a live preview of the finished page. The preview and the PDF are drawn from the same layout, so they cannot differ. Any number of charges, each with a price, a quantity and a total, and every heading and block is optional so the same form covers an unusual invoice.
- **Numbers you can trust.** Each invoice number is taken and saved in one step, so two invoices made at once never share a number, and a voided number is never reused.
- **A private record.** Every document made is logged (details only, never the PDFs) and searchable. A past agreement can be opened again to change one detail and re-issue it, and an invoice can be re-downloaded or copied forward a month.
- **PDF output.** Branded, consistent, with no loose editable file.

## Design decisions

- Refuse rather than warn: fixing the form is quicker than finding the mistake after signature.
- Details only in the log: any document can be made again exactly, so nothing needs storing.
- One page, one button: as few steps as possible for the person using it.
- Private by default: a login in front of everything, and payment details kept out of the code.

## Quality

70 automated tests cover the checks, the amounts in words, the filling of every blank, the layout of each PDF, invoice numbering (including many invoices made at the same moment), the record log and the access control.

## Demonstration and disclosure

The public showcase uses a fictional agency and invented sample wording; the real agreements are not shown, and the showcase does not include the code. This is a working tool for one agency, not a legal compliance product or a substitute for legal review.

## My contribution

I owned the product end to end: the brief, the business and legal rules, the design of the forms and documents, the testing and the deployment. The code was written with an AI coding assistant (Claude) under my direction: I set the architecture, reviewed and corrected the output, and sent work back until it matched the documents the agency already used.
