# Complete Markdown Cheatsheet

A comprehensive reference covering standard CommonMark syntax and GitHub Flavored Markdown (GFM) extensions, complete with compact examples for each element.

---

## 1. Headings

Use `#` symbols for headings (levels 1 through 6). Always leave a space after `#`.

**Syntax:**
```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

Alternative H1
==============

Alternative H2
--------------
```

---

## 2. Text Formatting & Emphasis

Style inline text using asterisks, underscores, tildes, or HTML tags.

**Syntax:**
```markdown
*Italic text* or _Italic text_
**Bold text** or __Bold text__
***Bold and italic*** or ___Bold and italic___
~~Strikethrough text~~
<u>Underlined text (HTML)</u>
<mark>Highlighted text (HTML)</mark>
H<sub>2</sub>O (Subscript)
X<sup>2</sup> (Superscript)
```

**Rendered:**
*Italic text* | **Bold text** | ***Bold and italic*** | ~~Strikethrough text~~

---

## 3. Paragraphs & Line Breaks

Separate paragraphs with a blank line. End a line with two or more spaces (or `<br>`) for a line break.

**Syntax:**
```markdown
This is the first paragraph.

This is the second paragraph.  
This line appears right below the previous line.
```

---

## 4. Blockquotes

Prefix lines with `>` to create quotes. Nest blockquotes using `>>`.

**Syntax:**
```markdown
> This is a single-level blockquote.
>
> > This is a nested blockquote inside the first one.
```

**Rendered:**
> This is a single-level blockquote.
>
> > This is a nested blockquote inside the first one.

---

## 5. Lists

### Unordered Lists
Use `-`, `*`, or `+` followed by a space. Indent by 2–4 spaces for nested items.

**Syntax:**
```markdown
- Item 1
- Item 2
  - Nested Item 2a
  - Nested Item 2b
- Item 3
```

### Ordered Lists
Use numbers followed by a period. Markdown automatically increments sequential numbers.

**Syntax:**
```markdown
1. First step
2. Second step
   1. Sub-step A
   2. Sub-step B
3. Third step
```

### Task Lists (GFM)
Create interactive checkboxes using `- [ ]` and `- [x]`.

**Syntax:**
```markdown
- [x] Design system architecture
- [x] Implement core agent loop
- [ ] Write unit tests
```

**Rendered:**
- [x] Design system architecture
- [x] Implement core agent loop
- [ ] Write unit tests

---

## 6. Code & Syntax Highlighting

### Inline Code
Wrap short code snippets or commands in single backticks `` ` ``.

**Syntax:**
```markdown
Run `mvn clean install` to build the project.
```

**Rendered:**
Run `mvn clean install` to build the project.

### Fenced Code Blocks
Wrap multi-line code in triple backticks ```` ``` ```` and specify the language name for syntax highlighting.

**Syntax:**
````markdown
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Markdown!");
    }
}
```
````

**Rendered:**
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Markdown!");
    }
}
```

---

## 7. Links

### Inline & Title Links
**Syntax:**
```markdown
[Example Link](https://example.com)
[Link with Tooltip](https://example.com "Hover tooltip text")
```

### Reference-Style Links
Keep prose clean by defining URLs at the bottom of the document.

**Syntax:**
```markdown
Read the [Official Documentation][docs-ref] for details.

[docs-ref]: https://example.com/docs "Documentation"
```

### Automatic Links & Email
**Syntax:**
```markdown
<https://example.com>
<user@example.com>
```

### Heading Anchor Links
Link to headings within the same file using lowercase text and hyphens for spaces.

**Syntax:**
```markdown
[Jump to Tables](#8-tables)
```

---

## 8. Images

Images follow the same syntax as links, prefixed with an exclamation mark `!`.

**Syntax:**
```markdown
![Alt text description](path/to/image.png "Optional image title")

[![Clickable Image Alt](badge.png)](https://example.com)
```

---

## 9. Tables (GFM)

Use pipes `|` and hyphens `-` to build tables. Use colons `:` in the header separator row to control alignment.

**Syntax:**
```markdown
| Feature | Left Aligned | Center Aligned | Right Aligned |
| :--- | :--- | :---: | ---: |
| Java Version | Java 17 | LTS | 2021 |
| Java Version | Java 21 | LTS | 2023 |
| Java Version | Java 25 | LTS | 2025 |
```

**Rendered:**
| Feature | Left Aligned | Center Aligned | Right Aligned |
| :--- | :--- | :---: | ---: |
| Java Version | Java 17 | LTS | 2021 |
| Java Version | Java 21 | LTS | 2023 |
| Java Version | Java 25 | LTS | 2025 |

---

## 10. Horizontal Rules (Dividers)

Place three or more hyphens `---`, asterisks `***`, or underscores `___` on a line by themselves.

**Syntax:**
```markdown
---
***
___
```

---

## 11. Escaping Special Characters

Prefix Markdown formatting characters with a backslash `\` to display them literally.

**Syntax:**
```markdown
\*Not italic\*
\# Not a heading
\[Not a link\]
```

**Rendered:**
\*Not italic\* | \# Not a heading | \[Not a link\]

---

## 12. Footnotes (GFM)

Add academic-style footnotes using `[^label]`.

**Syntax:**
```markdown
Markdown was created by John Gruber in 2004.[^1]

[^1]: John Gruber collaborated with Aaron Swartz on the syntax.
```

**Rendered:**
Markdown was created by John Gruber in 2004.[^1]

[^1]: John Gruber collaborated with Aaron Swartz on the syntax.

---

## 13. GitHub Alerts / Callouts (GFM)

Highlight key information blocks in GitHub-flavored renderers.

**Syntax:**
```markdown
> [!NOTE]
> Useful information that users should know.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

---

## 14. Collapsible Sections & Diagrams

### Collapsible Toggle (HTML `<details>`)
**Syntax:**
```markdown
<details>
<summary>Click to expand hidden details</summary>

Here is the hidden content inside the toggle block.
</details>
```

**Rendered:**
<details>
<summary>Click to expand hidden details</summary>

Here is the hidden content inside the toggle block.
</details>

### Mermaid Diagrams (Supported in GitHub, GitLab, Notion, etc.)
**Syntax:**
````markdown
```mermaid
flowchart LR
    A[User Prompt] --> B{LLM Decision}
    B -->|Call Tool| C[Execute Java Method]
    C --> B
    B -->|Final Answer| D[Output Response]
```
````

---

## 15. Mathematical Equations (LaTeX / MathJax)

Supported by GitHub, Jupyter, Obsidian, and many Markdown engines.

**Syntax:**
```markdown
Inline math: $E = mc^2$

Block math:
$$
\sum_{i=1}^{n} i = rac{n(n+1)}{2}
$$
```
