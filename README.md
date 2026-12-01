# To-Do · Today

A simple to-do list web page for the Senior Capstone Project.
一个暖纸色极简风格的待办清单网页：任务按上午 / 下午 / 已完成分组，可添加任务并设置优先级。

## What it does · 功能目的

* Grouped task list: Morning / Afternoon / Done sections
* Priority colors on the left edge of each card — pink = High, yellow = Medium, green = Low
* Add a task with a priority selector (High / Medium / Low)
* Click the front circle to delete a task; restore it from the Trash section
* Tasks are saved in the browser, so they stay after refresh
* Today's date is filled in automatically

## How to use · 使用方法

1. Open `index.html` in a browser.
2. Type a task, pick a priority, click **Add**.
3. New tasks appear at the top under "Today · 今天".
4. Click the circle in front of a task to delete it; in the Trash section, click the circle again to restore it.

## Version history · 版本迭代

* **v1.0 — 静态界面初稿**：暖纸色背景、白色圆角任务卡片，优先级用左侧彩色边条区分（高=粉、中=黄、低=绿）。
* **v1.1 — 分组展示**：任务按 Morning / Afternoon / Done 分组，并加上分组小标题。
* **v2.0 — 添加任务**：顶部输入框 + 优先级下拉框，点击 Add 新增任务；数据存入 localStorage，刷新页面不丢失。
* **v2.1 — 删除与恢复**：点击任务前的圆圈将其删除并移入 Trash 回收站；在回收站再次点击圆圈即可恢复。
* **v2.2 — 交互打磨**：删除 / 恢复统一由任务前的圆圈触发，改用兼容性更好的内联事件写法，清理旧缓存数据，并完善本 README。

## Tech stack · 技术栈

* **HTML5** — 页面结构（表单、任务列表、分组标题）
* **CSS3** — 暖纸色极简样式、卡片布局、优先级配色与响应式适配
* **JavaScript (ES5, vanilla，useAI)** — 任务渲染、添加 / 删除 / 恢复交互与事件处理
* **localStorage** — 浏览器本地持久化，刷新后任务不丢失

