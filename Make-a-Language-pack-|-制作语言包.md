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