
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