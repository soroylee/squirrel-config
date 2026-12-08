# 鼠须管五笔拼音混输配置（macOS）

个人使用的 [鼠须管 / Squirrel](https://github.com/rime/squirrel) 配置，基于 [KyleBing/rime-wubi86-jidian](https://github.com/KyleBing/rime-wubi86-jidian) 的 86 版极点五笔方案，在此基础上做了少量个人调整。**仅适用于 macOS。**

## 安装

1. 把仓库内容放进鼠须管的用户目录：

   ```bash
   cp -R <仓库目录>/. ~/Library/Rime/
   ```

2. 重新部署，二选一：
   - 状态栏输入法菜单里选「重新部署」
   - 或执行命令行：

     ```bash
     "/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
     ```

3. 首次部署会在 `~/Library/Rime` 下生成 `build/` 编译缓存，属于生成物，不用管它，也不入库。

`user.txt`（用户词典）、`installation.yaml`、`user.yaml`、`sync/` 都是本机数据，已排除在仓库之外，新机器上会自动重新生成。

## 文件说明

```bash
.
├── .gitignore                           # 忽略编译缓存、用户词典、设备信息
├── LICENSE                              # 沿用上游许可
├── default.custom.yaml                  # 全局配置：方案列表、候选数、按键、标点
├── squirrel.custom.yaml                 # 鼠须管外观：配色、竖排候选、字体
├── wubi86_jidian_pinyin.custom.yaml     # 方案补丁：用户词典、自动造词
├── wubi86_jidian_pinyin.schema.yaml     # 方案 - 五笔拼音混输（当前唯一方案）
├── pinyin_simp.schema.yaml              # 方案 - 拼音（混输反查的依赖，不单独使用）
├── pinyin_simp.custom.yaml              # 拼音方案的按键补丁
├── pinyin_simp.dict.yaml                # 词库 - 拼音码表
├── wubi86_jidian.dict.yaml              # 词库 - 五笔主码表
├── wubi86_jidian_extra.dict.yaml        # 词库 - 五笔扩展码表
├── wubi86_jidian_user.dict.yaml         # 词库 - 个人词库（自己加词的地方）
├── wubi86_jidian_user_hamster.dict.yaml # 词库 - 其它输入法添加的词
└── lua/kp_digit_commit_processor.lua    # 输入中按小键盘数字/符号时，把编码和符号一起上屏
```

## 和上游不同的地方

- 方案列表只保留「五笔拼音混输」，拼音可以直接打，不用切换方案。
- 候选窗口改为竖排，配色换成 `mytheme`：深灰底、浅色候选、薄荷绿高亮。
- 开启了用户词典和自动造词，`encode_commit_history` 关闭，不从上屏内容反向造词。
- 三个词库跟随上游更新到最新版本。

## 常用按键

| 按键                | 作用               |
| ------------------- | ------------------ |
| `Shift`             | 中英文切换         |
| `;` / `'`           | 选第 2、3 个候选   |
| `[` / `]`           | 上一页 / 下一页    |
| `Tab` / `Shift+Tab` | 下一页 / 上一页    |
| `Control+0`         | 打开方案与选项菜单 |

候选个数默认 5 个，改 `default.custom.yaml` 里的 `menu/page_size` 即可，最多 10 个。

## 想改什么，改哪个文件

| 需求                         | 文件                               |
| ---------------------------- | ---------------------------------- |
| 候选个数、按键、标点         | `default.custom.yaml`              |
| 配色、字体、横排或竖排       | `squirrel.custom.yaml`             |
| 用户词典、词频学习、自动造词 | `wubi86_jidian_pinyin.custom.yaml` |
| 自己加词                     | `wubi86_jidian_user.dict.yaml`     |

改方案里的开关时，写在 `wubi86_jidian_pinyin.custom.yaml` 里，不要直接改 `*.schema.yaml`，方案文件更新上游时会被覆盖。

## 加自己的词

编辑 `wubi86_jidian_user.dict.yaml`，在 `...` 这一行之后添加，词和编码之间用 **Tab**，不是空格：

```
分组词条	wxyt
```

改完重新部署生效。学到的词频存在 `~/Library/Rime/user.txt`，这是本机学习数据，不会提交到仓库。

## 许可与致谢

方案与词库版权归 [KyleBing/rime-wubi86-jidian](https://github.com/KyleBing/rime-wubi86-jidian) 原作者，本仓库沿用其 `LICENSE`。仅包含个人配置调整。
