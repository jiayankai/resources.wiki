`content` 配合 `::before` 和 `::after` 使用，主要用于显示一定的内容

## 基本使用

```html
<div class="rmb-money">123</div>
<div class="usd-money">234</div>
```
```css
.rmb-money::before { content: "￥"; }
.usd-money::before { content: "$"; }
```

效果 [CSS 中的content - 01](https://jiayankai.github.io/resources/CSS/CSS%20%E4%B8%AD%E7%9A%84content%20-%2001.html)


## 参考
> https://www.zhangxinxu.com/wordpress/2010/04/css-content%E5%86%85%E5%AE%B9%E7%94%9F%E6%88%90%E6%8A%80%E6%9C%AF%E4%BB%A5%E5%8F%8A%E5%BA%94%E7%94%A8/

> https://www.w3cplus.com/css/css-generated-content.html