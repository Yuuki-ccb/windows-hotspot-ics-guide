# Windows 11 移动热点连上却没网？换网卡后，先检查共享给了谁

一台接着网线的笔记本，换上腾达 U11 后，Pixel 8 显示 Wi‑Fi 6、5 GHz、接收链接速度 600 Mbps，网页却打不开。改成自动获取地址，手机干脆提示「IP 配置失败」。原本能用的 iPhone 也上不了网。

**最后奏效的操作是打开 `ncpa.cpl`，把实际提供网络的接口共享给当前热点的 Wi‑Fi Direct 虚拟接口。** 我这里换卡前是 `本地连接* 2`，换卡后变成了 `本地连接* 13`。手机看到的热点名称和密码一直没变，Windows 里的接收接口却换了。

> [!IMPORTANT]
> 这是一次实测记录。Windows 自带的移动热点如果已经正常工作，就保留现有设置。下面的手动共享适用于自动共享失效时的排查。**不要照抄接口编号、静态 IP 或 DNS。**

## 先试这几步

### 1. 找到当前热点接口

在「设置 → 网络和 Internet → 移动热点」中确认要共享的连接，选择通过 WLAN 共享，打开热点。按 `Win + R`，输入 `ncpa.cpl`，按回车。

找到描述为 **Microsoft Wi‑Fi Direct Virtual Adapter** 的活动连接。名称可能是「本地连接* 数字」。如果有好几个，先记下列表，再关开一次热点，看哪个接口随之断开、恢复。此操作会让已连接设备短暂掉线。也可使用下方的只读命令对比。

本次 `WLAN 2` 是腾达 USB 网卡，`本地连接* 13` 才是它发射热点时使用的虚拟接口。即使 `WLAN 2` 显示「未连接」，热点仍可能正常发射。

### 2. 选对上游和下游

**上游**提供网络，打开它的「属性 → 共享」。**下游**连接手机，在「家庭网络连接」下拉框里选它。这里的 ICS 指 Windows 的 Internet 连接共享（Internet Connection Sharing）。本机验证过以下两种组合。

| 想让手机怎样联网 | 在哪个接口上打开「共享」 | 家庭网络连接选哪个 |
| --- | --- | --- |
| 直接使用电脑的有线网络，电脑自己开着系统代理 | 以太网 | 当前热点虚拟接口，本例为`本地连接* 13` |
| 让手机流量交给电脑的 Mihomo TUN 处理 | 已启动且可用的 Mihomo 虚拟网卡 | 同一个热点虚拟接口 |

电脑的系统代理设置不会自动传给手机。使用第二种组合时，流量如何分流取决于 Mihomo 的配置。手机如果也开着 VPN 或代理，验证出口时要把这一层考虑进去。若只想共享有线网络，不必为了开热点额外开启 TUN。

### 3. 重新指定共享关系

1. 先记下原来的勾选状态、上游和目标接口，方便回退。确认有权共享当前网络，只让可信设备接入热点。
2. 如果原来的上游仍向这个热点共享，而你正准备换上游，先取消旧上游的共享并确定。不要动其他用途的虚拟交换机或网桥。
3. 右键目标上游 →「属性」→「共享」，勾选「允许其他网络用户通过此计算机的 Internet 连接来连接」。
4. 「家庭网络连接」选择第 1 步确认的热点虚拟接口。无需允许其他用户控制或禁用共享连接。确认名称后保存。
5. 手机断开再重连。**修复共享后，Pixel 8 用 DHCP 自动获取地址和手动设置静态 IPv4 都能上网。** 建议先用 DHCP，无需长期固定 IP。若保留过手动 DNS，尤其是只在某个 TUN 环境下可达的地址，切换模式后要重新检查。

如果目标接口不存在、上游不明确，或 Windows 提示要覆盖其他共享，先取消并核对。若改完更糟，取消刚启用的共享，按记录恢复原来的上游和下游，再重开热点。手动共享可能改变下游地址，切换网卡或重启后应重新确认。

## 按症状决定下一步

| 现象 | 最值得先做的检查 |
| --- | --- |
| Windows 提示「我们无法设置移动热点」 | 先确认 USB 网卡驱动已启动、能否生成 Wi‑Fi Direct 虚拟接口。双网卡电脑要确认实际由谁发射。 |
| 手机反复提示「已保存 / IP 配置失败」 | 看手机是否拿到 IPv4 地址和网关。若 DHCP 一直没有回复，先查共享接口和地址分配，改 DNS 不能解决地址获取失败。 |
| 有 IP、能看到网关，但仍上不了网 | 用电脑和手机访问同一个可直连的目标，手机测试时避免移动数据代替 Wi‑Fi。若电脑可达、手机直连 IP 超时，先查共享和转发。 |
| 直连地址可用，域名打不开 | 再检查 DNS、私人 DNS、手机 VPN 和电脑 TUN 的实际配置。 |
| 只在一部手机或一个频段下载慢 | 换另一台手机、换频段、换热点分别做对照。记录实际下载速度，别把 Wi‑Fi 链接速率当作网速。 |

## 这次到底发生了什么

### 第一件事：内置网卡开 5 GHz，只有 Pixel 下载很慢

在这台 Windows 11 笔记本上，内置 Realtek 8852BE 开 5 GHz 热点时，Pixel 8 的链接速率很高，实测下载却只有约 **1 Mbps**。改用 2.4 GHz 能到约 **15–21 Mbps**。同一部 Pixel 连 iPhone 热点能跑到约 **270 Mbps**，iPhone 连电脑原来的热点也能用。

Pixel 安全模式、改用 Wi‑Fi 5 等尝试都没有稳定解决低速问题。于是换了一张腾达 U11 做对照。**内置网卡与 Pixel 在 5 GHz 下为什么这么慢，至今没有定论。** 换卡是这次找到的可用方案，不能据此判定原网卡损坏。

### 第二件事：换卡后，连 iPhone 也上不了网

| 排查过程 | 观察到的结果 |
| --- | --- |
| 安装 U11 自带驱动，临时禁用内置无线网卡 | 初次开热点失败。保持内置网卡禁用，重新插拔 U11 后出现 Wi‑Fi Direct 虚拟接口，热点成功启动。仅在有线网络仍可用时做这种隔离测试。 |
| 用 USB 调试确认 Pixel 连接 | 频率 5220 MHz，Wi‑Fi 6，收发链接速率约 600 / 567 Mbps。只能证明无线连接已经建立。 |
| 切回 DHCP，查看 Android 网络日志 | 多次看到 DHCP DISCOVER，未看到对应 OFFER。关闭 iPhone 的 Wi‑Fi、仅留 Pixel 仍失败。 |
| 关闭电脑 TUN，保留系统代理，重开热点 | 故障仍在。单独关 TUN 没有修复热点。 |
| 临时使用已核对网段、避免冲突的静态地址及公共 DNS | 手机能解析到网关的 MAC，但外网 TCP 连接和 DNS 查询仍超时。排除了「只要换 DNS 就好」的猜想。 |
| 换回内置网卡复测 | 这次内置热点实际在 2.4 GHz，同样无法转发。两张卡都复现了断网，但这次对照不能解释最早的 5 GHz 低速。 |
| 查服务、端口、虚拟网络，重启 ICS 和电脑 | 相关服务在运行。UDP 67 只看到 Hyper‑V 默认交换机的地址。重启后仍未恢复。没有删除虚拟交换机或重置防火墙。 |
| 对比电脑与手机访问同一 IP | 电脑绕过系统代理能收到 HTTP 响应，手机经热点访问同一目标超时。HTTP 404 也说明对端有回应。 |
| 重新核对共享关系 | 重启后能枚举到 6 个连接，传统 ICS 接口没有列出启用共享的连接。以太网「共享」页也没有勾选。 |

### 修复后的验证

- **以太网 → 当前热点接口**：保存后，两台手机都能上网。Pixel 实测下载约 **130 Mbps**。手机指定 Wi‑Fi 接口访问外网 IP 收到响应，但 ping 电脑网关依然超时，说明单凭网关不回 ping 不能判定共享失败。
- **Mihomo → 当前热点接口**：取消以太网共享，启用电脑 TUN，再把 Mihomo 共享给相同下游，实际使用也恢复了。没有对这一模式另做同条件测速。

- **静态 IP 与 DHCP**：Pixel 8 最初用静态 IPv4 恢复联网，随后切回 DHCP 也能自动获取地址并正常上网。静态 IP 只是排查时用来绕过地址分配的一步。

旧接口绑定残留是一种可能的解释。能确认的是重新指定共享关系后恢复了联网。热点重开后能否一直保留这组设置，还有待验证。

### 如何理解约 130 Mbps 的测速结果

这次有线网络的标称限速为 **100 Mbps**。在无线信号良好、上游稳定的情况下，预期这套热点可以跑满百兆宽带。实际测速曾显示约 **130 Mbps**，高于标称值，具体原因未核实。这个读数只能说明当时测到了百兆量级，不能用来判断 U11 的吞吐上限或长期稳定速度。

这里的单位是 Mbps（兆比特每秒）。100 Mbps 理论上相当于 12.5 MB/s，130 Mbps 约为 16.25 MB/s。手机显示的 600 Mbps 是无线链接速率，和互联网下载速度要分开看。

## 可选：只读诊断

电脑端命令在 Windows PowerShell 中运行。若查询提示访问被拒绝，可在管理员 PowerShell 里重试。以下命令只读，不会启用、禁用或重置共享。

### 哪个接口随热点启停？

```powershell
Get-NetAdapter -IncludeHidden |
    Where-Object { $_.InterfaceDescription -like '*Wi-Fi Direct*' } |
    Format-Table Name, InterfaceDescription, Status, ifIndex -AutoSize

Get-NetIPAddress -AddressFamily IPv4 |
    Format-Table InterfaceAlias, InterfaceIndex, IPAddress, PrefixLength -AutoSize
```

用接口名称或索引对照两张表。热点的 IPv4 地址应与手机看到的网关一致。多张无线网卡并存时，可在设备管理器中按连接查看，确认虚拟接口属于哪张物理网卡。

### 传统 ICS 接口报告了哪些共享关系？

```powershell
$m = New-Object -ComObject HNetCfg.HNetShare
$rows = foreach ($c in $m.EnumEveryConnection) {
    $p = $m.NetConnectionProps($c)
    $s = $m.INetSharingConfigurationForINetConnection($c)
    $role = if (-not $s.SharingEnabled) {
        'Off'
    } elseif ($s.SharingConnectionType -eq 0) {
        'Public (upstream)'
    } else {
        'Private (downstream)'
    }
    [pscustomobject]@{ Name = $p.Name; Shared = $s.SharingEnabled; Role = $role }
}
"Connections: $(@($rows).Count)"
$rows | Format-Table -AutoSize
```

这里的 Public / Private 表示共享角色，与防火墙的公用 / 专用网络配置文件不同。若数量为 0，先检查枚举是否成功。传统接口的结果要与「共享」页和实际联网情况交叉验证。

### DHCP 和相关服务

```powershell
Get-Service SharedAccess, icssvc, hns, WinNat |
    Format-Table Status, Name, StartType -AutoSize
Get-NetUDPEndpoint -LocalPort 67 |
    Format-Table LocalAddress, LocalPort, OwningProcess -AutoSize
```

服务处于 Running 不保证转发有效。看到 Hyper‑V 监听自己的地址也不能证明它抢占了热点端口。`Get-NetNat` 没有输出同样不足以断言 NAT 损坏。我们手动调用 `EnableSharing(0)` 时还遇到过 `0x80040201`，它只提示事件调用失败，没有指出具体故障组件。最终使用的是图形界面。

### 可选：已授权 USB 调试的 Android 手机

```powershell
adb shell cmd wifi status
adb shell ip -4 addr show wlan0
adb shell ip route get 223.5.5.5
adb shell ping -I wlan0 -c 3 223.5.5.5
adb shell dumpsys network_stack | Select-String 'DISCOVER|OFFER|onProvisioningFailure' | Select-Object -Last 15
```

接口名和日志可见性因机型而异。示例用一个公共 DNS 地址测试 IP 连通性，可换成自己的已知可达目标。若路由显示 `tun0`，默认流量可能经过手机 VPN。测试后可关闭 USB 调试。公开求助前请打码热点名称、MAC、设备序列号、IP、代理配置和二维码。

## 参考资料

- [微软：将 Windows 设备用作移动热点](https://support.microsoft.com/zh-cn/windows/experience/connectivity-networking/use-your-windows-device-as-a-mobile-hotspot)
- [微软：ICS 的公共和专用连接及 NAT 转发](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ics/shared-connections)
- [微软：SHARINGCONNECTIONTYPE 枚举](https://learn.microsoft.com/zh-cn/windows/win32/api/netcon/ne-netcon-sharingconnectiontype)
- [微软：HRESULT 错误码](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/705fb797-2175-4a90-b5a3-3918024b10b8)
- [Mihomo：TUN 配置与 DNS 行为](https://wiki.metacubex.one/config/inbound/tun/)
