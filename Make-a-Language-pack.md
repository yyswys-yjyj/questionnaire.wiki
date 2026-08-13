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
https://github.com/yyswys-yjyj/questionnaire/blob/main/lang_template/zh_cn_176.json      
https://github.com/yyswys-yjyj/questionnaire/blob/main/lang_template/en_us_176.json


### 细节比对
#### v1.7.5 -> v1.7.6
##### 1. 新增
```json
{
  "add": {
    "ui.ask.title": "问卷询问",
    "ui.ask.subtitle": "向 AI 出题，AI 将通过工具作答",
    "ui.ask.titlePlaceholder": "输入问卷标题...",
    "ui.ask.addQuestion": "＋ 添加题目",
    "ui.ask.editQuestion": "编辑题目",
    "ui.ask.edit": "编辑",
    "ui.ask.delete": "删除",
    "ui.ask.type": "题型",
    "ui.ask.question": "题干",
    "ui.ask.questionPlaceholder": "输入题目内容...",
    "ui.ask.options": "选项",
    "ui.ask.optionsPlaceholder": "选项用逗号分隔，例如：是,否",
    "ui.ask.required": "必答",
    "ui.ask.confirm": "确认添加",
    "ui.ask.cancel": "取消",
    "ui.ask.saved": "✓ 已保存",
    "ui.ask.started": "✓ 已出题，问卷ID已发送给 AI",
    "ui.ask.noTitle": "请先输入问卷标题",
    "ui.ask.noQuestions": "请至少添加一道题目",
    "ui.ask.ready": "已就绪",
    "ui.ask.done": "已完成",
    "ui.ask.unpublished": "未发布",
    "ui.ask.unfilled": "未填",
    "ui.ask.filled": "已填",
    "ui.ask.answered": "已答",
    "ui.ask.total": "共 %d 题",
    "ui.ask.answer": "答案",
    "ui.ask.type.single": "单选",
    "ui.ask.type.multiple": "多选",
    "ui.ask.type.text": "文本",
    "ui.ask.type.textarea": "多行文本",
    "ui.ask.type.rating": "评分",
    "ui.ask.aiReady": "请使用 ask 子包工具作答（query / read / answer / finish）",
    "ui.ask.finishedAt": "完成时间",
    "ui.ask.emptyQuestions": "暂无题目，点击下方按钮添加",
    "ui.ask.needOptions": "选择题型至少需要 2 个选项",
    "ui.ask.fetching": "加载草稿中...",
    "ui.ask.draftListEmpty": "未找到草稿：目录为空或 list_files 无返回",
    "ui.ask.draftScanDone": "扫描完成，无未完成草稿",
    "ui.ask.draftListFail": "列出草稿失败: ",
    "ui.ask.draftSwitched": "已切换到草稿：",
    "ui.ask.draftLoadFail": "加载草稿失败: ",
    "ui.ask.draftPickerTitle": "继续填写未完成问卷",
    "ui.ask.draftPickerEmpty": "暂无未完成问卷",
    "ui.ask.saveFail": "保存失败: ",
    "ui.de.title": "编辑草稿",
    "ui.de.loading": "加载草稿中...",
    "ui.de.titlePlaceholder": "输入问卷标题...",
    "ui.de.noTitle": "请输入问卷标题",
    "ui.de.noId": "缺少草稿 ID",
    "ui.de.corrupt": "草稿不存在或已损坏",
    "ui.de.loadFail": "加载草稿失败: ",
    "ui.de.saveFail": "保存失败: ",
    "ui.de.saved": "✓ 已保存到该草稿",
    "ui.de.questionEmpty": "题干不能为空",
    "ui.de.needOptions": "选择题型至少需要 2 个选项",
    "ui.de.add": "＋ 添加题目",
    "ui.de.empty": "暂无题目，点击上方按钮添加",
    "ui.de.editQuestion": "编辑题目",
    "ui.de.addQuestion": "添加题目",
    "ui.de.type": "题型",
    "ui.de.question": "题干",
    "ui.de.questionPlaceholder": "输入题目内容...",
    "ui.de.options": "选项（逗号分隔）",
    "ui.de.optionsPlaceholder": "例如：是,否",
    "ui.de.required": "必答",
    "ui.de.cancel": "取消",
    "ui.de.confirm": "确定",
    "ui.de.count": "题",
    "ui.de.done": "已完成",
    "ui.de.ready": "已就绪",
    "ui.de.pending": "未发布",
    "ui.de.type.single": "单选",
    "ui.de.type.multiple": "多选",
    "ui.de.type.text": "单行文本",
    "ui.de.type.textarea": "多行文本",
    "ui.de.type.rating": "评分",
    "ui.de.type.likert": "李克特",
    "ui.de.type.nps": "NPS",
    "ui.de.type.time": "时间",
    "ui.form.fillOk": "已自动补全上次的答案",
    "ui.form.edit": "修改",
    "ui.form.editResubmit": "🔄 修改后重新提交",
    "ui.form.unfilled": "未填项：",
    "ui.setting.drafts": "问卷草稿管理",
    "ui.setting.draftsDesc": "查看 / 编辑 / 删除问卷草稿",
    "ui.setting.draftsScanning": "扫描中...",
    "ui.setting.draftsEmpty": "暂无问卷草稿",
    "ui.setting.draftsCount": "题",
    "ui.setting.draftsFail": "扫描草稿失败：",
    "ui.setting.draftDeleted": "已删除",
    "ui.setting.draftDelFail": "删除失败：",
    "ui.setting.draftEditHint": "已记录待编辑问卷 ID：",
    "ui.setting.draftDone": "已完成",
    "ui.setting.draftReady": "已就绪",
    "ui.setting.draftPending": "未发布",
    "ui.setting.draftFilled": "已填",
    "ui.setting.draftUnfilled": "未填",
    "ui.market.langpack.expand": "展开",
    "ui.market.langpack.collapse": "收起",
    "ui.market.langpack.noAuthor": "未知作者",
    "ui.market.langpack.fillBoth": "请填写邮箱和JSON内容",
    "ui.market.langpack.submitting": "提交中...",
    "ui.market.langpack.submitFail": "提交失败: ",
    "ui.market.langpack.deleteOk": "已删除",
    "ui.market.langpack.deleteFail": "删除失败: ",
    "ui.market.langpack.dlOk": "下载成功",
    "ui.market.langpack.dlFail": "下载失败: ",
    "ui.market.langpack.search": "搜索语言包...",
    "ui.market.langpack.prev": "上一页",
    "ui.market.langpack.next": "下一页",
    "ui.market.langpack.update": "更新",
    "ui.market.langpack.upToDate": "已是最新",
    "ui.market.langpack.readFail": "读取版本失败",
    "ui.market.langpack.selectFile": "选择文件"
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