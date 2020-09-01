## 参考
> https://www.w3cplus.com/css/a-percentage-unit-in-css.html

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

  * 父元素未设置明显的font-size，则 p 元素 默认使用浏览器的字体大小作为基准，即16px，计算结果为 16px * 150% = 24px

  * 如果父元素设置了font-size

    ```css
      .container { font-size: 24px; }
    ```

    则 p 元素基于 container，结果为 24px * 150% = 36px;

  * 如果父元素也设置为 百分比，则进行链式计算

    ```css
      .container { font-size: 150%; }
    ```

    则 container 的计算结果为 16px * 150% = 24px，p 则基于 container 的结果 24px * 150% = 36px