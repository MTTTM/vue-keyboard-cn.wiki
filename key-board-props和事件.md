
## props 
- emojiMap 表情包 
- disabledInputUpdateMixKeyBoardLang 禁用input更改 输入法的语言类型(input 的type 为mix时候有效)，默认不禁用
- keyBoardMaps 自定义的键盘按键配置，默认undefined


## props keyBoardMaps
- 格式:
```javacscript
   cnMap: [],
   enMap:[],
   enSymbolMap: [],
   numberMap: [],
 cnSymbolMap: [
    [
      {
        text: "【"
      },
      {
        text: "】"
      }
    ],
    [
      {
        text: "："
      },
      {
        text: "-"
      }
    ]
  ],
}

```


## event
- @show 键盘显示状态

```
 - 回调函数的参数是个对象，包含show，el
 - show 的值为布尔值
 - el 是键盘的最外层dom对象

```
