# 钉钉 Windows 历史版本归档

这里保存钉钉国内版 Windows 完整安装包。点击下表中的下载链接即可获取对应版本，无需网盘，也无需运行在线下载器。

| 完整版本号 | 构建日期 | 文件大小 | GitHub Releases |
| --- | --- | ---: | --- |
| 9.0.15.261208007 | 2026-12-08 | 517.9 MiB | [下载安装包](https://github.com/bling-yshs/dingtalk-windows-archive/releases/download/v9.0.15.261208007/DingTalk_v9.0.15.261208007.exe) |
| 9.0.10.261123007 | 2026-11-23 | 516.0 MiB | [下载安装包](https://github.com/bling-yshs/dingtalk-windows-archive/releases/download/v9.0.10.261123007/DingTalk_v9.0.10.261123007.exe) |
| 9.0.5.261029005 | 2026-10-29 | 513.8 MiB | [下载安装包](https://github.com/bling-yshs/dingtalk-windows-archive/releases/download/v9.0.5.261029005/DingTalk_v9.0.5.261029005.exe) |
| 9.0.2.261013001 | 2026-10-13 | 468.5 MiB | [下载安装包](https://github.com/bling-yshs/dingtalk-windows-archive/releases/download/v9.0.2.261013001/DingTalk_v9.0.2.261013001.exe) |
| 9.0.2.261011003 | 2026-10-11 | 468.5 MiB | [下载安装包](https://github.com/bling-yshs/dingtalk-windows-archive/releases/download/v9.0.2.261011003/DingTalk_v9.0.2.261011003.exe) |

9.0.2 有两个构建，选用时请核对最后九位数字。日期按构建号前六位标注。

## 如何核对安装包

文件从钉钉官方域名 `dtapp-cast.dingtalk.com` 下载，保留原始文件名和数字签名。在下载目录中打开 PowerShell，运行以下命令。请按实际文件名修改第一行。

```powershell
$file = '.\DingTalk_v9.0.15.261208007.exe'
Get-AuthenticodeSignature $file | Select-Object Status, @{Name='签名者'; Expression={$_.SignerCertificate.Subject}}
Get-FileHash $file -Algorithm SHA256
```

确认签名状态为 `Valid`，签名者为 `DingTalk Technology Co., Ltd.`，再核对下方的 SHA-256 值。若校验失败，请勿运行。

```text
f480eade800f5cab0a25b53777685975085a0ed34c05abd7e516f014ae5769e5  DingTalk_v9.0.15.261208007.exe
dc81c398d6f42f4e8af2db343c687e0e4dccee36bd6871fc60e73fcd6acb7ba4  DingTalk_v9.0.10.261123007.exe
63d33c69f4dda21f430e814253882e9f2c602e5ae0b776d4ccc6deb222647bde  DingTalk_v9.0.5.261029005.exe
860d2ed4cb7a55123773b08406b95220af550987c97e94c21393ca75b3d740bc  DingTalk_v9.0.2.261013001.exe
0e5481e6088b2c992e30fadd1214a30d3726b2571b25323c9724af2038b087ae  DingTalk_v9.0.2.261011003.exe
```

## 使用说明

回退版本前请备份重要的本地数据。旧版可能缺少安全更新或无法登录。如需当前版本，请前往[钉钉官网](https://www.dingtalk.com/download)。

本项目由社区维护，与钉钉官方无隶属关系。软件与商标归各自权利人所有。如遇文件问题或有权利相关诉求，请通过 [Issues](https://github.com/bling-yshs/dingtalk-windows-archive/issues) 联系维护者。
