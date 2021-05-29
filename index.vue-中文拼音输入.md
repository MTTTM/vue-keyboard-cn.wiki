
### q 键盘测试
#### test 1：

- preset

```javascript

 await document.querySeletor(".key-board-btn-Q").trigger("key-board-btn-Q")
```
- test

```javascript

  [vm].$refs['dynamicComponent'].zhMemoryResult.length>0
  &&
  document.querySeletorAll(".key-board-box-head .zh-text-item.active")[0].innerText==="去"

```
- return true

#### test2: 删除键测试


- preset

```javascript

 await document.querySeletor(".key-board-btn-delete").trigger("key-board-btn-Q")
```
- test

```javascript

  [vm].$refs['dynamicComponent'].zhMemoryResult.length==0
  &&
  document.querySeletorAll(".key-board-box-head .zh-text-item").length==0

```
- return true

### w 键盘测试
#### test1:
- preset

```javascript

 await document.querySeletor(".key-board-btn-W").trigger("key-board-btn-Q")
```
- test

```javascript

  [vm].$refs['dynamicComponent'].zhMemoryResult.length>0
  &&
  document.querySeletorAll(".key-board-box-head .zh-text-item.active")[0].innerText==="我"

```
- return true

#### test2: 按下键盘q后，再按下回车键

- preset

```javascript
  [root.vm].$on(EventKeys["vue-keyboard-cn-append-item"],data=>{
   await [root.vm].wrapper.setData({ foo: data })
 })
 await document.querySeletor(".key-board-btn-enter").trigger("key-board-btn-Q")

```
- test

```javascript
  root.vm.foo=="q"
  
```
- return true


### e 键盘测试
#### test1:
- preset

```javascript

 await document.querySeletor(".key-board-btn-W").trigger("key-board-btn-E")
```
- test

```javascript

  [vm].$refs['dynamicComponent'].zhMemoryResult.length>0
  &&
  document.querySeletorAll(".key-board-box-head .zh-text-item.active")[0].innerText==="阿"

```
- return true

#### test2: 按下键盘e后，再按下切换英文键盘 （清除所以未确定的拼音）

- preset

```javascript
 await document.querySeletor(".key-board-btn-changeLan").trigger("click")

```
- test

```javascript
  [vm].$refs['dynamicComponent'].zhMemoryResult.length==0
  &&
  document.querySeletorAll(".key-board-box-head .zh-text-item").length==0
  
```
- return true