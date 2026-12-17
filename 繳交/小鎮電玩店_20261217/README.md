---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://barrychang0526-del.github.io/arcade-town/
📦 **程式碼壓縮檔下載**：https://barrychang0526-del.github.io/arcade-town/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/barrychang0526-del/arcade-town
📝 **HackMD 筆記**：https://hackmd.io/@charles1119/HJNwgzZ-Xx
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:43:13

:::success
```tex!
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開闢一個小說店，可以問東野圭吾小說家的一些問題。
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>街角探險 3D 小鎮</title>

<style>
/* 電腦及手機介面樣式 */
*{
    box-sizing:border-box;
}

[hidden]{
    display:none!important;
}

body{
    margin:0;
    overflow:hidden;
    font:bold 16px/1.5 "Microsoft JhengHei",sans-serif;
    color:#302945;
}

canvas{
    display:block;
    touch-action:none;
}

button,input{
    font:inherit;
    color:inherit;
}

button{
    background:#fff7e2;
    border:2px solid #302945;
    border-radius:14px;
    padding:9px;
    cursor:pointer;
    touch-action:manipulation;
    box-shadow:0 3px #302945;
}

button:active{
    background:#ffe099;
    transform:translateY(2px);
}

button:disabled{
    opacity:.65;
}

#hud,#pad,#ride,#action,#talk,#exit,#map,#hint,#quit{
    position:fixed;
    z-index:2;
}

/* 左上方分數顯示 */
#hud{
    top:12px;
    left:12px;
    background:#fff9e9;
    border:2px solid;
    border-radius:16px;
    padding:10px;
}

/* 手機方向按鈕 */
#pad{
    bottom:20px;
    left:15px;
    display:grid;
    grid-template-columns:repeat(3,46px);
    gap:6px;
}

#pad button{
    height:46px;
    padding:0;
    touch-action:none;
    user-select:none;
}

#pad button:first-child{
    grid-column:2;
}

#pad button:nth-child(2){
    grid-column:1;
}

/* 交通工具選擇 */
#ride{
    bottom:20px;
    left:50%;
    transform:translateX(-50%);
    display:flex;
    gap:5px;
    background:#fff5da;
    padding:6px;
    border-radius:17px;
}

#ride button.active{
    background:#b7e5cc;
}

#action,#talk{
    bottom:20px;
    right:15px;
    background:#ffdb5e;
}

#talk{
    bottom:79px;
    background:#fff9e9;
}

#exit,#map{
    top:12px;
    right:12px;
}

#hint{
    bottom:91px;
    left:50%;
    transform:translateX(-50%);
    background:#302945e8;
    color:white;
    border-radius:18px;
    padding:7px 13px;
    text-align:center;
    max-width:90vw;
}

/* p5.js 電玩遊戲畫面 */
#game{
    position:fixed;
    inset:0;
    width:100%;
    height:100%;
    border:0;
    z-index:5;
}

#quit{
    top:10px;
    right:10px;
    z-index:6;
}

/* 小說問答視窗 */
dialog{
    width:min(92vw,480px);
    max-height:90dvh;
    overflow:auto;
    border:2px solid #302945;
    border-radius:19px;
    background:#fff9e9;
    padding:20px;
}

dialog::backdrop{
    background:#1d162f88;
}

#choices{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:10px;
    margin:15px 0;
}

#choices button.correct{
    background:#ade6b9;
}

#choices button.wrong{
    background:#ffc3be;
}

#ask{
    display:flex;
    gap:6px;
}

#ask input{
    min-width:0;
    flex:1;
    border:2px solid #327c69;
    border-radius:12px;
    padding:8px;
}

#chat{
    white-space:pre-wrap;
    font-weight:500;
}

#atlas{
    max-width:100%;
    height:auto;
}

/* 手機響應式調整 */
@media(max-width:700px){

    #ride{
        top:67px;
        bottom:auto;
        padding:4px;
    }

    #ride button{
        font-size:13px;
        padding:7px;
    }

    #hint{
        bottom:140px;
        font-size:13px;
    }

    #hud{
        font-size:12px;
        max-width:calc(100vw - 90px);
    }
}

</style>
</head>

<body>

<!-- 遊戲資訊與操作按鈕 -->
<div id="hud"></div>

<button id="map">地圖 M</button>
<button id="exit" hidden>回小鎮</button>

<div id="pad">
    <button data-dir="up">▲</button>
    <button data-dir="left">◀</button>
    <button data-dir="down">▼</button>
    <button data-dir="right">▶</button>
</div>

<div id="ride">
    <button data-ride="0">步行</button>
    <button data-ride="1">汽車</button>
    <button data-ride="2">機車</button>
    <button data-ride="3">腳踏車</button>
</div>

<button id="action">開門 E</button>
<button id="talk" hidden>問店員 C</button>

<div id="hint" hidden></div>

<iframe id="game" hidden title="電玩闖關"></iframe>
<button id="quit" hidden>離開遊戲</button>

<!-- 小說闖關視窗 -->
<dialog id="quiz">
    <h2 id="title"></h2>
    <p id="question"></p>

    <div id="choices"></div>

    <p id="feedback"></p>

    <button id="continue">繼續逛書店</button>
    <button id="retry" hidden>重新挑戰</button>
</dialog>

<!-- 東野圭吾作品自由問答 -->
<dialog id="book">
    <h2>東野圭吾作品問答</h2>

    <p>可以詢問作者背景、作品介紹或閱讀推薦。</p>

    <form id="ask">
        <input
            id="query"
            placeholder="例如：白夜行在寫什麼？"
            required
        >
        <button>送出</button>
    </form>

    <p id="chat" role="status"></p>

    <button id="closeBook">繼續逛書店</button>
</dialog>

<!-- 小鎮地圖 -->
<dialog id="mapBox">

    <h2>小鎮地圖</h2>

    <canvas id="atlas" width="400" height="400"></canvas>

    <p>方向鍵移動，E 開門或下車，0～3 切換交通工具。</p>

    <button id="closeMap">繼續遊戲</button>

</dialog>

<script type="module">

import * as T from './lib/three.module.js';

const $ = id => document.getElementById(id);

const clamp = T.MathUtils.clamp;
const side = [-1,1];
const PI = Math.PI;


// ==================================================
// 1. 建立 Three.js 場景
// ==================================================

const renderer = new T.WebGLRenderer({
    antialias:true
});

renderer.shadowMap.enabled = true;
renderer.shadowMap.type = T.PCFSoftShadowMap;

document.body.append(renderer.domElement);

const camera = new T.PerspectiveCamera(51,1,.1,120);

// 建立室外小鎮與小說店室內兩個場景
const town = new T.Scene();
const room = new T.Scene();

town.background = new T.Color(0x9edfff);
room.background = new T.Color(0x2b524a);

// 建立柔和光線及陰影
function light(scene){

    scene.add(
        new T.HemisphereLight(0xffffff,0xffdbba,2)
    );

    const sun = new T.DirectionalLight(0xffead5,1.8);

    sun.position.set(-8,15,9);
    sun.castShadow = true;

    Object.assign(sun.shadow.camera,{
        left:-25,
        right:25,
        top:25,
        bottom:-25,
        far:70
    });

    sun.shadow.camera.updateProjectionMatrix();

    sun.shadow.mapSize.set(1024,1024);
    sun.shadow.normalBias = .03;

    scene.add(sun);
}

light(town);
light(room);

// 自動調整畫布尺寸
function resize(){

    camera.aspect = innerWidth / innerHeight;

    camera.fov = camera.aspect < 1 ? 61 : 51;

    camera.updateProjectionMatrix();

    renderer.setPixelRatio(
        Math.min(devicePixelRatio,1.5)
    );

    renderer.setSize(innerWidth,innerHeight);
}

resize();

addEventListener('resize',resize);


// ==================================================
// 2. 基本模型製作工具
// ==================================================

const cube = new T.BoxGeometry();
const sphere = new T.SphereGeometry(1,16,12);
const poly = new T.DodecahedronGeometry(1);

const materials = new Map();

// 建立群組
function group(p,x=0,y=0,z=0){

    const g = new T.Group();

    g.position.set(x,y,z);

    p.add(g);

    return g;
}

// 建立基本立體模型
function mesh(p,g,c,x,y,z,w=1,h=1,d=1){

    if(typeof c === 'number'){

        if(!materials.has(c)){

            materials.set(
                c,
                new T.MeshLambertMaterial({color:c})
            );
        }

        c = materials.get(c);
    }

    const m = new T.Mesh(g,c);

    m.position.set(x,y,z);
    m.scale.set(w,h,d);

    m.castShadow = true;
    m.receiveShadow = true;

    p.add(m);

    return m;
}

// 方塊
const box = (p,c,x,y,z,w,h,d) =>
    mesh(p,cube,c,x,y,z,w,h,d);

// 球體
const ball = (p,c,x,y,z,r,h=r,d=r) =>
    mesh(p,sphere,c,x,y,z,r,h,d);

// 圓柱
function tube(p,c,x,y,z,r,h,b=r,n=12){

    return mesh(
        p,
        new T.CylinderGeometry(r,b,h,n),
        c,x,y,z
    );
}

// 製作兩點之間的圓柱連桿
function rod(p,c,a,b,r){

    const A = new T.Vector3(...a);
    const B = new T.Vector3(...b);

    const v = B.clone().sub(A);

    const m = tube(
        p,c,
        (A.x+B.x)/2,
        (A.y+B.y)/2,
        (A.z+B.z)/2,
        r,v.length()
    );

    m.quaternion.setFromUnitVectors(
        new T.Vector3(0,1,0),
        v.normalize()
    );

    return m;
}


// ==================================================
// 3. CanvasTexture 招牌及小說海報
// ==================================================

function label(p,text,x,y,z,w,h,bg,fg,art=-1){

    const c = document.createElement('canvas');

    c.width = 800;
    c.height = art < 0 ? 220 : 1000;

    const g = c.getContext('2d');

    g.fillStyle = bg;
    g.fillRect(0,0,c.width,c.height);

    g.strokeStyle = fg;
    g.lineWidth = 12;

    g.strokeRect(
        15,15,c.width-30,c.height-30
    );

    g.fillStyle = fg;
    g.textAlign = 'center';
    g.textBaseline = 'middle';
    g.font = 'bold 110px sans-serif';

    g.fillText(
        text,400,art<0?110:225,730
    );

    // 以原創圖案呈現東野圭吾小說主題
    if(art >= 0){

        g.font = 'bold 46px serif';
        g.fillText('東野圭吾',400,90);

        g.beginPath();

        // 白夜行：月亮與城市剪影
        if(art === 0){

            g.arc(400,495,155,0,2*PI);
            g.fill();

            for(let i=0;i<10;i++){

                g.fillStyle = '#202c46';

                g.fillRect(
                    40+i*73,
                    700-i%3*54,
                    68,245
                );
            }

        // 解憂雜貨店：信封
        }else if(art === 1){

            g.fillRect(145,410,510,300);

            g.strokeStyle = bg;
            g.lineWidth = 10;

            g.moveTo(145,410);
            g.lineTo(400,580);
            g.lineTo(655,410);

            g.stroke();

        // 嫌疑犯X的獻身
        }else{

            g.font = 'bold 460px serif';
            g.fillText('X',400,570);
        }
    }

    const map = new T.CanvasTexture(c);

    map.colorSpace = T.SRGBColorSpace;

    const m = mesh(
        p,
        new T.PlaneGeometry(w,h),
        new T.MeshBasicMaterial({map}),
        x,y,z
    );

    m.castShadow = false;
    m.receiveShadow = false;

    return m;
}


// ==================================================
// 4. 建立 40×40 草地與十字道路
// ==================================================

box(town,0x91d66a,0,-.25,0,40,.5,40);

// 建立十字道路、人行道與斑馬線
for(let i=0;i<2;i++){

    const g = group(town);

    g.rotation.y = i*PI/2;

    box(g,0x687184,0,.01+i*.002,0,5.6,.04,40);

    for(const s of side){

        box(g,0xf5d3a0,s*3.42,.035,11.65,1.5,.12,16.7);

        box(g,0xf5d3a0,s*3.42,.035,-11.65,1.5,.12,16.7);

        // 道路中央虛線
        for(let n=5;n<20;n+=2){

            box(g,0xffdf77,0,.047,s*n,.12,.02,1);
        }

        // 斑馬線
        for(let j=-3;j<=3;j++){

            box(g,0xfff6dc,j*.7,.047,s*3.25,.4,.02,1);
        }
    }
}

const houses = [];
const trees = [];
const stores = [];


// ==================================================
// 5. 建立四棟房屋、電玩店及小說店
// ==================================================

function house(x,front,w,wall,roof,name=''){

    const p = group(town,x,0,front);

    const d = 7;

    for(const s of side){

        // 牆面
        box(
            p,wall,
            s*(w+2.1)/4,2,-.12,
            (w-2.1)/2,4,.24
        );

        box(
            p,wall,
            s*(w/2-.12),2,-d/2,
            .24,4,d
        );

        // 窗戶與窗框
        const a = s*(w/4+.5);

        box(p,0xffebc1,a,1.91,.09,2.3,2.2,.26);
        box(p,0x6fbdcc,a,1.91,.25,2,1.94,.08);

        box(p,0xffebc1,a,1.91,.31,.1,1.94,.07);
        box(p,0xffebc1,a,1.91,.31,2,.1,.07);
    }

    // 後牆與入口上方牆面
    box(p,wall,0,2,-d+.12,w,4,.24);
    box(p,wall,0,3.55,-.12,2.1,.9,.24);

    box(p,0x493348,0,1.55,-2.5,3,3.1,.13);

    // 四角錐屋頂
    box(p,roof,0,4,-d/2,w+.55,.25,d+.55);

    const roofShape = new T.ConeGeometry(
        Math.SQRT1_2,1,4
    );

    roofShape.rotateY(PI/4);

    mesh(
        p,roofShape,roof,
        0,5.4,-d/2,
        w+.55,2.8,d+.55
    );

    // 使用門柱作為旋轉中心
    const door = group(p,-1.05,0,.1);

    box(
        door,
        name.includes('GAME')?0x9a67db:0xa56442,
        1.05,1.55,0,
        2.1,3.1,.16
    );

    box(
        door,0x6cced9,
        1.05,1.85,.11,
        1.73,1.9,.07
    );

    ball(door,0xffd05a,1.83,1.42,.21,.095);

    const h = {
        x,front,w,d,p,door,name
    };

    houses.push(h);

    // 商店招牌與門口裝飾
    if(name){

        const game = name.includes('GAME');

        stores.push(h);

        label(
            p,name,
            0,4.7,.53,
            7.45,1.64,
            game?'#281641':'#fff0c9',
            game?'#ff75cb':'#225945'
        );

        // 商店遮雨棚
        for(let n=0;n<14;n++){

            box(
                p,
                n%2
                ?(game?0xb28aeb:0xffedc7)
                :(game?0x7851bb:0xf58952),
                (n-6.5)*w/14,3.35,.49,
                w/14,.18,1.05
            );
        }

        // 商店門口花盆
        for(const s of side){

            box(
                p,0xc58d56,
                s*2.84,.18,1.03,
                2,.36,.7
            );

            for(let i=0;i<5;i++){

                ball(
                    p,0x43a96b,
                    s*2.84+(i-2)*.35,
                    .42,1.03,.26
                );

                ball(
                    p,i%2?0xffce53:0xf87392,
                    s*2.84+(i-2)*.35,
                    .65,1.03,.12
                );
            }
        }
    }
}

// 電玩店
house(
    -8.8,-5.5,9.5,
    0x562e83,0x392064,
    'GAME 電玩店'
);

// 小說店
house(
    8.8,-5.5,8.6,
    0xffc47a,0x268679,
    '小說店'
);

// 另外兩棟住宅
house(-9,15.3,7.8,0xff967c,0xb74452);
house(9,15.3,7.8,0x8cc5fa,0x41649f);


// ==================================================
// 6. 建立八棵樹
// ==================================================

for(const s of side){

    for(const z of [-15,-6,6,15]){

        const x = s*(Math.abs(z)>10?5:16);

        const p = group(town,x,0,z);

        tube(p,0x916044,0,1.25,0,.22,2.5,.31);

        mesh(
            p,poly,0x4fba70,
            0,3.2,0,
            1.57,1.65,1.4
        );

        mesh(
            p,poly,0x8bd45d,
            .45,4.35,.1,
            1.12,1.18,1.17
        );

        trees.push({x,z,p});
    }
}


// ==================================================
// 7. 建立主角與路人模型
// ==================================================

function person(parent,color,hat=0xf53342){

    const p = group(parent);

    const limbs = [];
    const skin = 0xffbf89;

    // 方塊身體
    box(p,color,0,1.02,0,.72,.72,.46);

    // 球形頭部與頭髮
    ball(p,skin,0,1.79,0,.55,.54,.53);
    ball(p,0x52332e,0,1.9,.12,.575,.48,.52);

    // 帽子
    ball(p,hat,0,2.11,0,.62,.34,.6);
    ball(p,hat,0,2.04,-.43,.55,.06,.49);

    for(const s of side){

        // 眼睛
        ball(
            p,0x302339,
            s*.2,1.77,-.5,
            .045,.065,.04
        );

        // 手腳旋轉關節
        const a = group(p,s*.45,1.27,0);
        const l = group(p,s*.2,.67,0);

        tube(a,color,0,-.16,0,.136,.35);
        ball(a,skin,0,-.43,0,.13,.16,.13);

        tube(l,0x4163a3,0,-.23,0,.16,.48);

        box(
            l,0xf4e4c4,
            0,-.56,-.06,
            .32,.19,.43
        );

        limbs.push({a,l,s});
    }

    return {p,limbs};
}

// 手腳自然擺動
function swing(h,t,power=.58){

    for(const {a,l,s} of h.limbs){

        a.rotation.x = s*Math.sin(t)*power;
        l.rotation.x = -a.rotation.x;
    }
}

// 建立戴紅帽的主角
const hero = person(town,0xffbc38);

box(hero.p,0xe89b3c,0,1,.31,.6,.6,.23);

const pos = hero.p.position;

// 手機版出生位置稍靠近電玩店
pos.set(
    innerWidth<innerHeight?-8.8:0,
    .04,
    4.4
);


// ==================================================
// 8. 建立貓狗寵物
// ==================================================

function animal(parent,cat,color){

    const p = group(parent);

    const legs = [];
    const tail = group(p,0,.4,.34);

    // 身體與頭部
    ball(p,color,0,.37,0,.22,.23,.37);
    ball(p,color,0,.63,-.31,.28,.27,.25);

    ball(p,0xffefd5,0,.55,-.54,.17,.105,.09);
    ball(p,0x302339,0,.61,-.6,.043);

    for(const s of side){

        // 寵物眼睛
        ball(p,0x302339,s*.12,.67,-.52,.034);

        // 貓咪尖耳朵、狗狗垂耳
        if(cat){

            tube(
                p,color,
                s*.16,.86,-.28,
                .01,.22,.13,4
            );

        }else{

            ball(
                p,0x875035,
                s*.25,.65,-.24,
                .11,.23,.1
            );
        }

        // 四隻腳
        for(const k of side){

            const l = group(p,s*.13,.27,k*.2);

            tube(l,color,0,-.11,0,.07,.23);

            legs.push({
                l,
                s:s*k
            });
        }
    }

    // 尾巴
    rod(tail,color,[0,0,0],[0,.32,.26],.06);

    return {p,legs,tail};
}


// ==================================================
// 9. 建立十二位路人及八隻寵物
// ==================================================

const colors = [
    0xfc8e78,
    0x558ae1,
    0x66bd91,
    0xffc55e,
    0xb58ae2,
    0xf898ba
];

// 設定路人的散步路線
const routes = [
    [-13,-3.65,-4.6,-3.65],
    [4.6,-3.65,13,-3.65],
    [-18,3.65,-4.6,3.65],
    [4.6,3.65,18,3.65],
    [-3.63,-18,-3.63,-5],
    [3.63,-18,3.63,-5],
    [-3.63,5,-3.63,18],
    [3.63,5,3.63,18],
    [-18,-3,-18,3],
    [18,-3,18,3],
    [-13,-17,-7,-17],
    [7,18,13,18]
];

const people = routes.map(([x,z,X,Z],i)=>{

    const h = person(
        town,
        colors[i%6],
        colors[(i+2)%6]
    );

    h.p.scale.setScalar(.79+i%3*.045);

    // 前八位路人各自攜帶貓或狗
    const pet = i<8
        ?animal(
            town,
            i%2===0,
            [
                0xe3994a,
                0xc0804b,
                0x838b9c,
                0xf2d69e
            ][i%4]
        )
        :null;

    return {
        h,pet,x,z,X,Z,
        t:(i+.5)/12,
        dir:i%2?1:-1
    };
});

// 更新路人與寵物散步動畫
function citizens(dt,time){

    for(const a of people){

        a.t += a.dir*dt*(
            .11/(1+Math.hypot(a.X-a.x,a.Z-a.z)/8)
        );

        // 走到終點後折返
        if(a.t<=0 || a.t>=1){

            a.t = clamp(a.t,0,1);
            a.dir *= -1;
        }

        const x = T.MathUtils.lerp(a.x,a.X,a.t);
        const z = T.MathUtils.lerp(a.z,a.Z,a.t);

        const angle = Math.atan2(
            (a.x-a.X)*a.dir,
            (a.z-a.Z)*a.dir
        );

        a.h.p.position.set(x,.08,z);
        a.h.p.rotation.y = angle;

        swing(a.h,time*7+a.t);

        // 寵物跟隨路人
        if(a.pet){

            const p = a.pet;

            p.p.position.set(
                x+Math.sin(angle)*1.1,
                .07,
                z+Math.cos(angle)*1.1
            );

            p.p.rotation.y = angle;

            p.tail.rotation.y =
                Math.sin(time*9)*.5;

            for(const {l,s} of p.legs){

                l.rotation.x =
                    s*Math.sin(time*11)*.55;
            }
        }
    }
}


// ==================================================
// 10. 建立汽車、機車及腳踏車
// ==================================================

function wheel(p,x,y,z,r,w){

    const g = group(p,x,y,z);

    mesh(
        g,
        new T.TorusGeometry(r-.06,.06,8,24),
        0x2c293a,
        0,0,0
    ).rotation.y = PI/2;

    tube(
        g,0xa9c5d2,
        0,0,0,
        r*.57,w
    ).rotation.z = PI/2;

    for(let k=0;k<3;k++){

        box(
            g,0xf0eee0,
            0,0,0,
            w+.02,r*1.44,.035
        ).rotation.x = k*PI/3;
    }

    return g;
}

function vehicle(kind,x,z){

    const p = group(town,x,.04,z);

    const wheels = [];

    const c = [
        0,
        0xff663b,
        0x19b7a1,
        0x367dcc
    ][kind];

    const car = kind===1;

    const r = car?.37:kind===2?.34:.43;

    // 汽車模型
    if(car){

        box(p,c,0,.66,0,1.9,.48,3.28);

        box(
            p,0xffd07b,
            0,.97,-1.02,
            1.88,.24,1.21
        );

        box(
            p,c,
            0,.96,1.16,
            1.88,.23,.96
        );

        for(const s of side){

            box(p,c,s*.9,.95,.1,.17,.4,1.47);

            box(
                p,0x6d4135,
                s*.43,1.12,.46,
                .7,.53,.18
            );

            // 車頭燈
            box(
                p,0xffec9c,
                s*.65,.84,-1.67,
                .32,.21,.07
            );

            // 車尾燈
            box(
                p,0xff2c47,
                s*.65,.84,1.67,
                .32,.2,.07
            );

            for(const k of side){

                wheels.push(
                    wheel(
                        p,s*.96,r,k*1.05,r,.21
                    )
                );
            }
        }

        // 擋風玻璃支架
        rod(
            p,0xdddce1,
            [-.84,1.15,-.5],
            [-.84,1.57,-.35],
            .04
        );

        rod(
            p,0xdddce1,
            [.84,1.15,-.5],
            [.84,1.57,-.35],
            .04
        );

        rod(
            p,0xdddce1,
            [-.84,1.57,-.35],
            [.84,1.57,-.35],
            .04
        );

    }else{

        // 機車與腳踏車輪胎
        for(const s of side){

            wheels.push(
                wheel(
                    p,0,r,s*.85,r,
                    kind===2?.17:.065
                )
            );
        }

        // 機車車身
        if(kind===2){

            box(p,c,0,.44,.08,.7,.22,1.49);

            ball(
                p,c,
                0,.73,.4,
                .45,.35,.7
            );

            box(
                p,c,
                0,.87,-.64,
                .69,.89,.21
            );

        }else{

            // 腳踏車三角形車架
            for(const [a,b] of [

                [[0,r,.85],[0,1.04,.16]],

                [[0,r,.85],[0,.47,0]],

                [[0,.47,0],[0,1.04,.16]],

                [[0,.47,0],[0,1.22,-.55]],

                [[0,1.04,.16],[0,1.22,-.55]]

            ]){

                rod(p,c,a,b,.045);
            }
        }

        // 座墊與車把
        box(
            p,0x483640,
            0,1.13,.25,
            .39,.11,.47
        );

        rod(
            p,0xc1d5e1,
            [0,r,-.85],
            [0,1.47,-.42],
            .05
        );

        rod(
            p,0x302945,
            [-.47,1.47,-.42],
            [.47,1.47,-.42],
            .045
        );
    }

    // 建立坐在車上的主角
    const driver = person(p,0xffbc38);

    driver.p.scale.setScalar(car?.67:.76);

    driver.p.position.set(
        0,car?.35:.7,.2
    );

    driver.p.visible = false;

    // 模擬駕駛姿勢
    for(const {a,l} of driver.limbs){

        a.rotation.x = .95;
        l.rotation.x = .95;
    }

    p.rotation.y = kind===1?-PI/2:PI/2;

    return {
        kind,
        p,
        wheels,
        r,
        driver,
        home:p.position.clone(),
        extent:car?1.94:1.31
    };
}

// 將三種交通工具放置於小鎮道路
const fleet = [

    vehicle(1,-6,1.35),

    vehicle(2,5.8,1.55),

    vehicle(3,11.8,1.55)

];


// ==================================================
// 11. 東野圭吾小說題庫
// ==================================================

const books = [

    {
        name:'白夜行',

        q:'兩位主角的故事橫跨多久？',

        a:[
            '十九年',
            '三個月',
            '五年',
            '四十年'
        ],

        info:'從大阪的一宗命案開始，故事橫跨十九年。',

        bg:'#243959',
        fg:'#fff1cc'
    },

    {
        name:'解憂雜貨店',

        q:'三名年輕人收到什麼意想不到的東西？',

        a:[
            '來自過去的煩惱信',
            '藏寶地圖',
            '未來的報紙',
            '失蹤名單'
        ],

        info:'跨越時空的信件串起不同人物的人生。',

        bg:'#1a5d50',
        fg:'#ffdc99'
    },

    {
        name:'嫌疑犯X的獻身',

        q:'石神是哪個科目的老師？',

        a:[
            '數學',
            '英文',
            '音樂',
            '地理'
        ],

        info:'石神擅長數學，湯川學研究物理。',

        bg:'#78394c',
        fg:'#ffebca'
    }

];


// ==================================================
// 12. 建立小說店室內場景
// ==================================================

// 木地板
box(room,0xc88a59,0,-.08,1,19,.15,15);

// 綠色牆面
box(room,0x1e554d,0,4,-5.5,19,8,.3);

for(const s of side){

    box(
        room,0x1e554d,
        s*9,4,1,
        .25,8,13
    );
}

// 木地板紋路
for(let i=0;i<25;i++){

    box(
        room,
        i%2?0xc88a59:0xd39762,
        0,.01,-5.3+i*.56,
        18,.025,.54
    );
}

// 紅色地毯
box(room,0x993d39,0,.035,1.2,13.5,.04,6.3);

// 作品展名稱
box(room,0x7e4c30,0,6.25,-5.25,15,.62,.25);

label(
    room,
    '東 野 圭 吾 作 品 展',
    0,6.27,-5.08,
    11,.88,
    '#194a40','#ffdc99'
);

const wood = 0x845038;

// 製作木質書櫃
function shelf(x,z,w,angle=0){

    const p = group(room,x,0,z);

    p.rotation.y = angle;

    box(
        p,0x59382a,
        0,2.7,0,
        w,5.4,.2
    );

    for(const s of side){

        box(
            p,wood,
            s*w/2,2.7,.2,
            .14,5.4,.58
        );
    }

    // 書櫃每一層的小說
    for(let j=0;j<7;j++){

        box(
            p,0xbf824d,
            0,j*.76+.1,.21,
            w,.11,.57
        );

        for(let i=0;i<Math.floor(w/.25)-1;i++){

            let h = .36+(i+j)%4*.07;

            box(
                p,
                colors[(i+j)%6],
                -w/2+.23+i*.25,
                j*.76+.17+h/2,
                .24,
                .23,h,.29
            ).castShadow = false;
        }
    }
}

// 左右兩側書櫃
for(const s of side){

    for(const z of [-3.45,0,3.45]){

        shelf(
            s*8.6,z,3.4,-s*PI/2
        );
    }
}

const rings = [];
const posters = [];

// 建立三個東野圭吾作品展示區
books.forEach((b,i)=>{

    const x = (i-1)*4.6;

    b.x = x;

    shelf(x,-5.2,4.45);

    // 海報畫框
    box(
        room,wood,
        x,3.77,-4.76,
        2.84,3.9,.19
    );

    // 東野圭吾小說主題海報
    const picture = label(
        room,b.name,
        x,3.77,-4.64,
        2.7,3.7,
        b.bg,b.fg,i
    );

    picture.userData.book = i;

    posters.push(picture);

    // 作品展示桌
    box(
        room,wood,
        x,.59,-3.48,
        2.8,1.18,1.02
    );

    box(
        room,0xc78d57,
        x,1.23,-3.48,
        3,.15,1.12
    );

    // 吊燈
    tube(
        room,0xe3b150,
        x,5.65,-3.45,
        .12,.39,.49
    );

    ball(
        room,0xffedd0,
        x,5.45,-3.45,
        .23,.15,.23
    );

    // 地面的答題感應光圈
    const ring = mesh(

        room,

        new T.RingGeometry(.76,.89,32),

        new T.MeshBasicMaterial({
            color:0xffcf57,
            side:T.DoubleSide
        }),

        x,.065,-1.7
    );

    ring.rotation.x = -PI/2;

    rings.push(ring);

});

// 小說店店員
const clerk = person(
    room,0x328d70,0x8a5f42
);

clerk.p.position.set(0,.18,-4.35);
clerk.p.rotation.y = PI;


// ==================================================
// 13. 遊戲狀態及鍵盤操作
// ==================================================

let mode = 'walk';

let target = null;
let active = null;

let velocity = 0;
let elapsed = 0;

let gameScore = 0;
let cleared = false;

let records = [
    null,
    null,
    null
];

let phase = 0;

const keys = new Set();

// 支援方向鍵及 WASD
const keyMap = {

    ArrowUp:'up',
    ArrowDown:'down',
    ArrowLeft:'left',
    ArrowRight:'right',

    KeyW:'up',
    KeyS:'down',
    KeyA:'left',
    KeyD:'right'

};

const paused = () =>
    !!document.querySelector('dialog[open]');

const canMove = () =>
    mode==='walk'||mode==='room';

function clear(){

    keys.clear();
}

// 更新遊戲目前狀態
function setMode(v){

    mode = v;
    elapsed = 0;

    clear();
    hud();
}

// 更新左上角得分及按鈕
function hud(){

    const inside = mode==='room';

    $('hud').textContent = inside

        ?'街角小說店　得分 '
            +records.filter(v=>v===true).length
            +' / 3'

        :(cleared?'闖關完成':'電玩小鎮')
            +'　電玩 '+gameScore+' / 3'
            +'　小說 '
            +records.filter(v=>v===true).length
            +' / 3';

    $('ride').hidden = mode!=='walk';
    $('map').hidden = inside;

    $('talk').hidden = !inside;
    $('exit').hidden = !inside;

    document.querySelectorAll(
        '[data-ride]'
    ).forEach(b=>{

        b.classList.toggle(
            'active',
            Number(b.dataset.ride)===(active?.kind??0)
        );
    });
}

// 提示玩家進行互動
function hint(text,action,enabled){

    $('hint').textContent = text;
    $('hint').hidden = !text;

    $('action').textContent = action+' E';
    $('action').disabled = !enabled;
}

// 鍵盤操作
addEventListener('keydown',e=>{

    if(paused()||!canMove())return;

    if(keyMap[e.code]){

        keys.add(keyMap[e.code]);

        e.preventDefault();
    }

    if(e.repeat)return;

    // 開門、答題或上下車
    if(e.code==='KeyE'||e.code==='Space'){

        e.preventDefault();

        interact();
    }

    // 0至3切換交通工具
    if(mode==='walk'&&/^[0-3]$/.test(e.key)){

        ride(Number(e.key));
    }

    // C與店員問答
    if(mode==='room'&&e.code==='KeyC'){

        $('book').showModal();
    }

    // Esc離開小說店
    if(mode==='room'&&e.code==='Escape'){

        leaveRoom();
    }

    // M開啟地圖
    if(mode==='walk'&&e.code==='KeyM'){

        showMap();
    }
});

addEventListener(
    'keyup',
    e=>keys.delete(keyMap[e.code])
);

addEventListener('blur',clear);

document.addEventListener(
    'visibilitychange',
    clear
);


// ==================================================
// 14. 手機方向控制
// ==================================================

document.querySelectorAll(
    '[data-dir]'
).forEach(b=>{

    b.onpointerdown = e=>{

        if(!canMove()||paused())return;

        e.preventDefault();

        b.setPointerCapture(e.pointerId);

        keys.add(b.dataset.dir);
    };

    b.onpointerup =
    b.onpointercancel =
    b.onlostpointercapture =
        ()=>keys.delete(b.dataset.dir);

});

// 計算移動方向，避免斜向移動速度過快
function direction(){

    const x =
        +keys.has('right')-+keys.has('left');

    const z =
        +keys.has('down')-+keys.has('up');

    const l = Math.hypot(x,z)||1;

    return [x/l,z/l];
}


// ==================================================
// 15. 碰撞偵測及小鎮邊界
// ==================================================

function blocked(x,z,r,skip=null){

    // 不可以離開40×40的小鎮
    if(
        Math.abs(x)>20-r ||
        Math.abs(z)>20-r
    ){

        return true;
    }

    // 不可以穿越房屋
    if(houses.some(h=>

        Math.hypot(

            Math.max(
                0,
                Math.abs(x-h.x)-h.w/2
            ),

            Math.max(
                0,
                Math.abs(z-h.front+h.d/2)-h.d/2
            )

        )<r

    )){

        return true;
    }

    // 不可以穿越樹木
    if(trees.some(t=>

        Math.hypot(x-t.x,z-t.z)<r+.3

    )){

        return true;
    }

    // 車輛碰撞偵測
    return fleet.some(v=>{

        if(v===skip)return false;

        const dx = x-v.p.position.x;
        const dz = z-v.p.position.z;

        const a = v.p.rotation.y;

        return Math.hypot(

            Math.max(
                0,
                Math.abs(
                    dx*Math.cos(a)-dz*Math.sin(a)
                )-(v.kind===1?1:.46)
            ),

            Math.max(
                0,
                Math.abs(
                    dx*Math.sin(a)+dz*Math.cos(a)
                )-(v.kind===1?1.65:1.28)
            )

        )<r;
    });
}

// 尋找附近沒有障礙物的位置
function free(x,z,r,skip){

    for(let d=0;d<=7;d+=.5){

        for(let i=0;i<16;i++){

            const a = i*PI/8;

            const X = x+d*Math.cos(a);
            const Z = z+d*Math.sin(a);

            if(!blocked(X,Z,r,skip)){

                return new T.Vector3(X,.04,Z);
            }
        }
    }

    return null;
}

// 判斷玩家是否靠近商店
function nearStore(){

    return stores.find(h=>

        Math.abs(pos.x-h.x)<1.8 &&
        pos.z>h.front &&
        pos.z<h.front+3.05

    );
}

// 判斷玩家是否靠近車輛
function nearCar(){

    return fleet.find(v=>

        v.p.position.distanceTo(pos)<v.extent+1.1

    );
}


// ==================================================
// 16. 切換步行、汽車、機車及腳踏車
// ==================================================

function ride(kind,near=false){

    if(
        mode!=='walk' ||
        paused() ||
        (active?.kind??0)===kind
    ){

        return;
    }

    const next = fleet.find(v=>v.kind===kind);
    const old = active;

    if(old){

        old.driver.p.visible = false;

        // 舊車回到附近安全停車位置
        const lot = free(
            old.home.x,
            old.home.z,
            old.extent,
            old
        );

        if(lot){

            old.p.position.copy(lot);
        }
    }

    const lane =
        next &&
        pos.z<-.2 &&
        pos.z>-5.5 &&
        Math.abs(pos.x)>4;

    const point = near

        ?next.p.position.clone()

        :free(
            pos.x,
            lane?-1:pos.z,
            next?.extent??.57,
            next
        );

    // 避免上下車時卡在房屋中
    if(!point){

        if(old){

            old.p.position.copy(pos);
            old.driver.p.visible = true;
        }

        return;
    }

    active = next??null;

    velocity = 0;

    clear();

    pos.copy(point);

    // 上車後隱藏步行角色
    hero.p.visible = !active;

    if(active){

        active.p.position.copy(pos);

        active.p.rotation.y = lane

            ?Math.sign(pos.x)*PI/2

            :hero.p.rotation.y;

        active.driver.p.visible = true;
    }

    hud();
}

// 手機交通工具按鈕
document.querySelectorAll(
    '[data-ride]'
).forEach(b=>{

    b.onclick = ()=>
        ride(Number(b.dataset.ride));
});


// ==================================================
// 17. 商店開門與互動
// ==================================================

function interact(){

    if(paused())return;

    // 小說店內的互動
    if(mode==='room'){

        if(pos.z>3.8){

            leaveRoom();

        }else{

            const i = bookNear();

            if(i>=0){

                question(i);
            }
        }

        return;
    }

    if(mode!=='walk')return;

    // 駕駛中按E可以下車
    if(active){

        ride(0);

        return;
    }

    target = nearStore();

    // 靠近商店時開門
    if(target){

        setMode('opening');

        hero.p.rotation.y = 0;

    }else{

        const v = nearCar();

        if(v){

            ride(v.kind,true);
        }
    }
}

$('action').onclick = interact;


// ==================================================
// 18. 進入原本的 p5.js 電玩遊戲
// ==================================================

function launchGame(){

    setMode('playing');

    $('game').hidden = false;
    $('quit').hidden = false;

    // 連接原本的遊戲資料夾
    $('game').src = './game/index.html';
}

$('game').onload = ()=>{

    if(mode==='playing'){

        $('game').contentWindow.focus();
    }
};

// 電玩遊戲完成後返回小鎮
function leaveGame(score){

    if(Number.isInteger(score)){

        gameScore = score;
        cleared = true;
    }

    $('game').hidden = true;
    $('quit').hidden = true;

    $('game').removeAttribute('src');

    // 將角色放回電玩店入口
    pos.set(
        target.x,
        .04,
        target.front-.9
    );

    hero.p.rotation.y = PI;

    // 播放從商店跑出來的動作
    setMode('running');
}

// 接收 p5.js 遊戲完成及得分訊息
window.addEventListener('message',e=>{

    if(
        mode!=='playing' ||
        e.source!==$('game').contentWindow ||
        e.origin!==location.origin
    ){

        return;
    }

    if(

        e.data?.type==='game-cleared' &&

        Number.isInteger(e.data.score) &&

        e.data.score>=0 &&

        e.data.score<=3

    ){

        leaveGame(e.data.score);
    }
});

$('quit').onclick = ()=>{

    if(mode==='playing'){

        leaveGame();
    }
};


// ==================================================
// 19. 進入及離開小說店
// ==================================================

function enterRoom(){

    // 將主角轉移至小說店室內場景
    room.add(hero.p);

    pos.set(0,.06,1.3);

    hero.p.rotation.y = 0;

    setMode('room');
}

function leaveRoom(){

    if(mode!=='room'||paused())return;

    // 將主角轉回室外小鎮
    town.add(hero.p);

    pos.set(
        target.x,
        .04,
        target.front-.9
    );

    hero.p.rotation.y = PI;

    setMode('running');
}

$('exit').onclick = leaveRoom;


// ==================================================
// 20. 小說店三關問答
// ==================================================

// 判斷角色靠近哪一本小說的展示區
function bookNear(){

    return books.findIndex(b=>

        Math.abs(pos.x-b.x)<1.85 &&
        pos.z<.55

    );
}

function question(i){

    if(mode!=='room'||paused())return;

    clear();

    const b = books[i];

    $('title').textContent =
        '《'+b.name+'》';

    $('question').textContent = b.q;

    $('feedback').textContent = '';

    $('choices').replaceChildren();

    // 隨機排列四個選項
    const order = [0,1,2,3];

    for(let j=3;j>0;j--){

        const k = Math.floor(
            Math.random()*(j+1)
        );

        [order[k],order[j]] =
            [order[j],order[k]];
    }

    // 顯示答題結果
    function result(){

        [...$('choices').children].forEach(
            (btn,n)=>{

                btn.disabled = true;

                if(order[n]===0){

                    btn.className = 'correct';
                }
            }
        );

        $('feedback').textContent =

            (
                records[i]
                ?'答對了！'
                :'正解：'+b.a[0]+'。'
            )

            +b.info;

        $('retry').hidden =
            records.includes(null);

        hud();
    }

    // 建立四個答案按鈕
    for(const n of order){

        const btn = document.createElement('button');

        btn.textContent = b.a[n];

        btn.onclick = ()=>{

            if(records[i]!==null)return;

            records[i] = n===0;

            if(n!==0){

                btn.className = 'wrong';
            }

            result();
        };

        $('choices').append(btn);
    }

    $('retry').hidden = true;

    // 已回答過的題目不重複計分
    if(records[i]!==null){

        result();
    }

    $('quiz').showModal();
}

$('continue').onclick = ()=>
    $('quiz').close();

// 三道題目完成後可重新挑戰
$('retry').onclick = ()=>{

    records = [
        null,
        null,
        null
    ];

    $('quiz').close();

    hud();
};


// ==================================================
// 21. 東野圭吾小說店員自由問答
// ==================================================

$('talk').onclick = ()=>{

    clear();

    $('book').showModal();
};

$('closeBook').onclick = ()=>
    $('book').close();

// 使用關鍵字比對預先建立的小說知識庫
const qa = [

    [
        /白夜行/,
        '一宗大阪命案牽起亮司與雪穗的人生，故事橫跨十九年。'
    ],

    [
        /解憂|雜貨|溫暖/,
        '三名年輕人在老店收到來自過去的煩惱信。'
    ],

    [
        /嫌疑|湯川|石神/,
        '數學老師石神與物理學家湯川學展開推理交鋒。'
    ],

    [
        /放學後|出道/,
        '1985年以《放學後》獲江戶川亂步賞。'
    ],

    [
        /得獎|直木/,
        '《嫌疑犯X的獻身》獲第134屆直木賞。'
    ],

    [
        /推薦|入門|作品/,
        '喜歡推理可讀《嫌疑犯X的獻身》，喜歡溫暖故事可讀《解憂雜貨店》。'
    ],

    [
        /東野|作者|生平|出生/,
        '東野圭吾是1958年生於大阪的日本推理小說家，曾擔任工程師。'
    ]

];

// 玩家輸入問題後尋找相符回答
$('ask').onsubmit = e=>{

    e.preventDefault();

    const q = $('query').value.trim();

    $('chat').textContent =

        qa.find(
            ([pattern])=>pattern.test(q)
        )?.[1]

        ??'目前尚未收錄這個問題，可以問我推薦作品或上述三本小說。';
};


// ==================================================
// 22. 點擊小說海報進入問答
// ==================================================

const ray = new T.Raycaster();

renderer.domElement.addEventListener(
    'click',
    e=>{

        if(mode!=='room'||paused())return;

        ray.setFromCamera(

            new T.Vector2(

                e.clientX/innerWidth*2-1,

                -e.clientY/innerHeight*2+1
            ),

            camera
        );

        const hit = ray.intersectObjects(
            posters
        )[0];

        if(hit){

            question(
                hit.object.userData.book
            );
        }
    }
);


// ==================================================
// 23. 小鎮地圖
// ==================================================

function showMap(){

    if(mode!=='walk'||paused())return;

    clear();

    velocity = 0;

    const c = $('atlas').getContext('2d');

    // 地圖草地
    c.fillStyle = '#a8d77c';

    c.fillRect(0,0,400,400);

    // 十字道路
    c.fillStyle = '#7e8496';

    c.fillRect(172,0,56,400);
    c.fillRect(0,172,400,56);

    // 地圖房屋位置
    for(const h of houses){

        c.fillStyle = h.name.includes('GAME')

            ?'#66429d'

            :h.name
                ?'#318155'
                :'#c28a7f';

        c.fillRect(

            200+(h.x-h.w/2)*10,

            200+(h.front-h.d)*10,

            h.w*10,

            h.d*10
        );

        c.font = 'bold 13px sans-serif';
        c.fillStyle = 'white';
        c.textAlign = 'center';

        c.fillText(

            h.name
                ?h.name.replace('GAME ','')
                :'住宅',

            200+h.x*10,

            200+(h.front-h.d/2)*10
        );
    }

    // 紅點代表玩家目前位置
    c.fillStyle = '#ff383e';

    c.beginPath();

    c.arc(
        200+pos.x*10,
        200+pos.z*10,
        7,0,2*PI
    );

    c.fill();

    $('mapBox').showModal();
}

$('map').onclick = showMap;

$('closeMap').onclick = ()=>{

    $('mapBox').close();
};


// ==================================================
// 24. 更新商店及問答提示
// ==================================================

function updateHints(){

    if(mode==='room'){

        const i = bookNear();

        hint(

            pos.z>3.8

                ?'回到街上'

                :i<0

                    ?'走近光圈或點選海報'

                    :books[i].name,

            pos.z>3.8?'離店':'答題',

            pos.z>3.8||i>=0
        );

        // 答對綠色、答錯紅色、未答黃色
        rings.forEach((r,i)=>{

            r.material.color.setHex(

                records[i]===null

                    ?0xffcf57

                    :records[i]

                        ?0x67e49d

                        :0xff8555
            );
        });

    }else if(mode==='walk'){

        const h = nearStore();

        const v = nearCar();

        if(active){

            hint('','下車',true);

        }else if(h){

            hint(
                '進入 '+h.name,
                '開門',
                true
            );

        }else if(v){

            hint(
                '靠近交通工具',
                '上車',
                true
            );

        }else{

            hint('','開門',false);
        }

    }else{

        hint('','開門',false);
    }
}


// ==================================================
// 25. 主程式與動畫更新
// ==================================================

const clock = new T.Clock();

function animate(){

    requestAnimationFrame(animate);

    const dt = Math.min(
        clock.getDelta(),
        .075
    );

    // 答題或進入電玩時暫停室外更新
    if(paused()||mode==='playing')return;

    elapsed += dt;

    const before = pos.clone();

    const [x,z] = direction();

    // 室外移動
    if(mode==='walk'){

        // 不同交通工具有不同速度
        const maxSpeed = active

            ?[0,11,9,7.4][active.kind]

            :5.4;

        velocity = active

            ?(
                x||z

                    ?Math.min(
                        maxSpeed,
                        velocity+dt*22
                    )

                    :Math.max(
                        0,
                        velocity-dt*42
                    )
            )

            :maxSpeed;

        // 平滑旋轉人物與車輛
        if(x||z){

            const angle = Math.atan2(-x,-z);

            const object = active
                ?active.p
                :hero.p;

            const delta =
                angle-object.rotation.y;

            object.rotation.y +=

                Math.atan2(
                    Math.sin(delta),
                    Math.cos(delta)
                )

                *Math.min(1,dt*13);
        }

        // 分段移動，防止高速穿越牆面
        const n = Math.max(
            1,
            Math.ceil(dt*velocity/.15)
        );

        const r = active?.extent??.57;

        for(let j=0;j<n;j++){

            const nx =
                pos.x+x*velocity*dt/n;

            const nz =
                pos.z+z*velocity*dt/n;

            if(!blocked(nx,pos.z,r,active)){

                pos.x = nx;
            }

            if(!blocked(pos.x,nz,r,active)){

                pos.z = nz;
            }
        }

        // 駕駛交通工具的輪胎旋轉
        if(active){

            active.p.position.copy(pos);

            for(const w of active.wheels){

                w.rotation.x -=

                    before.distanceTo(pos)/active.r;
            }

            hero.p.rotation.y =
                active.p.rotation.y;

            // 腳踏車踩踏板動畫
            if(active.kind===3){

                for(const {l,s} of active.driver.limbs){

                    l.rotation.x =
                        .95+s*Math.sin(phase)*.5;
                }
            }
        }

    // 小說店室內移動
    }else if(mode==='room'){

        pos.x = clamp(
            pos.x+x*dt*4.5,
            -6.3,6.3
        );

        pos.z = clamp(
            pos.z+z*dt*4.5,
            -2.12,4.9
        );

        if(x||z){

            hero.p.rotation.y =
                Math.atan2(-x,-z);
        }

    // 商店門旋轉打開
    }else if(mode==='opening'){

        target.door.rotation.y = Math.min(
            PI/2,
            elapsed*2.5
        );

        // 將角色平滑對準門口
        pos.x +=

            (target.x-pos.x)

            *Math.min(1,dt*10);

        if(target.door.rotation.y===PI/2){

            pos.x = target.x;

            setMode('entering');
        }

    // 主角走進商店
    }else if(mode==='entering'){

        pos.z -= dt*3.5;

        if(pos.z<target.front-1.05){

            if(target.name.includes('GAME')){

                launchGame();

            }else{

                enterRoom();
            }
        }

    // 主角從商店跑出來
    }else if(mode==='running'){

        pos.z += dt*6;

        if(pos.z>=target.front+3.6){

            setMode('closing');
        }

    // 商店門自動關閉
    }else if(mode==='closing'){

        target.door.rotation.y = Math.max(
            0,
            PI/2-elapsed*3
        );

        if(!target.door.rotation.y){

            target = null;

            setMode('walk');
        }
    }

    // 主角走路手腳擺動
    const distance = before.distanceTo(pos);

    phase += distance*3.2;

    swing(
        hero,
        phase,
        distance>.0001?.63:0
    );

    if(mode==='playing')return;

    updateHints();


// ==================================================
// 26. 相機平滑跟隨角色
// ==================================================

    const indoor = mode==='room';

    const portrait = innerWidth<innerHeight;

    const want = indoor

        ?new T.Vector3(

            pos.x*(portrait?1:.65),

            portrait?5.3:5.8,

            10.2+pos.z*.6
        )

        :new T.Vector3(

            pos.x,

            active?8:6,

            pos.z+(portrait?9:10.7)
        );

    camera.position.lerp(
        want,
        Math.min(1,dt*10)
    );

    camera.rotation.x = indoor

        ?(portrait?-.3:-.24)

        :(active?-.37:portrait?-.335:-.245);

    // 更新室外路人及寵物
    if(!indoor){

        citizens(dt,clock.elapsedTime);

        // 避免房屋遮擋主角
        for(const h of houses){

            h.p.visible = !(

                pos.z<h.front-h.d+.1 &&

                camera.position.z>h.front-h.d &&

                Math.abs(pos.x-h.x)<h.w/2+6
            );
        }

        // 避免樹木近距離遮擋主角
        for(const t of trees){

            t.p.visible = !(

                t.z>pos.z &&

                t.z<camera.position.z+2 &&

                Math.abs(pos.x-t.x)<2
            );
        }
    }

    // 依照玩家狀態顯示室內或室外場景
    renderer.render(
        indoor?room:town,
        camera
    );
}

// 啟動遊戲
hud();

camera.position.set(
    pos.x,
    6,
    pos.z+10.7
);

animate();

</script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 5 / 8 項（打包時間：2026/12/17 15:33:47）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 4）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [x] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [x] 繳交資料夾已上傳到學校作業區　*自行勾選*
