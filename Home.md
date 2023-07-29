# Welcome to the smartedu wiki!
### 1. 导航至视频播放页==>按F12打开控制台==>切换至网络页==>搜索“倍速播放”（就是那个弹窗的那段话，没有搜索到的话，刷新一下页面，让他重新加载）==>找到那个xx.js的文件名右键，复制链接地址【https://teacher.ykt.eduyun.cn/js/7914.aaaabdf5.js 】（这个地址会变化的，不必跟我一样）；
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/4a5344f0-3db8-4d1a-8df4-5e69adf3b5d4)

---
### 2. 点击“发起程序”==>再点一下“请求调用堆栈”中的第一个函数（你的可能和我不一样）
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/b0fb3ddf-a72b-41a5-a4ce-a224cda82576)

---
### 3. 点击上述调用堆栈后会自动切换至源码页面，右键标题栏文件名，选择“保存以备替代”（做好之后文件会出现**紫色小圆点**）
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/baa2fa80-b247-47ed-b9b8-e65895d9cc58)

---
### 4. 定位到大概1390行
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/7d06e912-1f3e-4c1e-a152-88971e221f7e)

---
### 5. 添加以下几行代码：
`            if (t == "https://teacher.ykt.eduyun.cn/js/7914.aaaabdf5.js") {
                let ot = t;
                t = "https://raw.githubusercontent.com/Edison-cgx/smartedu/main/m_2828.de557597.js";
                console.log(\`偷梁换柱[${ot}]==>[${t}]\`);
            }
`

![image](https://github.com/Edison-cgx/smartedu/assets/140296586/616e8544-a163-49cd-b199-c2502e72f429)

---
### 3. 保存，刷新页面，油猴脚本开始工作。