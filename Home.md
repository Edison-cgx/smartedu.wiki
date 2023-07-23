# Welcome to the smartedu wiki!
### 1. 导航至视频播放页==>按F12打开控制台==>切换至源码页==>找到chunk-vendors-5d017d22.js文件==>右键选择“保存以备替代”（做好之后文件会出现**紫色小圆点**）

![image](https://github.com/Edison-cgx/smartedu/assets/140296586/a3633f66-dea2-45dd-8718-fcd455853210)

---
### 2. 双击chunk-vendors-5d017d22.js定位到大概1390行，添加以下几行代码：
`
                if (t.includes("/js/2828.de557597.js")) {
                        let ot = t;
                        t = "https://raw.githubusercontent.com/Edison-cgx/smartedu/main/m_2828.de557597.js";
                        console.log(`偷梁换柱[${ot}]==>[${t}]`);
                }
`

![image](https://github.com/Edison-cgx/smartedu/assets/140296586/616e8544-a163-49cd-b199-c2502e72f429)

---
### 3. 保存，刷新页面，油猴脚本开始工作。