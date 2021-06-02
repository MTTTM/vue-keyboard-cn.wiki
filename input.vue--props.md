## v-model 

### case 1:(string|number)

- preset

```javascript

let wrapper = mount(Foo)
await wrapper.setProps({ value: '1' })

```

- test

```javascript
document.querySelector(".vue-keyboard-input-text").innerHTML==`<span class="vue-keyboard-text-item" tabindex="0">1</span>`

```
- return true



### case 2:"\r\n"

- preset

```javascript

let wrapper = mount(Foo)
await wrapper.setProps({ value: "\r\n" })

```

- test

```javascript
document.querySelector(".vue-keyboard-input-text").innerHTML==`<br>`

```
- return true


### case 3: 图片

- preset

```javascript

let wrapper = mount(Foo)
await wrapper.setProps({ value: "<img attr-img="" vue-keyboard-cn-emoji"="" class=" emoji-icon icon-smile" src="https://raw.githubusercontent.com/MTTTM/vue-keyboard-cn/main/src/dev/assets/images//person/1_smile.png">" })

```

- test

```javascript
document.querySelector(".vue-keyboard-input-text").innerHTML==`<img attr-img="" vue-keyboard-cn-emoji"="" class=" emoji-icon icon-smile" src="https://raw.githubusercontent.com/MTTTM/vue-keyboard-cn/main/src/dev/assets/images//person/1_smile.png">`

```
- return true



