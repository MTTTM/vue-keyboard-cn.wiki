# tools.js 函数测试用例

### getIndexInArray

- 传递参数: ”abcdef“,"b"
- 返回:[{index:"1",text:"b"}]

### getPingMatchObjKey
- 传递参数:
  - 参数1： ”nihaoma“
  - 参数2：来之zh.js文件的`zhKeysArray`格式如:
    `javascript
      ["chuang", "shuang", "zhuang", "chang", "cheng", "chong", "chuai"]
   `
- 返回:
   `javascript
      [
       {
         index: 0
         key: "ni"
       },
       {
         index: 2
         key: "hao"
       },
       {
        index: 5
        key: "ma"
       },
      ]
    `
### getFullPingMatchObjKey
#### 测试1：
- 传递参数:
  - 参数1： ”nihao“
  - 参数2：来之本地localstorage 格式如:
    `javascript
      ["__$lastClearTime","nihao"]
   `
- 返回:
   `javascript
      [
       {
        index: 0
        key: "nihao"
       }
      ]
    `
#### 测试1：
- 传递参数:
  - 参数1： ”nihao“
  - 参数2：来之本地localstorage 格式如:
    `javascript
      ["__$lastClearTime"]
   `
- 返回:
   `javascript
      []
    `
### splitStringToArray
### getElementIndexOnParent
### labelStringRemoveLabel
### labelStringRemoveLabelExceptImg
### uuid