# Shelf 和 Carrel

Shelf 是开源的 Chrome 侧栏书签管理器（商店 id `kgaehengmemalcpoabbkhgfffmecbdcf`），属于 Carrel 品牌。它是 Carrel 的"工程即营销"渠道：免费、开源、链到 Carrel。这里记它和 Carrel 的连接，以及开发上要注意的事。

## 和 Carrel 的连接

- 卸载时打开 `usecarrel.app/shelf/uninstalled`（问卷写入 D1 表 `shelf_uninstall_feedback`）。
- Carrel 托管 `/shelf`、`/export-arc-bookmarks`（网页版转换器，解析代码从 Shelf 复制）和 `/tools`。
- 每个 Shelf 文件夹的标题以 "(Shelf)" 或 "(Shelf|Home|Pins|Favorites)" 结尾。

## 开发注意（旧的 wxt-sider 代码）

- Astryx 的 `tailwind-theme.css` 把 `--radius-xs/sm/md/lg/xl` 重映射成自己的语义值（约 4–6 / 8–10 / 12 / 28px），`rounded-xl` 放在 56px 的小方块上会变成圆。小的可交互元素用 `rounded-md`；拿不准就在构建出的 CSS 里查。
- 拖拽用 `react-dnd` + `HTML5Backend`。可拖的行或小块里的 favicon `<img>` 必须加 `draggable={false}`，否则按在图上会触发浏览器自带的图片拖拽，`useDrop` 收不到，放下时什么都不发生，也不报错。

Carrel 那边的代码在 Carrel 仓库（`../readless`）。
