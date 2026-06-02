## Welcome to the s-ui-install1.4.2 wiki!

# S-UI面板+节点部署
## 1、必要更新操作(Debian/Ubuntu)
```bash
apt update -y && apt install -y curl socat wget
```
注意：如果是centos系统，则运行yum update -y && yum install -y curl socat wget

## 2、安装S-UI
```
bash <(curl -s https://raw.githubusercontent.com/leespeng/s-ui-install1.4.2/main/install.sh)
```
## 3、挑选SNI伪装域名（任选一个）

### 🎲 一键随机挑选 SNI 伪装域名（不重复）
你可以直接运行下面的脚本，它会从 200 个稳定域名里**随机选出 10 个**，下次运行会从剩下的里面再选 10 个，以此类推，直到全部选完再自动重置。

```bash
bash <(curl -Ls https://raw.githubusercontent.com/leespeng/s-ui-install1.4.2/main/random-sni.sh)
```
## 4、开启BBR
```
安装完成后，输入 s-ui 就能看到管理面板，如下图片所示，可以重新查看面板信息
<img width="961" height="674" alt="1" src="https://github.com/user-attachments/assets/4508b0f3-14da-43d1-9360-e43e592ec01e" />
重新获取SUI后台访问地址，可输入s-ui运行，再次输入10运行，查看面板参数来确定面板后台地址、管理员登录信息：
<img width="501" height="348" alt="2" src="https://github.com/user-attachments/assets/f73a76c9-8ad9-4aa5-bf11-ef532a9f9a9a" />
输入s-ui运行，输入18运行，输入1运行，开启BBR加速，显著提升速度
<img width="507" height="138" alt="3" src="https://github.com/user-attachments/assets/c6a85584-a194-440b-9e27-be6cf52a3254" />

