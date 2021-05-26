# tools.js 函数测试用例

### getIndexInArray

- 传递参数:
 - 参数1:"abcdef"
 - 参数2："b"
- 返回:
```javascript 

[{index:"1",text:"b"}]

```

### getPingMatchObjKey
- 传递参数:
  - 参数1： ”nihaoma“
  - 参数2：来之zh.js文件的`zhKeysArray`格式如:
    ```javascript

      ["chuang", "shuang", "zhuang", "chang", "cheng", "chong", "chuai"]

   ```
- 返回:
   ```javascript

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

    ```
### getFullPingMatchObjKey
#### 测试1：
- 传递参数:
  - 参数1： ”nihao“
  - 参数2：来之本地localstorage 格式如:
    ```javascript

      ["__$lastClearTime","nihao"]

   ```
- 返回:
   ```javascript

      [
       {
        index: 0
        key: "nihao"
       }
      ]

    ```
#### 测试2：
- 传递参数:
  - 参数1： ”nihao“
  - 参数2：来之本地localstorage 格式如:
    ```javascript

      ["__$lastClearTime"]
   ```
- 返回:
   ````javascript

      []

   ```
### wrapStringSingleItem
- 参数: "你"
- 返回:
```javascript

 `<span class="vue-keyboard-text-item"  tabindex="0">你</span>`

```
    
### splitStringToArray
#### 测试1
- 参数:"1"
- 返回:
```javascript

 `<span class="vue-keyboard-text-item"  tabindex="0">1</span>`

```

#### 测试2
- 参数:
```html 
 4<img attr-img=""vue-keyboard-cn-emoji" class=" emoji-icon icon-wink" src="https://raw.githubusercontent.com/MTTTM/vue-keyboard-cn/main/src/dev/assets/images//person/6_wink.png" />1

```
- 返回:
 ```javascript

    [
     '<span class="vue-keyboard-text-item"  tabindex="0">4</span>',
     '<img attr-img=""vue-keyboard-cn-emoji" class=" emoji-icon icon-wink" src="https://raw.githubusercontent.com/MTTTM/vue-keyboard-cn/main/src/dev/assets/images//person/6_wink.png" />',
   '<span class="vue-keyboard-text-item"  tabindex="0">1</span>'

]
```
#### 测试3
- 参数:"0\r\n2"
- 返回:
 ```javascript

    [
       '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
      '<br/>',
      '<span class="vue-keyboard-text-item"  tabindex="0">2</span>'
   ]
   
```

### getElementIndexOnParent
- case:

```javascript
let createChild=function(elementName="p"){
    let t=document.createElement("div");
    wrap.appendChild(t);
}
createChild("p");
createChild("p");
createChild("p");
createChild("div");
document.body.appendChild(wrap)
```
- params: HTML DOM Div Object
- return 3

### labelStringRemoveLabel

### labelStringRemoveLabelExceptImg
### uuid