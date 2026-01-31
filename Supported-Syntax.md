| id | syntax | props (besides position-tracking props) | description | custom |
|---|---|---|---|---|
| alert | `> [!TYPE]` or `> [!TYPE]#id` | variant (NOTE, TIP, IMPORTANT, WARNING, CAUTION), title, internalLinkId, children | GitHub-style alerts | n |
| external_link_tab | `@[display](target)` | display, target | Link (opens in new tab) | y |
| external_link_title | `[display][[title]](target)` | display, title, target | Link + title | y |
| external_link_tab_title | `@[display][[title]](target)` | display, title, target | Link (opens in new tab) + title | y |
| heading | `#`, `##`, `###`, etc. | level, id, text, children | Standard markdown headings with auto-generated IDs | n |
| iframe | `@![title](source)` | title, source | YouTube/CodePen/general iframe | y |
| image | `![alt](source)` | alt, source | Standard image | n |
| image_link | `![alt](source)((target))` | alt, source, target | Image + link | y |
| image_display | `![alt][[display]](source)` | alt, display, source | Image + caption | y |
| image_display_link | `![alt][[display]](source)((target))` | alt, display, source, target | Image + caption + link | y |
| internal_link | `[display]<target>` | display, target | Internal link (in-page anchor link) | y |
| internal_link_title | `[display][[title]]<target>` | display, title, target | Internal link (in-page anchor link) + title | y |
| math | `$...$`, `\(...\)`, `\l...\l` (LaTeX) or `` `...` ``, `\a...\a` (AsciiMath) | math, typed (latex, asciimath), mathMl, svg | Inline math expressions | n |

**Notes:**
- **custom** column in above table: Indicates whether the syntax is a SeeMark-specific extension.
    - `n` = Standard markdown/GitHub syntax that works in other markdown parsers
    - `y` = Custom SeeMark syntax with extended functionality (won't work in standard markdown parsers)

- **position tracking**:
  - All supported syntax listed in the table (including standard GitHub markdown syntax) will include position information in the rendered components.
  - The `position` prop (with `start` and `end` properties) indicates the character position of the syntax element in the original markdown source.

- Standard markdown syntax not listed in above table is still supported and will be included in the final output, though without the enhanced SeeMark features like custom component wrappers or position tracking.

- **alert**:
  - Supports GitHub-style blockquote alerts with five variants: NOTE, TIP, IMPORTANT, WARNING, CAUTION.
  - Syntax: `> [!TYPE]` where TYPE is one of the variants (case-insensitive).
  - Optional internal linking: `> [!TYPE]#id` creates an in-page anchor link to `#id-source`.
  - Example: `> [!NOTE]` or `> [!WARNING]#my-warning`

- **heading**:
  - All standard markdown headings (`#` through `######`) are converted to custom components.
  - IDs are auto-generated from the heading text.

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

