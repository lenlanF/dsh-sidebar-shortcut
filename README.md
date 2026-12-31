# dsh-sidebar-shortcut

一个 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) 客户端插件：把任意已安装插件——或任意已有的左侧边栏入口——整理成可折叠的快捷分组。

## 功能

- **挑选插件**：设置页卡片列出所有已安装插件，勾选你想放进左侧边栏的那些。
- **自定义名称与图标**：每个快捷方式都可以覆盖显示名称和图标（短文本 / emoji / `http(s)` 图片地址）。
- **智能打开目标**：带 `settings.section` 的插件直接打开它的设置页；其余打开插件包/插件页。关闭设置视图后会回到之前所在的页面。
- **多个自定义分组**：新建 / 重命名 / 删除分组，把每个快捷方式归到某个组（也可以不分组平铺）。每个组在左侧边栏独立折叠/展开，并记住折叠状态。
- **接管已有侧边栏入口**：把宿主 / 第三方的左侧边栏图标（如插件市场、自动化任务、任务看板、智能体、技能中心）拉进你的分组。原始行会被隐藏（移到宿主的“更多”菜单里），在所选分组下显示一个镜像行；点击它打开原面板。接管的条目同样支持自定义名称和图标。`plugins` 行由宿主保留，不能接管。
- **显式保存 / 取消**：所有编辑在按下 **保存** 之前都只是本地草稿；**取消** 会丢弃草稿。不会每次按键都写入。

## 安装（本地测试）

通过 profile 的 `package.json` 声明并完整重启应用，把插件装进 DSH **桌面 profile**：

```jsonc
// <profile>/package.json
{
  "dependencies": {
    "dsh-sidebar-shortcut": "file:./vendor/dsh-sidebar-shortcut-<version>.tgz"
  },
  "dsh": {
    "profile": {
      "bundles": ["dsh-sidebar-shortcut"]
    }
  }
}
```

用 `pnpm pack` 打包 tarball，复制到 `<profile>/vendor/`，再用 DSH 自带的 Node/pnpm 运行 `pnpm install --no-frozen-lockfile`。需要**完整重启 DSH** 才会加载新的客户端 bundle。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| `lib/client.js` | 客户端部分（全部功能：设置卡片、侧边栏行、分组逻辑） |
| `lib/index.js` | 宿主部分——极简 cordis 插件（`apply` 为空操作） |
| `lib/index.d.ts` | 宿主部分的类型声明 |
| `cordis.patch.yml` | 把客户端插件注册进客户端 cordis 组合 |
| `test-harness.cjs` | 离线测试工具，用假的客户端上下文运行 `apply()` |

## 兼容性说明

- 客户端 cordis 只用**声明式 `inject` 数组**；`ctx` 是代理，所以 `remote.pluginManager` 和 `layout` 必须显式写出。
- 插槽注册的第二个参数**就是 React 组件**：宿主渲染 `<Comp {...props} />`，因此宿主传入的 props（如 `entries`、`onOpen`、`onPinnedChange`）必须透传。
- `ctx.slots.inject(...)` 返回的是**销毁函数**（直接调用，不是 `.dispose()`）。
- 宿主的面板固定状态只存在内存里；本插件每次启动都会重新应用持久化的隐藏/显示状态。
- 面板“接管”能力通过标准插槽注入获得，不可用时会优雅降级（镜像行仍可用，原始行保持不变）。

## 许可证

MIT——见 [LICENSE](./LICENSE)。
