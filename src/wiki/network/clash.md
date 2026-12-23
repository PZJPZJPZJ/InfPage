---
routeMeta:
  itemTitle: Clash
  itemDesc: 网络代理工具
  itemIcon: board.zash.run.place
---
# Clash:代理工具
## 客户端
### Clash Verge Rev
- [Clash Verge Rev-Github](https://github.com/clash-verge-rev/clash-verge-rev)
  - [Windows x64](https://gh-proxy.com/github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.3.1/Clash.Verge_2.3.1_x64-setup.exe)
  - [Windows arm64](https://gh-proxy.com/github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.3.1/Clash.Verge_2.3.1_arm64-setup.exe)
  - [macOS x64](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.2.2/Clash.Verge_2.2.2_x64.dmg)
  - [macOS arm64](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.2.2/Clash.Verge_2.2.2_aarch64.dmg)
  - [Linux x64](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.2.2/Clash.Verge_2.2.2_amd64.deb)
  - [Linux arm64](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.2.2/Clash.Verge_2.2.2_arm64.deb)

### FlClash
- [FlClash-Github](https://github.com/chen08209/FlClash)
  - [Android ARMv8](https://gh-proxy.com/github.com/chen08209/FlClash/releases/download/v0.8.80/FlClash-0.8.80-android-arm64-v8a.apk)
  - [Android ARMv7](https://gh-proxy.com/github.com/chen08209/FlClash/releases/download/v0.8.80/FlClash-0.8.80-android-armeabi-v7a.apk)
  - [Android x64](https://github.com/chen08209/FlClash/releases/download/v0.8.80/FlClash-0.8.80-android-armeabi-v7a.apk)

### Hiddify
- [Hiddify-Github](https://github.com/hiddify/hiddify-app)
  - [Android Universal](https://github.com/hiddify/hiddify-next/releases/latest/download/Hiddify-Android-universal.apk)
  - [iOS Universal](https://apps.apple.com/us/app/hiddify-proxy-vpn/id6596777532)

### Mihomo
- [Mihomo-Github](https://github.com/MetaCubeX/mihomo)
  - [Mihomo-x64-网盘](https://pzjpzjpzj.lanzoum.com/iukrO36s6wcd)

### Sing Box
- [Sing Box](https://github.com/SagerNet/sing-box)

### iOS软件
- [Shadowrocket](https://apps.apple.com/us/app/shadowrocket/id932747118)
- [QuantumultX](https://apps.apple.com/us/app/quantumult-x/id1443988620)
- [Stash](https://apps.apple.com/us/app/stash-rule-based-proxy/id1596063349)
- [Surge](https://apps.apple.com/us/app/surge-5/id1442620678)
- [Clash Mi](https://apps.apple.com/us/app/clash-mi/id6744321968)

### OpenWRT插件
- [ShellCrash](https://github.com/juewuy/ShellCrash)
- [OpenClash](https://github.com/vernesong/OpenClash)
- [PassWall](https://github.com/xiaorouji/openwrt-passwall)

## 核心部署
### Docker容器部署
```yaml title="DockerCompose(桥接模式)"
services:
  mihomo:
    container_name: mihomo
    image: metacubex/mihomo:latest
    volumes:
      - ./config:/root/.config/mihomo
    networks:
      default:
    ports:
      - 7892:7892/tcp
      - 7892:7892/udp
      - 9090:9090
    restart: unless-stopped
networks:
  default:
    enable_ipv6: true
```
```yaml title="DockerCompose(宿主机网络模式)"
services:
  mihomo:
    container_name: mihomo
    image: metacubex/mihomo:latest
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./config:/root/.config/mihomo
    network_mode: host
    restart: unless-stopped
```
```yaml title="DockerCompose(旁路网关模式)"
services:
  mihomo:
    container_name: mihomo
    image: metacubex/mihomo:latest
    dns:
      - 127.0.0.1
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./config:/root/.config/mihomo
    networks:
      macvlan:
        ipv4_address: 192.168.0.2 # 本容器固定地址
    sysctls:
      net.ipv4.ip_forward: 1
    restart: unless-stopped
networks:
  macvlan:
    name: macvlan
    driver: macvlan
    driver_opts:
      parent: enp1s0 # 本机出口网卡
    enable_ipv6: true
    ipam:
      config:
        - subnet: 192.168.0.0/24 # 局域网子网
          gateway: 192.168.0.1 # 局域网关
```
### Windows本地运行
#### 直接启动
1. 右键以管理员权限运行`mihomo.exe`
2. 修改`%USERPROFILE%\.config\mihomo\config.yaml`默认配置
#### 后台启动
1. 在`mihomo.exe`程序所在目录创建`mihomo.vbs`输入指令保存，右键`mihomo.exe`进入属性>兼容性>勾选以管理员身份运行此程序
  ```vb title="mihomo.vbs"
  set ws=WScript.CreateObject("WScript.Shell")
  ws.run "mihomo.exe",0
  ```
2. 双击运行或创建快捷方式到启动文件夹开机自动执行
   - 用户开机启动文件夹:`%USERPROFILE%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`
   - 系统开机启动文件夹:`C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp`
#### 计划任务
1. 右键开始菜单或此电脑，点击管理进入计算机管理
2. 在左侧选择**系统工具>任务计划程序>任务计划程序库**，在右侧选择**创建任务**
3. 在常规选项卡中，点击**更改用户或组**，输入`SYSTEM`检查名称，确认无误后确定
4. 在**触发器**选项卡中，点击**新建**按钮，开始任务选择**启动时**，可设置延迟任务时间，完成后确定
5. 在**操作**选项卡中，点击**新建**按钮，操作选择**启动程序**，点击浏览选择`mihomo.exe`，添加参数输入`-d "C:\Users\Admin\.config\mihomo"`（引号内修改为配置文件所在绝对文件夹路径），完成后确定
6. 完成所有配置后按确定保存任务
#### 创建服务
1. 下载`NSSM`并解压`nssm.exe`到任意目录
2. 在该目录运行`nssm install`命令，在弹出窗进行服务安装
3. 进入**Application**选项卡
   - **Path**选择`mihomo.exe`
   - **Startup directory**保持自动填写
   - **Arguments**填写`-d .\`
   - **Service name**填写`Mihomo`
4. 点击**Install Service**安装服务
5. 进入任务管理器的服务选项卡找到`Mihomo`右键开始
6. 运行`nssm remove`命令，在弹出窗输入`Mihomo`可卸载服务

## 在线面板
- [ZashBoard](https://board.zash.run.place/)
- [MetaCubeXD](https://metacubex.github.io/metacubexd/)

## 订阅转换
### 在线工具
- [SubConverters-订阅转换](https://subconverters.com/)
- [ACL4SSR-订阅转换](https://acl4ssr-sub.github.io/)
- [HappLinkDecryptor-HAPP订阅解密](https://leeeet.dev/happ-decryptor/)

### SubConverter
1. 下载[SubConverter](https://github.com/tindy2013/subconverter)
    - 推荐使用[SubConverter MetaCubeX](https://github.com/MetaCubeX/subconverter)改版
2. 解压并打开`subconverter.exe`
3. 订阅地址输入本地URL<http://127.0.0.1:25500/sub?target=%TARGET%&url=%URL%>
    - `%TARGET%`替换为`auto`(自动)/`clash`(Clash)/`quanx`(QuantumultX)
    - `%URL%`使用[URLEncode](https://www.urlencoder.org/)编码原订阅地址后替换

### SubStore
1. 下载[SubStore](https://github.com/sub-store-org/Sub-Store/releases/latest/download/sub-store.bundle.js)
2. 下载`Node.js`使用`node sub-store.bundle.js`命令运行
3. 访问<http://localhost:3000>管理订阅

### HappLinkDecryptor
1. 下载[HappLinkDecryptor](https://github.com/LeeeeT/happ-decryptor)
2. 使用`Node.js`进行部署

## 配置教程
### 规则仓库
- [GeoSite解析](https://github.com/v2fly/domain-list-community/tree/master/data)
- [GeoIP解析](https://github.com/Loyalsoldier/geoip/tree/release/text)
- [BlackMatrix详细规则](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash)

### 配置文件
#### 配置教程
- [Mihomo Wiki](https://wiki.metacubex.one/)
- [Mihomo GitHub](https://github.com/MetaCubeX/mihomo/blob/Alpha/docs/config.yaml)
#### 常用配置
```yaml title=".config\mihomo\config.yaml"
port: 7890
socks-port: 7891
mixed-port: 7892
redir-port: 7893
tproxy-port: 7894
ipv6: true
allow-lan: true
lan-allowed-ips:
  - 0.0.0.0/0
lan-disallowed-ips:
  - ::/0
unified-delay: true
tcp-concurrent: true
external-controller: 0.0.0.0:9090
external-ui: ui
external-ui-url: "https://github.com/Zephyruso/zashboard/releases/latest/download/dist.zip"

geodata-mode: true
geox-url:
  geoip: "https://fastly.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geoip-lite.dat"
  geosite: "https://fastly.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geosite.dat"
  mmdb: "https://fastly.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/country-lite.mmdb"
  asn: "https://fastly.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/GeoLite2-ASN.mmdb"
geo-auto-update: true
geo-update-interval: 24

find-process-mode: strict
global-client-fingerprint: chrome

profile:
  store-selected: true
  store-fake-ip: true

sniffer:
  enable: true
  sniff:
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    TLS:
      ports: [443, 8443]
    QUIC:
      ports: [443, 8443]
  skip-domain:
    - "Mijia Cloud"
    - "+.push.apple.com"

tun:
  enable: true
  stack: mips
  dns-hijack:
    - "any:53"
    - "tcp://any:53"
  auto-route: true
  auto-redirect: true # false:旁路模式使tun接管所有流量
  auto-detect-interface: true

dns:
  enable: true
  ipv6: true
  listen: 0.0.0.0:53
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-range6: 2001:2::1/64
  fake-ip-filter-mode: rule
  fake-ip-filter:
    - GEOSITE,private,real-ip
    - GEOSITE,category-ntp,real-ip
    - GEOSITE,CN,real-ip
    - MATCH,fake-ip
  nameserver:
    - https://223.5.5.5/dns-query
    - https://120.53.53.53/dns-query
  proxy-server-nameserver:
    - https://223.5.5.5/dns-query
    - https://120.53.53.53/dns-query
  direct-nameserver:
    - https://223.5.5.5/dns-query
    - https://120.53.53.53/dns-query
  nameserver-policy:
    geosite:geolocation-!cn:
      - https://1.1.1.1/dns-query
      - https://8.8.8.8/dns-query
  respect-rules: true

proxy-providers:
  proxy:
    type: http
    url: https://example.com?clash=1 # 修改为节点订阅地址
    interval: 86400
    health-check:
      enable: true
      url: https://cp.cloudflare.com/generate_204
      interval: 60
      lazy: false

proxy-groups:
  - name: 国际代理
    type: select
    include-all: true
    exclude-filter: "(?i)订阅|官网|网站|流量|套餐|重置"
    proxies: [故障转移,DIRECT]

  - name: 特殊代理
    type: select
    include-all: true
    exclude-filter: "(?i)订阅|官网|网站|流量|套餐|重置"
    proxies: [美国节点,DIRECT]

  - name: 国内代理
    type: select
    include-all: true
    exclude-filter: "(?i)订阅|官网|网站|流量|套餐|重置"
    proxies: [DIRECT,故障转移]

  - name: 故障转移
    type: fallback
    proxies: [香港节点,台湾节点,新加坡节点,美国节点,日本节点,韩国节点,DIRECT]
    url: https://cp.cloudflare.com/generate_204
    interval: 60

  - name: 香港节点
    type: url-test
    include-all: true
    filter: "(?i)香港"
    exclude-filter: "(?i)专线"
    tolerance: 100

  - name: 台湾节点
    type: url-test
    include-all: true
    filter: "(?i)台湾"
    exclude-filter: "(?i)专线"
    tolerance: 100

  - name: 新加坡节点
    type: url-test
    include-all: true
    filter: "(?i)新加坡"
    exclude-filter: "(?i)专线"
    tolerance: 100

  - name: 美国节点
    type: url-test
    include-all: true
    filter: "(?i)美国"
    exclude-filter: "(?i)专线"
    tolerance: 100

  - name: 日本节点
    type: url-test
    include-all: true
    filter: "(?i)日本"
    exclude-filter: "(?i)专线"
    tolerance: 100

  - name: 韩国节点
    type: url-test
    include-all: true
    filter: "(?i)韩国"
    exclude-filter: "(?i)专线"
    tolerance: 100

rules:
  # Private
  - GEOSITE,private,DIRECT
  # Special
  - GEOSITE,category-ai-!cn,特殊代理
  - GEOSITE,tiktok,特殊代理
  # Microsoft
  - DOMAIN-SUFFIX,rewards.bing.com,DIRECT
  - DOMAIN-SUFFIX,rewardsplatform.microsoft.com,DIRECT
  - GEOSITE,bing@cn,国内代理
  - GEOSITE,bing,国际代理
  - GEOSITE,microsoft@cn,国内代理
  - GEOSITE,microsoft,国际代理
  # Steam
  - DOMAIN-SUFFIX,steamserver.net,DIRECT
  - GEOSITE,steam@cn,国内代理
  - GEOSITE,steam,国际代理
  # Google
  - GEOSITE,google,国际代理
  - GEOSITE,youtube,国际代理
  # Cloudflare
  - GEOSITE,cloudflare,国际代理
  # GitHub
  - GEOSITE,github,国际代理
  # Media
  - GEOSITE,twitter,国际代理
  - GEOSITE,telegram,国际代理
  - GEOSITE,netflix,国际代理
  - GEOSITE,spotify,国际代理
  # Domestic
  - GEOSITE,bilibili,国内代理
  - GEOSITE,cn,国内代理
  # GeoIP
  - GEOIP,private,DIRECT,no-resolve
  - GEOIP,google,国际代理
  - GEOIP,cloudflare,国际代理
  - GEOIP,twitter,国际代理
  - GEOIP,telegram,国际代理
  - GEOIP,netflix,国际代理
  - GEOIP,cn,国内代理
  # Others
  - MATCH,国际代理
```

#### 配置片段
```yaml title="覆盖订阅配置"
proxy-providers:
  proxy:
    type: http
    url: https://example.com?clash=1
    interval: 86400
    health-check:
      enable: true
      url: https://cp.cloudflare.com/generate_204
      interval: 60
      lazy: false
    override:
      udp: true # true:强制启用节点UDP
      skip-cert-verify: false # true:强制跳过证书验证
```
```yaml title="飞牛穿透服务端"
listeners:
  - name: fn-connect-vmess
    type: vmess
    port: 3000
    listen: 127.0.0.1 # 监听本地即可
    ws-path: /chromium/x # 可修改/chromium/后的子路径
    users:
      - username: fnconnect # 任意设置不影响连接
        uuid: ab853535-8d71-4561-a893-b82ae0a5db0c # 可修改任意UUID
        alterId: 0
```
```yaml title="飞牛穿透客户端"
proxies:
  - name: fnConnect
    type: vmess
    server: example.5ddd.com # 飞牛账户域名
    port: 443
    uuid: ab853535-8d71-4561-a893-b82ae0a5db0c # 同服务端设置
    alterId: 0
    cipher: auto
    udp: true
    tls: true
    network: ws
    packet-encoding: xudp
    client-fingerprint: chrome
    ws-opts:
      path: /chromium/x # 同服务端设置
      headers:
        Cookie: mode=relay;
    health-check:
      enable: true
      url: https://cp.cloudflare.com/generate_204
      interval: 60
      lazy: false
```
```yaml title="优先国外DNS解析（防泄露）"
dns:
  enable: true
  ipv6: true
  listen: 0.0.0.0:53
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-range6: fdfe:dcba:9876::1/64
  fake-ip-filter-mode: rule
  fake-ip-filter:
    - GEOSITE,private,real-ip
    - GEOSITE,category-ntp,real-ip
    - GEOSITE,CN,real-ip
    - MATCH,fake-ip
  nameserver:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query
  proxy-server-nameserver:
    - https://223.5.5.5/dns-query
    - https://120.53.53.53/dns-query
  direct-nameserver:
    - https://223.5.5.5/dns-query
    - https://120.53.53.53/dns-query
  respect-rules: true
```