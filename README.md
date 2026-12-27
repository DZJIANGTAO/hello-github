# hello-github

我的第一个仓库，用来练手。

## 这是什么

2026 年 12 月开始接触 Git 和 GitHub 的第一个仓库。里面不是项目代码，而是我的使用记录和常用命令，
方便以后忘了直接翻。

## 环境

| 项目 | 说明 |
|---|---|
| 系统 | Windows |
| Git | 2.56.1（便携版，装在用户目录，不污染系统） |
| 连接方式 | SSH over 443：`git@github.com:DZJIANGTAO/仓库名.git` |
| 提交身份 | `DZJIANGTAO` + GitHub noreply 邮箱（不暴露真实邮箱） |

> 为什么用 SSH 443 而不是普通 HTTPS：本地网络对 `github.com` 是按域名定向干扰的，
> HTTPS 连接时通时断；SSH 走 443 端口不受这套干扰，稳定得多。

## 每天会用到的那几条命令

```bash
git status                 # 看当前有哪些改动
git add .                  # 把改动加入待提交
git commit -m "改了什么"    # 存一个快照（写清楚改了什么，以后好找）
git push                   # 推到 GitHub
git pull                   # 把别人的/别的设备的改动拉下来
```

看历史、退回旧版本：

```bash
git log --oneline                        # 历史列表，每行前面是版本号
git checkout <版本号> -- 文件名            # 把某个文件恢复到那一版
git switch -c 新分支名                     # 开个分支试改动，不影响主线
```

## 踩过的坑

1. **私钥被加了密码**：`ssh-keygen -N '""'` 在 PowerShell 里会变成两个引号字符当密码，
   表现是服务端日志 `Server accepts key` 但最终 `Permission denied`。要用 `-N ''`。
2. **`github.com` 解析正常但请求超时**：不是 DNS 问题，是按域名干扰，换 IP 没用，得走 SSH。
3. **hosts 文件曾丢失**：`C:\Windows\System32\drivers\etc\hosts` 不存在会导致很多奇怪现象，需要重建。

## 相关

- 个人主页：https://dzjiangtao.github.io
- 主页源码：https://github.com/DZJIANGTAO/DZJIANGTAO.github.io
