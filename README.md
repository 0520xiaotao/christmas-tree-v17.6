# christmas-tree-v17.6

一棵纯前端的圣诞树：单文件 Canvas + CSS，**没有任何外部依赖**（无 CDN、无图片、无字体文件），一个 `index.html` 就能跑。

## 在线地址

https://0520xiaotao.github.io/christmas-tree-v17.6/

## 用法

- 打开页面后**轻触圣诞树**即可点亮，星顶点亮、雪落下、祝福语浮现
- 右上角三个圆点是**三套配色**，点一下换一棵（树的形状固定不变）
- URL 加参数可自定义抬头：`?to=小明` → 页面显示 `To. 小明`

## 本地运行

直接双击 `index.html`，或用任意静态服务器：

```bash
python -m http.server 8000
```

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面本体（约 44 KB，自包含） |
| `.nojekyll` | 让 Pages 原样输出，不走 Jekyll 构建 |

## 许可

个人使用随意。
