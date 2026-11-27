# FormFiller — Design Spec

Personal macOS app for filling PDF forms downloaded from the web, then saving them to send in. Single user (Ghost). Not for distribution.

## Scope

**In:**
- PDFs with real AcroForm fields (the common case).
- Detecting XFA forms and warning about them.

**Out:**
- Scanned forms and OCR.
- Creating or designing forms.
- Digital (cryptographic) signatures.
- Running form JavaScript.
- Rendering XFA.

**Deferred (v2):**
- Flat PDFs with no fields (line/box detection from vector content).
- Click-to-place text boxes.

## Goals

### 1. Recognize fields accurately

Read the AcroForm field tree directly with CoreGraphics (`CGPDFDocument`) instead of relying on PDFKit's view of it. The reader must handle:

- **Nested fields.** Full names are joined with `.` (e.g. `applicant.first`).
- **Inherited attributes.** `FT`, `Ff`, `DA`, `Opt`, `MaxLen` can come from parent fields. `DA` can also come from the AcroForm-level `/DA`.
- **Merged field/widget dictionaries and separate widget kids.**
- **Radio groups and checkboxes.** Export ("on") values come from each widget's `/AP /N` keys other than `Off`.
- **Orphan widgets.** These are widgets that aren't listed in any page's `/Annots` but have `/P`. PDFKit doesn't show them, so the app creates a PDFKit widget for each one.
- **Fill order.** Fields are ordered by page, then top-to-bottom, then left-to-right. Widgets whose tops are within 4 pt of each other count as the same row.

### 2. Input type matches the expected value

The field kind and flags pick the editor:

| Field | Editor |
|---|---|
| Text | text field |
| Multiline text | text area |
| Comb text | fixed-length text field (`MaxLen`) |
| Checkbox | toggle |
| Radio group | segmented control or picker |
| Combo or list choice | picker; editable combo also allows free text |
| Read-only field | shown, but not editable |

Formats come from the `/AA /F` (format) and `/AA /K` (keystroke) JavaScript strings. These are parsed as text and never executed:

| Function | Value format |
|---|---|
| `AFNumber_Format` | number (decimals, separator style, currency) |
| `AFPercent_Format` | percent |
| `AFDate_FormatEx(pattern)` | date with that pattern |
| `AFDate_Format(n)` | date, using the standard table below |
| `AFTime_Format(n)` | time, using the standard table below |
| `AFSpecial_Format(0…3)` | ZIP, ZIP+4, phone, SSN |
| `AFSpecial_KeystrokeEx(mask)` | the given mask |

How input is handled:

- **Pasted or typed input is normalized** to the field's format, or rejected with an inline message. It is never silently mangled.
- **Dates** are entered with a date picker or typed text, and parsed with the field's pattern.
- **Stored value (`/V`):**
  - Number and percent fields store the canonical decimal rounded to the field's decimals, e.g. `1234.50` or `0.155`. This is what Acrobat's format scripts expect.
  - All other formats store the display-formatted string.
  - The appearance PDFKit generates therefore shows numbers without a currency symbol. This is an accepted limitation for v1.

**Standard tables:**

- **`AFDate_Format(n)`, for n = 0–13:**
  `m/d`, `m/d/yy`, `mm/dd/yy`, `mm/yy`, `d-mmm`, `d-mmm-yy`, `dd-mmm-yy`, `yy-mm-dd`, `mmm-yy`, `mmmm-yy`, `mmm d, yyyy`, `mmmm d, yyyy`, `m/d/yy h:MM tt`, `m/d/yy HH:MM`
- **`AFTime_Format(n)`, for n = 0–3:**
  `HH:MM`, `h:MM tt`, `HH:MM:ss`, `h:MM:ss tt`
- **`AFNumber_Format` separator style:**
  - 0 → `1,234.56`
  - 1 → `1234.56`
  - 2 → `1.234,56`
  - 3 → `1234,56`

### 3. Font size matches the document

**Document body size:** the most common font size among the PDF's own text, weighted by character count and rounded to 0.5 pt. It is sampled across all pages with PDFKit.

**Size per field:**

```
base = bodySize ?? DA size (if > 0) ?? 10
size = clamp(base, min: 6, max: widgetHeight × 0.7)
```

- The height cap doesn't apply to multiline fields; their maximum is `base`.
- **Shrink only on overflow.** For single-line and comb fields, if the value is wider than the widget width minus 4 pt, reduce the size in 0.5 pt steps down to 6 pt. Below 6 pt the text is left to clip, and the editor shows a "doesn't fit" warning.

**Font family:**

| DA font | Font used |
|---|---|
| `Helv` | Helvetica |
| `TiRo` | Times-Roman |
| `Cour` | Courier |
| anything else | Helvetica |

The resolved size and font are written into the field's `DA` (via PDFKit `annotation.font`), so other viewers show the same size.

### XFA

| Form type | What the app does |
|---|---|
| XFA-only (`/XFA` present, no AcroForm fields) | Blocking banner: "This is an XFA form. Only Adobe Acrobat/Reader can fill it." Nothing is editable. |
| Hybrid (`/XFA` present, AcroForm fields too) | Persistent warning: "This form also contains XFA data. Recipients using Adobe Acrobat may not see your entries." Filling is allowed. |

## UX

- One window per document.
- `PDFView` on the left. Field inspector sidebar on the right: fields in fill order, each with its typed editor.
- Clicking a widget in the page selects that field in the sidebar and focuses its editor. PDFKit's in-place widget editing is disabled, so validation can't be bypassed.
- Tab and Shift-Tab move through fields in fill order.
- Save is always "Save As…". The suggested name is `<original>-filled.pdf`, and the app never overwrites the downloaded original.

## Platform

- macOS 14+.
- Swift 5.10+ (Xcode 15.3+), SwiftUI + AppKit (PDFKit, CoreGraphics).
- No third-party dependencies, no network access.
