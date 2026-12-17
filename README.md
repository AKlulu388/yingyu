# 英语试卷精读工具

把一份英语试卷变成可以逐句点开精读的网页。句子原地标出主谓宾定状补，点词出释义，译文和语法点紧贴句下展开。

![预览](preview.png)

## 它解决什么

做完整套卷，当天还记得讲了什么，过两三天只剩"做过这篇"的印象。不是没读，是读的时候只解了题，没留下能回收的东西：生词没记下，长句靠语感蒙过去，语法点讲评完就散了。

这个工具把每句话拆成三层，都贴在原句上：

- **成分** —— 主语蓝、谓语朱红、宾语青绿、状语橙，点一下这块就看它在句中干什么
- **词汇** —— 点带虚线的词，出音标、词性、释义、记忆点，可收进生词本
- **句子** —— 点句子，译文、成分说明、语法点直接接在句子下面，不弹窗、不跳转

## 怎么用

| 操作 | 效果 |
| --- | --- |
| 点句子 | 句下展开译文、成分说明、语法点 |
| 点彩色块 | 该成分加深高亮，对应说明同步标出 |
| 点带虚线的词 | 弹释义，可加入生词本 |
| 不会 / 模糊 / 已会 | 标掌握度，句首出现红 / 黄 / 绿竖条 |
| 顶部开关 | 成分、词义（行内灰字释义）、译文（全句常显）、只看未掌握 |
| ⋯ | 导入试卷、导出试卷、导出复习数据、清除数据 |

键盘：`J` 下一句、`K` 上一句、`空格` 展开、`1/2/3` 标掌握度。

## 打开方式

**在线**：开启 GitHub Pages 后直接访问仓库地址

**本地**：把 `index.html` 复制到手机，用 Chrome / Edge 打开。单文件，不联网也能跑。

**装成 App（APK）**：仓库内置了 GitHub Actions，推代码后自动构建 APK。

1. 推代码到 `main`，或到仓库 Actions 页点 `Build APK` → `Run workflow`
2. 等两三分钟，进这次运行，页面底部 `Artifacts` 下载 `yingyu-apk`
3. 解压得到 `英语试卷精读.apk`，传到手机安装（需允许「安装未知来源应用」）

打标签会额外发 Release：

```bash
git tag v1.0 && git push origin v1.0
```

APK 就是把这个网页装进一个全屏 WebView，离线可用，数据和浏览器里各自独立。

**Termux**

```bash
pkg install -y git
git clone https://github.com/AKlulu388/yingyu.git
cd yingyu && ls
```

## 自带样例

`sample-宜春完形.json` 是《宜春市 2025—2026 学年上学期高三期末考试 英语》完形填空 41–55，共 18 句，逐句做了译文、成分拆解、语法点、生词释义和空号标记。

> 答案按文意推断，仅供参照，请以官方答案为准。

## 换一份卷子

点右上角「导入」选 JSON 文件即可。格式：

```json
{
  "paper": "卷子名称",
  "sections": [
    {
      "type": "cloze",
      "title": "完形填空 41–55",
      "sentences": [
        {
          "en": "Like many kids, Liam sometimes gets to use his mom's phone as a treat.",
          "zh": "和许多孩子一样，利亚姆有时可以玩妈妈的手机，作为一种奖励。",
          "structure": "状语 + 主语 + 状语 + 谓语 + 宾语 + 状语",
          "grammar": ["get to do sth 表示“得以、有机会做某事”"],
          "chunks": [
            { "t": "Like many kids", "role": "状语", "note": "方式状语" },
            { "t": "Liam", "role": "主语", "note": "动作的发出者" }
          ],
          "words": [
            { "t": "treat", "pos": "n.", "ph": "/triːt/", "m": "奖励；乐事", "note": "动词义“对待、治疗”也常考" }
          ],
          "blanks": [41]
        }
      ]
    }
  ]
}
```

要点：

- `chunks[].t`、`words[].t` 必须和 `en` 里的写法逐字一致，程序自己去句子里找位置
- 同一个词出现两次，加 `"occ": 2` 指定第几个
- `role` 只能是：主语 / 谓语 / 宾语 / 定语 / 状语 / 补语 / 其他
- `blanks` 只写题号数字，正文里其他数字不会被误标
- 除 `en` 外所有字段都可省略，缺了只是少显示一块，不会报错

详细说明见 [使用说明.md](使用说明.md)。

## 数据

全部存在浏览器 localStorage，不上传、不同步。换设备用「⋯ → 导出复习数据」带走。

## 目录

```
index.html                        单文件应用
preview.png                       预览图
sample-宜春完形.json               样例试卷
使用说明.md                        详细用法与 JSON 规范
.github/workflows/build-apk.yml   GitHub Actions：自动构建 APK
android/                          安卓 WebView 壳工程
  app/src/main/java/.../MainActivity.java
  app/src/main/AndroidManifest.xml
  app/build.gradle
```
