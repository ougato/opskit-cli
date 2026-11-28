# 官方 CLI 脚本化契约（实施中）

`plugin run NAME -- ARGS` 的插件发现与执行共享同一总期限和受监督reader，发现耗时不能在进入invoke时重新获得完整预算。invoke仍重新读取启用/信任/授权及较短配置期限；路由不再在主进程重复读取启用配置。ARGS的大小写、顺序、重复参数与插件--help继续原样传递，未引入插件业务专属的平台参数。源码专项及实际产物范围以[最新台账](validation-status-20261015.md)为准。

插件 CLI 通过 SDK 显示的等待、计数进度和上传传输诊断写入 stderr，包括嵌套的插件服务调用。插件业务结果可通过 stdout 单独收集。

平台维护命令 `plugin inspect-workspaces [--limit 256]` 返回 `{entries: [{token, kind}], unknown}`，kind为directory/unsafe。limit范围1..256，全扫描最多4096项；结果仅是只读观察，不建立所有权、不授权删除，不读取目录内容、不调用Docker。缺失命名空间保持不存在；失败/超限1、参数错误2、取消130。详见[资源元数据恢复](plugin-resource-metadata-recovery.md)。

全局 `--output text|json`；JSON 输出为 `{schema_version: 1, ok, data, error}`，连续采样/逐跳输出使用 JSON Lines。`--non-interactive` 拒绝输入和菜单，`--yes` 只批准普通确认。尚未迁移的软件与管理命令仍需补齐统一输出，不代表全部 CLI 已完成。

命令解析错误（未知命令、缺参、类型或范围错误）在根级 JSON 模式返回单个错误 envelope 和退出码 2，不回显原始敏感参数。`--output json --version` 返回版本对象。仅根级 --output 选择平台格式，插件自己的 --output 不影响平台解析。

## 已迁移命令

`plugin prepare` 使用独立解释器快照、经过审核的离线 wheel 和哈希锁，不授予插件执行信任。已安装插件可由框架自动准备基础运行环境；旧 `--base-image` 和 Docker 插件镜像参数已移除。当前参数、SDK 摘要与授权边界见[插件规范](plugin-spec.md)，开发入口见[插件开发指南](plugin-development.md)。

`plugin fingerprint [PATH] [--check|-c]`不boot。生成返回status=written及file=CHECKSUMS.yaml；校验只读，ok退出0，missing/mismatch保留status且ok=false、退出1。不存在/链接根目录退出2；操作错误不回显私有路径。生成只修改指定插件内清单，不授予信任。

- `monitor dashboard|cpu|memory|disk|network|processes` 支持 `--once`、`--watch`、`--count`、`--interval`。非 TTY 默认一次；进程支持 `--limit`、`--sort cpu|memory`、`--pid`，网络支持 `--interface`，磁盘支持 `--mount`。

监控无关过滤参数在解析阶段拒绝。`--watch --count 0` 无限采样，正数 count 限定次数，`--once` 与 watch 冲突且 count 不得大于 1。指定 PID 直接读取该进程，消失或无权读取保留不可用状态并退出 1；`--pid` 与显式 `--limit` 或 `--sort` 互斥，即使显式值等于默认值也退出2，且不启动采样。未知接口或不可访问挂载点退出 2。显式过滤不进入交互菜单，取消退出 130。

磁盘枚举与分区容量读取共同在一次性受管进程执行，`get_disks` 的单次默认期限为 10 秒（包含 worker 启动和采集），`monitor disk`、dashboard 及菜单复用此边界；连续采样每次重新计时，不把整个 watch 限制为 10 秒。超时/worker 失败不返回空列表，CLI 输出失败 envelope 并退出 1，键盘取消退出 130。回收复用现有进程监督与最多两次各 1 秒的等待；不是硬实时保证。最多接受 256 个分区，超额或超过消息大小限制显式失败。已有权限/普通 OSError 的单分区跳过规则保留，空列表不能证明全部挂载点可读。CLI 尚无磁盘期限参数；其他同步采集项及故障文件系统仍需独立审查。
- `network ping HOST --count 4 --timeout 30`。

ping 的 timeout 包含主机解析和实际命令执行；数字 IP 不解析，主机名一次受监督解析后把选定数字 IP 传给 ping，避免命令再解析。预算耗尽立即失败；不可达返回 ok=false、退出 1，同时保留包数和耗时数据。macOS 的 IPv6 使用 ping6，真实平台支持仍须验收。
- `network traceroute HOST --max-hops 20 --timeout 120`。
- `network dns HOST --family any|ipv4|ipv6 --timeout 10`；IP 自动反查，也可明确 `--reverse`。反查仅允许 `--family any`（默认），其他family值在解析调用前退出2；family只过滤正向查询地址。期限范围 0.1..3600 秒；系统解析在独立进程中执行，超时/取消终止并回收进程，不遗留解析线程。预算含进程启动和结果等待，失败退出非零；终止后的必要进程回收耗时另计，不保证硬实时返回。
- `network port-scan HOST --ports 22,80,8000-8010 --timeout 0.5 --concurrency 16 --total-timeout 30`。端口范围 1..65535，并发最大 50；只支持 TCP。timeout 是单连接预算，total-timeout 包含一次 DNS 与全部连接，范围 0.1..3600 秒；耗尽返回错误，不把未扫描端口当关闭。数字 IP 跳过 DNS；主机名使用系统解析的首个排序地址，当前不逐个扫描所有地址。使用非阻塞套接字，超时/取消关闭在途连接，无扫描线程残留。DNS 进程回收耗时另计。
- `network speed-test --url URL --duration 15`：预算包含进程启动、DNS、连接、跳转和读取。用原始响应字节计数，避免自动解压；最多 5 次跳转、1 GiB，达到字节上限返回 limit_reached。测量窗口结束时使用最后确认的累计字节（进度最多每 0.1 秒更新），elapsed_seconds 包含启动/请求与回收，速率据此计算。无数据/请求失败非零退出，不把空结果当成功。取消回收进程；菜单事件取消保留最后确认的速率。
- `network public-ip --timeout 10`：整个候选 API 查询共用预算，响应最多 1 KiB，仅接受非压缩 IP 文本；超时或无有效结果非零退出。请求在独立进程中执行，父进程可取消和回收；必要回收耗时另计。

端口扫描在菜单和交互终端中按已完成的探测数显示进度，开放和关闭的端口都计入。JSON 输出只包含扫描结果或错误。
安装阶段若能获取实际字节数和总大小，按当前镜像已写入的字节数显示下载百分比。换源时清空前一源的进度，文件完整落盘后才完成下载阶段。包管理器、uv 等子进程未提供可测总量时，使用活动进度条显示动画和耗时。

Ping、DNS 正反向解析、下载测速和公网 IP 查询在菜单和交互终端中使用活动进度条，执行期间显示动画和耗时，结束后保留结果行。JSON 输出保持纯数据。
路由追踪也使用活动进度条，同时实时输出各跳的结果。到达目标时显示完成，未到达或中途出错时保留失败行。JSON 模式继续逐条输出节点和最终结果。

监控实时页面在首轮采样时显示临时等待提示，数据就绪后切换到实时画面。采样异常时恢复原终端，显示错误并等待返回。磁盘菜单和交互终端的单次磁盘查询保留采样结果行。连续 CLI 采样和 JSON 输出直接返回数据。

命令示例：`opskit --output json monitor memory --once`；`opskit --output json network dns localhost --family ipv4`。查询结果不会启动主菜单或后台更新。

网络采样结果（monitor network及dashboard.net）使用rate_schema_version: 2，外层CLI envelope仍为schema_version: 1。bytes_sent/bytes_recv是原始累计bytes，speed_send/speed_recv为窗口内bytes/s；sampled_at为本次计数读取后的UTC时间，各接口共用一次monotonic观察时间。window_seconds表示相邻成功观察的实际间隔，不是请求interval。interval仍是采样完成后的等待时间。

每次CLI调用或菜单实时页面拥有独立网络基线。第一条rate_status=initial、计数回退为counter_reset、非正时间窗口为invalid_window；以上speed及window均为null，不用0冒充实测。available时窗口为正数、速率可为真实0；下一条从重置后的新基线计算。消失接口立即清理，重现视为首样本。无显式采样会话的直接get_net调用各自独立。菜单对未知速率显示N/A。旧脚本须处理nullable速率，不能盲目作数值运算。

该检测不证明物理接口身份：相同名称的接口若在两个观察之间被替换且累计计数没有回退，当前计数无法区分；仅保证观察到的消失/回退不继承错误基线。不启动探测流量，最多4096个接口，超额显式失败。CPU有自己的采样契约，进程有自己的采样契约，不能用网络schema声明其已完成。

CPU采样（monitor cpu及dashboard.cpu）独立使用rate_schema_version: 2，rate_unit=percent。总量和每核来自同一对cpu_times(percpu=True)读取；只请求一次0.1秒等待，window_seconds记录两次读取完成之间的实际monotonic间隔，started_at/sampled_at为对应UTC时间。调度、定时器精度和读取耗时影响窗口，不保证精确100ms。CLI的interval是采样完成之后等待，与CPU窗口无关。

总使用率按各核CPU时间增量加权，不平均已经四舍五入的每核百分比。Linux从总时间扣除重复包含在user/nice内的guest/guest_nice，iowait不算忙碌；Windows/macOS按psutil公开cpu_times字段约定统计。实现不依赖psutil私有百分比缓存或私有函数。count_logical是本次实际读取的核心数，频率/物理核心数是随后查询的附加元数据，不宣称它们与利用率同时捕获。

available时percent/per_core为数值。counter_reset、topology_changed、invalid_counters、no_ticks或invalid_window时利用率全部null，菜单显示N/A；monitor cpu/dashboard保留数据并返回ok=false、退出1。invalid_window的window_seconds为null；其他无效计数仍保留观察窗口。库存为空或超过4096核心显式失败。计数异常不修成0；零增量不等于实测空闲。一次读取之间同数目的核心替换无法由索引识别，macOS及声明Python版本的原生验收仍需完成，进程采样按下面的独立契约验证。

进程采样（monitor processes）使用每条ProcessEntry的rate_schema_version: 2。CPU的rate_unit=percent、cpu_scope=one_logical_cpu，按本进程user/system时间增量除以实际monotonic窗口，排除子进程时间；多线程可超过100%。created_at是系统创建时间秒数，sampled_at为本条CPU计数读取后的UTC时间，window_seconds为相邻同身份读取间隔。内存百分比沿用psutil相对主机物理内存的定义，不能当容器配额使用率。

--pid范围为1..4294967295；每次CLI调用/菜单页面独立基线，同步采样会话按PID及创建时间核对。首样本initial的CPU为null；下一条同身份available可为真实0。PID复用、计数回退或无效窗口不得继承旧速率。再次用新Process对象复核创建时间，避免其对象缓存导致属性来自不同身份。单PID消失/权限不足/不可读僵尸分别gone/access_denied/zombie，保留一条状态报告、ok=false、退出1；身份改变及异常计数也退出1。直接get_process在不可读取时抛ProcessSamplingError，不再返回None；无显式采样会话的独立调用各自为首样本。

列表采用同一采集器，CPU排序首次无测量时请求一次0.1秒等待并重新采集；内存排序不为CPU等待。库存/基线最多16384，清理消失PID后再读取，超额失败；PID0空闲伪进程不参与排名。已知值先于未知值，并列保留枚举顺序；默认列表容错保留不可读状态行，--limit可能截去这些行，因此排名仅覆盖可观察的指标，不能证明所有系统进程可读。菜单未知CPU/内存显示N/A。当前完整排序仍O(P log P)、存储O(P)；初始化有两次枚举及额外身份复核成本，性能另测，不能宣称已提速。psutil枚举和同步属性调用尚无整次监督预算，其他平台及真实权限/PID复用验收继续开放。

## 插件生命周期

以下命令以 `opskit plugin` 开头，每个子命令都支持 `--help`。

| 功能 | 子命令 |
|---|---|
| 列表与详情 | `list`、`show NAME` |
| 安装与卸载 | `install URL [--branch BRANCH] [--as ALIAS]`、`remove NAME` |
| 更新 | `update NAME [--fetch-profile FILE] [--allow-private]`、`update --all` |
| 启停与运行 | `enable NAME`、`disable NAME`、`run NAME -- ARGS` |
| 插件信任 | `trust NAME --fingerprint SHA256`、`revoke NAME` |
| 插件权限 | `permissions list [--plugin NAME]`、`permissions show GRANT_ID`、`permissions revoke GRANT_ID` |
| 插件服务授权 | `authorize-service CALLER SERVICE --caller-fingerprint SHA256 --provider-fingerprint SHA256`、`revoke-service CALLER SERVICE` |
| 更新恢复 | `inspect-updates [--limit N]`、`recover-update TRANSACTION --record-sha256 SHA256` |
| 沙盒清理 | `inspect-native-profiles [--limit N]`、`recover-native-profile TRANSACTION --record-sha256 SHA256` |
| 临时清理 | `inspect-native-workspaces [--limit N]`、`recover-native-workspace TRANSACTION --record-sha256 SHA256` |
| 缓存清理 | `inspect-native-cache CATALOG [--limit N]`、`clean-native-cache CATALOG OBJECT_ID --record-sha256 SHA256` |
| 磁盘策略 | `disk-policy [--minimum-free-mib MIB]` |
| 状态检查与修复 | `inspect-state NAME [--caller CALLER]`、`repair-state NAME --record-sha256 SHA256 [--caller CALLER]` |

安装还支持 `--fetch-profile FILE` 和 `--allow-private`，完成后需要显式授信。用 `plugin show NAME` 核对内容指纹和权限，再用 `plugin trust NAME --fingerprint SHA256` 确认。`--yes` 无法替代指纹。卸载保留插件状态数据，JSON 或无交互模式下需在根命令上指定 `--yes`。插件业务参数由 `plugin run NAME -- ARGS` 原样传入插件。

### 安装与卸载

```powershell
opskit plugin install "E:/repos/my-plugin" --branch develop --as my-plugin-local
opskit plugin list
opskit plugin show my_plugin
opskit plugin trust my_plugin --fingerprint SHA256
opskit --yes plugin remove my_plugin
```

用 `list` 返回的清单名称更新、授信及卸载。上例的 `SHA256` 替换为 `show` 返回的指纹，`--as` 只指定本机安装目录。

交互终端执行 `plugin install` 时会显示安装阶段和等待动画，适用于环境检查、仓库采集、运行环境准备。JSON 输出只包含结构化结果。

### 更新结果

- `update NAME` 与 `update --all` 二选一。更新使用安装时记录的来源和分支。私有凭据和私网放行请用单个插件命令指定
- `update --all` 按顺序处理所有已安装插件，单项失败后继续，最终返回 `plugins` 结果列表及 `failed` 计数。有失败项时退出 1，参数错误退出 2。使用 `opskit --output json plugin update --all` 可在脚本中读取完整结果
- 交互终端在复制候选版本时，按已复制文件数显示该步骤的百分比。更新成功以完整性校验和发布结果为准。无总量的更新阶段显示彩色等待点阵
- HTTPS 拉取有明确的响应正文长度时，按已接收正文的字节数显示下载百分比。分块响应、无长度响应和 SSH 拉取继续显示等待点阵
- `updated` 表示已装入新版，`unchanged` 表示内容相同。两种成功结果均保留已有信任，`authorization_required` 为 `false`
- 当前安装需要授信、候选版本低于已安装版本、候选内容校验失败时，更新被拒绝，结果为 `failed` 并包含 `error`。当前安装需要授信时，用 `plugin show` 核对指纹，再执行 `plugin trust` 后重试

### 插件权限

```powershell
opskit --output json plugin permissions list --plugin cocos
opskit plugin permissions show GRANT_ID
opskit plugin permissions revoke GRANT_ID
```

`GRANT_ID` 使用列表中的完整 `id`。详情包含插件名、指纹、操作与资源。撤销会删除指定的永久权限，同时使正在使用的本次授权失效。插件执行信任由 `plugin trust` 和 `plugin revoke` 管理。

### 插件维护

```powershell
opskit --output json plugin inspect-updates
opskit --output json plugin inspect-native-profiles
opskit --output json plugin inspect-native-workspaces
opskit --output json plugin inspect-native-cache runtime
opskit plugin disk-policy
opskit plugin disk-policy --minimum-free-mib 4096
```

从对应的检查结果中取有效条目的 `transaction` 或 `object`、`record_sha256`，填入上表中对应的恢复或清理命令。缓存类型为 `runtime`、`fetch`、`prepare`，检查和清理使用同一类型。`--limit` 范围为 1–256，默认 256，超过查询上限会报错。磁盘最低剩余空间范围为 256–1048576 MiB，适用于框架写入前的检查。

## 卸载 OpsKit

`opskit uninstall` 是官方独立程序的卸载入口。通过此命令可以交互选择「程序卸载」和「完全卸载」。脚本使用全局 `--yes` 确认，`--purge` 额外删除标准位置的 OpsKit 插件和数据，`--dry-run` 只预览。已管理的软件文件及自定义目录保留。Windows 仅删除有安装记录的用户 PATH 项。目录版卸载删除命令入口和安装时添加的 PATH 项，保留相邻的 `.versions` 目录供运行中的会话继续使用，JSON 通过 `retained_runtime` 返回该目录的绝对路径。JSON 的 `status` 为 `preview`、`removed` 或 `scheduled`。Windows 后台清理失败时，在 `failure_log` 指定的位置写入原因。

## 软件查询与偏好

指定名称的 `software install/uninstall/upgrade/switch` 已统一结构化结果，进度送往 stderr；这些入口不执行菜单启动初始化或隐式应用平台更新。编排位于 software/lifecycle_cli.py，执行仍复用菜单的 software.actions。版本型 install/upgrade 要求 --version；switch 只能选择本地已安装版本，upgrade 目标已安装时复用 switch。版本标识拒绝路径分隔符、控制字符等不安全输入。uninstall 要求 --version 或 --all（多版本软件），两者互斥；单版本软件拒绝这两个选项。无交互卸载要求全局 --yes。参数或能力不支持在依赖安装之前拒绝；安装后无法 detect 不再报成功。software manage 保持交互专属，脚本调用模块的具体管理命令。

Python、Node.js、Go 和 Java 支持 `software install NAME --version VERSION --install-location DIRECTORY`。目录可以包含空格，命令行中用引号包住整个路径。安装菜单在选择版本后预填该工具的托管目录，直接回车使用预填值。指定新位置时输入绝对路径或以 `~` 开头的用户目录，目标须为空目录或尚未创建。各工具的版本共用一个托管目录，已有托管版本时继续使用该目录。省略 CLI 参数时自动使用当前托管目录或原有默认目录。

`software capabilities NAME` 的 `custom_install_location` 表示该工具是否接受此选项，`install_location` 显示当前平台的托管目录。

下载安装失败后，可以对同一个目录重试。OpsKit 会核对失败时记录的目录身份，再使用其中留下的安装文件。

`software diagnose NAME` 调用所属模块的只读报告，不执行平台 boot 或旧菜单。当前支持 rustdesk/tailscale/xui/wg_server/wg_client；平台或能力不支持提前拒绝。专用 diagnose 与软件入口共享报告；不健康/空检查返回 ok=false、退出 1，保留 checks。RustDesk 普通诊断不读取或输出连接密钥内容、不写状态、不查询公网。报告目前是基础检查，完整监听、API/TLS、路由和连通性仍待补齐。

RustDesk 另验证 TCP 21115/21116/21117 和 UDP 21116 的本机监听与 hbbs/hbbr 可执行文件归属。只读取系统 socket/process 表，不发送探测流量。权限不足或无法验证归属返回失败原因，不把缺乏可见性断言为“端口已关闭”。当前检查未覆盖可选 WebSocket、外部防火墙/公网可达性或安装产物可信性。

`software list/search/installed/versions` 支持 JSON；list/search 支持 `--category` 与 `--platform linux|windows|darwin`。跨平台查询不运行外平台检测，安装状态为 null。`software capabilities NAME` 区分真实脚本化安装、交互向导和分类，未完成的向导不标为已支持。

菜单读取可选版本时显示临时等待提示。交互终端直接查询版本，以及插件自动安装依赖时查询推荐版本，使用活动进度条并保留结果行。JSON 版本查询直接返回数据。
Windows 的 Redis 版本列表以 Windows 发布仓库中可下载的 x64 MSYS2 安装包为准。
Windows Redis 下载在响应提供可用文件长度时按已写入字节计算百分比。长度未知时显示活动动画，换源后重新计数，下载成功后才显示 100%。
交互终端直接执行软件安装、卸载、升级或切换时，在阶段进度前显示一次软件及操作标题，并与第一行进度间隔一行。
切换已安装版本使用活动进度条。升级目标已安装、只需切换时，沿用同一进度阶段。

`software install wg_client --token-file FILE`，FILE 为 `-` 时从 stdin 读取；与 `--token` 互斥，拒绝空值和超过 64 KiB 的输入。 文件输入通过同一个描述符验证单硬链接普通文件、大小及身份，读取前后复核路径、文件大小及时间元数据；拒绝符号链接/重解析点及已观察到的替换或内容变更。POSIX打开使用nonblocking/no-follow，防止替换成FIFO后等待写入者；UTF-8编码错误返回固定提示，不包含内容。stdin保留字节上限。读取前后还会在同一描述符上核验私密权限：Linux要求当前有效用户所有且group/other权限位全部为0；macOS还拒绝所有存在的扩展ACL（包括限制性ACL），不尝试近似解释其顺序；Windows仅接受当前用户、SYSTEM或Administrators所有，DACL授权仅限这些主体和经核实owner的OWNER RIGHTS，不支持的ACE及权限查询失败明确拒绝。不自动chmod或修改ACL。该边界不防御管理员/同账户恶意写入者，不提供原子内容快照；父目录保护、网络文件系统及完整敏感导出事务仍待验收，可使用显式stdin避免文件权限兼容问题。

`preferences show` 仅返回主题和语言；`theme list/set NAME`、`language list/set zh|en|auto` 提供显式查询与持久化设置。查询不创建配置文件。

## 已接入的安装配置与管理

`update status [--timeout SECONDS]`（默认10秒）只读查询当前版本、二进制更新模式、待更新文件存在性及缓存版本，不boot、不创建配置/缓存；`pending_verification: not_checked`明确没有验证产物，存在文件不表示可安全应用。

`opskit update install` 手动检查、确认、下载并应用正式更新。脚本使用 `opskit --non-interactive --yes --output json update install`。仅支持打包程序，沿用发布渠道、灰度和 SHA256 校验。`--check-timeout`（默认 30 秒）和 `--timeout`（默认 300 秒）分别限制查询和候选包准备，应用阶段另有启动检查时限。确认的版本与下载结果绑定，应用时再次核对候选身份。无可用更新正常退出，状态为 `no_update`。单文件安装保留原有替换流程，Windows 可返回 `scheduled`，并在后续启动确认健康。

Windows 与 Linux 的目录安装使用同一命令。版本匹配且本地基础文件完整时优先下载增量包，否则下载完整目录包。结果 `state: applied` 表示候选程序已通过启动检查并启用，下次启动进入新版本。JSON 同时返回 `installation: directory`、`transport`（`incremental`、`full` 或 `cached`）和 `download_bytes`（本次采用的资产大小，复用已准备版本为 0）。`opskit --output json update status` 可查询当前运行版本、已选版本、待应用版本、上一版本和最近被拒绝的版本。启动失败时，启动器尝试恢复上一版本，失败版本不会被自动重复安装。

后台准备好的目录版更新会在菜单退出时应用。若菜单在退出前中断，下次打开菜单时继续应用。命令行的 `update download` 可只准备候选版本，`update apply` 校验并启用已准备版本。

`update check [--timeout SECONDS]`（默认30秒）复用现有更新源/灰度策略，在受监督进程内查询，配置上限64 KiB、元数据上限256 KiB，拒绝压缩响应。检查不写更新缓存、不创建机器标识、不发送遥测；完整放量不需要新建身份，部分灰度缺已有身份时明确失败。网络/无效响应失败不作为“无更新”；无符合策略的版本返回available=false/reason=no_eligible_update，候选版本返回checksum_verified=false（此命令尚未下载/验证产物）。期限范围均0.1..3600秒，取消回收worker。显式download及索引任务reconcile已接入；完整应用/恢复事务仍未完成。

`opskit --output json --yes update apply`只允许打包可执行程序模式；源码模式退出2且不创建数据。需要确认，JSON/无交互必须使用根级--yes。应用要求缓存中明确的、更高整数pending_version，普通完整产物及有效 SHA256 摘要，不猜版本。成功结果为version、state（Windows scheduled，其他平台applied）和health_confirmed=false；scheduled不代表替换已完成。同步替换使用原子操作，跨文件系统先校验暂存副本再提交；Unix替换后异常/取消尝试恢复已校验备份及重试产物。备份清理失败不会误报应用失败。目标级版本权威及索引任务reconcile已接入；仍缺真实断电、未索引/旧任务、完整marker凭据及退役；apply未提供总期限参数，不能标完整生产验收。

启动时的自动应用要求候选具有可核实的归属、版本及摘要，并继续执行摘要与事务检查；旧式固定名称候选缺少身份凭据时不会自动应用。未知的同名旧程序、临时文件、损坏记录或未完成产物会保留，不能安全回收时下载可能因配额不足而拒绝。`--post-update` 是更新重启使用的隐藏内部标记，不能替代事务凭据。缓存记录使用有界读取、链接检查、资源锁和原子写入；同账户不遵守锁的竞争和真实冻结包恢复仍需验收。当前变更与验证进展见[启动至首屏审查与待办](启动至首屏审查与待办.md)。

现有更新下载服务限制单个产物≤1 GiB（含断点），拒绝压缩、过大声明或实际写入；拒绝暂存链接/硬链接，私有目录不可写时失败，不使用共享系统temp固定文件。下载和候选记录写入使用暂存区锁；应用、marker原子提交、回滚及Windows helper另共享程序目标锁，路径不依赖数据目录。完整启动/异步任务恢复仍待完成。Mach-O头识别只是基本格式检查，真实产物仍须摘要验证和平台运行验收。

内部健康回滚现使用本地明确backup_id及目标/版本/摘要记录，原子恢复，失败保留恢复记录。新记录缺失或不一致时拒绝，旧式备份不自动猜选；没有新增公开rollback命令。健康/marker记录最多64 KiB、普通JSON对象，拒绝链接/硬链接，原子私有写入。启动marker替换成功后的清理失败不冒充应用失败。恢复记录是本地一致性凭据，不是发布者签名；Windows失联恢复、断电及真实跨用户权限验收仍未完成。

Windows任务使用独立产物副本及随机脚本目录，helper持有暂存区及程序目标字节锁并在目标旁校验复制后原子提交，保留原ACL；移除直接覆盖/共享pending重启移动回退。健康记录仅在实际提交后写入。status若缓存含apply_job，则增加id/version/state/health_confirmed白名单对象；scheduled表示最后调度记录，不证明helper当前存活，applied表示记录的提交完成，不等于健康确认，applied_recovery_incomplete表示已提交而恢复记录失败。任务索引不能越界，记录受64 KiB与普通对象约束；原始异常和路径不输出。目标级版本权威、配额及索引任务reconcile见下节；全生命周期失联恢复和任务退役仍待完成。

`software install ohmyzsh --config FILE` 要求 `schema_version: 1`、布尔 `with_p10k` 与 `switch_shell`；`software install tailscale --config FILE` 要求版本字段及布尔 `exit_node`。拒绝缺字段、未知字段和字符串代替布尔值。配置示例位于 docs/examples。Tailscale 安装不发起登录，出口节点默认示例关闭。

`tailscale status/diagnose/login/down/restart`；登录默认返回授权 URL，不等待浏览器完成，也不隐式发布出口节点。`--timeout SECONDS`（默认 60，范围 1..3600）包含初始登录、状态查询及显式 `--wait` 的授权等待，超出总预算失败；晚到的成功状态也不作为成功。`--advertise-exit-node` 单独批准出口发布，当前 macOS 集成不支持，显式选项在登录前拒绝。登录失败不回显命令输出，取消退出 130；真实守护进程与提权进程树回收仍需平台验收。

`ohmyzsh status`、`ohmyzsh p10k apply-preset/configure`、`ohmyzsh shell switch`。configure 是交互专属，JSON/无交互模式拒绝；脚本化提权使用 sudo -n，不弹密码输入。

`software install xui --config FILE` 要求显式 host，支持 panel_port/panel_user/panel_base_path/vless_port/sni/dest。密码从 panel_password_file 读取；未提供时生成并要求 credentials_output_file。路径相对配置目录解析，敏感导出拒绝覆盖。安装要求 Linux/systemd，API 或服务配置失败不报成功。

`xui status/diagnose/traffic/logs`；日志支持 `--lines` 和 `--follow`。菜单与命令行共用日志读取和逐行脱敏，读取失败显示错误。状态掩码密码、私钥、UUID 和连接链接。`xui links --output-file FILE` 只向新建私有文件导出，stdout 不含链接。默认导出 JSON，加 `--raw` 导出单行 VLESS URI 文本。现有 systemd 快照隐藏入口仍被定时器调用，暂保留兼容。

敏感导出要求已有的受保护目标目录：POSIX目录由当前有效用户所有，group/other不可写；macOS还拒绝目录扩展ACL。Windows目录所有者须为当前用户/SYSTEM/Administrators，其他主体可有读取权限但不可有写入、删除或改权限的授权；最终父目录不能为重解析点。共享可写目录明确拒绝，不自动修改用户目录权限。先完成JSON序列化，再在目录内创建私密暂存文件，写入及同步完成后以不覆盖方式发布，已有文件、链接或目录保持原样。POSIX使用目录描述符及原子link；Windows创建时即指定私密ACL，并使用文件句柄相对目录重命名及失败删除。发布前后及最终同步后重查目录身份和权限；Windows在规范化路径之前拒绝末尾点/空格、保留设备名及备用数据流文件名。普通失败清理仅处理本次对象；POSIX目录一旦失去保护，保留私密暂存文件，避免按名称清理误删替换对象，恢复机制仍开放。同账户恶意写入者、管理员、网络文件系统和断电后孤立暂存文件的完整恢复仍未验收，不能等同于整个安装/服务事务已完成。

XUI默认卸载保留 `/etc/x-ui` 中的面板数据库、配置、凭据状态、待处理入站及流量历史，不提供隐含purge。只移除程序、命令入口及服务/定时器单元。缺少systemd时整个卸载在删除前拒绝，不把“无法管理服务”当成“服务已停止”。单元LoadState明确not-found时允许继续；loaded/masked须成功停止并禁用，查询失败或其他状态拒绝继续。命令/删除/reload非零退出中止卸载，不标记成功或清除系统配置恢复记录；各阶段使用20秒内部预算，不是整次事务timeout，也不保证前序已完成操作全部回滚。当前仅有隔离夹具与三端专项，真实systemd/跨用户及最终产物仍需验收。

XUI diagnose 额外比对 state 和实际面板配置、验证面板监听归属、以 SQLite 只读连接检查 VLESS 入站启用及 REALITY，并探测固定 loopback CSRF API（默认最多 3 秒、64 KiB、不使用代理/重定向/压缩）。不输出 token/凭据/数据库内容；CSRF 健康不等于认证 API 或 REALITY 握手通过，总预算已接入，深度检查及真实平台仍待补齐。

XUI报告内部现共用30秒预算：状态读取和监听枚举使用可终止的一次性进程；状态仅接受最多64 KiB的普通JSON文件，返回诊断所需端口/路径，不传递密码、私钥、链接。版本/服务/面板设置使用有界输出的进程树监督；面板设置查询只用sudo -n，权限不足直接失败。数据库锁等待/查询与API接收剩余预算，拒绝晚到的成功结果。CLI已提供 --timeout（默认30秒，0.1..3600），真实Linux提权/原生打包与特殊文件系统仍需验收。

`software install wg_server --config FILE` 要求 domain/public_ip/credentials_output_file，支持 subnet_octet（1..254）、label、acme_email。令牌仅导出到新的私有文件；443 被其他服务占用时拒绝，不替换或停止该服务。

`wireguard server status/diagnose/peer list/add/rename/remove/export`。节点 ID 为现有公钥，与名称和菜单顺序无关；add/rename 要求 `--name`，export 要求 `--output-file`，脚本删除使用 `--yes`。普通结果不包含令牌。

`wireguard client status/diagnose [--tunnel ID]`、`wireguard client tunnel list/add --token-file FILE/remove ID/update-token ID --token-file FILE` 已接入。ID 为现有 `wg_iface`，不按菜单序号选择；删除使用全局 `--yes`。安装拒绝覆盖现有配置，新隧道名称受 Linux 网卡名称长度限制；失败清理隧道配置和服务，保留共享依赖。更新快照旧配置、状态文件和服务启用/活动状态，健康检查通过才提交；失败尝试恢复，恢复不完整明确报错。普通查询不输出 token/UUID。诊断目前检查服务和配置存在性，完整路由、转发及连通性检查仍待补齐。

### 公网发放与私网导入令牌

隧道标签为 1–12 个 ASCII 字符，以字母、数字或下划线开头，之后也可使用连字符。私网接口名使用 `wg-<标签>`，总长度最多 15 字节。公网安装、生成令牌与私网导入共用校验规则。

```bash
# 公网端。记录 add 返回的客户端公钥 ID
opskit --output json wireguard server peer add --name office --label wan-jp
opskit wireguard server peer export PEER_ID --output-file wireguard-token.json

# 私网端。通过安全渠道传输导出的私有文件
opskit wireguard client tunnel validate-token --token-file wireguard-token.json
opskit wireguard client tunnel add --token-file wireguard-token.json
opskit wireguard client status --tunnel wg-wan-jp
opskit wireguard client tunnel update-token wg-wan-jp --token-file replacement.json
```

`--label` 可省略，默认使用公网端保存的标签。已有公网端保存超长标签时，通过 `peer add --label` 指定这一次发放的短标签，服务端原有标签及已配置客户端保持原样。私网端会拒绝超长标签的旧令牌，请重新发放。为同一私网主机安装多个隧道时，每条隧道使用不同标签。

`--token-file` 支持导出的 JSON、仅含原始令牌的私有文件，以及 `-` 表示标准输入。`validate-token` 只校验格式和标签，返回标签，不启动服务或探测连通性。更新令牌按已有接口 ID 操作，保留该接口的名称。私网端使用令牌里的公网地址拨号，TLS SNI 和 WebSocket Host 均使用令牌里的域名。软件管理入口 `opskit software install wg_client --token-file FILE` 同样接受上述令牌文件格式。 公网端的 Xray 专用出站只转发到本机 WireGuard 的 UDP 3002 端口。

WireGuard两种报告内部共用30秒预算：状态读取和服务查询受进程树监督；客户端配置只验证普通文件和非空，不读取私钥内容。Tailscale报告同样共用30秒预算，macOS复用一次状态查询；普通命令查询采用有界capture。预算耗尽不开始后续检查，晚到健康结果拒绝。RustDesk文件元数据使用一次性worker，服务与监听共用预算。五种software diagnose和专用诊断CLI均已提供 --timeout（默认30秒，0.1..3600）；真实平台、深度检查与特殊文件系统仍待验收。必要的进程创建和回收包含实际耗时，预算不构成硬实时承诺。

程序目标旁共享版本记录现将from/to build与实际SHA256、随机事务ID及prepared/applied阶段绑定。应用在目标锁内拒绝未知摘要、损坏记录、降级和未重启的旧运行进程；授权回滚单独记录反向转换。Windows延迟任务提交前核对绑定的prepared记录，被新任务替代时拒绝。记录写入中断后按实际旧/新摘要解释版本；这不代表完整断电恢复已验收，也不抵御可修改宿主私有文件的同账户攻击者。


## 显式更新下载

`update download --timeout SECONDS`已接入（默认300秒，范围0.1..3600），只在打包模式执行；源码模式退出2且不创建运行数据。候选由现有版本/rollout/kill-switch和可信仓库策略选择，不接受任意URL或强制旧版本。成功返回candidate_version、candidate_id、checksum_verified=true、state=downloaded、applied=false；没有符合策略的版本返回available=false。

下载、摘要校验和发布在同一个可终止worker及总预算中进行；实际下载worker持有固定缓存根的暂存区OS锁，阻止并发下载/应用/清理；父进程异常退出而worker仍存活时不会提前放开锁。复用现有下载器，暂存到私有随机update-candidates/ID目录；完成验证和持久化后才原子发布缓存指针。此前候选不会被新下载的残包或摘要不匹配的产物覆盖。应用、启动检查及status解析同一指针；apply仍重新核对摘要，status仍只称not_checked。

发布点是最后的原子缓存记录写入。超时/取消发生在该点附近时可能已发布完整候选而响应未返回，应查询status后重试；不得将操作失败解释为保证没有提交。必要的OS文件操作/锁创建及worker回收不构成硬实时保证。尚无跨调用断点续传。新候选分配前执行有界库存检查和受控清理：最多4个目录条目、总文件字节2GiB+1MiB，并为下一次1GiB下载另预留128KiB元数据。当前候选和启动marker引用始终保留；只回收有效所有权记录下的普通文件，拒绝链接/硬链接/损坏记录，未知内容保留，额度不足则拒绝新下载。库存最多64个根条目，不自动递归删除用户目录；超限或不确定旧目录需独立审查。

后台更新复用该下载服务，不维护第二套发布流程。下载和checksum每次重定向均要求HTTPS、无URL凭据，最多5次跳转；checksum拒绝压缩，响应上限4KiB。所有下载错误只报告安全阶段，不回显URL、token或传输异常。实际原生产物和正式发布仍需验收。

Windows调度任务目录现固定于cache/update-jobs/ID，helper使用固定缓存根的暂存锁，不随candidate_id改变。任务拥有独立摘要绑定快照；未被marker引用的旧候选可清理而不损坏任务产物。异步任务配额及失联恢复仍未完成。


## Windows任务阶段与健康归属

任务创建时写schema_version/job_id/version/target/parent_pid及preparing所有权记录；快照和脚本完成后写launching，再严格原子合并cache.apply_job，只有该索引持久化成功才Popen。快照、脚本、意图或索引失败不启动helper。Popen失败写launch_failed结果，status能通过已存索引读取。

Popen成功后写scheduled及可用的helper_pid。若该写入失败，保留已索引launching而不把活helper标launch_failed、不另建重试marker。apply此时仍只表示调度已交给OS；status的launching是缓存意图，不能判断helper是否存活。result缺失、launching和scheduled均不等于替换完成。

helper实际提交后写入的健康记录包含job_id；confirm_health保留该归属。status的health_confirmed必须同时满足整数版本、confirmed=true、同一job_id及非明确失败阶段。旧记录只有相同版本不能确认具体任务，返回false。新增metadata job_id必须与目录及索引一致；仅返回白名单字段，不导出目标路径、PID、摘要或原始异常。

进程身份快照与任务配额见下节；失联恢复和断电日志仍未完成，helper_pid本身不是存活证明。


## Helper启动确认与只读存活快照

Windows helper启动后、等待父进程前写私有running.json，绑定job_id/version/PID、原生FILETIME创建时刻、实际脚本路径与进程映像。平台启动前持久化helper_executable。update status的apply_job新增helper_status：alive、exited、identity_mismatch或unknown。

alive需要确认记录有效、任务ID和版本匹配、原生创建ticks精确一致、实际映像与启动前记录相符、argv中真实-File参数指向该任务apply.ps1，且读取后复核创建身份。缺确认或权限不足是unknown；PID被复用或映像/参数不符是identity_mismatch，不向该PID发送信号。确认过的进程不存在是exited。

这是查询时快照，不保证将来存活。result与helper_status分开：scheduled+exited可能是失联或结果写入失败，status只读且不改成failed/applied。完整事务恢复必须核对目标摘要、事务阶段及备份；不凭进程退出猜测结果。查询仍在一次性worker及原有总预算中，启动确认最多64KiB且拒绝链接/硬链接。创建时刻、PID、argv和路径不对外返回。

## Windows任务存储配额

新job.json采用schema_version=2，显式记录backup_id及transaction_id（无引用时null），status保留schema1读取兼容。调度在缓存根锁内、创建任务和启动helper之前预留快照大小加128KiB元数据预算；最多8条目、2GiB+1MiB总预算，未知及旧内容计入预算。

只有配额不足时清理无目标事务且可证明未启动、无ACK/结果的preparing任务，或无目标事务、存在失败结果和ACK且身份probe确认exited的任务。活动索引、health/marker任务及备份引用受保护；未知文件、旧记录、成功应用、恢复不完整、缺确认及不确定任务均保留。非递归删除并复核文件身份，所有权记录最后删除。不能安全释放空间则拒绝调度，不改变旧索引或执行目标；这不是完整失联恢复，不新增公开cleanup/force参数。

## 显式失联记录核对

`update reconcile --timeout SECONDS`（默认30，0.1..3600）只在打包模式运行，源码退出2且不创建运行数据。它修复记录，不执行产物、替换程序、自动回滚或发送进程信号，不需要--yes。一次性worker自行持有缓存根与当前可执行目标锁；监督包含库存读取、身份核对、摘要与记录提交，超时/取消后回收worker，部分已原子提交的记录保留供重试。和下载一样，响应丢失时应查询status或再次核对，不把超时当作“没有任何记录写入”。

仅处理cache.apply_job引用的schema2任务，目标从当前可执行路径取得，拒绝缓存任意路径。核对同一upgrade事务ID/from/to build/摘要，以及普通单链接、大小有界的backup_id文件和侧车记录。helper必须经ACK身份核对为exited；无ACK/权限不足/复用PID/存活时返回state=deferred及固定reason，不猜测结果。另允许明确尚未到launching、无ACK/结果的preparing关闭未提交事务，不能据此宣称新字节已提交。

目标匹配新摘要：将目标事务补为applied，重建缺失的job_id/backup_id健康记录，保留同任务既有confirmed及fails；目标匹配旧摘要且事务未applied：事务标aborted，恢复凭据为failed/reason=target_unchanged。aborted不能接受新摘要作为版本权威，也不能被旧helper的prepared检查通过。未知摘要、备份损坏、事务已替代及同版本其他任务健康记录拒绝；不改变可执行文件和备份。

恢复凭据单独写recovery.json，包含schema/job_id/version/transaction_id/state/reason及目标摘要；status验证绑定及摘要后优先使用它，可覆盖缺失、损坏或恢复不完整的helper结果，增加reconciled=true。stdout仍只输出白名单ID/版本/状态，路径、摘要、PID和原始异常不输出。无索引返回no_job；旧任务返回deferred/legacy_job。启动在健康回滚、marker重试及post-update清理之前，以30秒预算核对已有索引；未解决或出错时暂停自动更新写入，不自动重复调度。

备份清理在缓存根锁内保留最近3份及cache/health/marker/schema2任务的所有备份引用；旧/未知任务不能证明引用完整则保留全部。库存最多256个备份目录条目、64个任务、每任务16文件；有损坏引用或链接拒绝清理，删除前复核文件身份且不递归。未索引/旧任务恢复、成功任务退役、marker完整凭据、真实断电及原生发布继续待验收。

## 健康记录读改写与后台确认

mark_update_applied、confirm_health、启动失败计数及回滚判断现在与helper/reconcile使用同一缓存根OS锁，从读取到写入完整持锁。记录必须为普通私有有界JSON；build是正整数，confirmed为布尔，fails为非负整数（旧缺省值0），可选job_id必须是32位十六进制ID。坏记录保留，不在日志回显原始异常或记录内容。

健康发布不得覆盖更高build；同build的重放保留confirmed/fails/job_id，相同build但备份归属不同拒绝覆盖。当前运行build不匹配时，确认与启动检查都不更改或删除记录。回滚成功仍保留健康/备份引用，供恢复与后续退役；不能仅凭布尔返回值删除可能尚未写完的恢复证据。

普通confirm_health返回布尔：true表示已确认或无需更改，false表示失败/竞争，均不保证其他版本已健康。后台在HEALTH_CONFIRM_DELAY之后，以默认360秒的monotonic竞争重试窗口等待根锁，每次重读最新记录；只重试明确ResourceBusyError，不把坏JSON/unsafe路径或其他OS错误当竞争。窗口到期保留记录、固定日志说明延后。此窗口限制锁竞争重试，未承诺文件I/O或线程调度硬实时期限。

备份清理失败不撤销已持久化健康确认。索引任务reconcile复用同一健康类型检查并保留既有确认和计数。不同数据目录/不同程序目标的完整健康归属、其他终态任务退役，以及原生多账户验收仍需继续完成。

## 回滚历史与候选策略补充（2026-10-13）

update status在没有活动任务时可读取last_apply_job；有有效退役凭据的回滚任务报告state=rolled_back、active=false、restored_version，health_confirmed=false。历史结果不表示helper当前存活，且不以旧result.json覆盖有效退役结果。

update check对目标升级下限拒绝的build返回available=false、reason=rolled_back_version，不返回候选版本。目标升级build须严格高于历史最高回滚build；download在传输前、apply在备份前及事务准备时重新检查。check仍只读，不代表候选摘要已验证。
