# How to make a Language pack | 制作你的语言包

> 这是v1.7.4引入的新功能：多语言     

语言包存放`/storage/emulated/0/Download/Operit/questionnaire/lang/`

### 1.地区语言包
创建一个语言包如下：
```json
{
  "id": "zh_cn",
  "author":"your_name",
  "lang": {
    "键": "值"
  }
}
```

**id**是语言包的唯一标识符，遵循BCP 47 语言标签的格式，不需要写入displayname，工具包会自动识别名称     
工具包中内置的语言是en_us，会自动生成zh_cn和en_us的json     

### 2.自定义语言包
```json
{
  "id": "mylangpack",
  "displayname":"我的语言包",
  "author":"your_name",
  "lang": {
    "键": "值"
  }
}
```
相比于地区语言包，你可以定义你的语言包的名字，且displayname本身支持BCP 47 语言标签：

```json
{
  "id": "mylangpack",
  "displayname":{
    "zh_cn":"我的语言包",
    "en_us":"mylangpack"
  },
  "author":"your_name",
  "lang": {
    "键": "值"
  }
}
```

### 3.现在开始
从仓库下载我们的语言包模板：     
https://github.com/yyswys-yjyj/questionnaire/blob/main/lang_template/zh_cn_17A.json      
https://github.com/yyswys-yjyj/questionnaire/blob/main/lang_template/en_us_17A.json


### 细节比对
#### v1.7.5 -> v1.7.10
##### 1. 新增

```json
{
  "add": {
    "ui.ask.allowOther": "启用其他",
    "ui.ask.idLabel": "问卷ID: ",
    "ui.ask.noAskId": "问卷 ID 未分配",
    "ui.ask.untitled": "(无标题)",
    "ui.de.allowOther": "启用其他",
    "ui.form.building": "📋 表单制作中...",
    "ui.form.defaultTitle": "问卷",
    "ui.form.err.attrSyntax": "不支持的属性写法：请在 <questionnaire> 标签内使用标准 JSON 格式，不要将 title/questions 等作为标签属性。正确示例：<questionnaire>{\"title\":\"问卷标题\",\"questions\":[...]}</questionnaire>",
    "ui.form.err.badType": "第%s题 type 不合法: %s",
    "ui.form.err.blockedMsg": "问卷已被拦截：当前设置为拦截模式，问卷不会显示。",
    "ui.form.err.blockedTitle": "(问卷已被拦截)",
    "ui.form.err.emptyData": "问卷数据为空或格式不正确",
    "ui.form.err.emptyQuestion": "第%s题 question 为空",
    "ui.form.err.enableOtherSingle": "第%s题 enableOther 仅支持 single 题型",
    "ui.form.err.exprNoQuestion": "第%s组第%s个缺少?",
    "ui.form.err.groupNotArray": "第%s组不是数组",
    "ui.form.err.jsonSyntax": "JSON 语法错误: %s",
    "ui.form.err.noOptionsField": "第%s题（%s）不应有 options 字段",
    "ui.form.err.optionsShort": "第%s题（%s）选项不足",
    "ui.form.err.parseFailTitle": "(解析失败)",
    "ui.form.err.qNoName": "第%s题",
    "ui.form.err.refUnknownVar": "引用了不存在的变量: %s",
    "ui.form.err.resultFormat": "result 格式错误",
    "ui.form.err.resultNotArray": "result 格式错误：result 必须是二维数组",
    "ui.form.err.resultSyntax": "结果表达式语法错误: %s",
    "ui.form.err.resultcodeConflict": "resultcode 和 result 不能同时存在，请只使用其中一个",
    "ui.form.err.sectionRequired": "第%s题 section 类型不能设置 required",
    "ui.form.err.unknownField": "第%s题存在不支持的字段 '%s'，正确字段名：type/question/options/required/subtitle/enableOther/id",
    "ui.form.err.wrongClose": "XML 标签错误：使用了 \"%s\" 作为闭合标签，正确应为 </questionnaire>",
    "ui.form.err.wrongCloseTitle": "(标签错误)",
    "ui.market.langpack.count": " 个",
    "ui.market.source.add": "＋ 添加市场源",
    "ui.market.source.addUrl": "添加",
    "ui.market.source.added": "已添加源: ",
    "ui.market.source.basePlaceholder": "输入基源 URL，用于获取源信息...",
    "ui.market.source.choose": "选择默认源（加载市场包时使用）",
    "ui.market.source.confirm": "✓ 确认无误",
    "ui.market.source.current": "当前源",
    "ui.market.source.delete": "删除",
    "ui.market.source.deleted": "已删除源: ",
    "ui.market.source.done": "✓ 完成添加",
    "ui.market.source.empty": "暂无自定义源",
    "ui.market.source.extraPlaceholder": "添加代理 URL...",
    "ui.market.source.fetch": "获取源信息",
    "ui.market.source.fetchFail": "获取失败: ",
    "ui.market.source.fetching": "获取中...",
    "ui.market.source.invalid": "源信息格式不正确（需要 title / organization / url / list）",
    "ui.market.source.isDefault": "✓ 默认",
    "ui.market.source.loadFail": "读取源配置失败: ",
    "ui.market.source.loadFrom": "从当前源加载中...",
    "ui.market.source.noList": "源返回的列表为空",
    "ui.market.source.official": "官方",
    "ui.market.source.org": "提供者",
    "ui.market.source.packCount": "语言包",
    "ui.market.source.retry": "重新输入",
    "ui.market.source.setDefault": "设为默认",
    "ui.market.source.stepBase": "第一步：添加基源",
    "ui.market.source.stepConfirm": "第二步：确认源信息",
    "ui.market.source.stepUrls": "第三步：备用 URL（无 https:// 前缀自动补全）",
    "ui.market.source.title": "市场源",
    "ui.market.source.urlCount": "URL",
    "ui.setting.langParseFail": "解析语言包失败: "
  }
}
```


#### v1.7.4 -> v1.7.5
##### 1.新增
```json
{
  "add":{
    "ui.market.langpack.title": "语言包市场",
    "ui.market.langpack.refresh": "刷新",
    "ui.market.langpack.download": "下载",
    "ui.market.langpack.installed": "已安装",
    "ui.market.langpack.loadFail": "加载市场列表失败",
    "ui.market.langpack.downloadFail": "下载失败",
    "ui.market.langpack.downloadSuccess": "下载成功",
    "ui.market.langpack.publishTitle": "发布你的语言包",
    "ui.market.langpack.publishDesc": "在 GitHub 提交 Issue 来发布你的语言包",
    "ui.market.langpack.publishBtn": "在 GitHub 发布",
    "ui.market.langpack.noItems": "暂无可用语言包",
    "ui.market.langpack.fetching": "获取中...",
    "ui.market.langpack.installing": "安装中...",
    "ui.market.langpack.checkFail": "检查失败：",
    "ui.market.langpack.version": "版本",
    "ui.market.langpack.authorLabel": "作者",
    "ui.market.langpack.reinstall": "重新安装",
    "ui.market.langpack.manageTitle": "语言包管理",
    "ui.market.langpack.manageRefresh": "请刷新",
    "ui.market.langpack.manageEmpty": "当前无语言包",
    "ui.market.langpack.manageDelete": "删除"
  }
}
```

##### 2.修改
```
ui.setting.builtinEn -> ui.setting.builtinLang
```

#### any -> v1.7.4 
引入语言包功能