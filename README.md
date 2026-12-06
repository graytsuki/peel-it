<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>撕了吧！PEEL IT!</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#eeeae5;color:#393632;font-family:Arial,"Microsoft JhengHei",sans-serif}
button{font:inherit;cursor:pointer}
header{height:76px;padding:0 6%;display:flex;align-items:center;justify-content:space-between;background:#fffdf9;border-bottom:1px solid #ded8cf}
.logo{font-size:23px;font-weight:900;letter-spacing:2px}.logo span{color:#e58d70}
.header-info{font-size:13px;color:#888078}
nav{display:flex;justify-content:center;gap:12px;padding:18px}
nav button{border:1px solid #ded8cf;background:#fffdf9;color:#777068;border-radius:30px;padding:9px 22px}
nav button.active{background:#e58d70;color:white;border-color:#e58d70}
.page{display:none;max-width:1100px;margin:0 auto;padding:25px 24px 60px}.page.active{display:block}
.heading{text-align:center;margin:20px 0 30px}.heading h1{font-size:30px;margin:0 0 10px}.heading p{color:#928980;font-size:14px}
.item-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.item-card{border:1px solid #e2dcd3;background:#fffdf9;border-radius:13px;padding:12px;text-align:left;transition:.2s;color:#393632}
.item-card:hover{transform:translateY(-4px);border-color:#e58d70;box-shadow:0 7px 20px #8e79651c}
.item-preview{height:145px;border-radius:9px;background:#f0ece6;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;margin-bottom:12px}
.preview-object{width:75px;height:115px;border:5px solid #55565b;border-radius:12px;background:linear-gradient(145deg,#b9c5cc,#59636e);box-shadow:5px 7px 10px #0002;position:relative}
.preview-object::after{content:"";position:absolute;inset:9px 5px;background:linear-gradient(145deg,#dce8ed,#8c9ca7);border-radius:5px}
.preview-object.tablet{width:112px;height:85px}.preview-object.laptop{width:120px;height:78px;border-radius:5px}.preview-object.tv{width:150px;height:90px;border-radius:5px}
.preview-object.window{width:112px;height:104px;border:7px solid #aeb8bb;border-radius:3px;background:linear-gradient(90deg,#d8dddf,#f7f8f8 48%,#bfc8cb);box-shadow:4px 6px 9px #0002}
.preview-object.window::before{content:"";position:absolute;inset:5px;background:linear-gradient(90deg,transparent 47%,#aeb8bb 47%,#aeb8bb 53%,transparent 53%),linear-gradient(0deg,transparent 47%,#aeb8bb 47%,#aeb8bb 53%,transparent 53%),linear-gradient(145deg,#a9d8ed,#5b9fc7 55%,#397da9);border:1px solid #d6e0e3}
.preview-object.window::after{content:"";position:absolute;inset:5px;border:2px solid #d7e0e2;pointer-events:none}
.preview-object.fridge{width:66px;height:116px;border:4px solid #aeb8b8;border-radius:5px;background:linear-gradient(90deg,#dce2e0,#f7f8f5 48%,#cbd3d1)}
.preview-object.fridge::before{content:"";position:absolute;left:0;right:0;top:64%;height:3px;background:#aab4b1}
.preview-object.fridge::after{inset:24px 7px auto auto;width:4px;height:25px;border-radius:4px;background:#929d9b}
.preview-object.box{width:110px;height:90px;border:3px solid #9eaaa6;background:#c9d7d1;border-radius:8px}
.preview-object.jar{width:85px;height:85px;border-radius:15px 15px 22px 22px;border:3px solid #d3b7a5;background:#f4dfd0}
.item-card h3{margin:0 0 5px;font-size:16px}.item-card p{margin:0;font-size:12px;color:#999087}.done-label{display:inline-block;margin-top:9px;font-size:11px;color:#6c9879}
.game-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}
.back-button{border:1px solid #ded8cf;background:#fffdf9;padding:9px 17px;border-radius:30px;color:#69635c}
.game-title{text-align:center}.game-title h2{margin:0 0 5px}.game-title p{margin:0;color:#948b82;font-size:13px}
.game-area{max-width:720px;margin:0 auto;padding:28px;background:#fffdf9;border:1px solid #e3ddd5;border-radius:16px}
.object-stage{height:360px;background:radial-gradient(ellipse at center,#faf8f4,#e9e3db);border-radius:12px;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;user-select:none;touch-action:none}
.product{width:180px;height:275px;border:9px solid #454a50;border-radius:25px;background:linear-gradient(145deg,#c9d5dc,#788895);box-shadow:12px 15px 25px #0002;position:relative;isolation:isolate;cursor:grab;touch-action:none}
.product::before{content:"";position:absolute;inset:13px;border-radius:10px;background:linear-gradient(145deg,#e1e9ec,#9baeb8);z-index:0}
.product::after{content:"";position:absolute;width:38px;height:5px;border-radius:10px;background:#59636b;bottom:7px;left:50%;transform:translateX(-50%);z-index:1}
.product.tablet{width:300px;height:220px;border-radius:18px}.product.laptop{width:330px;height:215px;border-radius:10px}.product.tv{width:430px;height:245px;border-radius:8px}
.product.box{width:300px;height:220px;border:5px solid #a1b3ac;border-radius:12px;background:linear-gradient(145deg,#dce7e0,#b0c5b9)}
.product.box::before{background:linear-gradient(145deg,#e7eee9,#c5d6cc)}
.product.jar{width:220px;height:220px;border:5px solid #d5b7a1;border-radius:30px 30px 42px 42px;background:linear-gradient(145deg,#f4dfd0,#d8b8a2)}
.product.window{width:330px;height:260px;border:12px solid #aeb8bb;border-radius:4px;background:linear-gradient(90deg,#c6ced0,#f5f7f7 48%,#aeb9bc);box-shadow:12px 15px 25px #0002}
.product.window::before{inset:0;border-radius:0;background:linear-gradient(90deg,transparent 48%,#aeb8bb 48%,#aeb8bb 52%,transparent 52%),linear-gradient(0deg,transparent 48%,#aeb8bb 48%,#aeb8bb 52%,transparent 52%),linear-gradient(145deg,#b9e2f2,#6eadd0 55%,#397fa9);box-shadow:inset 0 0 0 2px #dce5e7}
.product.window::after{display:none}
.product.window .product-inner{display:none}
.product.fridge{width:205px;height:300px;border:7px solid #aeb9b8;border-radius:8px;background:linear-gradient(90deg,#cbd3d1,#f5f7f4 48%,#d5ddda);box-shadow:12px 15px 25px #0002}
.product.fridge::before{inset:0;border-radius:0;background:linear-gradient(to bottom,transparent 0 64%,#aeb8b6 64.5%,#f2f4f1 65.5%),linear-gradient(90deg,#dce2df,#f8f9f6 50%,#d5ddda)}
.product.fridge::after{width:5px;height:76px;left:auto;right:15px;top:83px;bottom:auto;transform:none;border-radius:5px;background:#8d9996}
.product.jar::before{background:linear-gradient(145deg,#f6e9df,#e6cbbc);inset:12px}
.product-inner{position:absolute;z-index:1;inset:0;display:flex;align-items:center;justify-content:center;color:#687780;font-size:13px;letter-spacing:2px;pointer-events:none;user-select:none}
.product.router .product-inner{font-size:12px;font-weight:bold;letter-spacing:1px;padding-top:25px;align-items:flex-end;padding-bottom:36px;color:#87958f}
.product.router .product-inner::before{content:"";position:absolute;left:24%;right:24%;top:25%;height:3px;background:repeating-linear-gradient(90deg,#a8b3ae 0 3px,transparent 3px 7px);box-shadow:0 6px 0 #b5bfba,0 12px 0 #c2cbc6}
.product.router .product-inner::after{content:"";position:absolute;left:18%;right:18%;top:12%;height:9px;background:radial-gradient(circle at 10% 50%,#76a98a 0 3px,transparent 4px),radial-gradient(circle at 25% 50%,#d4b46d 0 3px,transparent 4px),radial-gradient(circle at 40% 50%,#76a98a 0 3px,transparent 4px)}
.product.fridge .product-inner{align-items:flex-start;padding-top:18px;font-size:10px;letter-spacing:3px;color:#a0aaa7}
.product.fridge .product-inner::before{content:"";position:absolute;left:0;right:0;top:64.5%;height:2px;background:#aab4b1}
.product.fridge .product-inner::after{content:"";position:absolute;right:12px;top:30%;width:5px;height:72px;border-radius:5px;background:linear-gradient(90deg,#87928f,#d5dcda,#87928f);box-shadow:0 0 2px #65716e}
.product:active{cursor:grabbing}
.film-svg{position:absolute;inset:0;width:100%;height:100%;z-index:3;overflow:visible;pointer-events:none}
.film-base{fill:url(#filmGradient);stroke:#ffffffdf;stroke-width:10}.film-curl{fill:url(#curlGradient);stroke:#ffffffb8;stroke-width:5;filter:url(#curlShadow)}
.film-edge{fill:none;stroke:#ffffff;stroke-width:30;stroke-linecap:round;opacity:.98;filter:drop-shadow(0 8px 7px #354b5688)}
.film-glint{fill:none;stroke:#ffffff;stroke-width:12;opacity:.95;stroke-linecap:round}.film-ridge{fill:none;stroke:#6f8994;stroke-width:48;opacity:.36;stroke-linecap:round;filter:blur(8px)}
.product:active{cursor:grabbing}
.instruction{text-align:center;margin:20px 0 12px;color:#777067;font-size:14px}
.progress-track{height:8px;border-radius:20px;background:#e9e4dd;overflow:hidden}.progress-fill{height:100%;width:0%;background:linear-gradient(90deg,#e58d70,#f3b69f);transition:width .06s}
.progress-text{text-align:center;color:#aaa096;font-size:12px;margin-top:8px}
.material-picker{margin:0 0 18px;padding:16px;background:#f8f5f0;border:1px solid #e9e1d8;border-radius:12px}
.material-heading{display:flex;justify-content:space-between;align-items:center;margin-bottom:11px;gap:10px}
.material-heading strong{font-size:14px}.material-heading span{font-size:11px;color:#9a9086}
.material-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px}
.material-option{border:1px solid #e3dbd2;border-radius:9px;background:#fffdf9;padding:10px 5px;color:#746b62;min-width:0;transition:.15s}
.material-option:hover{border-color:#d99a80;transform:translateY(-2px)}
.material-option.active{border:2px solid #e58d70;background:#fff5ef;color:#a65e48;padding:9px 4px;box-shadow:0 3px 10px #e58d7020}
.material-swatch{height:28px;width:38px;margin:0 auto 7px;border-radius:5px;border:1px solid #cfc8bf;box-shadow:inset 0 1px 5px #fff9}
.material-option b{display:block;font-size:12px;white-space:nowrap}.material-option small{display:block;font-size:10px;color:#a49a90;margin-top:3px}
.finish-button{display:block;margin:22px auto 0;border:none;border-radius:30px;background:#e58d70;color:white;padding:12px 32px;opacity:.4;pointer-events:none}
.finish-button.ready{opacity:1;pointer-events:auto}
.finish-panel{display:none;text-align:center;padding:35px 15px}.finish-panel h2{font-size:28px}.finish-panel p{color:#888078}
.finish-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin-top:25px}
.finish-actions button{padding:11px 24px;border-radius:30px;border:1px solid #ded8cf;background:white;color:#6e675e}.finish-actions .primary{background:#e58d70;color:white;border-color:#e58d70}
.object-stage .product{transition:transform .65s cubic-bezier(.2,.75,.25,1),opacity .65s ease}
.object-stage .product.slide-out{transform:translateX(125%) rotate(8deg);opacity:0}
.object-stage .product.slide-in{transform:translateX(-125%) rotate(-8deg);opacity:0}
.achievement-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.achievement{padding:20px;border-radius:12px;background:#fffdf9;border:1px solid #e3ddd5}
.achievement.locked{opacity:.45;filter:grayscale(1)}.achievement h3{font-size:16px;margin:0 0 8px}.achievement p{color:#918980;font-size:13px;margin:0}
.achievement-mark{width:35px;height:35px;background:#f5e4dc;border-radius:50%;margin-bottom:12px}
.record-summary{text-align:center;background:#fffdf9;border:1px solid #e3ddd5;padding:25px;border-radius:13px;margin-bottom:25px}
.record-summary strong{color:#e58d70;font-size:30px}
.achievement-toast{position:fixed;right:24px;bottom:24px;z-index:9999;width:min(340px,calc(100vw - 32px));display:flex;align-items:center;gap:13px;padding:16px 18px;background:#fffdf9;border:1px solid #eadfd5;border-left:5px solid #e58d70;border-radius:13px;box-shadow:0 8px 30px #0002;opacity:0;transform:translate(24px,12px);pointer-events:none;transition:opacity .28s ease,transform .28s ease}
.achievement-toast.show{opacity:1;transform:translate(0,0)}
.achievement-toast-icon{flex:0 0 42px;width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:#f8e6dc;color:#d77e60;font-size:22px;font-weight:900}
.achievement-toast-kicker{font-size:10px;letter-spacing:1.5px;color:#c58a73;margin-bottom:3px}
.achievement-toast h2{font-size:16px;margin:0 0 3px;color:#443b35}
.achievement-toast p{font-size:12px;color:#8e8379;margin:0;line-height:1.45}
@media(max-width:500px){.achievement-toast{right:12px;bottom:12px}}
@media(max-width:750px){.material-grid{grid-template-columns:repeat(3,1fr)}.item-grid{grid-template-columns:repeat(2,1fr)}.achievement-grid{grid-template-columns:repeat(2,1fr)}.game-area{padding:14px}.object-stage{height:300px}.product.tv{width:290px;height:170px}.product.laptop{width:260px;height:175px}header{padding:0 4%}}
@media(max-width:420px){.achievement-grid{grid-template-columns:1fr}.heading h1{font-size:24px}.product.tablet{width:245px;height:180px}.game-top{gap:8px}.game-title h2{font-size:17px}.product.fridge{width:170px;height:260px}.product.window{width:280px;height:220px}}
</style>
</head>
<body>
<header><div class="logo">PEEL<span> IT!</span></div><div class="header-info">JUST PEEL IT OFF.</div></header>
<nav>
<button class="active" onclick="showPage('select',this)">選擇物品</button>
<button onclick="showPage('records',this)">撕膜紀錄</button>
<button onclick="showPage('achievements',this)">成就</button>
</nav>
<div class="achievement-toast" id="achievementToast" role="status" aria-live="polite">
  <div class="achievement-toast-icon">★</div>
  <div><div class="achievement-toast-kicker">ACHIEVEMENT UNLOCKED</div><h2 id="achievementToastName">成就名稱</h2><p id="achievementToastDescription">成就說明</p></div>
</div>
<section id="select" class="page active">
<div class="heading"><h1>今天想撕什麼？</h1><p>那些捨不得撕掉的保護膜，今天全部撕掉吧。</p></div>
<div class="record-summary home-total"><div>累積撕膜次數</div><strong id="homeTotal">0</strong><div style="color:#999;font-size:13px;margin-top:5px">每一次撕除都值得紀念。</div></div>
<div class="item-grid" id="itemGrid"></div>
</section>
<section id="game" class="page">
<div class="game-top">
<button class="back-button" onclick="backToSelect()">← 返回</button>
<div class="game-title"><h2 id="gameName">手機螢幕</h2><p id="gameMethod">角落慢撕</p></div><div style="width:65px"></div>
</div>
<div class="game-area">
<div class="material-picker">
<div class="material-heading"><strong>選擇封膜材質</strong><span>不同材質有不同聲音與質感</span></div>
<div class="material-grid" id="materialGrid"></div>
</div>
<div class="object-stage" id="stage">
<div class="product" id="product">
<div class="product-inner" id="productInner"></div>
<svg class="film-svg" id="filmSvg" viewBox="0 0 1000 1000" preserveAspectRatio="none">
<defs>
<linearGradient id="filmGradient" x1="0" y1="0" x2="1" y2="1">
<stop offset="0" stop-color="#ffffff" stop-opacity=".82"/><stop offset=".24" stop-color="#dceaf0" stop-opacity=".42"/><stop offset=".5" stop-color="#b6ccd5" stop-opacity=".48"/><stop offset=".72" stop-color="#ffffff" stop-opacity=".76"/><stop offset="1" stop-color="#c4d8df" stop-opacity=".42"/>
</linearGradient>
<linearGradient id="curlGradient" x1="0" y1="0" x2="1" y2="1">
<stop offset="0" stop-color="#ffffff" stop-opacity=".78"/><stop offset=".22" stop-color="#ffffff" stop-opacity=".98"/><stop offset=".48" stop-color="#a9c1cb" stop-opacity=".82"/><stop offset=".72" stop-color="#faffff" stop-opacity=".98"/><stop offset="1" stop-color="#718e9a" stop-opacity=".68"/>
</linearGradient>
<filter id="curlShadow" x="-35%" y="-35%" width="180%" height="180%">
<feGaussianBlur in="SourceAlpha" stdDeviation="12" result="blur"/><feOffset in="blur" dx="12" dy="16" result="offsetBlur"/><feComponentTransfer in="offsetBlur" result="shadow"><feFuncA type="linear" slope=".58"/></feComponentTransfer><feMerge><feMergeNode in="shadow"/><feMergeNode in="SourceGraphic"/></feMerge>
</filter>
</defs>
<path id="filmBase" class="film-base"/><path id="filmCurl" class="film-curl"/><path id="filmEdge" class="film-edge"/><path id="filmGlint" class="film-glint"/><path id="filmRidge" class="film-ridge"/>
</svg>
</div>
</div>
<div id="playingPanel">
<div class="instruction" id="instruction">按住封膜任一角，沿斜對角往對面拖曳！</div>
<div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>
<div class="progress-text" id="progressText">撕除進度 0%</div>
<button class="finish-button" id="finishButton" onclick="finishPeeling()">撕乾淨了！</button>
</div>
<div class="finish-panel" id="finishPanel">
<h2>撕乾淨了！</h2><p>終於不用再捨不得了。</p><p id="finishMessage"></p>
<p id="nextMessage">準備好下一件物品了嗎？</p>
</div>
</div>
</section>
<section id="records" class="page">
<div class="heading"><h1>撕膜紀錄</h1><p>看看你已經成功撕掉多少層保護膜。</p></div>
<div class="record-summary"><div>累積撕膜次數</div><strong id="recordTotal">0</strong><div style="margin-top:14px">已完成物品</div><strong id="recordCount">0 / 8</strong><div style="color:#999;font-size:13px;margin-top:5px">每一次撕除都值得紀念。</div></div>
<div class="item-grid" id="recordGrid"></div>
</section>
<section id="achievements" class="page">
<div class="heading"><h1>成就收藏</h1><p>撕膜的路上，也留下了一些紀錄。</p></div>
<div class="record-summary">已解鎖成就<br><strong id="achievementCount">0 / 13</strong></div>
<div class="achievement-grid" id="achievementGrid"></div>
</section>
<script>
const items=[
{id:"phone",name:"全新手機",description:"螢幕角落的保護膜",method:"斜對角剝除",instruction:"從任一角落按住封膜，往對角線方向撕開！",objectClass:""},
{id:"tablet",name:"平板螢幕",description:"大面積透明保護膜",method:"大面積斜撕",instruction:"從任一角落開始，沿斜對角慢慢撕開！",objectClass:"tablet"},
{id:"laptop",name:"筆電外殼",description:"長條型表面貼膜",method:"斜角撕除",instruction:"從貼膜角落掀起，往對角線方向拉！",objectClass:"laptop"},
{id:"tv",name:"電視螢幕",description:"超大面積出廠保護膜",method:"大面積斜撕",instruction:"選一個角落開始，慢慢把整片膜掀起！",objectClass:"tv"},
{id:"window",name:"銀框窗戶",description:"藍色玻璃表面的保護膜",method:"玻璃面斜角剝除",instruction:"從藍色玻璃任一角落掀起，避開銀色鋁框慢慢撕開！",objectClass:"window"},
{id:"fridge",name:"全新冰箱",description:"冰箱門板的大面積保護膜",method:"大面積門板撕除",instruction:"從冰箱門板角落開始，把整片保護膜撕下來！",objectClass:"fridge"},
{id:"box",name:"壓克力收納盒",description:"盒子表面的保護膜",method:"斜角剝除",instruction:"從透明盒子的角落掀起封膜，往對角拉！",objectClass:"box"},
{id:"jar",name:"保養品",description:"瓶身表面透明封膜",method:"弧面斜角撕除",instruction:"從瓶身封膜角落開始，斜斜地撕開！",objectClass:"jar"}
];
const materials=[
{id:"clear",name:"透明薄膜",hint:"輕薄滑順",swatch:"linear-gradient(135deg,#ffffff,#b9d8e3 55%,#ffffff)",colors:["#ffffff","#dceaf0","#b6ccd5","#ffffff","#c4d8df"],frequency:1750,q:.8,volume:.045,texture:"soft",pop:235},
{id:"thick",name:"厚塑膠膜",hint:"厚實皺褶",swatch:"repeating-linear-gradient(135deg,#ffffff 0 5px,#b9c8cc 6px 9px)",colors:["#f8ffff","#d2e0e3","#8faab3","#f7ffff","#9aafb5"],frequency:850,q:.45,volume:.075,texture:"rough",pop:155},
{id:"matte",name:"霧面膜",hint:"柔和沙沙",swatch:"linear-gradient(135deg,#e7e7e2,#b8bdbb)",colors:["#e9ece9","#d5dad7","#aeb9b7","#f0f1ed","#b9c1bf"],frequency:1150,q:1.1,volume:.035,texture:"fine",pop:190},
{id:"foil",name:"鋁箔封膜",hint:"清脆皺響",swatch:"linear-gradient(135deg,#ffffff,#9da5aa 45%,#f7f7f7 70%,#aeb5b9)",colors:["#ffffff","#d2d6d8","#929da3","#ffffff","#a6afb4"],frequency:2600,q:1.8,volume:.085,texture:"crinkle",pop:310},
{id:"holo",name:"雷射幻彩膜",hint:"亮面細響",swatch:"linear-gradient(120deg,#f6b6d6,#b9d7ff,#d6c0ff,#fff0b5)",colors:["#fff5ff","#d8c9ff","#a9c9e8","#fff0fb","#b7dce0"],frequency:2200,q:2.2,volume:.05,texture:"sparkle",pop:270}
];
let selectedMaterial="clear";
const achievements=[
{id:"first",name:"第一次下定決心",description:"完成第一次撕膜。",check:d=>d.total>=1},
{id:"three",name:"越撕越順手",description:"完成三個不同物品。",check:d=>d.completed.length>=3},
{id:"five",name:"撕膜專家",description:"完成五個不同物品。",check:d=>d.completed.length>=5},
{id:"all",name:"封膜終結者",description:"完成全部八個物品。",check:d=>d.completed.length>=8},
{id:"tablet",name:"大面積清除",description:"撕掉平板螢幕的保護膜。",check:d=>d.completed.includes("tablet")},
{id:"jar",name:"瓶身剝膜達人",description:"撕掉保養品的透明封膜。",check:d=>d.completed.includes("jar")},
{id:"appliance",name:"家電也不放過",description:"撕掉路由器或冰箱的保護膜。",check:d=>d.completed.includes("window")||d.completed.includes("fridge")},
{id:"hundred",name:"百撕可樂",description:"累積撕下 100 次封膜。",check:d=>d.total>=100},
{id:"mat-clear",name:"清透手感",description:"使用透明薄膜完成一次撕除。",check:d=>(d.usedMaterials||[]).includes("clear")},
{id:"mat-thick",name:"厚實派",description:"使用厚塑膠膜完成一次撕除。",check:d=>(d.usedMaterials||[]).includes("thick")},
{id:"mat-matte",name:"霧裡看膜",description:"使用霧面膜完成一次撕除。",check:d=>(d.usedMaterials||[]).includes("matte")},
{id:"mat-foil",name:"鋁箔脆響",description:"使用鋁箔封膜完成一次撕除。",check:d=>(d.usedMaterials||[]).includes("foil")},
{id:"mat-holo",name:"幻彩收藏家",description:"使用雷射幻彩膜完成一次撕除。",check:d=>(d.usedMaterials||[]).includes("holo")}
];
let saveData;
try{saveData=JSON.parse(localStorage.getItem("peelItSave"))||{completed:[],total:0,unlocked:[],usedMaterials:[]};}catch(e){saveData={completed:[],total:0,unlocked:[],usedMaterials:[]};}
saveData.completed=(saveData.completed||[]).filter(id=>items.some(item=>item.id===id));
saveData.unlocked=(saveData.unlocked||[]).filter(id=>achievements.some(a=>a.id===id));
saveData.usedMaterials=(saveData.usedMaterials||[]).filter(id=>materials.some(m=>m.id===id));
saveData.total=Number(saveData.total)||0;
let currentItem=null,progress=0,dragging=false,startX=0,startY=0,startProgress=0;
let peelCorner={x:0,y:0},peelVector={x:1/Math.SQRT2,y:1/Math.SQRT2},dragVector={x:1/Math.SQRT2,y:1/Math.SQRT2},peelDiagonal=1000*Math.SQRT2;
let audioContext=null,noiseSource=null,noiseGain=null,transitioning=false,finishTimer=null;
let achievementQueue=[],achievementToastTimer=null,achievementToastBusy=false;
const product=document.getElementById("product");
const filmBase=document.getElementById("filmBase"),filmCurl=document.getElementById("filmCurl"),filmEdge=document.getElementById("filmEdge"),filmGlint=document.getElementById("filmGlint"),filmRidge=document.getElementById("filmRidge");
function save(){try{localStorage.setItem("peelItSave",JSON.stringify(saveData));}catch(e){}}
function showPage(page,button){
document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));document.getElementById(page).classList.add("active");
document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));if(button)button.classList.add("active");
if(page==="records")renderRecords();if(page==="achievements")renderAchievements();
}
function renderItems(){
document.getElementById("homeTotal").textContent=saveData.total;const grid=document.getElementById("itemGrid");grid.innerHTML="";
items.forEach(item=>{const done=saveData.completed.includes(item.id),card=document.createElement("button");card.className="item-card";
card.innerHTML=`<div class="item-preview"><div class="preview-object ${item.objectClass}"></div></div><h3>${item.name}</h3><p>${item.description}</p><span class="done-label">${done?"✓ 已完成":"尚未撕除"}</span>`;
card.onclick=()=>{clearTimeout(finishTimer);transitioning=false;startGame(item.id);};grid.appendChild(card);});
}
function updateMaterialButtons(){
document.querySelectorAll(".material-option").forEach(button=>{
button.classList.toggle("active",button.dataset.materialId===selectedMaterial);
});
}
function renderMaterials(){
const grid=document.getElementById("materialGrid");
if(grid.children.length===materials.length){updateMaterialButtons();return;}
grid.innerHTML="";
materials.forEach(material=>{
const button=document.createElement("button");
button.className="material-option";
button.type="button";
button.dataset.materialId=material.id;
button.innerHTML=`<span class="material-swatch" style="background:${material.swatch}"></span><b>${material.name}</b><small>${material.hint}</small>`;
button.onclick=()=>selectMaterial(material.id);
grid.appendChild(button);
});
updateMaterialButtons();
}
function selectMaterial(id){
if(!materials.some(m=>m.id===id))return;
selectedMaterial=id;
updateMaterialButtons();
applyMaterial();
}
function applyMaterial(){
const material=materials.find(m=>m.id===selectedMaterial)||materials[0];
document.querySelectorAll("#filmGradient stop").forEach((stop,index)=>stop.setAttribute("stop-color",material.colors[index]||material.colors[0]));
const curlColors=material.id==="foil"?["#d9dfe2","#ffffff","#aab3b8","#ffffff","#7d898f"]:material.id==="matte"?["#e4e7e3","#f5f6f3","#c5ceca","#f2f3ef","#aeb9b5"]:material.colors;
document.querySelectorAll("#curlGradient stop").forEach((stop,index)=>stop.setAttribute("stop-color",curlColors[index]||curlColors[0]));product.dataset.material=material.id;
}
function startGame(id,keepPage=false){
currentItem=items.find(item=>item.id===id);if(!currentItem)return;
renderMaterials();progress=0;dragging=false;transitioning=false;
document.getElementById("gameName").textContent=currentItem.name;document.getElementById("gameMethod").textContent=currentItem.method;document.getElementById("instruction").textContent=currentItem.instruction;
product.className="product "+currentItem.objectClass;product.classList.remove("slide-out","slide-in");
document.getElementById("playingPanel").style.display="block";document.getElementById("finishPanel").style.display="none";
document.getElementById("filmSvg").style.display="block";
applyMaterial();filmBase.style.opacity="1";filmCurl.style.opacity="0";filmEdge.style.opacity="1";filmGlint.style.opacity=".8";filmRidge.style.opacity="0";
setObjectFilmShape();updateProgress();
if(!keepPage)showPage("game");
}
function backToSelect(){clearTimeout(finishTimer);transitioning=false;showPage("select",document.querySelector("nav button"));renderItems();}
function clipPolygon(poly,corner,vector,threshold,keepPeeled){
const value=pt=>(pt.x-corner.x)*vector.x+(pt.y-corner.y)*vector.y,inside=pt=>keepPeeled?value(pt)<=threshold:value(pt)>=threshold,out=[];
for(let i=0;i<poly.length;i++){const a=poly[i],b=poly[(i+1)%poly.length],va=value(a),vb=value(b),ia=inside(a),ib=inside(b);
if(ia&&ib)out.push(b);else if(ia&&!ib){const t=(threshold-va)/(vb-va);out.push({x:a.x+(b.x-a.x)*t,y:a.y+(b.y-a.y)*t});}
else if(!ia&&ib){const t=(threshold-va)/(vb-va);out.push({x:a.x+(b.x-a.x)*t,y:a.y+(b.y-a.y)*t});out.push(b);}}
return out;
}
function pathFromPolygon(poly){if(!poly||poly.length<3)return "";return "M"+poly.map(pt=>pt.x.toFixed(2)+" "+pt.y.toFixed(2)).join(" L")+" Z";}
function getPeelFront(threshold){
const corners=[{x:0,y:0},{x:1000,y:0},{x:1000,y:1000},{x:0,y:1000}],hits=[];
for(let i=0;i<4;i++){const a=corners[i],b=corners[(i+1)%4],va=(a.x-peelCorner.x)*peelVector.x+(a.y-peelCorner.y)*peelVector.y,vb=(b.x-peelCorner.x)*peelVector.x+(b.y-peelCorner.y)*peelVector.y;
if(threshold>=Math.min(va,vb)-.001&&threshold<=Math.max(va,vb)+.001&&Math.abs(vb-va)>.001){const t=(threshold-va)/(vb-va);if(t>=0&&t<=1){const pt={x:a.x+(b.x-a.x)*t,y:a.y+(b.y-a.y)*t};if(!hits.some(q=>Math.hypot(q.x-pt.x,q.y-pt.y)<1))hits.push(pt);}}}
if(hits.length<2)return hits;let best=[hits[0],hits[1]],dist=0;
for(let i=0;i<hits.length;i++)for(let j=i+1;j<hits.length;j++){const d=Math.hypot(hits[i].x-hits[j].x,hits[i].y-hits[j].y);if(d>dist){dist=d;best=[hits[i],hits[j]];}}return best;
}
function setFilmPaths(p){
const rect=[{x:0,y:0},{x:1000,y:0},{x:1000,y:1000},{x:0,y:1000}],threshold=peelDiagonal*p;
const remaining=clipPolygon(rect,peelCorner,peelVector,threshold,false),peeled=clipPolygon(rect,peelCorner,peelVector,threshold,true),front=getPeelFront(threshold);
filmBase.setAttribute("d",pathFromPolygon(remaining));filmCurl.setAttribute("d",pathFromPolygon(peeled));
if(front.length===2){const [a,b]=front,mid={x:(a.x+b.x)/2,y:(a.y+b.y)/2},normal={x:-peelVector.y,y:peelVector.x},bend=58+Math.sin(p*Math.PI)*48,control={x:mid.x+normal.x*bend,y:mid.y+normal.y*bend};
filmEdge.setAttribute("d",`M${a.x} ${a.y} Q${control.x} ${control.y} ${b.x} ${b.y}`);
const offset=42,ga={x:a.x-peelVector.x*offset,y:a.y-peelVector.y*offset},gb={x:b.x-peelVector.x*offset,y:b.y-peelVector.y*offset},gm={x:(ga.x+gb.x)/2+normal.x*(bend+8),y:(ga.y+gb.y)/2+normal.y*(bend+8)};
filmGlint.setAttribute("d",`M${ga.x} ${ga.y} Q${gm.x} ${gm.y} ${gb.x} ${gb.y}`);
const ra={x:a.x-peelVector.x*72,y:a.y-peelVector.y*72},rb={x:b.x-peelVector.x*72,y:b.y-peelVector.y*72};
filmRidge.setAttribute("d",`M${ra.x} ${ra.y} Q${mid.x+normal.x*(bend+38)-peelVector.x*72} ${mid.y+normal.y*(bend+38)-peelVector.y*72} ${rb.x} ${rb.y}`);
}else{filmEdge.setAttribute("d","");filmGlint.setAttribute("d","");filmRidge.setAttribute("d","");}
filmBase.style.opacity=remaining.length>=3?"1":"0";filmCurl.style.opacity=p>0&&p<1?"1":"0";filmEdge.style.opacity=p>0&&p<1?"1":"0";filmGlint.style.opacity=p>0&&p<1?".95":"0";filmRidge.style.opacity=p>0&&p<1?".8":"0";
}
function setObjectFilmShape(){
const svg=document.getElementById("filmSvg");
if(currentItem.id==="phone")svg.style.clipPath="inset(0 round 25px)";
else if(currentItem.id==="tablet")svg.style.clipPath="inset(0 round 18px)";
else if(currentItem.id==="laptop")svg.style.clipPath="inset(0 round 10px)";
else if(currentItem.id==="tv")svg.style.clipPath="inset(0 round 8px)";
else if(currentItem.id==="fridge")svg.style.clipPath="inset(0 round 5px)";
else if(currentItem.id==="window")svg.style.clipPath="inset(12px round 2px)";
else if(currentItem.id==="box")svg.style.clipPath="inset(0 round 12px)";
else svg.style.clipPath="inset(0 round 30px 30px 42px 42px)";
}
function choosePeelCorner(event){
const rect=product.getBoundingClientRect(),x=event.clientX-rect.left,y=event.clientY-rect.top,w=rect.width,h=rect.height;
const corners=[{x:0,y:0,vx:1,vy:1},{x:w,y:0,vx:-1,vy:1},{x:w,y:h,vx:-1,vy:-1},{x:0,y:h,vx:1,vy:-1}];
corners.sort((a,b)=>Math.hypot(x-a.x,y-a.y)-Math.hypot(x-b.x,y-b.y));const chosen=corners[0],len=Math.hypot(w,h);
peelCorner={x:chosen.x===0?0:1000,y:chosen.y===0?0:1000};peelVector={x:chosen.vx/Math.SQRT2,y:chosen.vy/Math.SQRT2};dragVector={x:chosen.vx*w/len,y:chosen.vy*h/len};peelDiagonal=1000*Math.SQRT2;
}
function updateProgress(){
progress=Math.max(0,Math.min(1,progress));const percent=Math.round(progress*100);
document.getElementById("progressFill").style.width=percent+"%";document.getElementById("progressText").textContent="撕除進度 "+percent+"%";
setFilmPaths(progress);document.getElementById("finishButton").classList.toggle("ready",progress>=1);
}
function movementToProgress(dx,dy){const rect=product.getBoundingClientRect(),len=Math.hypot(rect.width,rect.height);return(dx*dragVector.x+dy*dragVector.y)/len;}
function startScrapeSound(){
try{const AudioCtx=window.AudioContext||window.webkitAudioContext;if(!AudioCtx)return;if(!audioContext)audioContext=new AudioCtx();if(audioContext.state==="suspended")audioContext.resume();if(noiseSource)stopScrapeSound();
const material=materials.find(m=>m.id===selectedMaterial)||materials[0],bufferSize=audioContext.sampleRate*2,buffer=audioContext.createBuffer(1,bufferSize,audioContext.sampleRate),data=buffer.getChannelData(0);
for(let i=0;i<bufferSize;i++){let sample=Math.random()*2-1;if(material.texture==="crinkle")sample=Math.random()>.965?(Math.random()*2-1)*1.8:sample*.22;else if(material.texture==="fine")sample=sample*.22+Math.sin(i*.035)*.08;else if(material.texture==="rough")sample=sample*.75+Math.sin(i*.008)*.15;else if(material.texture==="sparkle")sample=sample*.38+Math.sin(i*.06)*.12;else sample*=.38;data[i]=sample*.48;}
noiseSource=audioContext.createBufferSource();noiseSource.buffer=buffer;noiseSource.loop=true;const filter=audioContext.createBiquadFilter();filter.type="bandpass";filter.frequency.value=material.frequency;filter.Q.value=material.q;
noiseGain=audioContext.createGain();noiseGain.gain.value=.0001;noiseSource.connect(filter);filter.connect(noiseGain);noiseGain.connect(audioContext.destination);noiseSource.start();
}catch(e){}
}
function updateScrapeSound(amount){if(!noiseGain||!audioContext)return;const material=materials.find(m=>m.id===selectedMaterial)||materials[0],movementFactor=Math.min(1,amount/28);noiseGain.gain.setTargetAtTime(.004+material.volume*movementFactor,audioContext.currentTime,.035);}
function stopScrapeSound(){if(noiseGain&&audioContext)noiseGain.gain.setTargetAtTime(.0001,audioContext.currentTime,.04);if(noiseSource){try{noiseSource.stop(audioContext.currentTime+.15);}catch(e){}noiseSource=null;}noiseGain=null;}
function playPop(){
try{const AudioCtx=window.AudioContext||window.webkitAudioContext;if(!AudioCtx)return;if(!audioContext)audioContext=new AudioCtx();if(audioContext.state==="suspended")audioContext.resume();
const material=materials.find(m=>m.id===selectedMaterial)||materials[0],now=audioContext.currentTime,osc=audioContext.createOscillator(),gain=audioContext.createGain(),noise=audioContext.createBufferSource();
const buffer=audioContext.createBuffer(1,Math.floor(audioContext.sampleRate*.12),audioContext.sampleRate),data=buffer.getChannelData(0);for(let i=0;i<data.length;i++)data[i]=(Math.random()*2-1)*(1-i/data.length);
noise.buffer=buffer;const noiseFilter=audioContext.createBiquadFilter();noiseFilter.type="highpass";noiseFilter.frequency.value=material.frequency*.55;const noiseVol=audioContext.createGain();
noiseVol.gain.setValueAtTime(material.id==="foil"?.11:.045,now);noiseVol.gain.exponentialRampToValueAtTime(.001,now+.12);osc.type=material.id==="foil"?"triangle":"sine";
osc.frequency.setValueAtTime(material.pop,now);osc.frequency.exponentialRampToValueAtTime(material.pop*.28,now+.18);gain.gain.setValueAtTime(.001,now);gain.gain.linearRampToValueAtTime(.12,now+.012);gain.gain.exponentialRampToValueAtTime(.001,now+.2);
osc.connect(gain);gain.connect(audioContext.destination);noise.connect(noiseFilter);noiseFilter.connect(noiseVol);noiseVol.connect(audioContext.destination);osc.start(now);osc.stop(now+.21);noise.start(now);noise.stop(now+.13);
}catch(e){}
}
product.addEventListener("pointerdown",event=>{
if(progress>=1||!currentItem||transitioning)return;dragging=true;startX=event.clientX;startY=event.clientY;startProgress=progress;if(progress===0)choosePeelCorner(event);
product.setPointerCapture(event.pointerId);startScrapeSound();event.preventDefault();
});
product.addEventListener("pointermove",event=>{
if(!dragging||!currentItem)return;const dx=event.clientX-startX,dy=event.clientY-startY,movement=movementToProgress(dx,dy);
progress=Math.min(1,Math.max(0,startProgress+movement));updateProgress();updateScrapeSound(Math.abs(dx)+Math.abs(dy));event.preventDefault();
});
function endDrag(){if(!dragging)return;dragging=false;stopScrapeSound();if(progress>=1)finishPeeling();}
product.addEventListener("pointerup",endDrag);product.addEventListener("pointercancel",endDrag);
function finishPeeling(){
if(!currentItem||progress<1||transitioning)return;transitioning=true;progress=1;updateProgress();stopScrapeSound();playPop();
document.getElementById("filmSvg").style.display="none";
if(!saveData.completed.includes(currentItem.id))saveData.completed.push(currentItem.id);
saveData.total+=1;
if(!saveData.usedMaterials.includes(selectedMaterial))saveData.usedMaterials.push(selectedMaterial);
const newlyUnlocked=checkAchievements();
save();renderItems();
document.getElementById("playingPanel").style.display="none";document.getElementById("finishPanel").style.display="block";
document.getElementById("finishMessage").textContent="你已經撕掉了「"+currentItem.name+"」的「"+(materials.find(m=>m.id===selectedMaterial)?.name||"透明薄膜")+"」！";
const currentIndex=items.findIndex(item=>item.id===currentItem.id),nextItem=items[(currentIndex+1)%items.length];
document.getElementById("nextMessage").textContent="下一個物品："+nextItem.name+"（即將自動開始）";
if(newlyUnlocked.length){achievementQueue.push(...newlyUnlocked);showNextAchievement();}
finishTimer=setTimeout(()=>autoNextItem(nextItem),1250);
}
function autoNextItem(nextItem){
if(!currentItem||!transitioning)return;
product.classList.add("slide-out");
setTimeout(()=>{
startGame(nextItem.id,true);
product.classList.add("slide-in");
requestAnimationFrame(()=>requestAnimationFrame(()=>product.classList.remove("slide-in")));
setTimeout(()=>{transitioning=false;},680);
},650);
}
function replay(){if(currentItem)startGame(currentItem.id);}
function checkAchievements(){
const newlyUnlocked=[];
achievements.forEach(a=>{
if(a.check(saveData)&&!saveData.unlocked.includes(a.id)){
saveData.unlocked.push(a.id);newlyUnlocked.push(a);
}
});
return newlyUnlocked;
}
function showNextAchievement(){
if(achievementToastBusy||!achievementQueue.length)return;
achievementToastBusy=true;
const achievement=achievementQueue.shift();
document.getElementById("achievementToastName").textContent=achievement.name;
document.getElementById("achievementToastDescription").textContent=achievement.description;
const toast=document.getElementById("achievementToast");
toast.classList.add("show");
clearTimeout(achievementToastTimer);
achievementToastTimer=setTimeout(()=>{
toast.classList.remove("show");
achievementToastTimer=setTimeout(()=>{
achievementToastBusy=false;
if(achievementQueue.length)showNextAchievement();
},320);
},3000);
}
function renderRecords(){
document.getElementById("recordCount").textContent=saveData.completed.length+" / "+items.length;document.getElementById("recordTotal").textContent=saveData.total;
const grid=document.getElementById("recordGrid");grid.innerHTML="";
items.forEach(item=>{const done=saveData.completed.includes(item.id),card=document.createElement("div");card.className="item-card";
card.innerHTML=`<div class="item-preview"><div class="preview-object ${item.objectClass}"></div></div><h3>${item.name}</h3><p>${done?"已完成撕除":"尚未解鎖紀錄"}</p>`;grid.appendChild(card);});
}
function renderAchievements(){
checkAchievements();save();document.getElementById("achievementCount").textContent=saveData.unlocked.length+" / "+achievements.length;
const grid=document.getElementById("achievementGrid");grid.innerHTML="";
achievements.forEach(a=>{const unlocked=saveData.unlocked.includes(a.id),card=document.createElement("div");card.className="achievement "+(unlocked?"":"locked");
card.innerHTML=`<div class="achievement-mark"></div><h3>${unlocked?a.name:"尚未解鎖"}</h3><p>${a.description}</p><p style="margin-top:10px;color:#b28b77">${unlocked?"✓ 已獲得":"？？？"}</p>`;grid.appendChild(card);});
}
renderMaterials();renderItems();checkAchievements();save();
</script>
</body>
</html>
