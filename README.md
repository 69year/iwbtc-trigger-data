# IWBTC 触发器数据

《I Wanna Be the Creator》触发器编辑器的数据源。编辑器启动时拉 `manifest.json`
比对版本号，不一致才下载下面的 JSON。

## 文件

| 文件 | 大小 | 内容 |
|---|---|---|
| `manifest.json` | < 1 KB | 版本号 + 文件清单。启动时只拉这一个 |
| `function-library.json` | 320 KB | 104 个类、2989 个函数的签名与说明 |
| `trigger-parameters.json` | 380 KB | 枚举选项（变量类型 / 运算符 / Unity 枚举）与函数分组 |
| `i18n/*.json` | 各 450–530 KB | 函数库的四语言翻译（见下） |

## 用法

编辑器读取顺序：**优先本地缓存 → 回退随包数据**。远程拉取失败时静默降级，
不阻塞启动。所以断网、GitHub 不可达都不影响使用，只是数据不保证是最新的。

## 翻译

`i18n/` 下按文件名区分语言。`zh-CN.json` 是作者原文，其余三份是社区翻译。

每条的形状：

```json
"VarManager::SetVariable(System.String,System.Object)": {
  "displayName": "设置变量",
  "text": "设置· = ·",
  "explain": "……"
}
```

`text` 里的 `·` 是参数占位符，**数量和顺序必须和原文一致**——它决定参数插在哪。
翻译时最容易错的就是这里（曾经把全角 `・` 混进来，肉眼一样但对代码是不同字符）。

key 带上参数类型是必须的：`JFY_CurvilinearMotion::SetSpeed` 有两个重载，
只用 `类::方法` 会撞车。

文件里另有一个 `@classes` 段，存 104 个类的显示名：

```json
"@classes": { "VarManager": "Variable", "GameResourceManager": "Game Resources" }
```

## 版本

`manifest.json` 的 `gameVersion` 对应游戏版本。游戏更新后这里跟着改，
编辑器据此判断要不要重新下载。

## 版权

游戏数据由游戏作者导出，**版权归游戏作者所有**。本仓库仅作为编辑器读取的数据源，
不构成对数据的授权或再许可。游戏本体的所有权利归其作者。

`i18n/` 下除 `zh-CN.json` 外的翻译是本仓库贡献者的作品，可自由使用。

如果你是该数据的权利人并希望本仓库变更或移除内容，请提 issue。
