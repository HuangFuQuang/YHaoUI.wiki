在移动端中，经常使用flex布局多栏内容，比如上面的图片，YHaoUI同样拥有这个功能
使用时，您需要按照以下规定使用，需要三个步骤
## 1.在最外层DIV使用.
.yhao-flex-container
## 2.设置L,R
<DIV CLASS=”yhao-flexL”></DIV>
<DIV CLASS=”yhao-flexR”></DIV>
## 3.设置L固定宽度
这个需要您手动自行设置，yhaoui规定，若用户不设置，将会使用默认值，默认L宽度：99px
## 案例：
<div class=”yhao-flex-container”>
  <div class=”yhao-flexL”>
//内容区
  </div>
 <div class=”yhao-flexR”>
   //内容区
 </div>
</div>
