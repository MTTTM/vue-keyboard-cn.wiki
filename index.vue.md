# index.vue

### 显示
- preset
```
this.$root.$emit(EventKeys["vue-keyboard-cn-show"],true)
```

- test
```
document.querySelector(".key-board-box").style.display === ""
```
- return true

### 受到input获取焦点事件
- preset

```javascript

 let data={
allowEnter: false,
canSwitchOtherBoard: false,
inputId: "input-id-1622138235034-eeb5a538-14cd-0130-ca16-dcf78398f65c",
isFocus: true,
showZh: true,
tmpValueNoFlash: "4w000000000102",
type: "mix",
}
 this.$root.$on(EventKeys["vue-keyboard-cn-focus"],data)

```
#### test 1:

```javascript

 document.querySelectorAll('.key-board-btn-Q').length==1

```
- return true

#### test 2:

```javascript

 document.querySelector(".key-board-box-item-curr-text").innerText===”中“

```
- return true

### test 3: (禁止回车键，时候，点击回车键，键盘隐藏)

```javascript

 document.querySelector(".key-board-btn-enter").trigger("click")
document.querySelector(".key-board-box").style.display === "none";

``` 

- return true



