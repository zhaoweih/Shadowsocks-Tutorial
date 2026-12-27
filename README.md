[🌏English](./README_en.md)

**[全部文章目录](https://github.com/zhaoweih/Shadowsocks-Tutorial/wiki/%E7%9B%AE%E5%BD%95)**

> 🚀安装成功后如果想加速Shadowsocks的小伙伴可以看看我这篇文章[给小白的kcptun加速shadowsocks教程](./kcptun_shadowsocks_tutorial.md)(效果很明显)
>
> 如果过程中出现问题无法解决可以发送邮件到我邮箱zhaoweihao.dev@gmail.com  或者[提issues](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues)
>
> 如果工程师朋友们需要加速git克隆速度可以查看这篇文章[给小白的git配置shadowsocks代理加速教程](./git/git_shadowsocks_readme.md)

# 前言

为什么要做这个库？因为有句话说“不会翻墙的程序员不是好程序员”，但是某些原因，翻墙可是越来越难了，我之前是用某灯，但是自从上个月开始某灯也不稳定了；我还以为可以和某灯相宿相飞一段时间的，后来就投靠了Shadowsocks了，为什么会选择Shadowsocks呢，因为可以自己搭建服务器，不再受牵制，而且由于是个人服务器被封IP的几率也不会很大；当然你也可以和自己信任的人共享使用，但是Shadowsocks的教程网络上真是参次不齐，很容易误导那些只想翻墙而不是要了解它原理的人，所以我就蹦出个想法：做个几乎是一键式的傻瓜Shadowsocks（以下简称ss）搭建教程给小白们，让大家都能共享自由的互联网。

如今越来越多开发者和普通用户也会自建个人 VPS 代理来使用海外 AI 服务，例如 **ChatGPT（OpenAI）**、**Claude（Anthropic）**、**Gemini（Google）**、**Grok**、**Perplexity**，以及 **Claude Code**、**Cursor**、**Codex**、**GitHub Copilot** 等 AI 编程工具和大模型 API。相比多人共用的公共节点，独享个人服务器 IP 通常更稳定，也更不容易触发 AI 平台的地区限制或风控。

# 开始

## 购买VPS服务器

俗话说，万事起头难。想想倒也是这样，也不是说购买VPS服务器有多难，是接受它比较难，我当时也是一个还没买过服务器的小白，对于第一次尝试的东西都没有底，怎么敢随意下手。好了，你现在可以放心了，据我使用，Vultr和DigitalOcean这两个服务商都是可以随时部署随时摧毁服务器，是按每小时计费的，一个月是5美金，大概0.007美金一小时，就算你创建一个服务器IP刚好是被某墙屏蔽了，那就删掉也只是扣0.1美金，作为一个穷学生的我都能接受了，你还犹豫吗？

### 1、注册并登录

[<img src="./images/logo_onwhite.svg" alt="Vultr logo" title="Vultr" style="zoom: 50%;" />](https://www.vultr.com/?ref=7370522)

Vultr推荐链接：https://www.vultr.com/?ref=7370522

这里我比较推荐Vultr，为什么呢？因为他节点选择多，延迟低，掉包也低，而且支持按小时计费； 注册登录后先充值5美金，用paypal绑定国内银行卡可以最低充值5美金，当然也有支付宝，支付宝要最低10美金。

![](./images/make_a_payment.png)

### 2、部署服务器

第一步：在左侧菜单点击**Compute**→**Instances**，然后点击**Deploy Server**按钮添加一个服务器

![](./images/choose_server.png)

在右上角点击**Switch to old version**切换回经典视图

![](./images/switch_back.png)

选择**Cloud Compute**

![](./images/choose_type.png)

第二步：在打开的页面选择德国Frankfurt服务器 (由于日本服务器滥用导致很多IP被封了，可以选择欧洲服务器，例如法国、德国等) ，如果喜欢其他服务器也可以选择，后续操作是一样一样的

> 💡 **AI 服务选区建议**：如果你主要用于访问 **ChatGPT**、**Claude**、**Gemini**、**Grok** 等 AI 平台或调用 **OpenAI / Claude / Gemini API**，建议选择美国、新加坡、德国、法国、英国或日本等支持地区，避免选择香港等不受主流 AI 平台支持的地区。

![](./images/choose_location.png)

第三步：接下来要注意了，系统最好选择**Debian 12 x64**，点击Debian可以下拉选择12 x64

![](./images/choose_system.png)

第四步：选择套餐，当然ss不需要配置太高的服务器，最低配置5美金一个月的就可以了，反正我每次看2.5美金都是卖光的，如果你能看到那赶紧选啊，千年一遇。

![](./images/choose_plan.png)

记得**取消选中自动备份**(会收1美金/月)

![](./images/auto_backup.png)

第五步：接着就是部署起来了，当然你也可以给服务器起个名字再部署

![](./images/6.png)

第六步：接着等待服务器启动完成，看到Status是绿色的Running就是启动完成了，这个过程大概需要1-3分钟。

![](./images/7.png)

第七步：复制IP地址和密码，后面有用

![](./images/server_info.png)

第八步：启动完成后，当然测试一下有没有被封掉IP了，打开命令管理器或者终端，输入 ping+你的IP地址，例如我服务器IP是8.8.8.8，则ping 8.8.8.8，如果出现下图的返回信息则这个IP是可以用的，偶尔一个request timeout也是可以的，是掉包现象，如果出现一直request timeout就把这服务器删掉重新部署吧。

![](./images/10.png)

好了，到此为止最困难的事情已经过去了，后面都是一键式的了，喝杯茶🍵再继续。

## 在服务器安装ss

因为我是用mac的，考虑到大多数人还是使用windows为主，我就把我的旧电脑给翻出来开机继续做教程。基于windows 7。

- **如果你是用mac，那恭喜你，下面连接的步骤直接打开终端输入**

`ssh root@你的服务器IP地址`

**连接就可以，然后可以跳过安装并运行xshell这个步骤**



- **如果你是用windows10,可以打开系统自带的powershell工具:**





![](./images/powershell_windows_menu.png)

**输入**

`ssh root@你的服务器IP地址`

![](./images/powershell_run.png)

**连接就可以，然后可以跳过安装并运行xshell这个步骤**

### 安装并运行xshell

**提示：如果服务器可以ping通，但xshell无法连接说明服务器被封端口了（很多vultr日本服务器有这种状况），请更换其他地区服务器或者更换服务器商**

windows下ssh连接需要下载Xshell，百度搜一搜就能下载了，当然你也可以用其他的，这里以Xshell为例，安装好Xshell后点击文件-新建

![](./images/w-1.png)

接下来配置连接,名称随便起，主机填写你的服务器IP地址，下面都默认就好

![](./images/w-2.png)

接下来在弹出的窗口填root（默认服务器用户名）

![](./images/w-3.png)

这里就要填入你在上篇复制的服务器密码了

![](./images/w-4.png)

### 安装ss

上面登录成功后如图所示

![](./images/w-5.png)

下面就是精髓的部分了，感谢[@teddysun](https://github.com/teddysun)大佬制作的一键安装脚本，具体更多细节可查看博客：https://teddysun.com/486.html  (由于大佬的[退出](https://teddysun.com/548.html),所以下面的命令目前还可以使用，但是版本已经不再更新)

同时感谢[@peinuanqin-nus](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues/72#issuecomment-3017717903) 提供的脚本修复方案

```bash
wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/zhaoweih/Shadowsocks-Tutorial/main/sh/shadowsocks-all.sh
chmod +x shadowsocks-all.sh
./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log
```

复制粘贴上面代码到xshell，在xshell要右键粘贴，然后就会有一大串不知名代码蹦出，停在这里了

![](./images/w-6.png)

这时候按一下**Enter回车键**它又可以继续了～

接着又蹦出些东西，是让我们选择ss的服务器端，这里我选择libev版本的，输入**4**按回车

![](./images/libev/1.png)

如同往常，接下来是要填入ss客户端登录的密码，这里我随意填：**abc123456**

![](./images/libev/2.png)

接下来是输入端口号（1-65535任意数字），这里我随便填个**12853**的

![](./images/libev/3.png)

接下来是选择加密方式，最好选择xchacha20-ietf-poly1305，输入**13**

![](./images/libev/4.png)

接着是否需要开启simply-obfs插件，默认就行，**回车**

![](./images/libev/5.png)

接着又是反手一个**回车**就好

![](./images/libev/6.png)

这里可能需要等待一会，看到下图就是大功告成了。干杯🍻！

这个最好截图一下，以防忘记了。

我就当大家英文水平还好吧，下面说的就是你的服务器IP，服务器端端口，密码，加密方式。

![](./images/libev/7.png)

⚠️注意：最后需要关闭下系统的防火墙，粘贴下面的命令然后回车就行

```bash
sudo ufw disable
```

## 下载客户端

如果你跟着我到了这一步就代表安装好了服务器端，但是我们的电脑手机作为客户端也是需要安装客户端软件的。下面是各个终端的下载地址（我用过Windows,MAC,Android,IOS操作起来都是差不多的。）：

Windows：https://github.com/shadowsocks/shadowsocks-windows/releases

Android:https://github.com/shadowsocks/shadowsocks-android/releases

MAC:https://github.com/shadowsocks/ShadowsocksX-NG/releases

Linux:https://github.com/shadowsocks/shadowsocks-qt5/wiki/Installation



IOS: 

由于国区APP下架VPN类APP，包括支持ss类的APP，所以需要切换账号

建议注册一个国外账号，不要国内账号换区，这样既可以需要下载国内APP时切换国区账号，需要下载国外APP时切换外区账号。

**建议不想折腾的可以淘宝买一个国外App Store账号，便宜方便快捷**

步骤：

1.获取一个国区以外的账号

注册国外appid教程：https://www.zhihu.com/question/26458172

（相关注册外区账号教程很多，可以自行搜索）

**由于苹果的新政策，注册apple id在付款方式选择的时候非当地ip无法选择none选项，例如我注册英国区账号，需要ip为英国才可以。即在注册时要搭梯子，对应ip注册。**

2.在APPStore中切换为国区以外账号

3.在AppStore搜索**Potatso Lite**安装

注：或者其他支持shadowsocks的APP也可以，这里比较推荐Potatso Lite
- [Potatso Lite](https://itunes.apple.com/us/app/potatso-lite/id1239860606?mt=8)

  

**下面以windows为例演示：**

打开上方网址下载客户端：

![](./images/libev/9.png)

接着解压后打开Shadowsocks.exe，右击右下角小飞机，点击服务器-编辑服务器：

![](./images/edit_server.png)

还记得上面建议保存的图片吗？这里就用到了，服务器IP，端口，密码，加密方式，然后点击确定

![](./images/libev/8.png)



最后确保打开了PAC模式：

![](./images/super_easy_shadowsocks_tutorial/21.png)



- 这里简要说一下PAC模式和全局模式问题：

PAC模式就是访问国内网站会走国内IP，访问被封的网站走服务器IP

全局就是全部走服务器IP

这里建议选择PAC模式，PAC的地址都是保存在[gfwlist](https://github.com/gfwlist/gfwlist)

如果访问 **ChatGPT**、**Claude**、**Gemini** 等 AI 网站或使用 **Cursor**、**Claude Code** 等 AI 工具时在 PAC 模式下无法连接或提示地区限制，可以切换为**全局模式**（命令行 AI 工具还需在终端配置代理环境变量，详见下方 Q&A）。

希望大家遇到PAC无法访问的网站多上去提issues。

### 神圣时刻

接着最神圣的时刻来了，在浏览器输入google.com，回车，蹦，谷歌回来了；同样也可以打开 **ChatGPT**、**Claude** 或 **Gemini** 测试一下是否正常访问。

![](./images/w-16.png)

# 补充
## 设置多端口

[如何启用 Shadowsocks 的多端口](https://stanleyzhao.xyz/2019/06/01/%E5%A6%82%E4%BD%95%E5%90%AF%E7%94%A8Shadowsocks%E7%9A%84%E5%A4%9A%E7%AB%AF%E5%8F%A3/)

## 常用命令
start 启动
stop 停止
restart 重启
status 状态

### Shadowsocks-libev 版：
``` bash
/etc/init.d/shadowsocks-libev start
/etc/init.d/shadowsocks-libev stop
/etc/init.d/shadowsocks-libev restart
/etc/init.d/shadowsocks-libev status
```

### Shadowsocks-Python 版：
``` bash
/etc/init.d/shadowsocks-python start
/etc/init.d/shadowsocks-python stop
/etc/init.d/shadowsocks-python restart
/etc/init.d/shadowsocks-python status
```

### ShadowsocksR 版：
``` bash
/etc/init.d/shadowsocks-r start
/etc/init.d/shadowsocks-r stop
/etc/init.d/shadowsocks-r restart
/etc/init.d/shadowsocks-r status
```

### Shadowsocks-Go 版：
``` bash
/etc/init.d/shadowsocks-go start
/etc/init.d/shadowsocks-go stop
/etc/init.d/shadowsocks-go restart
/etc/init.d/shadowsocks-go status
```

## 如何卸载
运行如下命令，根据提示，选择对应版本卸载
``` bash
./shadowsocks-all.sh uninstall
```
# 最后

最后，这里我们的任务完成了，但是如果你想优化一下服务器连接，可以安装BBR加速。具体可以看这篇文章：[文章](https://teddysun.com/489.html)

> 使用root用户登录，运行以下命令：
>
> ```bash
> wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh
> ```
>
> 安装完成后，脚本会提示需要重启 VPS，输入 y 并回车后重启。

# Q&A

汇总一些邮件反馈的问题

**[已解决]1.问题：-bash: wget: command not found
环境：服务器：linode，新加坡服务器，cent os7**  

可以参照这篇文章安装wget后尝试：https://www.wn789.com/5624.html

**[已解决]2.问题:当访问Google学术时，会提示 : 
"We are sorry, but your computer or network may be sending automated queries. To protect our users, we can't process your request right now "**  

由于谷歌有自己的一套反代理爬虫的机制，所以很多 VPS 的 ip 会被谷歌检测到是代理，遇到这种情况可以用更换服务器即可，如果没有其他服务器可用，可以用**谷歌学术镜像**。

**[已解决]3.[Error] Failed to install python**  

原因是安装脚本的依赖列表里写的是 Python 2 的包名（`python`/`python-dev`/`python-setuptools`），而这些包从 **Debian 11、Ubuntu 20.04 起就已经被移除了**，所以 apt 找不到包直接中断，即使你选的是 libev 版本也一样会卡在这里。

脚本现已修复：会自动检测系统上有没有 Python 2，没有就改用 `python3` 系列的包。如果你用的是旧版脚本，重新下载一次即可。参考 [#27](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues/27)

**[已解决]4.可以ping通但是连不上**

这个情况有可能是防火墙没关闭，因为现在vultr默认会打开防火墙，所以需要关闭防火墙端口才能通

```bash
sudo ufw disable
```

执行后可以用`ufw status`查看是否已经关闭，显示inactive就是关闭了防火墙

（`systemctl status firewalld`只适用于 CentOS 等使用 firewalld 的系统，Debian/Ubuntu 上会提示 `Unit firewalld.service could not be found`）

![](./images/firewall_inactive.png)

[在线检查端口是否开放](https://tool.chinaz.com/port)

**[已解决]5.无法访问 ChatGPT / Claude / Gemini / Cursor / Claude Code，或提示地区不支持、IP 被风控**

常见原因及排查方法：

1. **服务器地区不在支持列表**：**ChatGPT（OpenAI）**、**Claude（Anthropic）**、**Gemini（Google）** 等主流 AI 服务不支持香港等地区，建议选择美国、新加坡、德国、法国、英国或日本等支持地区的 VPS 节点。
2. **PAC 规则未覆盖部分 AI 域名**：部分 AI 网页端、认证接口或大模型 API 域名可能尚未收录在 `gfwlist` 中，可先切换为**全局模式**排查。
3. **终端 AI 工具不走系统代理**：在浏览器可以打开 Claude / ChatGPT，但 **Claude Code**、**Codex** 或调用 **OpenAI / Anthropic / Gemini API** 的命令行脚本连不上时，通常是因为终端不会自动继承系统代理，需要在终端设置代理环境变量（端口请按本地 Shadowsocks 客户端实际监听端口填写）：

   ```bash
   export HTTP_PROXY=http://127.0.0.1:1080
   export HTTPS_PROXY=http://127.0.0.1:1080
   ```

4. **VPS 数据中心 IP 被风控**：部分云厂商机房 IP 段可能被 OpenAI、Anthropic 或 Google 标记为代理 IP，导致弹验证码、限流或拒绝访问。由于 Vultr 按小时计费，可以直接销毁当前实例并重新部署以更换新的 IP。

# 讨论
## Discord
**我创建了一个Discord讨论组，遇到问题的小伙伴可以一起讨论**

[![Discord](./images/discord.svg)](https://discord.gg/wHFxCVk)

# 更多
**如果想详细了解有关shadowsocks翻墙知识的小伙伴可以查看下面文章**

- [浅谈vpn、vps、Proxy以及shadowsocks之间的联系和区别](https://medium.com/@thomas_summon/%E6%B5%85%E8%B0%88vpn-vps-proxy%E4%BB%A5%E5%8F%8Ashadowsocks%E4%B9%8B%E9%97%B4%E7%9A%84%E8%81%94%E7%B3%BB%E5%92%8C%E5%8C%BA%E5%88%AB-b0198f92db1b)

# 建议

如果大家对这篇文章有任何疑问都可以提[issues](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues)，如果你有其他更简单或者其他方法翻墙也可以pull requests。

# 关于

我是一名初入社会的社畜，一个追求自由的少年，如果想要找我，可以给我发邮件📧

📮我的邮箱：zhaoweihao.dev@gmail.com

# 赞赏

我目前生活还是蛮自如的，有吃的有喝的，就不用赞赏了。喜欢就给我个star或者fork一下吧❤️，谢谢！
