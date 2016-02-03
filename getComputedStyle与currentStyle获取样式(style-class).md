http://www.jb51.net/article/34863.htm

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>显示隐藏</title>
<style>
#div1{ display:none;width:200px; height:200px; background:#ccc;}
</style>
<script>
// 谁 什么样式
function getStyle(obj,name){
  if(obj.currentStyle){
    return obj.currentStyle[name];
  } else {
    return getComputedStyle(obj,false)[name];
  }
}
window.onload = function(){
  var oBtn = document.getElementById("btn1");
  var oDiv = document.getElementById("div1");
  oBtn.onclick = function(){
    if(getStyle(oDiv,"display") == "block"){
      oDiv.style.display = "none";
    } else {
      oDiv.style.display = "block";
    }
  };
};
</script>
</head>

<body>
<input id="btn1" type="button" value="aaa">
<div id="div1"></div>

</body>
</html>
```

这个可以运用到通过class 控制显示隐藏