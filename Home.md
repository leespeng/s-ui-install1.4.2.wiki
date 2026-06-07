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
输入s-ui运行，输入18运行，输入1运行，开启BBR加速，显著提升速度
## 5、给VPS套上Cloudflare WARP
```
bash <(curl -fsSL https://git.io/warp.sh)
```
```
bash <(curl -fsSL git.io/warp.sh) wg4
```
## 6、验证状态
安装完成后，输入以下命令查看 WARP 是否正在运行：
```
bash <(curl -fsSL git.io/warp.sh) status
```
