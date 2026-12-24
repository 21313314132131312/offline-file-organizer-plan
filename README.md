# Offline File Organizer Plan | 本地文件整理规划器

A metadata-only browser planner for organizing local files by extension, UTC modification month or both. Preview proposed relative paths and possible target collisions, then download a JSON plan. The plan is marked `not_executed`. It does not read file contents, move, delete, copy or rename source files.

**Quick start:** Open the [index.html file page](./index.html), click **Download raw file**, then open the saved HTML in a desktop browser. Select local files or a folder, select a grouping rule and generate the plan. Review collisions before doing anything with your files.

**中文：** 离线按文件类型、UTC 修改月份或两者预览整理方案。工具不实际搬动、删除、复制或重命名源文件。浏览器选择器可能遗漏隐藏、无权限或空目录；文件名和相对路径也是隐私，不要随意共享 JSON。碰撞提示不是操作系统兼容性保证。

**Verification:** 29/29 author tests and independent simulated-interface tests covering 70 attempts, 57 states, thousands of synthetic records and collision cases. Node DOM substitution, not real Windows, Chrome file-picker or filesystem application validation. No real customer files or usage claims.
