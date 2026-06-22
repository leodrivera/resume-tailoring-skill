---
name: docx-generation-reference
schema_version: 1
description: Complete python-docx code reference for resume DOCX generation. Authoritative helper functions, OOXML patterns, and document structure for a clean, ATS-friendly one-page layout.
---

# DOCX Generation Reference

Derived from an audited resume (paragraph-by-paragraph review). Replace the example name, LinkedIn URL, contact details, and city in the snippets with the user's actual values from the resume library before generating.

All numeric values (fonts, margins, colors, spacing) and layout order are inlined below — this file is self-contained.

---

## 0. Environment

Skill-local venv. `<skill_dir>` = base directory announced by the Skill tool at load time (e.g. `~/.claude/skills/resume-tailoring`). Do not resolve from the repo path.

```bash
# Run:
<skill_dir>/.venv/bin/python script.py

# Bootstrap if missing:
uv venv <skill_dir>/.venv --seed
<skill_dir>/.venv/bin/pip install python-docx
```

Resume library: `./resumes/` (project-relative; see SKILL.md Phase 0).

---

## 1. Imports

```python
from docx import Document
from docx.shared import Pt, Inches, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.oxml.ns import qn
from docx.oxml import OxmlElement
from docx.opc.constants import RELATIONSHIP_TYPE as RT
```

---

## 2. Document setup

```python
doc = Document()
section = doc.sections[0]
section.top_margin    = Inches(1.0)   # NOT 0.6
section.bottom_margin = Inches(0.7)
section.left_margin   = Inches(0.7)   # NOT 0.75
section.right_margin  = Inches(0.7)
style = doc.styles['Normal']
style.font.name = 'Calibri'
style.font.size = Pt(10.5)
```

---

## 3. set_font helper

```python
def set_font(run, name="Calibri", size=10.5, bold=False, italic=False, color=None):
    run.font.name = name
    run.font.size = Pt(size)
    run.font.bold = bold
    run.font.italic = italic
    if color:
        run.font.color.rgb = RGBColor(*color)
```

---

## 4. Header — Name + Contact

```python
# Name: size 20, bold, centered, color #1F497D
# sb=8, sa=2, ls=Pt(13)
p_name = doc.add_paragraph()
p_name.alignment = WD_ALIGN_PARAGRAPH.CENTER
p_name.paragraph_format.space_before = Pt(8)
p_name.paragraph_format.space_after = Pt(2)
p_name.paragraph_format.line_spacing = Pt(13)
r = p_name.add_run("{Full Name}")
set_font(r, size=20, bold=True, color=(31, 73, 125))

# Contact: grey 505050, size 9.5, centered — ALL on ONE line
# sb=0, sa=4
# Format: "City  |  linkedin  |  email  |  phone"
# LinkedIn MUST be real OOXML hyperlink
p_contact = doc.add_paragraph()
p_contact.alignment = WD_ALIGN_PARAGRAPH.CENTER
p_contact.paragraph_format.space_before = Pt(0)
p_contact.paragraph_format.space_after = Pt(4)
p_contact.paragraph_format.line_spacing = Pt(13)

r = p_contact.add_run("{City, Country}  |  ")
set_font(r, size=9.5, color=(80, 80, 80))

add_hyperlink(p_contact, "{linkedin.com/in/handle}",
              "https://www.linkedin.com/in/{handle}",
              size=9.5, color=(80, 80, 80))

r2 = p_contact.add_run("  |  {email}  |  {phone}")
set_font(r2, size=9.5, color=(80, 80, 80))
```

---

## 5. Clickable hyperlink helper — MANDATORY for URLs

```python
def add_hyperlink(paragraph, display_text, url, size=9.5, color=(80, 80, 80)):
    """Real OOXML hyperlink styled to match surrounding text — no blue/underline."""
    part = paragraph.part
    r_id = part.relate_to(url, RT.HYPERLINK, is_external=True)

    hyperlink = OxmlElement('w:hyperlink')
    hyperlink.set(qn('r:id'), r_id)

    run = OxmlElement('w:r')
    rPr = OxmlElement('w:rPr')

    rFonts = OxmlElement('w:rFonts')
    rFonts.set(qn('w:ascii'), 'Calibri')
    rFonts.set(qn('w:hAnsi'), 'Calibri')
    rPr.append(rFonts)

    sz = OxmlElement('w:sz')
    sz.set(qn('w:val'), str(int(size * 2)))   # half-points
    rPr.append(sz)

    szCs = OxmlElement('w:szCs')
    szCs.set(qn('w:val'), str(int(size * 2)))
    rPr.append(szCs)

    color_elem = OxmlElement('w:color')
    color_elem.set(qn('w:val'), '{:02x}{:02x}{:02x}'.format(*color))
    rPr.append(color_elem)

    u = OxmlElement('w:u')
    u.set(qn('w:val'), 'none')           # strip default underline
    rPr.append(u)

    run.append(rPr)
    t = OxmlElement('w:t')
    t.text = display_text
    run.append(t)

    hyperlink.append(run)
    paragraph._p.append(hyperlink)
    return hyperlink

# CRITICAL: Do NOT use rStyle=Hyperlink — overrides to Word's blue/underline.
# CRITICAL: Plain text URLs are NEVER clickable in Word. Always use add_hyperlink().
```

---

## 6. Section separator (horizontal rule)

Section separators are EMPTY paragraphs with a bottom border — placed BETWEEN sections
(after the last item of a section, before the next section heading).
Do NOT add rules after headings.

```python
def add_section_separator(doc):
    p = doc.add_paragraph()
    p.paragraph_format.space_before = Pt(2)
    p.paragraph_format.space_after = Pt(2)
    pPr = p._p.get_or_add_pPr()
    pBdr = OxmlElement('w:pBdr')
    bottom = OxmlElement('w:bottom')
    bottom.set(qn('w:val'), 'single')
    bottom.set(qn('w:sz'), '6')
    bottom.set(qn('w:space'), '1')
    bottom.set(qn('w:color'), '999999')
    pBdr.append(bottom)
    pPr.append(pBdr)
```

---

## 7. Section headings

```python
def add_section_heading(doc, text):
    p = doc.add_paragraph()
    p.paragraph_format.space_before = Pt(6)   # NOT 10
    p.paragraph_format.space_after = Pt(2)    # NOT 3
    p.paragraph_format.line_spacing = Pt(13)
    run = p.add_run(text)                      # NOT uppercased
    set_font(run, size=11.5, bold=True, color=(31, 73, 125))
```

---

## 8. Role header

Line 1: `Company — Title` combined on ONE line (not title alone).
Line 2: dates only (no company).
Line 3 (optional): role context.

```python
def add_role_header(doc, company, title, dates, role_desc=None, first_in_section=False):
    # Line 1: "Company — Title"
    sb1 = Pt(2) if first_in_section else Pt(6)
    p = doc.add_paragraph()
    p.paragraph_format.space_before = sb1
    p.paragraph_format.space_after = Pt(0)
    p.paragraph_format.line_spacing = Pt(13)
    p.paragraph_format.keep_with_next = True
    run = p.add_run(f"{company} — {title}")
    set_font(run, size=11.0, bold=True)    # NOT 11.5

    # Line 2: dates
    sa2 = Pt(3) if not role_desc else Pt(2)
    p2 = doc.add_paragraph()
    p2.paragraph_format.space_before = Pt(0)
    p2.paragraph_format.space_after = sa2
    p2.paragraph_format.line_spacing = Pt(13)
    p2.paragraph_format.keep_with_next = True
    r_dates = p2.add_run(dates)
    set_font(r_dates, size=10.0, italic=True, color=(80, 80, 80))

    # Line 3 (optional): role context
    if role_desc:
        p3 = doc.add_paragraph()
        p3.paragraph_format.space_before = Pt(0)
        p3.paragraph_format.space_after = Pt(3)
        p3.paragraph_format.line_spacing = Pt(13)
        p3.paragraph_format.keep_with_next = True   # stick to first bullet
        r = p3.add_run(role_desc)
        set_font(r, size=10.0, italic=True, color=(80, 80, 80))
```

**Why `keep_with_next` on every role-header line:** prevents an orphaned role header at the bottom of a page (company + dates + description on page N, all bullets pushed to page N+1). All three header paragraphs are tagged so Word treats them as a unit anchored to the first bullet of the role.

---

## 9. Bullets

Accepts inline markdown bold (`**text**`) — each `**...**` span renders as a Word bold run. Use to emphasize key metrics, scale indicators, percentages, or named systems. Same input string also writes to the `.md` output, keeping markdown and DOCX bolding in sync.

```python
import re

_BOLD_RE = re.compile(r'(\*\*[^*]+\*\*)')

def add_bullet(doc, text):
    p = doc.add_paragraph(style='List Bullet')
    p.paragraph_format.space_before = Pt(0)
    p.paragraph_format.space_after = Pt(2)
    p.paragraph_format.left_indent = Inches(0.2)
    p.paragraph_format.line_spacing = Pt(13)
    for part in _BOLD_RE.split(text):
        if not part:
            continue
        if part.startswith('**') and part.endswith('**'):
            run = p.add_run(part[2:-2])
            set_font(run, size=10.5, bold=True)
        else:
            run = p.add_run(part)
            set_font(run, size=10.5)
    return p
```

---

## 10. Skill rows

Label (category name + colon) bold. Value normal weight. Two runs.

```python
def add_skill_row(doc, label, value):
    p = doc.add_paragraph()
    p.paragraph_format.space_before = Pt(0)
    p.paragraph_format.space_after = Pt(2)
    p.paragraph_format.line_spacing = Pt(13)
    r1 = p.add_run(f"{label}:")
    set_font(r1, size=10.5, bold=True)
    r2 = p.add_run(f" {value}")
    set_font(r2, size=10.5, bold=False)
```

---

## 11. Body paragraphs (summary etc.)

Accepts inline markdown bold (`**text**`) same as `add_bullet()` — reuses `_BOLD_RE` from section 9.

```python
def add_body_paragraph(doc, text):
    p = doc.add_paragraph()
    p.paragraph_format.space_before = Pt(0)
    p.paragraph_format.space_after = Pt(4)
    p.paragraph_format.line_spacing = Pt(13)
    for part in _BOLD_RE.split(text):
        if not part:
            continue
        if part.startswith('**') and part.endswith('**'):
            run = p.add_run(part[2:-2])
            set_font(run, size=10.5, bold=True)
        else:
            run = p.add_run(part)
            set_font(run, size=10.5)
```

---

## 12. Education lines

Institution name bold. Rest (degree, dates) normal weight. Two runs.

```python
def add_education_line(doc, institution, rest):
    # rest = " — Degree  |  Level  |  Dates"
    p = doc.add_paragraph()
    p.paragraph_format.space_before = Pt(0)
    p.paragraph_format.space_after = Pt(2)
    p.paragraph_format.line_spacing = Pt(13)
    r1 = p.add_run(institution)
    set_font(r1, size=10.5, bold=True)
    r2 = p.add_run(rest)
    set_font(r2, size=10.5, bold=False)
```

---

## 13. Document structure order

```
Name paragraph
Contact paragraph
add_section_separator()
add_section_heading("Professional Summary")
Summary paragraph
add_section_separator()
add_section_heading("Skills")
skill rows...
add_section_separator()
add_section_heading("Professional Experience")
role headers + bullets...
add_section_separator()
add_section_heading("Education")
education lines...
```
