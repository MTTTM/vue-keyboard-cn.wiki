
## props 
- emojiMap 表情包 
- disabledInputUpdateMixKeyBoardLang 禁用input更改 输入法的语言类型(input 的type 为mix时候有效)，默认不禁用
- keyBoardMaps 自定义的键盘按键配置，默认undefined


## props keyBoardMaps
- 格式:
```javacscript
   cnMap: [],
   enMap:[],
  cnSymbolMap: [
    [
      {
        text: "【"
      },
      {
        text: "】"
      },
      {
        text: "{"
      },
      {
        text: "}"
      },
      {
        text: "#"
      },
      {
        text: "%"
      },
      {
        text: "^"
      },
      {
        text: "*"
      },
      {
        text: "+"
      },
      {
        text: "="
      }
    ],
    [
      {
        text: "："
      },
      {
        text: "-"
      },
      {
        text: "\\"
      },
      {
        text: "|"
      },
      {
        text: "~"
      },
      {
        text: "@"
      },
      {
        text: "《"
      },
      {
        text: "》"
      },
      {
        text: "￥"
      },
      {
        text: "&"
      },
      
    ],
    [
      {
        text: "（",
      },
      {
        text: "）",
      },
      {
        text: "·"
      },
      {
        text: "?"
      },
      {
        text: "!"
      },
      {
        text: "“"
      },
      {
        text: "”"
      },
      {
        text: "delete",
        classString:"icon iconfont icon-delete",
        hideText:true,
        isBigBtn:true,
        operate: "delete"
      }
    ],
    [
      {
        text: "返回",
        hideText:true,
        classString:"icon iconfont icon-back",
        operate: "back"
      },
      {
        text: "，"
      },
      {
        text: "。"
      },
      {
        text:"\r\n",
        otherText:"enter",
        hideText:true,
        classString:"icon iconfont icon-enter"

      }
    ]
  ],
  enSymbolMap: [
    [
      {
        text: "["
      },
      {
        text: "]"
      },
      {
        text: "{"
      },
      {
        text: "}"
      },
      {
        text: "#"
      },
      {
        text: "%"
      },
      {
        text: "^"
      },
      {
        text: "*"
      },
      {
        text: "+"
      },
      {
        text: "="
      }
    ],
    [
      {
        text: "_"
      },
      {
        text: "-"
      },
      {
        text: "\\"
      },
      {
        text: "|"
      },
      {
        text: "~"
      },
      {
        text: "@"
      },
      {
        text: "<"
      },
      {
        text: ">"
      },
      {
        text: "$"
      },
      {
        text: "/"
      },
      {
        text: "&"
      }
    ],
    [
      {
        text: "(",
      },
      {
        text: ")",
      },
      {
        text: ":"
      },
      {
        text: "?"
      },
      {
        text: "!"
      },
      {
        text: "\""
      },
      {
        text: "\""
      },
      {
        text: "delete",
        classString:"icon iconfont icon-delete",
        hideText:true,
        isBigBtn:true,
        operate: "delete"
      }
    ],
    [
      {
        text: "返回",
        hideText:true,
        classString:"icon iconfont icon-back",
        operate: "back"
      },
     
      {
        text: ","
      },
      {
        text: "."
      },
      {
        text:"\r\n",
        otherText:"enter",
        hideText:true,
        classString:"icon iconfont icon-enter"
      }
    ]
  ],
  numberMap: [
    [
      {
        text: "%"
      },
      {
        text: 1
      },
      {
        text: 2
      },
      {
        text: 3
      },
      {
        text: "delete",
        classString:"icon iconfont icon-delete",
        hideText:true,
        operate: "delete"
      }
    ],
    [
      {
        text: "+"
      },
      {
        text: "4"
      },
      {
        text: 5
      },
      {
        text: 6
      },
      {
        text: "."
      }
    ],
    [
      {
        text: "-"
      },
      {
        text: 7
      },
      {
        text: 8
      },
      {
        text: 9
      },
      {
        text: "="
      }
    ],
    [
      {
        text: "/"
      },
      {
        text: "返回",
        hideText:true,
        classString:"icon iconfont icon-back",
        operate: "back"
      },
      {
        text: "0"
      },
      {
        text: "&nbsp;",//解析html时候会有问题
        classString:"icon iconfont icon-Spacebar",
        hideText:true
      },
      {
        text:"\r\n",
        otherText:"enter",
        hideText:true,
        classString:"icon iconfont icon-enter"
      }
    ]
  ],

```


## event
- @show 键盘显示状态

```
 - 回调函数的参数是个对象，包含show，el
 - show 的值为布尔值
 - el 是键盘的最外层dom对象

```
