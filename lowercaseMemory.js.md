# lowercaseMemory.js 单元测试

### getCaseItem && setCaseItem

#### case 1:

- preset
```javascript
   localStorage.clear()
```
- test

```javascript
 getCaseItem()
```
- return  "capitalize"

#### case 2:

- preset
```javascript
   localStorage.clear()
   setCaseItem()
```
- test

```javascript
 getCaseItem()
```
- return  "capitalize"

#### case 3:

- preset
```javascript
   localStorage.clear()
   setCaseItem("1")
```
- test

```javascript
 getCaseItem()
```
- return  "lowercase"

