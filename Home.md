Welcome to the YHaoUI wiki!
快速上手
获取YHaoUI
   YHaoUI是一套基于微信官方样式库weui以及开发规范的移动端基础组件库，同微信原生视觉体验一致，主要用于在微信内开发餐饮服务产品，兼容目前主流操作系统包括ios,Android,后期将增加PC端，VUE版本 除了包含官方Weui所有功能外，还增加了flex布局、购物车、侧边导航、 幕布、 icon等组件以及元素。

使用方法：直接引入YHaoUI.min.css

关于命名
CSS 首先要解决的是命名的问题。要按照一定的约定，保证组件命名不会冲突。同时也要让组件使用者能够清晰的了解命名的含义。这里采用了微信命名规则，所有样式前面均有yhao-前缀
第一级前缀
代表这个类的类别，用”-”链接，包括icon,bg,container
如：yhao-bg\yhao-container\yhao-icon
第二级前缀
代表这个类别下的一个属性或者直系子元素,属性用”_”链接，直系子元素用”__”链接
如：yhao-bg_Lightgrey 这个代表背景类别下的一个高亮属性
如:yhao-cells__title 这个代表表格类别下的一个直系子元素
第三级前缀
代表这个类别下直系子元素里面的子元素，yhaoui命名最大支持三级前缀，
用”_二级_三级”链接,注意,三级与二级关系不一定代表父子元素，只要满足DOM模型的上下级关系即可
如：yhao-btn_plain_default 代表按钮类别下plain小类下的默认样式,
两个“-”命名规则
icon类别下使用两个”-”进行区别
如：yhao-icon-back 代表返回图标
特殊命名：布局命名
这个是yhaoUI自身创立的命名规则
使用两个“-”进行连接，目前只扩展了两种餐饮布局方案
如：yhao-container-A
其中yhao-container-这个是固定写法，后面跟大写字母，ABC等，代表布局方案
还有导航栏的布局也是这种方法如：yhao-Bottom-Nav  Bottom代表方向，Nav代表导航栏
目前yhaoUI仅有这两种特殊命名
兼容weui1.0.0命名规则
由于开发需要过渡，整个yhaoui目前仍处于开发调试阶段，为了保证不会污染原先用weui开发的项目，yhaoui最大限度保留了weui这个前缀以及部分原始设置的值，后面有详细描述哪些地方被保留
yhao字体图标
YHaoUI图标库使用原创字体格式以及微信字体格式两套格式，都使用base64编码规则内嵌入css里面，目前包含以下图标（这里只列出原创格式图标）
使用时，推荐使用<i>\<span>标签引入即可
<i class=”yhao-icon-canyin”></i>
名称	图标	命名
人民币		.yhao-icon-renminbi
餐饮		.yhao-icon-canyin

卡券
		.yhao-icon-kaquan

联系
		.yhao-icon-Telephone

美元
		.yhao-icon-dollar

广播
		.yhao-icon-broadcast

会员中心
		.yhao-icon-kttx

单选-fill
		.yhao-icon-danxuanfill

单选
		.yhao-icon-danxuan

还有以下：
方形未选中.yhao-icon-fangxingweixuanzhong
方形选中-fill.yhao-icon-fangxingxuanzhongfill
方形选中.yhao-icon-fangxingxuanzhong
关闭1.yhao-icon-close4
关闭2-fill.yhao-icon-closefill
关闭2.yhao-icon-close3
加号.yhao-icon-add
加号2-fill.yhao-icon-addfill
会员卡.yhao-icon-huiyuanqia
客服.yhao-icon-kefu
微信支付.yhao-icon-wechat
餐饮.yhao-icon-food
打钩.yhao-icon-dagou
地址.yhao-icon-address
角标.yhao-icon-jiaobiao
微信支付.yhao-icon-wx
关闭2.yhao-icon-close2
VIP卡icon.yhao-icon-VIP
定位icon.yhao-icon-dingwei
返回icon.yhao-icon-back1
关闭icon.yhao-icon-close1
积分支付icon.yhao-icon-jifenzhifu
辣椒icon.yhao-icon-lajiao
现金支付icon.yhao-icon-xianjinzhifu
线.yhao-icon-xian
折.yhao-icon-zhe
购物车icon.yhao-icon-gouwucheicon
+.yhao-icon-jiahao1
—.yhao-icon-minus
积分.yhao-icon-jifen
Vip1.yhao-icon-vip1

颜色值：
所有颜色值分为两个部分，一个是背景颜色值，一个是字体颜色值，目前包含以下颜色

//背景颜色
 .yhao-bg_Lightgrey{
   background: @yhaoBgColorDefault;
 }
.yhao-bg_primary{
  background: @yhaoBgprimary;
}
.yhao-bg_success{
  background: @yhaoBgsuccess;
}
.yhao-bg_info{
  background: @yhaoBginfo;
}
.yhao-bg_warning{
  background: @yhaoBgwarning;
}
.yhao-bg_danger{
  background: @yhaoBgdanger;
}
.yhao-bg_disable{
  background: @weuiBtnDefaultDisabledBg;
}
 //字体颜色
.yhao-fc_disable{
  color: #cccccc!important;
}
.yhao-fc_primary{
  color: @weuiColorPrimary!important;
}
.yhao-fc_warn{
  color:@yhaoBgsuccess!important;
}
总体布局方案
为了移动端开发相关餐饮页面，YHaoUI自带两套方案，分别为A\B，两方案都需要结合flex



在这个方案中，使用
<div class="yhao-container-A">
//内容区
</div>
A方案下，内容区距离底部44px，超出内容均为滑动显示
B方案下,内容区距离底部88px超出内容均为滑动显示

Flex
在移动端中，经常使用flex布局多栏内容，比如上面的图片，YHaoUI同样拥有这个功能
使用时，您需要按照以下规定使用，需要三个步骤
1.在最外层DIV使用..yhao-flex-container
2.设置L,R
<DIV CLASS=”yhao-flexL”></DIV>
<DIV CLASS=”yhao-flexR”></DIV>
3.设置L固定宽度，这个需要您手动自行设置，yhaoui规定，若用户不设置，将会使用默认值，默认L宽度：99px
案例：
<div class=”yhao-flex-container”>
  <div class=”yhao-flexL”>
//内容区
  </div>
 <div class=”yhao-flexR”>
   //内容区
 </div>
</div>




导航：
yhaoUI内置左右底部三种导航栏，其中底部只规定宽高及位置，
左侧列表导航栏
推荐使用ul\li
<ul class=”yhao-Left-Nav”>
  <li class=”yhao-Left-Nav__item”>
//内容区
  </li>
<ul>
右侧导航栏
<ul class=”yhao-Right-Nav”>
  <li class=”yhao-Right-Nav__item”>
//内容区
  </li>
<ul>
在这里，我们使用一个叫yhao-Left-Active的类，与yhao-Left-Nav__item同级来代表用户选择了该项
两个导航栏会自动使用不同的样式应用。

定位
yhaoUI内置一个叫定位的方案，目前处于开发状态，只有一个方案，.yhao-position-A
主要用于处理一些小图标的定位问题，使用时只需引入这个类即可
页面
yhaoUI吸收weUI的页面布局优点，在不影响weUI的页面类使用下，增加几个新的标题样式.yhao-h1\.yhao-h2\yhao-h3
按钮，按钮组
yhaoUI保留了weui的按钮组功能以及使用方法，不仅修改了一些参数，同时增加yhaoUI自己的按钮风格,推荐使用a标签
按钮外观
圆形外观：yhao-btnc
矩形外观：yhao-btn (后面将改变这个命名)
同weui一样，任何按钮均需要引入一个按钮外观类，其次才是按钮的类别
yhaoUI按钮外观同样适用weui的按钮类别
新的按钮类别
yhao-btn_submit
yhao-btn_back
Yhao-btn_save
案例：
<a class=”yhao-btnc yhao-btn_submit”></a>
按钮组：
目前适配订餐按钮按钮组
yhao-cartcontrol_wrapper
<div class="yhao-cartcontrol_wrapper">
     <a class="yhao-btnc yhao-btn_default yhao-icon-minus"></a>
     <span class="yhao-num">2</span>
     <a class="yhao-btnc yhao-btn_submit yhao-icon-jiahao1"></a>
 </div>
禁用按钮
在某些情况下，您需要禁用按钮，yhaoui目前使用weui的禁止样式
weui-btn_disabled

弹窗
在weui基础上,yhaoui增加一个商品展示弹窗组件，该组件将要配合相关脚本实现
yhao-popup
案例
<div class="yhao-popup" id="Actionsheet" style="opacity: 0;">
    <div class="yhao-bgmask"></div>
    <div class="yhao-actionsheet">
        <div class="yhao-actionsheet__img">
                <i class="yhao-icon-close1"></i>
                <img src="images/gu.jpg" style="width: 100%;height: 300px">
            </div>
        <div class="yhao-actionsheet__menu">
                <h2>扬子面条（汤面）</h2>
                <div>
                    <span class="yhao-icon-renminbi">0.01</span><span>/份</span>
                </div>
                <div class="yhao-cartcontrol_wrapper">
                    <a class="yhao-btnc yhao-btn_default yhao-icon-minus">
                    </a>
                    <span class="yhao-num">2</span>
                    <a class="yhao-btnc yhao-btn_submit yhao-icon-jiahao1">
                    </a>
                </div>
            </div>
        <div class="yhao-actionsheet__content"></div>
    </div>
</div>

幕布
在某些情况下，您需要一个透明幕布作为相应用户的点击等操作
yhao-mask，在任何需要点击的元素上增加该类，即可