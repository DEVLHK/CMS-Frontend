# CMS 前端运维手册

> 适用系统：CentOS 7（glibc 2.17）
> 最后更新：2026-11-09

## 1. 架构概览

| 组件     | 地址                              | 说明                                                          |
| -------- | --------------------------------- | ------------------------------------------------------------- |
| 前端页面 | `http://192.168.200.172:5000`     | 静态产物，由 `serve` 提供，`pm2` 托管（进程名 `cms-web`） |
| 后端接口 | `http://192.168.200.172:8004`     | FastAPI（CMS-Backend 工程），CORS 已放行前端 :5000 地址       |
| 产物目录 | `/home/dev/cms/dist`（dev 用户）  | 本地构建后 rsync 上去的 `dist/`，发布目标                     |
| 读取路径 | `/app/hbs/cms/CMS-Frontend/dist`  | 软链接 → `/home/dev/cms/dist`，`serve` 通过它读取产物         |
| 代码仓库 | 前端 CMS-Frontend / 后端 CMS-Backend | 与 `/app/hbs/cms/` 平级（服务器侧为软链接目录）            |

**核心原则：构建只在开发机（mac）上做，服务器只放构建产物。**
服务器 glibc 太老（2.17），pnpm 12、vite-plus 原生绑定等均无法运行，不要尝试在服务器上 `pnpm build`。

## 2. 目录与权限（一次性初始化）

产物放在 `dev` 用户的 home 下，由 `hbs` 用户运行 `serve` 读取，**路径上每一级目录都必须允许其他人进入（x）**，否则报 `Permission denied`：

```bash
# dev 用户（或 root）执行
chmod o+x /home/dev /home/dev/cms      # 允许其他用户穿越这两级目录
chmod -R a+rX /home/dev/cms/dist       # dist 所有人可读、目录可进入

# hbs 用户执行：建立软链接
mkdir -p /app/hbs/cms
ln -sfn /home/dev/cms/dist /app/hbs/cms/CMS-Frontend/dist
```

验证：`cd /app/hbs/cms/CMS-Frontend/dist && ls`（hbs 用户应能看到 `index.html` 等）。

## 3. 日常发布流程（开发机执行）

```bash
cd /Users/ken.lin/WorkSpace/Git/GitHub/DEVLHK/CMS-Frontend

# 1. 确认 .env.prod 的 VITE_SERVICE_BASE_URL 指向生产后端
#    当前值：http://192.168.200.172:8004

# 2. 构建
pnpm build

# 3. 发布（替换服务器上的 dist，秒级生效；目标在 dev 用户 home 下）
rsync -av --delete dist/ dev@192.168.200.172:/home/dev/cms/dist/
```

更新 dist **不需要重启 serve**——它每次请求直接读磁盘，下一个访问者拿到的就是新版本。
已打开旧页面的用户刷新即可；页面内置更新检测（`VITE_AUTOMATICALLY_DETECT_UPDATE=Y`）会弹提示引导刷新。

## 4. 服务管理（服务器 hbs 用户执行）

```bash
# 查看状态
pm2 list
pm2 logs cms-web        # 实时日志，Ctrl+C 退出

# 重启 / 停止 / 删除
pm2 restart cms-web
pm2 stop cms-web
pm2 delete cms-web

# 确认端口在监听
ss -tlnp | grep 5000
```

进程定义：`serve -s /app/hbs/cms/CMS-Frontend/dist -l 5000`，`-s` 为 SPA 模式（history 路由刷新不 404）。

### 4.1 首次部署 / 进程丢失时重建

```bash
npm i -g serve pm2          # 仅首次

# 先清掉旧的/重名进程，避免端口被占（曾出现多个进程并存、旧进程占端口返回 404 的事故）
pm2 list
pm2 delete all              # 本机只跑这一个服务时可放心执行；有其他进程请按名字逐个删

# 确认产物存在（经软链接读取）
ls /app/hbs/cms/CMS-Frontend/dist/index.html

# 启动：直接传参给 serve，不经过 bash 包装（避免出现 "dist -l 5000" 这类残废进程名）
pm2 start serve --name cms-web -- -s /app/hbs/cms/CMS-Frontend/dist -l 5000
pm2 save                    # 保存进程列表
pm2 startup                 # 注册开机自启（按输出提示执行 sudo 命令，仅首次）

# 验证
curl -I http://localhost:5000           # 期望 HTTP/1.1 200
pm2 logs cms-web --lines 20         # 应看到 "Serving /app/hbs/cms/CMS-Frontend/dist"
```

若报 `serve: command not found`（pm2 环境 PATH 未包含 `~/node/bin`），改用绝对路径：

```bash
pm2 start ~/node/bin/serve --name cms-web -- -s /app/hbs/cms/CMS-Frontend/dist -l 5000
pm2 save
```

服务器重启后 pm2 会自动拉起 `cms-web`。

## 5. 回滚

**方式一：发布前备份（推荐）**，发布命令改为：

```bash
ssh dev@192.168.200.172 "cp -r /home/dev/cms/dist /home/dev/cms/dist_backup_$(date +%Y%m%d)"
rsync -av --delete dist/ dev@192.168.200.172:/home/dev/cms/dist/
```

回滚：

```bash
ssh dev@192.168.200.172 "rm -rf /home/dev/cms/dist && mv /home/dev/cms/dist_backup_20261109 /home/dev/cms/dist"
```

**方式二：本地切回旧版本重新构建发布**（产物带内容 hash，不会互相污染）。

## 6. 服务器环境备忘（踩坑记录）

| 项               | 值 / 说明                                                                                                                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Node             | `~/node/bin/node` v22.23.3，**unofficial glibc-217 构建**（官方包在 CentOS 7 上跑不起来）；PATH 已写入 `~/.bashrc`                                                                   |
| npm              | 随上面的 node 自带                                                                                                                                                                   |
| pnpm             | v10.18.3，纯 JS 版（`npm i -g pnpm@10`）。**禁用 v12 / standalone 二进制**（glibc 报错）                                                                                             |
| pnpm 配置        | `~/.npmrc` 含 `manage-package-manager-versions=false`；`~/.bashrc` 含 `export npm_config_manage_package_manager_versions=false`（防止按 packageManager 字段自动下载 pnpm 12 二进制） |
| 服务器 pnpm 用途 | 仅备用。**不要在服务器上 install / build**——vite-plus 的原生 `.node` 绑定与新 glibc 编译，无法加载                                                                                   |
| dist             | 不进 git 仓库（.gitignore 已忽略），也不参与 `pnpm commit` 的 lint                                                                                                                   |
| 前端端口 5000    | 与后端 CORS 白名单 `http://192.168.200.172:5000` 对应（`run_cms_app.py` 的 `allow_origins`），改动端口需同步后端并重启后端                                                          |
| 目录权限         | `/home/dev`、`/home/dev/cms` 需 `o+x`（其他人可穿越），dist 需 `a+rX`；缺一时 hbs 用户 `cd dist` 报 `Permission denied`                                                              |

## 7. 常见问题排查

| 现象                                           | 排查                                                                                                                        |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 页面打不开                                     | `pm2 list` 看 cms-web 是否 online；`ss -tlnp \| grep 5000` 看端口；`pm2 logs cms-web` 看报错                        |
| 首页返回 404 / pm2 里有多个同名或残废进程      | 有旧进程占着 5000 且指向错误目录。`pm2 delete all` 后按 4.1 的直接传参方式重建；确认 `ls /app/hbs/cms/CMS-Frontend/dist/index.html` 存在 |
| `cd dist` / 访问报 `Permission denied`         | 路径穿越权限缺失：`chmod o+x /home/dev /home/dev/cms` + `chmod -R a+rX /home/dev/cms/dist`（见第 2 节）                     |
| 刷新子路由 404                                 | 确认 serve 用了 `-s` 参数（SPA 模式）                                                                                       |
| 页面能开但接口报错/跨域                        | 后端 8004 是否存活；后端 `run_cms_app.py` 的 `allow_origins` 是否为前端实际地址 `:5000`（改过需重启后端）；防火墙是否放通 8004 |
| 更新后页面没变化                               | 浏览器缓存，强制刷新（产物文件名带 hash，刷新 index.html 即可拿到新版）；确认 rsync 是否成功                                |
| 服务器重启后服务没起来                         | `pm2 list` 为空 → 重新 `pm2 resurrect` 或检查 `pm2 startup` 是否配置过                                                      |
| 误在服务器执行了 pnpm 12 相关命令报 GLIBC_2.18 | 正常现象，切回 `~/node/bin/pnpm`（v10）；`which pnpm` 确认路径                                                              |

## 8. 快速自检清单

```bash
# 服务器上一条命令检查全链路
pm2 list && ss -tlnp | grep -E ':(5000|8004)' && curl -sI http://127.0.0.1:5000 | head -1 && curl -s http://192.168.200.172:8004/docs -o /dev/null -w '%{http_code}\n'
```

预期：cms-web online；5000/8004 两个端口都在监听；前端返回 200；后端 swagger 返回 200。
