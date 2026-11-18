# 参与贡献

## 反馈某设备是否能用

大多数驱动是根据协议文档编写的，无法在每种型号上测试。请提交 issue 并附上：

- 设备名称，以及它通过接收器、线缆还是蓝牙连接
- `WirelessBattery.exe --list` 的输出
- `WirelessBattery.exe --dump` 的输出
- 厂商自家软件显示的电量

## 添加新设备

1. 运行 `WirelessBattery.exe --dump`，找到设备的 vendor/product ID，以及厂商自定义集合
   （usage page `FFxx`）及其报告长度。
2. 找到电量协议。推荐去处：HeadsetControl、OpenRazer、Solaar、rivalcfg、OpenRGB、
   OpenLinkHub，或对厂商软件做 USB 抓包（Wireshark + USBPcap）。
3. 如果 `src/drivers/` 里已有该厂商的驱动，把 product ID（以及差异部分）加进去。
   否则新建 `src/drivers/<vendor>.cpp`：

   ```cpp
   #include "drivers.h"

   void PollAcme(PollContext& ctx) {
       for (auto [vid, pid] : ctx.Products(0x1234)) {           // unclaimed products of this vendor
           for (const HidColl* c : ctx.Find(vid, pid, [](const HidColl& c) { return c.page() == 0xFF00; })) {
               HidDev d;
               if (!d.Open(*c)) continue;
               std::vector<BYTE> r;
               if (!d.Write({ 0x01, 0x02 }) || d.Read(r, 500) < 3) continue;   // hidapi-style buffers
               DeviceStatus s;
               s.key = L"acme:" + Hex4(pid);
               s.name = HidProduct(*c);
               s.kind = DeviceKind::Mouse;
               s.via = L"2.4G 接收器";
               s.percent = Clamp100(r[2]);
               ctx.Add(s, vid, pid);
               break;
           }
       }
   }
   ```

4. 在 `src/drivers/drivers.h` 中声明该函数，在 `src/devices.cpp` 的 `PollAllDevices()`
   中调用（放在通用兜底之前），并把文件加入 `build.bat`。
   `Makefile` 会自动收录新文件。
5. 更新 `README.md` 中的设备表格。

### 驱动编写规则

- **只读：** 只发送读取状态的请求。绝不修改设置、灯光或模式。
- **精确匹配：** 只与你能通过 vendor/product ID、或该协议独有的厂商自定义集合识别的设备通信。
- **必须超时：** 缺失的设备不能让轮询卡住超过约一秒。被动协议可能需要更长时间来覆盖文档标明的
  推送间隔（例如 Delux 和雷柏）。每个匹配集合保持最多 4 秒的单一绝对截止时间，不要因为无关
  报告而重置它，并在注释中说明为什么需要这个例外。
- **注明出处：** 在文件顶部的注释中写明协议来源。

## 代码风格

C++17，仅用 Win32，无第三方依赖。保持二进制体积小。格式大致遵循现有代码
（4 空格缩进，120 列行宽）。

## 自动安全检查

每个 pull request 都会经过"PR safety check"扫描，检查本应用绝不应做的事（网络访问、
启动程序、读取键盘/剪贴板/屏幕、自启动项、二进制文件、构建或 release 变更）。
被标记不等于被拒绝：只需在 PR 描述中解释被标记的行即可。

可以使用 AI 工具，但请从提交信息中移除给 AI 署名的 `Co-authored-by` 行（例如
`Co-authored-by: Claude ...`）。只要这些行还在，检查就会失败。
