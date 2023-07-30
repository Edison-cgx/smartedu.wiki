# Welcome to the smartedu wiki!
### 1. 导航至视频播放页==>按F12打开控制台==>切换至网络页==>搜索“倍速播放”（就是那个弹窗的那段话，没有搜索到的话，刷新一下页面，让他重新加载）==>根据搜索结果，找到那个xxx.js的文件名右键，复制链接地址【https://teacher.ykt.eduyun.cn/js/7914.aaaabdf5.js 】记下来，后面会用到。（这个地址、文件名会变化的，不必跟我一样）；
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/4a5344f0-3db8-4d1a-8df4-5e69adf3b5d4)

---
### 2. 点击“发起程序”==>再点一下“请求调用堆栈”中的第一个函数K右边的蓝色连接（你的可能和我不一样，点第一个就行了）
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/b0fb3ddf-a72b-41a5-a4ce-a224cda82576)

---
### 3. 点击上述调用堆栈后会自动切换至源码页面，右键标题栏文件名，选择“保存以备替代”（做好之后文件会出现**紫色小圆点**）
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/baa2fa80-b247-47ed-b9b8-e65895d9cc58)

---
### 4. 定位到大概1390行（注意看文件名左边，会出现前面提到的**紫色小圆点**）
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/7d06e912-1f3e-4c1e-a152-88971e221f7e)

---
### 5. 添加以下几行代码，特别注意t== "是你步骤1中复制的链接地址，你的地址很可能和我不一样"：
- 再说一次：你的地址很可能和我不一样，务必改成**步骤1**中的地址！
- 再说两次：复制后务必**务必**改成**步骤1**中，你右键复制的地址！
- 再说三次：是你**步骤1**中复制的地址，很可能和我**不一样**，今天和明天也可能**不同**（网站可能更新了）
- **代码如下：**

`            if (t == "https://teacher.ykt.eduyun.cn/js/7914.aaaabdf5.js") {
                let ot = t;
                t = "https://raw.githubusercontent.com/Edison-cgx/smartedu/main/fix.js";
                console.log("偷梁换柱");
            }
`
![image](https://github.com/Edison-cgx/smartedu/assets/140296586/d066abd2-4c96-4e35-a1be-1861be838ea7)

---
### 6. 保存，刷新页面，油猴脚本开始工作，此时可以倍速、后台播放。

---
### 7. 出现问题，请仔细检测上述步骤，特别是步骤5！！！
- 改完后如果网页加载出错，请效仿我的【[fix.js](https://github.com/Edison-cgx/smartedu/blob/08b83ee6e36d50baef88aecffd822f1ab06c9b62/fix.js)】文件，把步骤1中的两个检测函数屏蔽了：be（倍速检测）、e（后台检测），可搜索console.log，我已经打好标记了。再把改完后的文件上传到[GitHub](https://github.com/)、[码云](https://gitee.com/)（这个好，国产的，文件加载快，我是为了避免查水表才用github的）或者什么地方，再把t改为你upload的URL，大概步骤如下：
> 1. 下载步骤1中的js文件
> 2. 格式化方便编辑 https://www.qianbo.com.cn/Tool/Beautify/Js-Formatter.html
> 3. 屏蔽检测函数，然后上传github
> 4. 偷梁换柱，替换原来的检测文件
> 5. 最后，如果你用github，可以给我推一个Pull requests^_^