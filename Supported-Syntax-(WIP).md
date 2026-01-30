| id | syntax | props | description | customed |
|---|---|---|---|---|
| alert | `> [!TYPE]` or `> [!TYPE]#id` | variant, title, internalLinkId, children | GitHub-style alerts (NOTE, TIP, IMPORTANT, WARNING, CAUTION) | n |
| heading | `#`, `##`, `###`, etc. | level, id, text, children | Standard markdown headings with auto-generated IDs | n |
| iframe | `@![title](source)` | title, source | YouTube/CodePen/一般 iframe | y |
| external_link | `[display](target)` | display, target | 標準連結 | n |
| external_link_tab | `@[display](target)` | display, target | 連結+開新分頁 | y |
| external_link_title | `[display][[title]](target)` | display, title, target | 連結+title | y |
| external_link_tab_title | `@[display][[title]](target)` | display, title, target | 連結+開新分頁+title | y |
| image | `![alt](source)` | alt, source | 標準圖片 | n |
| image_link | `![alt](source)((target))` | alt, source, target | 圖片+連結 | y |
| image_display | `![alt][[display]](source)` | alt, display, source | 圖片+圖說文字 | y |
| image_display_link | `![alt][[display]](source)((target))` | alt, display, source, target | 圖片+圖說文字+連結 | y |
| internal_link | `[display]<target>` | display, target | 頁內連結 | y |
| internal_link_title | `[display][[title]]<target>` | display, title, target | 頁內連結+title | y |
| math | `$...$`, `\(...\)`, `\l...\l` (LaTeX) or `` `...` ``, `\a...\a` (AsciiMath) | math, typed, mathMl, svg | Inline math expressions | n |

**Notes:**
- **customed**: Indicates whether the syntax is a SeeMark-specific extension
    - `n` = Standard markdown/GitHub syntax that works in other markdown parsers
    - `y` = Custom SeeMark syntax with extended functionality (won't work in standard markdown parsers)

Even standard markdown syntax (marked `n`) is enhanced by SeeMark with position tracking and React component rendering.

- **position tracking**:
  - All supported syntax listed in the table (including standard GitHub markdown syntax) will include position information in the rendered components.
  - The `position` prop (with `start` and `end` properties) indicates the character position of the syntax element in the original markdown source.
  - This applies to both custom SeeMark syntax and standard markdown elements like headings, images, and links.

- **alert**:
  - Supports GitHub-style blockquote alerts with five variants: NOTE, TIP, IMPORTANT, WARNING, CAUTION.
  - Syntax: `> [!TYPE]` where TYPE is one of the variants (case-insensitive).
  - Optional internal linking: `> [!TYPE]#id` creates a backlink to `#id-source`.
  - Example: `> [!NOTE]` or `> [!WARNING]#my-warning`

- **heading**:
  - All standard markdown headings (`#` through `######`) are converted to custom components.
  - IDs are auto-generated from the heading text using slugification.
  - Duplicate heading texts get numbered suffixes (e.g., `my-heading`, `my-heading-1`).

- **iframe**:
  - We don't support GitHub since it doesn't have official embed support.
  - The syntax automatically detects YouTube and CodePen URLs and renders them with Youtube/CodePen custom components. For other URLs, a standard iframe is rendered. You can supply your own custom components for YouTube, CodePen, and iframe rendering by passing them to seemark's `createMarkdownToReactParser` function as shown in the usage example below.

```js
createMarkdownToReactParser({
  options: {...},
  components: { youtube: YouTubeComponent, codepen: CodePenComponent, iframe: IframeComponent },
});
```

- **math**:
  - LaTeX delimiters: `$...$` (dollar), `\(...)` (bracket), or `\l...\l` (latex)
  - AsciiMath delimiters: `` `...` `` (grave accent) or `\a...\a` (asciimath)
  - Rendered as MathML (for screen readers) and SVG (for visual display).
  - Example: `$E = mc^2$` or `` `x^2 + y^2 = r^2` ``
