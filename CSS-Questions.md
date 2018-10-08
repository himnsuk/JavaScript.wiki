## Horizontal and vertical align content in the browser

[Stack Overflow Solution Link](https://stackoverflow.com/questions/396145/how-to-vertically-center-a-div-for-all-browsers)

Below is the best all-around solution I could build to vertically and horizontally centre a fixed-width, flexible height content box. It was tested and working for recent versions of Firefox, Opera, Chrome, and Safari.

```
.outer {
  display: table;
  position: absolute;
  height: 100%;
  width: 100%;
}

.middle {
  display: table-cell;
  vertical-align: middle;
}

.inner {
  margin:0 auto;
  width: 400px;
  text-algin-center;
  /*whatever width you want*/
}
```
```
<div class="outer">
  <div class="middle">
    <div class="inner">
      <h1>The Content</h1>
      <p>Once upon a midnight dreary...</p>
    </div>
  </div>
</div>
```
[Fiddle Link](https://jsfiddle.net/himnsuk/0g5unp47/)
