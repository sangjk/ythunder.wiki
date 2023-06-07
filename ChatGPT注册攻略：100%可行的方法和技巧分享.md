简单来讲，[[ChatGPT](https://ifama.top/)](https://ifama.top/) 就是一个极其智能的AI聊天机器人，能够像人类一样聊天交流，懂得也比咱们多，甚至能完成撰写邮件、视频脚本、文案、翻译、代码、客服、写论文等工作。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977188340-f7361188-658e-4c23-9022-f621282b1bc8.png#)
对小孩子来说也许稍显稚嫩，对大学生来说刚刚好，而对姬宝这样的社畜而言简直是降维打击。
这么牛叉的东西当然不少人想要尝试，不过问题也是一大堆，注册问题、网络问题、接码问题、IP问题等等，实在是很难倒腾明白。
所以今天姬宝就给大伙带来一个简单的申请使用 [[ChatGPT](https://ifama.top/)](https://ifama.top/) 方法，准备好迎接光荣的进化吧！
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977188663-cf85b9e1-3b1c-462e-98fb-3b6328571c02.png#)
由于 [[ChatGPT](https://ifama.top/)](https://ifama.top/) 和Bing必应搜索是合作关系，所以新Bing使用的内核还是[[ChatGPT](https://ifama.top/)](https://ifama.top/) 所使用的 GPT3.5 AI模型升级版，比原生 [[ChatGPT](https://ifama.top/)](https://ifama.top/) 还要聪明强大点。
新版Bing搜索地址：bing.com/new
不过新版Bing搜索引擎还未正式开放使用，需要先申请通过方可加入，国内访问新版 Bing 搜索会被重定向到国区版，导致根本无法申请。
第一步，使用新版 Bing 当然需要打开微软家的 Edge 浏览器（Win10以上电脑自带），安装一个扩展插件「Header Editor」，在扩展商店中搜索「Header Editor」扩展，进行安装。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977188931-2b30bd50-e83b-43c1-978a-06febe700f7f.png#)
接下来在电脑桌面新建一个记事本文件，将以下代码粘贴进去：
{
  "request": [
    {
      "enable": true,
      "name": "bing-cn-to-www",
      "ruleType": "redirect",
      "matchType": "prefix",
      "pattern": "https://cn.bing.com/",
      "exclude": "",
      "group": "bing-redirect",
      "isFunction": false,
      "action": "redirect",
      "to": "https://www.bing.com/"
    }
  ],
  "sendHeader": [
    {
      "enable": true,
      "name": "bing",
      "ruleType": "modifySendHeader",
      "matchType": "regexp",
      "pattern": "^http(s?)://www\\.bing\\.com/(.*)",
      "exclude": "",
      "group": "bing-direct",
      "isFunction": false,
      "action": {
        "name": "x-forwarded-for",
        "value": "8.8.8.8"
      }
    }
  ],
  "receiveHeader": [],
  "receiveBody": []
}
粘贴完成后选择将文件另存为任意名称的json格式文件（如ab.json）。下面的 保存类型 选择为 “所有文件”，完成后点击下方的“保存” ，生成到桌面即可，如图所示。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977189227-8233c0ef-44c3-40ee-8376-2695f97902cc.png#)
之后将保存的json文件导入插件「Header Editor」中，导入步骤" 打开「Header Editor」的设置-导出和导入-导入-选择 json 文件-保存"。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977189475-4cc2ca7f-eda4-4689-9810-ddf4216b6f50.png#)
这时再访问新版 Bing 就不会被重定向到CN版本了，注意此时还需要将相关语言设置为英文。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977189916-2c0d9d29-ca05-49c7-b0b7-a729dce1db6e.png#)
最后打开新版Bing，登录微软账户就可以申请加入 [[ChatGPT](https://ifama.top/)](https://ifama.top/) 体验计划啦，目前申请人数较多，需要等待大概4-6天时间。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977190249-ab75ff33-adad-4c6a-a060-e9a6a5708941.png#)
若没有成功的，可以在设置中彻底删除 bing 相关的 Cookie，再输入网址重试即可。
以上文章来源；宝藏姬
![](https://cdn.nlark.com/yuque/0/2023/jpeg/26115951/1685977190491-7a0adb8f-23fc-47bb-9cc9-c91995e642fa.jpeg#)
**以上需要申请。还是没有直接**[**[ChatGPT](https://ifama.top/)**](https://ifama.top/)**官网体验爽，动手能力强的还是去官方注册**
手机验证完成注册步骤就成功了，就可以登录去体验啦~~
登录之后直接点击底部聊天即可开始体验。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977190811-59c21c7b-1528-4114-ad84-d8752e4e060b.png#)

[[ChatGPT](https://ifama.top/)](https://ifama.top/)能做什么？
**一、重构你的代码**
    如果你是一个开发的新人，也许你对代码的规范和代码的复杂度掌握不好，这时候你就可以利用[[ChatGPT](https://ifama.top/)](https://ifama.top/)来重构你的代码，例子如下：
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977191148-4754e4b8-29fb-4d7f-8d73-5ccd54986e75.png#)
这里让[[ChatGPT](https://ifama.top/)](https://ifama.top/)帮我们优化了一下写入文件的代码，不但帮我们简化了代码，还给我们讲述了为啥要这样。如果不明白还可以继续问，如下图：
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977191544-f3281127-6064-49aa-a292-40408cfd42a9.png#)
**二、研究和比较组件**
    现在各种语言的开源框架比较多，那么这些框架都好吗，是不是有时候很忧郁？这时候你可以问问[[ChatGPT](https://ifama.top/)](https://ifama.top/)，[[ChatGPT](https://ifama.top/)](https://ifama.top/)可以帮你研究这些组件，研究的结果可以让你作为参考。如下问题“比较一下.net的网络控件httpclient和RestShar”。
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977192059-be51dad2-45d5-4fc4-9116-cae60e842a08.png#)

[[ChatGPT](https://ifama.top/)](https://ifama.top/)先介绍了两个控件，并列出了两个控件的优缺点，可以供您选择。
**三、帮你理解代码**
    如果你是新手，有看不懂的代码，这时候[[ChatGPT](https://ifama.top/)](https://ifama.top/)可以帮你理解，这样减少你查阅代码知识点的时间。如下是二叉搜索树代码，我们问问[[ChatGPT](https://ifama.top/)](https://ifama.top/)，看[[ChatGPT](https://ifama.top/)](https://ifama.top/)能不能理解。
publicclassSolution{publicvoidRecoverTree(TreeNode root){if(root ==null){return;}        List<int> list =newList<int>();        Stack<TreeNode> stack =newStack<TreeNode>();        TreeNode node = root;// 中序遍历        while (stack.Count != 0 || node != null) {            while (node != null) {                stack.Push(node);                node = node.left;            }            node = stack.Pop();            list.Add(node.val);            node = node.right;        }        int index1 = -1, index2 = -1, value1 = -1, value2 = -1;        int preValue = list[0], value = -1;        // 查找出替换的索引即值        for (int i = 1; i < list.Count; i++) {            value = list[i];            if (preValue > value) {                if (index1 == -1) {                    index1 = i - 1;                    value1 = preValue;                    // 替换的位置相邻                    index2 = i;                    value2 = value;                } else {                    index2 = i;                    value2 = value;                    break;                }            }            preValue = value;        }        // 中序遍历修正        node = root;        int index = 0;        while (stack.Count != 0 || node != null) {            while (node != null) {                stack.Push(node);                node = node.left;            }            node = stack.Pop();            if (index == index1) {                node.val = value2;            } else if (index == index2) {                node.val = value1;                break;            }            node = node.right;            index++;        }    }}

[[ChatGPT](https://ifama.top/)](https://ifama.top/)的回答如下：
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977192403-a65eac24-a6c5-4f93-9e35-f4da830fbe8e.png#)
上面解释得很详细，尽管不是太完美，但也能大概率满足我们的需求。
**四、生成编码框架**
    如果你不想自己写框架，这时[[ChatGPT](https://ifama.top/)](https://ifama.top/)也可以帮助你，你只需要给它几种提示，它就可以生成我们所需的代码框架，以及所选择的技术、框架和版本。给我们省略了大量的时间。如下案例：
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977192791-d40041ce-3c88-47f6-8896-38ec6e9a4594.png#)
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977193109-cba73fd8-759a-4be3-abe2-ff5500384276.png#)
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977193428-1e70d98e-7976-4a48-9c67-148efb56efaa.png#)
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977193688-4c03c838-96a4-4a20-81d7-9e80632627d7.png#)
**五、写项目总结等文档**
    文笔也是大多数程序员的软肋，这下有了[[ChatGPT](https://ifama.top/)](https://ifama.top/)的帮助，让你写文档你不用犯愁了。你可以把你的项目框架，项目的模块，项目周期等提供给[[ChatGPT](https://ifama.top/)](https://ifama.top/)，[[ChatGPT](https://ifama.top/)](https://ifama.top/)可以在几分钟内帮你写一篇文档，这样你就不用为写文章犯愁了，并且大大节省了你的时间。示例如下：
![](https://cdn.nlark.com/yuque/0/2023/png/26115951/1685977193984-88384d05-32ce-4bfe-8099-ef6a75decf44.png#)
当然需要注意的是不能完全照搬，文章的结构比较完美，可以采用，但是细节还需要根据项目的具体情况自己润色一下，毕竟[[ChatGPT](https://ifama.top/)](https://ifama.top/)是AI机器。