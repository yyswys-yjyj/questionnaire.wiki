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


### 细节比对
#### any -> v1.7.4 
引入语言包功能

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