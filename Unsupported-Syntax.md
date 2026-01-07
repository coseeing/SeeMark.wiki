| id | syntax | props | description | implemented(y/n) |
|---|---|---|---|---|
| iframe | `@![title](source)` | title, source | YouTube/CodePen iframe | y |
| external_link | `[display](target)` | display, target | 標準連結 | y |
| external_link_tab | `@[display](target)` | display, target | 連結+開新分頁 | y |
| external_link_title | `[display][[title]](target)` | display, title, target | 連結+title | y |
| external_link_tab_title | `@[display][[title]](target)` | display, title, target | 連結+開新分頁+title | y |
| image | `![alt](source)` | alt, source | 標準圖片 | y |
| image_link | `![alt](source)((target))` | alt, source, target | 圖片+連結 | y |
| image_display | `![alt][[display]](source)` | alt, display, source | 圖片+圖說文字 | y |
| image_display_link | `![alt][[display]](source)((target))` | alt, display, source, target | 圖片+圖說文字+連結 | y |
| internal_link | `[display]<target>` | display, target | 頁內連結 | y |
| internal_link_title | `[display][[title]]<target>` | display, title, target | 頁內連結+title | y |

**Notes:**
- **iframe**: 
  - We don't support GitHub since it doesn't have official embed support.
  - The syntax automatically detects YouTube and CodePen URLs and renders them with Youtube/CodePen custom components. For other URLs, a standard iframe is rendered. You can supply your own custom components for YouTube, CodePen, and iframe rendering by passing them to seemark's `createMarkdownToReactParser` function as shown in the usage example below.

```js
const seeMarkReactParse = useCallback(
  (markdown) => {
    return createMarkdownToReactParser({
      options: {
        latexDelimiter,
        documentFormat,
        imageFiles,
        shouldBuildImageObjectURL,
      },
      components: { youtube: YouTubeComponent, codepen: CodePenComponent, iframe: IframeComponent },
    })(markdown);
  },
  [imageFiles, latexDelimiter, documentFormat]
);
```