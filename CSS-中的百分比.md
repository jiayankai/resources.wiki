# CSS 中的百分比

  百分比，是一个相对值，不同属性的下的百分比，相对的计算基数则不同
<a name="3dhfr"></a>
## font-size

  font-size 中的百分比是相对于显式设置font-size的父元素（父元素未设置，继续向上）的，如果都没有找到，则使用页面默认font-size: 16px，该寻找过程有些类似冒泡的过程

  举例说明：

  ```html
  <html>
    <body>
      <div class="container">
        <p class="p">一段内容</p>
      </div>
    </body>
  </html>
  ```


  ```css
    .p { font-size: 150%; }
  ```


- 父元素未设置明显的font-size，则 p 元素 默认使用浏览器的字体大小作为基准，即16px，计算结果为 16px * 150% = 24px



- 如果父元素设置了font-size
  ```css
  .container { font-size: 24px; }
  ```

  则 p 元素基于 container，结果为 24px * 150% = 36px;<br />

- 如果父元素也设置为 百分比，则进行链式计算
  ```css
    .container { font-size: 150%; }
  ```
  则 container 的计算结果为 16px _ 150% = 24px，p 则基于 container 的结果 24px _ 150% = 36px<br />

<a name="01QXQ"></a>
## line-height
  line-height具有继承性，在没有显式的写明line-height时，则继承自父级元素，当显式的写明line-height为百分比时，则是相对于自身 font-size 的<br />

  举例说明：
  ```html
  <html>
    <body>
      <div class="container">
        <p class="p">一段内容</p>
      </div>
    </body>
  </html>
  ```
  ```css
  .p {
    font-size: 24px;
  }
  ```

- 当父元素具有line-height，而元素自身没有显式指明 line-height 时，则使用继承 line-height
  ```css
  .container {
    font-size: 16px;
    line-height: 150%;
  }
  ```
  该情况下，p 元素的line-height继承自父元素的 16px * 150% = 24px<br />

- 当元素自身具有line-height时，则使用自身的 font-size 进行计算
  ```css
  .container {
    font-size: 16px;
    line-height: 150%;
  }

  .p{
    font-size: 24px;
    line-height: 150%;
  }
  ```
  该情况下，p 元素的 line-height 为 24px * 150% = 36px

## width、height
  width 和 height 的百分比是相对于其父元素的，但是当父元素没有显式的指明 width 和 height 时，当前节点的 width 和 height 则默认为 auto

## margin、padding
  margin 和 padding 的百分比都是相对于元素的 width 进行计算的

## border-radius
  border-radius 的百分比 是相对元素的 width 和 height
  
  举个例子：
  ```html
    <div class="container"></div>
  ```

  ```css    
    .container {
      width: 300px;
      height: 200px;
      border-radius: 50%;
    }
  ```

## top、right、bottom、left

## 参考


> [https://www.w3cplus.com/css/a-percentage-unit-in-css.html](https://www.w3cplus.com/css/a-percentage-unit-in-css.html)
