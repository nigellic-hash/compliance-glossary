# compliance-glossary · 合规术语手册

面向金融从业者的合规概念通俗化整理：FATF、AML、受益所有人、PEP、VASP、制裁筛查、中国监管新规等。

**在线阅读**：<https://nigellic-hash.github.io/compliance-glossary/>

## 它是什么

- 把日常反洗钱工作中反复出现的术语，写成"一句话定义 + 通俗解释 + 监管依据 + 实践视角"四段式卡片
- 面向两类读者：入行初期需要快速建立概念框架的新人；需要向业务方解释合规概念的金融 IT 产品经理
- 内容为公开监管知识的通俗化整理，不构成法律意见，执行口径以现行法规为准

## 结构

```
index.html      单页站点（搜索 + 分类过滤）
data/terms.js   术语卡片数据（加新术语只改这个文件）
```

## 如何新增一张术语卡

编辑 `data/terms.js`，按既有结构追加一个对象即可，页面自动渲染：

```js
{
  id: "slug",          // 唯一标识
  zh: "中文名",
  en: "English name",
  cat: "concept",      // intl | concept | screening | cn
  one: "一句话定义",
  body: ["段落一", "段落二"],
  basis: "监管依据（法条/规章/FATF建议）",
  practice: "实践视角（系统落地/常见坑）",
  related: ["其他术语id"]
}
```

写卡三条原则：只陈述公开来源可查证的事实；法条日期必须精确；"实践视角"只写系统落地经验，不涉及任何机构内部信息。

## LICENSE

内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh) 授权；代码 MIT。
