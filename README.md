# 课表工坊

把一学期的课程排到一张表上，检查同周冲突，再导出适合手机查看的 PNG 长图。用浏览器就能打开，无需注册。

**[在线使用](https://hunter23912.github.io/schedule/)** · [示例课表 JSON](docs/example.json) · [产品说明](PRODUCT.md)

[![课表工坊编辑界面，展示同一时段交替上课的物理实验与程序设计](docs/preview.png)](https://hunter23912.github.io/schedule/)

## 试试单双周排课

1. 在 [example.json](docs/example.json) 页面点击 **Download raw file** 下载示例。打开课表工坊，选择 **恢复** 并导入文件。**导入会替换当前课表**，已有课程时请先点 **备份**。
2. 看周二第 6–8 节。单周上物理实验，双周上程序设计。两门课占用相同节次，各自的上课周次没有重叠。
3. 点击课程卡片，把其中一门的周次改为「每周」并保存，查看冲突提示。周次也支持 `1-8` 和 `1-8,11-16`。
4. 在 **课表设置** 中调整学期周数、节次时间和行高。同一门课可以添加多个时段。
5. 点击 **导出 PNG** 检查预览，再下载到手机。

课程会自动写入当前站点的浏览器本地存储。更换设备、浏览器或清除站点数据前，请下载 JSON 备份。PNG 适合查看，恢复和继续编辑需要 JSON 文件。

## 本地开发

项目使用 React、TypeScript 和 Vite。在仓库根目录安装依赖并启动开发服务。

```sh
npm ci
npm run dev
```

按终端给出的地址打开页面。预览生产构建时运行以下命令。

```sh
npm run build
npm run preview
```

部署到 GitHub Pages 的 `/schedule/` 子目录时，用 `npm run build -- --base=/schedule/` 生成 `dist/`。当前线上站点从 `gh-pages` 分支根目录发布，默认分支保存源码。

## 代码导览

- [src/model.ts](src/model.ts) 定义课程和时段，处理周次表达式、冲突判断与备份校验。
- [src/TimetableBoard.tsx](src/TimetableBoard.tsx) 排列课程卡片，支持屏幕展示和导出视图。
- [src/App.tsx](src/App.tsx) 处理课程编辑、自动保存、JSON 导入导出和 PNG 预览。
