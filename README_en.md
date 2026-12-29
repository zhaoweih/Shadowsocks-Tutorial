[🇨🇳 中文](./README.md)

**[Table of Contents](https://github.com/zhaoweih/Shadowsocks-Tutorial/wiki/%E7%9B%AE%E5%BD%95)** (in Chinese)

> 🚀 Once Shadowsocks is up and running, try my [beginner's guide to speeding up Shadowsocks with kcptun](./kcptun_shadowsocks_tutorial.md) (in Chinese). I noticed quite a difference.
>
> If you get stuck, email me at [zhaoweihao.dev@gmail.com](mailto:zhaoweihao.dev@gmail.com) or [open an issue](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues).
>
> Want to clone Git repositories faster? See my [beginner's guide to using Shadowsocks as a Git proxy](./git/git_shadowsocks_readme.md) (in Chinese).

# Introduction

Why did I start this project? There's a saying that “a programmer who can't get past the Great Firewall isn't a good programmer.” Getting past it has become harder over the years. I'd hoped to stick with my old service for a while. Then, about a month before I wrote this guide, it became unreliable. That's when I switched to Shadowsocks.

What sold me on Shadowsocks was the freedom to run my own server. In my experience, a personal server is less likely to have its IP address blocked. You can also share it with people you trust.

The Shadowsocks tutorials I found varied widely in quality. Sometimes you just want to get online without learning how everything works first. So I wrote the guide I wish I'd had. It walks you through setting up Shadowsocks (SS) in just a few steps, with a one-click script to do most of the work. I hope it helps more people enjoy an open internet.

# Getting Started

## Get a VPS

Renting your first virtual private server (VPS) can feel daunting. I'd never rented one before, and I was nervous about paying for something I wasn't sure would work.

Here's what put me at ease. Both Vultr and DigitalOcean bill by the hour, so you can create a server whenever you like and delete it when you're done. When I tried them, a basic server cost about $5 a month, or roughly $0.007 an hour. If I got an IP address that was already blocked, I could delete the server right away and pay about $0.10 in total. Even on a tight student budget, I could afford that.

### 1. Create an Account and Sign In

[<img src="./images/logo_onwhite.svg" alt="Vultr logo" title="Vultr" style="zoom: 50%;" />](https://www.vultr.com/?ref=7370522)

Vultr referral link: https://www.vultr.com/?ref=7370522

I recommend Vultr for its hourly billing and wide choice of server locations. In my experience, latency and packet loss have both been low. Once you've signed in, add funds to your account. The minimum deposit is $5 if you use PayPal with a bank card issued in China, or $10 if you use Alipay.

![](./images/make_a_payment.png)

### 2. Deploy the Server

**Step 1.** In the left sidebar, select **Compute** → **Instances**, then click **Deploy Server**.

![](./images/choose_server.png)

In the upper-right corner, click **Switch to old version** to return to the classic interface.

![](./images/switch_back.png)

Select **Cloud Compute**.

![](./images/choose_type.png)

**Step 2.** Choose a server location. I'm using Frankfurt, Germany. Many IP addresses for servers in Japan have been blocked due to abuse, so consider a location in Europe, such as France or Germany. The remaining steps are the same wherever you deploy your server.

![](./images/choose_location.png)

**Step 3.** Select **Debian 12 x64** from the Debian drop-down menu.

![](./images/choose_system.png)

**Step 4.** Choose a plan. The $5 monthly plan is enough for Shadowsocks. If you spot the $2.50 plan, grab it! It's almost always sold out when I check.

![](./images/choose_plan.png)

Remember to **disable automatic backups**, which cost an additional $1 per month.

![](./images/auto_backup.png)

**Step 5.** Give the server a name if you like, then deploy it.

![](./images/6.png)

**Step 6.** Wait for the server to start. This usually takes 1–3 minutes. When you see **Running** in green under **Status**, the server is ready.

![](./images/7.png)

**Step 7.** Copy the server's IP address and password. You'll need both later.

![](./images/server_info.png)

**Step 8.** Check whether you can reach the server. Open Command Prompt or a terminal and type `ping` followed by the server's IP address. For example, if the address is `8.8.8.8`, run `ping 8.8.8.8`.

A reply like the one below means the IP address is reachable. An occasional `Request timed out` message can indicate packet loss. If every request times out, the IP address may be blocked. In that case, try deleting the server and deploying a new one.

![](./images/10.png)

That's the hardest part done! The script takes care of most of the rest, so now's a good time for a cup of tea. 🍵

## Install SS on the Server

I usually work on a Mac, but I dusted off my old Windows 7 computer for the screenshots in this section. If you're on macOS or Windows 10, you can connect directly over SSH.

- **On macOS**, open Terminal and run the following command.

  ```bash
  ssh root@your_server_ip_address
  ```

  Once you're connected, skip the Xshell instructions and go straight to **Install SS**.

- **On Windows 10**, open PowerShell.

  ![](./images/powershell_windows_menu.png)

  Run the following command.

  ```bash
  ssh root@your_server_ip_address
  ```

  ![](./images/powershell_run.png)

  Once you're connected, skip the Xshell instructions and go straight to **Install SS**.

### Install and Run Xshell

**Note** — If the server responds to ping but Xshell cannot connect, the server's SSH port may be blocked. This happens frequently with Vultr's Japanese servers. Try a server in another region or use a different provider.

For this Windows example, I'll use Xshell. You can use another SSH client if you prefer. Download Xshell from its official website and install it. Open Xshell and select **File** → **New**.

![](./images/w-1.png)

Give the connection any name you like. Enter your server's IP address in the **Host** field and leave the other settings at their defaults.

![](./images/w-2.png)

In the window that appears, enter `root`, the server's default username.

![](./images/w-3.png)

Enter the server password you copied earlier.

![](./images/w-4.png)

### Install SS

Once you've signed in, you should see a screen like this.

![](./images/w-5.png)

Thanks to [@teddysun](https://github.com/teddysun) for creating the one-click installation script. For more details, see https://teddysun.com/486.html (in Chinese). The commands below still work, but the original script is no longer maintained because [the author stepped away from the project](https://teddysun.com/548.html) (in Chinese).

Thanks also to [@peinuanqin-nus](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues/72#issuecomment-3017717903) for providing a fix for the script.

```bash
wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/zhaoweih/Shadowsocks-Tutorial/main/sh/shadowsocks-all.sh
chmod +x shadowsocks-all.sh
./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log
```

Paste the commands above into your SSH session. In Xshell, right-click to paste. You'll see quite a bit of output before the script pauses at the prompt shown below.

![](./images/w-6.png)

Press Enter to continue.

The script asks which SS server implementation to install. For this guide, I'm using the libev version. Enter **4** and press Enter.

![](./images/libev/1.png)

Choose a password for your SS clients. The example below uses **abc123456**.

![](./images/libev/2.png)

Enter a port number from 1 to 65535. This example uses **12853**.

![](./images/libev/3.png)

Choose an encryption method. I recommend **xchacha20-ietf-poly1305**, so enter **13**.

![](./images/libev/4.png)

When the script asks whether to install the simple-obfs plugin, press Enter to accept the default (no).

![](./images/libev/5.png)

Press Enter again at the next prompt.

![](./images/libev/6.png)

Installation may take a while. When you see a message like the one below, you're done. Cheers! 🍻

Take a screenshot so you have the server's IP address, port, password, and encryption method handy when you set up the client.

![](./images/libev/7.png)

⚠️ **Note** — The following command disables the system firewall. Paste it into your terminal and press Enter.

```bash
sudo ufw disable
```

## Download a Client

Now that the server is ready, download a client for your computer or mobile device. I've used the Windows, macOS, Android, and iOS clients, and the setup is similar across all four platforms.

Windows: https://github.com/shadowsocks/shadowsocks-windows/releases

Android: https://github.com/shadowsocks/shadowsocks-android/releases

macOS: https://github.com/shadowsocks/ShadowsocksX-NG/releases

Linux: https://github.com/shadowsocks/shadowsocks-qt5/wiki/Installation

### iOS

VPN apps, including apps that support SS, have been removed from the App Store in mainland China. To download one, you'll need an account for another region.

I recommend keeping your existing account and creating a separate one for the other region. That way, you can switch accounts whenever you need an app from either store.

**If you'd prefer to skip registration, buying an App Store account for another region on Taobao is a quick, inexpensive option.**

1. Get an App Store account for a region outside mainland China.

   Here's [one guide to registering an Apple ID for another region](https://www.zhihu.com/question/26458172) (in Chinese). You can find others online.

   **Under Apple's policy, you may not see `None` as a payment option unless your IP address matches the region you select during registration. For example, registering a UK account may require a UK IP address. Use a proxy or VPN with an IP address from the corresponding region during registration.**

2. Sign in to the App Store with the new account.
3. Search for **Potatso Lite** in the App Store and install it.

I recommend Potatso Lite, but you can use any app that supports Shadowsocks.

- [Potatso Lite](https://itunes.apple.com/us/app/potatso-lite/id1239860606?mt=8)

### Set Up the Windows Client

Use the Windows link above to download the client.

![](./images/libev/9.png)

Extract the archive and run `Shadowsocks.exe`. Right-click the paper airplane icon in the system tray, then select **Servers** → **Edit Servers**.

![](./images/edit_server.png)

Enter the server's IP address, port, password, and encryption method from the screenshot you saved earlier. Then click **OK**.

![](./images/libev/8.png)

Make sure PAC mode is enabled.

![](./images/super_easy_shadowsocks_tutorial/21.png)

The two modes handle traffic differently.

- **PAC mode** connects directly to websites in China and routes requests for blocked websites through your server.

- **Global mode** routes all requests that reach the local proxy through your server.

I recommend PAC mode. Its routing rules are maintained in [gfwlist](https://github.com/gfwlist/gfwlist).

If you still can't reach a site in PAC mode, please open an issue in the gfwlist repository.

### The Moment of Truth

Type `google.com` in your browser's address bar and press Enter. And just like that, Google's back!

![](./images/w-16.png)

# Additional Information

## Configure Multiple Ports

[How to Enable Multiple Ports in Shadowsocks](https://stanleyzhao.xyz/2019/06/01/%E5%A6%82%E4%BD%95%E5%90%AF%E7%94%A8Shadowsocks%E7%9A%84%E5%A4%9A%E7%AB%AF%E5%8F%A3/) (in Chinese)

## Common Commands

Find the version you installed below. Use `start`, `stop`, or `restart` to control the service and `status` to check whether it's running.

### Shadowsocks-libev

```bash
/etc/init.d/shadowsocks-libev start
/etc/init.d/shadowsocks-libev stop
/etc/init.d/shadowsocks-libev restart
/etc/init.d/shadowsocks-libev status
```

### Shadowsocks-Python

```bash
/etc/init.d/shadowsocks-python start
/etc/init.d/shadowsocks-python stop
/etc/init.d/shadowsocks-python restart
/etc/init.d/shadowsocks-python status
```

### ShadowsocksR

```bash
/etc/init.d/shadowsocks-r start
/etc/init.d/shadowsocks-r stop
/etc/init.d/shadowsocks-r restart
/etc/init.d/shadowsocks-r status
```

### Shadowsocks-Go

```bash
/etc/init.d/shadowsocks-go start
/etc/init.d/shadowsocks-go stop
/etc/init.d/shadowsocks-go restart
/etc/init.d/shadowsocks-go status
```

## Uninstall Shadowsocks

Run the following command and choose the version you want to uninstall when prompted.

```bash
./shadowsocks-all.sh uninstall
```

# Optional: Enable BBR

You're all set. If you'd like to improve connection performance, you can also enable BBR. See [this guide to BBR](https://teddysun.com/489.html) (in Chinese) for details.

> Sign in as `root` and run the following command.
>
> ```bash
> wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh
> ```
>
> When the script asks whether to restart the VPS, type `y` and press Enter.

# Q&A

These questions came from readers who emailed me.

**[Resolved] 1. `-bash: wget: command not found`**

Environment: Linode server in Singapore running CentOS 7.

Follow [this guide](https://www.wn789.com/5624.html) (in Chinese) to install `wget`, then try again.

**[Resolved] 2. Google Scholar reports: "We are sorry, but your computer or network may be sending automated queries. To protect our users, we can't process your request right now."**

Google uses anti-proxy and anti-bot systems, so many VPS IP addresses get flagged as proxies. If this happens, switch to another server. If you don't have a spare server, you can use a **Google Scholar mirror**.

**[Resolved] 3. `[Error] Failed to install python`**

Older versions of the installation script listed three Python 2 packages as dependencies (`python`, `python-dev`, and `python-setuptools`). These packages were removed starting with **Debian 11 and Ubuntu 20.04**. When `apt` couldn't find them, installation stopped even if you selected the libev version.

The script now checks whether the package manager offers `python`. If it doesn't, the script uses the `python3` packages instead. If you have an older copy, download the script again. See [#27](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues/27) for details.

**[Resolved] 4. The server responds to ping, but the client cannot connect**

The firewall may be blocking the connection. Vultr enables the firewall by default. The following command disables it.

```bash
sudo ufw disable
```

Run `ufw status` to check the result. If the output shows `inactive`, the firewall is disabled.

The command `systemctl status firewalld` works on systems that use firewalld, such as CentOS. On Debian or Ubuntu, you may see `Unit firewalld.service could not be found`.

![](./images/firewall_inactive.png)

[Check online whether a port is open](https://tool.chinaz.com/port) (in Chinese)

# Discussion

## Discord

Join the Discord server to ask questions and discuss the guide with other readers.

[![Discord](./images/discord.svg)](https://discord.gg/wHFxCVk)

# Further Reading

Curious about how VPNs, VPSs, proxies, and Shadowsocks fit together?

- [VPNs, VPSs, Proxies, and Shadowsocks Explained](https://medium.com/@thomas_summon/%E6%B5%85%E8%B0%88vpn-vps-proxy%E4%BB%A5%E5%8F%8Ashadowsocks%E4%B9%8B%E9%97%B4%E7%9A%84%E8%81%94%E7%B3%BB%E5%92%8C%E5%8C%BA%E5%88%AB-b0198f92db1b) (in Chinese)

# Feedback and Contributions

If you have a question about this guide, [open an issue](https://github.com/zhaoweih/Shadowsocks-Tutorial/issues). If you've found a simpler way or want to share a different approach, pull requests are welcome!

# About

I'm early in my career, working an office job and dreaming of a little more freedom. Feel free to drop me a line. 📧

📮 [zhaoweihao.dev@gmail.com](mailto:zhaoweihao.dev@gmail.com)

# Donations

I've got everything I need, so there's no need to donate. If you found this guide helpful, consider starring or forking the repository. Thanks! ❤️
