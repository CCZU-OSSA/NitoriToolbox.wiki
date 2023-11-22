[代码参考](https://github.com/CCZU-OSSA/NitoriToolbox/blob/main/lib/app/protocol/recommend.dart)

# 推荐包配置

## 示例

```json
{
  "title": "推荐的标题",
  "subtitle": "推荐的副标题"
  "apps": []
}
```

## 参数说明

|参数|参数类型|是否可选|默认参数|示例参数|
|-----|-----|-----|-----|-----|
|title|String|❌|❌|"标题"|
|subtitle|String|❌|❌|"副标题"|
|apps|List<Map<String,dynamic>>|❌|❌|[]|

# 单个配置

## 示例

```json
{
  "title": "标题",
  "titleScale": 1.0,
  "subtitle": "副标题",
  "open": "https://cn.bing.com",
  "usefonticon": false,
  "icon": {...}
}
```

## 参数说明

|参数|参数类型|是否可选|默认参数|示例参数|
|-----|-----|-----|-----|-----|
|title|String|❌|❌|"标题"|
|subtitle|String|❌|❌|"副标题"|
|titleScale|double?|✅|1.0|0.8|
|usefonticon|bool?|✅|false||
