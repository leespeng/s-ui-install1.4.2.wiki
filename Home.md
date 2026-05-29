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
```
如发现节点不能使用，或延迟显示-1，以下域名请随机挑选用于SNI，直到正常使用即可，或者直接照抄视频中一模一样的域名填写，确保可用
aws.com
bing.com
snap.licdn.com
devblogs.microsoft.com
cdn.bizibly.com
www.apple.com
ts1.tc.mm.bing.net
fpinit.itunes.apple.com
go.microsoft.com
catalog.gamepass.com
gray-config-prod.api.arc-cdn.net
apps.mzstatic.com
tag.demandbase.com
r.bing.com
tag-logger.demandbase.com
cdn-dynmedia-1.microsoft.com
services.digitaleast.mobi
gray.video-player.arcpublishing.com
azure.microsoft.com
beacon.gtv-pub.com
amd.com
```
## 4、开启BBR
```
