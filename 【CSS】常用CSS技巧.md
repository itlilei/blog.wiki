# 常用CSS技巧

## 1.CSS多列等高布局

原理：
------
通过padding补偿法，首先把列的padding-bottom设为一个足够大的值，再把列的margin-bottom设一个与前面的padding-bottom的正值相抵消的负值，父容器设置超出隐藏，这样子父容器的高度就还是它里面的列没有设定padding-bottom时的高度，当它里面的任一列高度增加了，则父容器的高度被撑到它里面最高那列的高度，其他比这列矮的列则会用它们的padding-bottom来补偿这部分高度差。因为背景是可以用在padding占用的空间里的，而且边框也是跟随padding变化的

代码如下：
---
``` html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <title>CSS多列等高布局</title>
  <style>
    body{ padding:0; margin:0; color:#f00;}
    .container{ margin:0 auto; width:600px; border:3px solid #00C;overflow:hidden; /*这个超出隐藏的声明在IE6里不写也是可以的*/  }
    .left{ float:left; width:150px; background:#B0B0B0;  padding-bottom:2000px;  margin-bottom:-2000px;
    }
    .right{ float:left; width:450px; background:#6CC;  padding-bottom:2000px;  margin-bottom:-2000px;
    }
  </style>
</head>
<body>
<div class="container">
  <div class="left">left</div>
  <div class="right">right<br><br><br>height>left height，但left的padding-bottom补偿了这部分高度</div>
  <div style="clear:both"></div>
</div>
</body>
</html>
```

