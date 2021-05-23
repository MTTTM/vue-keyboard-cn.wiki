## 建议
1. 一般，最外层布局添加一个即可
2.  如果页面需要因为布局需要，可以额外再添加，input需要添加props keyBoard,否则会触发最外层的key-board的显示
3. vue-keyboard-cn 使用window.$__vue_keyboard_cn_show变量来做去重处理，如果window.$__vue_keyboard_cn_show为true，那其他为展示的键盘就不会再出现
4. 因为全局变量是可改变的，使用是有风险的，所以尽可能使用2的方式而不是依赖全局变量做判断
