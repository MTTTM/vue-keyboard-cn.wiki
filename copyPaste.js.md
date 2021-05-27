# copyPaste.js 单元测试

### saveCopyList && getCopyLocalStorage
- preset

```javascript
  localStorage.clear();
  saveCopyList(["a","b"]);
```


- return 

```javascript
    getCopyLocalStorage()==["a","b"]
   
```

### addOne

#### case 1:(追加一个)
- preset

```javascript
  localStorage.clear();
```
- params  "abc"

- return 

```javascript
    ["abc"]
```

#### case 2:(追加一个，已存在20条记录时候)
- preset

```javascript
  localStorage.clear();
  for(let i=0;i<20;i++){
     addOne(i)
  }
    addOne("最新的")
```
- return  (保存20条，删掉最后一条)

```javascript
    [
      "最新的",
      "0",
      "1",
      "2",
      "3",
      "4",
      "5",
      "6",
      "7",
      "8",
      "9",
      "10",
      "11",
      "12",
      "13",
      "14",
      "15",
      "16",
      "17",
      "18"    
    ]
```




### saveCopyList
- preset

```javascript
  localStorage.clear();
  saveCopyList(["a","b"]);
```


- return 

```javascript
    JSON.parse(localStorage.getItem("vue-keyboard-copy"))
    equal(["a","b"])
```


### nativeCopyString

- params:"122"
- return "122"