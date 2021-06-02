## 键盘的默认输入法(mix类型的input是否【禁用】切换键盘的中文或英文输入法，默认【否】)



### 不禁用

- preset

```javascript
  <key-board :emojiMap="emoji"/>



let data={
   allowEnter: false,
   canSwitchOtherBoard: true,
   inputId: "input-id-1622138235034-eeb5a538-14cd-0130-ca16-dcf78398f65c",
   isFocus: true,
   showZh: true,
   tmpValueNoFlash: "4w000000000102",
   type: "mix",
   inputLang:"en",//切换为英文输入法
}
 this.$root.$on(EventKeys["vue-keyboard-cn-focus"],data)


```
- test

```javascript


document.querySelector(".key-board-box-item-curr-text").innerText===”en“



```
-return true



### 禁用

- preset

```javascript
  <key-board :emojiMap="emoji" :disabledInputUpdateMixKeyBoardLang="true"/>



let data={
   allowEnter: false,
   canSwitchOtherBoard: true,
   inputId: "input-id-1622138235034-eeb5a538-14cd-0130-ca16-dcf78398f65c",
   isFocus: true,
   showZh: true,
   tmpValueNoFlash: "4w000000000102",
   type: "mix",
   inputLang:"en"//切换为英文输入法
}
 this.$root.$on(EventKeys["vue-keyboard-cn-focus"],data)


```
- test

```javascript


document.querySelector(".key-board-box-item-curr-text").innerText===”en“



```
-return false

