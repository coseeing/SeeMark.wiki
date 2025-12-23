| id | syntax | props | description | implemented(y/n) |
|---|---|---|---|---|
| youtube | `@{YOUTUBE}[title](source)` | title, source | youtube iframe |  |
| codepen | `@{CODEPEN}[title](source)` | title, source | codepen iframe |  |
| github | `@{GITHUB}[title](source)` | title, source | github iframe |  |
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

