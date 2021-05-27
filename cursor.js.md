# cursor.js

### first

- params:

```javascript
  [
   '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>'
 ]

```
- return 

```javascript
      {
      index:0,
      arr: [
       '<span class="key-board-flash"></span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>'
    ]

}

```

### last

- params:

```javascript
  [
   '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>'
 ]

```
- return 

```javascript
      {
      index:4,
      arr: [
       
       '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      '<span class="key-board-flash"></span>',
    ]

}

```


### moveTo

#### case 1:(光标从最后一位往前挪一位)

- params 1:

```javascript
  [
   '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>'
 ]

```
- params 2:3

- return 

```javascript
      {
      index:3,
      arr: [
       
       '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
       '<span class="key-board-flash"></span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      
    ]

}

```
#### case 2:(光标挪动到第一位)

- params 1:

```javascript
  [
   '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>'
 ]

```
- params 2:0

- return 

```javascript
      {
      index:0,
      arr: [
       '<span class="key-board-flash"></span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      
    ]

}

```

#### case 3:(光标挪动到第最后一位)

- params 1:

```javascript
  [
   '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
   '<span class="vue-keyboard-text-item"  tabindex="0">9</span>'
 ]

```
- params 2:4

- return 

```javascript
      {
      index:4,
      arr: [
       '<span class="vue-keyboard-text-item"  tabindex="0">1</span>',
       '<span class="vue-keyboard-text-item"  tabindex="0">0</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      '<span class="vue-keyboard-text-item"  tabindex="0">9</span>',
      '<span class="key-board-flash"></span>',
      
    ]

}

```