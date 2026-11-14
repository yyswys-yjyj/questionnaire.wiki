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
https://github.com/yyswys-yjyj/questionnaire/blob/main/lang_template/zh_cn_t.json      
https://github.com/yyswys-yjyj/questionnaire/blob/main/lang_template/en_us_t.json


### 细节比对
#### v1.8.0 (180) -> v1.8.1 (181)

##### 1. 新增

```json
{
  "add": {
    "displayname": {
      "zh_cn": "简体中文",
      "en_us": "Chinese (Simplified)"
    },
    "ui.ask.saved": "已保存",
    "ui.ask.started": "已出题，问卷ID已发送给 AI",
    "ui.de.type.confirm": "确定",
    "ui.de.type.number": "数字",
    "ui.de.numMin": "最小值",
    "ui.de.numMax": "最大值",
    "ui.de.numStep": "步长",
    "ui.de.numUnit": "单位",
    "ui.de.numPlaceholder": "可空",
    "ui.form.err.numField": "第%s题 %s 必须是数字",
    "ui.form.err.numRange": "第%s题 min 不能大于 max",
    "ui.form.err.numUnit": "第%s题 unit 必须是字符串",
    "ui.form.errRequired": "此题为必答题，请填写",
    "ui.form.requiredHint": "必答",
    "ui.form.charUnit": "字",
    "ui.form.pickedCount": "已选 %s / %d 项",
    "ui.form.selectAll": "全选",
    "ui.form.deselectAll": "取消全选",
    "ui.form.scrollHint": "共 %s 项，可上下滑动 ↑↓",
    "ui.form.err.qfRequired": "第%s题使用了必选(required)，但题型过滤器已禁用必选",
    "ui.form.err.qfOther": "第%s题（%s）使用了\"其他\"输入(enableOther)，但题型过滤器已禁用单选\"其他\"",
    "ui.form.confirmed": "已确认",
    "ui.form.notConfirmed": "未确认",
    "ui.form.longPressToConfirm": "长按确认",
    "ui.form.confirmedHint": "已确认，点击可取消",
    "ui.setting.type.confirm": "确认",
    "ui.setting.type.number": "数字",
    "ui.setting.preview.confirm": "确认项",
    "ui.setting.preview.confirmText": "我已阅读并同意上述内容",
    "ui.setting.preview.number": "数字输入",
    "ui.setting.preview.numberUnit": "个",
    "ui.setting.home.bannerSub": "AI 问卷提问·设置",
    "ui.setting.home.bannerNote": "主题 / 布局 / 行为、语言包、草稿与更新，全在这里",
    "ui.setting.themeDesc": "切换问卷题型的交互形态",
    "ui.setting.history.toggleDesc": "保留每次填写记录，方便回溯",
    "ui.setting.scheme.copied": "已复制到剪贴板",
    "ui.setting.scheme.copyFail": "复制失败: ",
    "ui.setting.modern": "现代",
    "ui.setting.layout.segContinuous": "连续",
    "ui.setting.layout.segCompact": "紧凑",
    "ui.setting.qLayout.lockedByModern": "现代化主题固定为每页 3 题",
    "ui.setting.layout.lockedByModern": "现代主题下按钮布局已锁定为竖排",
    "ui.setting.modernDesc": "现代"
  }
}
```

##### 2. 修改

| 键名 | v1.8.0 (180) | v1.8.1 (181) |
|------|--------------|--------------|
| `ui.form.likertNeutral` | "一般"（存在） | 已删除（见第3节） |
| `ui.form.remindMsg` | "⚠️ " | 已删除（见第3节） |
| `ui.setting.lang.scanning` | "扫描中..." | 已删除（见第3节） |
| `ui.setting.lang.switch` | "切换" | 已删除（见第3节） |
| `ui.setting.lang.none` | "内置语言包" | 已删除（见第3节） |
| `ui.setting.strictDesc` | "检查全部语法" | 已删除（见第3节） |
| `ui.setting.strictDescRelaxed` | "放行非致命错误" | 已删除（见第3节） |
| `ui.setting.lang.loadFail` | "语言包加载失败：" | 已删除（见第3节） |
| `ui.setting.switchFail` | "切换失败：" | 已删除（见第3节） |
| `ui.setting.layout.rowDesc` | "一行一个（突出）" | 已删除（见第3节） |
| `ui.setting.layout.scrollDesc` | "LazyRow滑动（经典）" | 已删除（见第3节） |
| `ui.setting.layout.continuousDesc` | "连续显示（经典）" | 已删除（见第3节） |
| `ui.setting.layout.compactDesc` | "紧凑翻页（新版，分页）" | 已删除（见第3节） |
| `ui.setting.timePickerDesc` | "按钮选择器（时/分/秒按钮）" | 已删除（见第3节） |
| `ui.setting.timeInputDesc` | "手动输入（hh:mm:ss格式）" | 已删除（见第3节） |
| `ui.setting.displayHiddenDesc` | "显示源码（不渲染问卷）" | 已删除（见第3节） |
| `ui.setting.displayBlockedDesc` | "拦截显示（警告页）" | 已删除（见第3节） |
| `ui.setting.preview.ratingExample` | "3星 - 一般" | 已删除（见第3节） |
| `ui.setting.preview.npsExample` | "评分：7（被动者）" | 已删除（见第3节） |
| `ui.setting.preview.second` | "秒" | 已删除（见第3节） |
| `ui.market.langpack.loadFail` | "加载市场列表失败" | 已删除（见第3节） |
| `ui.market.langpack.downloadFail` | "下载失败" | 已删除（见第3节） |
| `ui.market.langpack.downloadSuccess` | "下载成功" | 已删除（见第3节） |
| `ui.market.langpack.publishTitle` | "发布你的语言包" | 已删除（见第3节） |
| `ui.market.langpack.publishDesc` | "在 GitHub 提交 Issue 来发布你的语言包" | 已删除（见第3节） |
| `ui.market.langpack.publishBtn` | "在 GitHub 发布" | 已删除（见第3节） |
| `ui.market.langpack.installing` | "安装中..." | 已删除（见第3节） |
| `ui.market.langpack.checkFail` | "检查失败：" | 已删除（见第3节） |
| `ui.market.langpack.reinstall` | "重新安装" | 已删除（见第3节） |
| `ui.market.langpack.fillBoth` | "请填写邮箱和JSON内容" | 已删除（见第3节） |
| `ui.market.langpack.submitting` | "提交中..." | 已删除（见第3节） |
| `ui.market.langpack.submitFail` | "提交失败: " | 已删除（见第3节） |

##### 3. 删除

```json
{
  "delete": {
    "ui.form.version": "版本",
    "ui.form.type": "类型",
    "ui.form.questions": "题目数",
    "ui.form.fingerprint": "指纹",
    "ui.form.expired": "已过期",
    "ui.form.expiredHint": "该问卷已过期",
    "ui.form.collapsedHint": "点击展开",
    "ui.form.sectionResult": "结果",
    "ui.form.rollSpec": "卷谱",
    "ui.form.parseError": "解析失败",
    "ui.form.invalidFormat": "格式错误",
    "ui.form.historyFill": "一键补全",
    "ui.form.starLabel": " 星 - ",
    "ui.form.likertNeutral": "一般",
    "ui.form.timeSelected": "已选: ",
    "ui.form.rollSpecLabel": "卷谱: ",
    "ui.form.remindMsg": "⚠️ ",
    "ui.setting.lang.current": "当前语言",
    "ui.setting.lang.scan": "扫描语言包",
    "ui.setting.lang.scanning": "扫描中...",
    "ui.setting.lang.switch": "切换",
    "ui.setting.lang.none": "内置语言包",
    "ui.setting.strictDesc": "检查全部语法",
    "ui.setting.strictDescRelaxed": "放行非致命错误",
    "ui.setting.lang.loadFail": "语言包加载失败：",
    "ui.setting.switchFail": "切换失败：",
    "ui.setting.layout.rowDesc": "一行一个（突出）",
    "ui.setting.layout.scrollDesc": "LazyRow滑动（经典）",
    "ui.setting.layout.continuousDesc": "连续显示（经典）",
    "ui.setting.layout.compactDesc": "紧凑翻页（新版，分页）",
    "ui.setting.timePickerDesc": "按钮选择器（时/分/秒按钮）",
    "ui.setting.timeInputDesc": "手动输入（hh:mm:ss格式）",
    "ui.setting.displayHiddenDesc": "显示源码（不渲染问卷）",
    "ui.setting.displayBlockedDesc": "拦截显示（警告页）",
    "ui.setting.preview.ratingExample": "3星 - 一般",
    "ui.setting.preview.npsExample": "评分：7（被动者）",
    "ui.setting.preview.second": "秒",
    "ui.market.langpack.loadFail": "加载市场列表失败",
    "ui.market.langpack.downloadFail": "下载失败",
    "ui.market.langpack.downloadSuccess": "下载成功",
    "ui.market.langpack.publishTitle": "发布你的语言包",
    "ui.market.langpack.publishDesc": "在 GitHub 提交 Issue 来发布你的语言包",
    "ui.market.langpack.publishBtn": "在 GitHub 发布",
    "ui.market.langpack.installing": "安装中...",
    "ui.market.langpack.checkFail": "检查失败：",
    "ui.market.langpack.reinstall": "重新安装",
    "ui.market.langpack.fillBoth": "请填写邮箱和JSON内容",
    "ui.market.langpack.submitting": "提交中...",
    "ui.market.langpack.submitFail": "提交失败: "
  }
}
```


#### v1.7.10 (17A) -> v1.8.0 (180)

##### 1. 新增

```json
{
  "add": {
    "ui.setting.back": "返回",
    "ui.setting.home.title": "设置首页",
    "ui.setting.home.filled": "已填写问卷",
    "ui.setting.home.filledCount": "%d 份",
    "ui.setting.home.currentLang": "当前语言包",
    "ui.setting.home.entries": "功能",
    "ui.setting.page.appearance": "外观",
    "ui.setting.page.appearance.desc": "主题、按钮布局、问卷布局与题型预览",
    "ui.setting.page.behavior": "行为",
    "ui.setting.page.behavior.desc": "时间输入、显示模式、严格度与历史记录",
    "ui.setting.page.lang": "语言包",
    "ui.setting.page.lang.desc": "扫描、切换语言包",
    "ui.setting.page.drafts": "草稿",
    "ui.setting.page.drafts.desc": "管理问卷草稿",
    "ui.setting.page.update": "更新",
    "ui.setting.page.update.desc": "版本检查、新版特性与更新历程",
    "ui.setting.page.about": "关于",
    "ui.setting.page.about.desc": "插件信息与作者",
    "ui.setting.scheme.title": "方案管理",
    "ui.setting.scheme.desc": "保存/导入问卷外观与行为方案",
    "ui.setting.scheme.saveTitle": "保存当前设置为方案",
    "ui.setting.scheme.nameReq": "请输入方案名称",
    "ui.setting.scheme.namePlaceholder": "方案名称",
    "ui.setting.scheme.saveBtn": "保存",
    "ui.setting.scheme.exportTitle": "一键导出当前配置",
    "ui.setting.scheme.exportBtn": "导出",
    "ui.setting.scheme.exportResult": "方案字符串（复制以下内容以便分享）：",
    "ui.setting.scheme.importTitle": "一键导入方案",
    "ui.setting.scheme.importPlaceholder": "粘贴方案字符串...",
    "ui.setting.scheme.importBtn": "导入",
    "ui.setting.scheme.imported": "已应用导入的方案",
    "ui.setting.scheme.importInvalid": "方案字符串无效",
    "ui.setting.scheme.listTitle": "已保存的方案",
    "ui.setting.scheme.empty": "暂无已保存方案",
    "ui.setting.scheme.emptyHint": "在上方输入名称，保存当前外观与行为设置。",
    "ui.setting.scheme.applyBtn": "应用",
    "ui.setting.scheme.deleteBtn": "删除",
    "ui.setting.scheme.deleted": "已删除方案",
    "ui.setting.scheme.deleFail": "删除失败：",
    "ui.setting.page.preview": "题型预览",
    "ui.setting.page.preview.desc": "按当前主题与布局实时预览各题型渲染",
    "ui.setting.preview.other": "其他…",
    "ui.setting.preview.otherPlaceholder": "请输入自定义内容...",
    "ui.setting.preview.star": "星",
    "ui.setting.preview.starHint": "点击评分",
    "ui.setting.preview.ratingVeryBad": "很差",
    "ui.setting.preview.ratingBad": "较差",
    "ui.setting.preview.ratingNormal": "一般",
    "ui.setting.preview.ratingGood": "满意",
    "ui.setting.preview.ratingVeryGood": "非常满意",
    "ui.setting.preview.likertSelected": "已选: ",
    "ui.setting.preview.npsPromoter": "推荐者",
    "ui.setting.preview.npsPassive": "被动者",
    "ui.setting.preview.npsDetractor": "贬损者",
    "ui.setting.preview.npsScore": "评分: ",
    "ui.setting.preview.npsMin": "0（不可能）",
    "ui.setting.preview.npsMax": "10（非常可能）",
    "ui.setting.qf.title": "题型过滤器",
    "ui.setting.qf.desc": "控制问卷可使用的题型范围，以及是否允许必选和单选「其他」输入。",
    "ui.setting.qf.useGlobal": "使用全局配置",
    "ui.setting.qf.useGlobalOn": "使用全局配置（全部题型可用）",
    "ui.setting.qf.customOn": "自定义题型过滤器",
    "ui.setting.qf.types": "允许的题型",
    "ui.setting.qf.toggled": "题型过滤器",
    "ui.setting.qf.required": "允许必选",
    "ui.setting.qf.requiredSwitch": "是否允许必选",
    "ui.setting.qf.other": "允许单选「其他」",
    "ui.setting.qf.otherSwitch": "是否允许单选「其他」",
    "ui.setting.blocklist.title": "问卷屏蔽词",
    "ui.setting.blocklist.desc": "问卷标题、描述与所有题目内容中出现下方任一屏蔽词时会被拦截。留空则不使用屏蔽检查器。",
    "ui.setting.blocklist.placeholder": "输入屏蔽词...",
    "ui.setting.blocklist.add": "添加",
    "ui.setting.blocklist.empty": "请输入要屏蔽的词",
    "ui.setting.blocklist.added": "已添加屏蔽词",
    "ui.setting.blocklist.removed": "已移除屏蔽词",
    "ui.setting.blocklist.none": "当前不使用屏蔽检查器",
    "ui.setting.blocklist.count": " 个"
  }
}
```

##### 2. 修改

> Tips: 主要是去掉了emoji，可以忽略此处改动

```json
{
  "modified": {
    "ui.form.submitBtn": "提交",
    "ui.form.submitBtnFull": "提交问卷",
    "ui.ask.saved": "已保存",
    "ui.ask.started": "已出题，问卷ID已发送给 AI",
    "ui.de.saved": "已保存到该草稿",
    "ui.setting.saved": "已保存",
    "ui.setting.foundPacks": "找到 %d 个语言包",
    "ui.setting.switched": "已切换语言包，界面已立即生效",
    "ui.setting.latestVerText": "已是最新版 v",
    "ui.market.source.confirm": "确认无误",
    "ui.market.source.done": "完成添加",
    "ui.market.source.isDefault": "默认"
  }
}
```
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