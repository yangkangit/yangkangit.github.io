# 发布日记和动态

打开 `content/diary.json` 或 `content/dynamics.json`，在 `entries` 数组中添加一条内容，然后保存、提交并推送到 GitHub。

```json
{
  "entries": [
    {
      "title": "",
      "text": ""
    }
  ]
}
```

- 日记写入 `content/diary.json`，动态写入 `content/dynamics.json`。
- 日期和标题都可以省略；正文 `text` 需要填写。
- 动态可以加配图：把图片放进 `assets/images/`，再填写 `image` 路径；`imageAlt` 可写图片说明。
- 新内容写在数组前面，就会显示在前面。
- 文件保持空数组时，网站继续显示“暂无动态”或“暂无公开日记”。
- 正文会作为普通文字显示，不会执行其中的网页代码。


