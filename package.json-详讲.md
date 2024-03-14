上一章，我们在 `package.json` 文件里写入了如下内容：
```json
{
  "name": "demo",
  "version": "1.0.0",
  "description": "一个示例插件",
  "minsdk": "4.2.1",
  "files": [],
  "dependencies": []
}
```
这章就来讲下它们的作用
### 必选项
| 键 | 类型 | 注释 | 用途 |
| ---- | ---- | ---- | ---- |
| name | 字符串 | 插件显示名称 | 显示用 |
| version | 字符串 | 插件显示版本 | 显示用 |
| description | 字符串 | 插件显示注释 | 显示用 |
| minsdk | 字符串 | 插件最低需要的pynotepad版本 | 当pynotepad版本低于此值，会拒绝安装 |
| files | json列表 (具体之后会讲) | 记录插件代码运行设置 | 插件代码执行需要 |
| dependencies | 字符串列表 | 插件依赖的插件名 | 缺少依赖时，会列出缺少的插件并拒绝安装 |

### 可选项
| 键 | 类型 | 注释 | 用途 |
| ---- | ---- | ---- | ---- |
| maxsdk | 字符串 | 插件最高允许的pynotepad版本 | 当pynotepad版本高于此值，会拒绝安装 |