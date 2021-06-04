### float

#### case 1:

- params: 1
- return false

#### case 2:

- params:1.1
- return true 可以输入小数个数小于默认2的小数

#### case 3:

- params:"1.20"
- return true

#### case 4:

- params 

  - param1:1.123
- return false  小数个数超过默认2

#### case 5:

- params 

  - param1:1.123
  - params2:3
- return true

### int

#### case 1:

- params:1
- return:true

#### case 2:

- params:1.1
- return :false

### cn

#### case 1:

- params:1
- return false

#### case 2:
- params:"你好"
- return true

#### case 3:
- params:"你·好"
- return true

#### case 3:
- params:"hello"
- return false

### en

### case 1

- params:"hello"
- return true
### case 1

- params:"hel lo"
- return false

