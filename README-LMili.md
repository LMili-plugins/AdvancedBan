# AdvancedBan — LMili 适配版

- 原仓：https://github.com/DevLeoko/AdvancedBan （克隆时 HEAD `2af7d93`，2025-03-28，版本 2.3.0）
- 协议：GPL-3.0，保留原仓 `LICENSE.md` 与署名（author: Leoko）
- 适配基准：MiliMCL/LMili-Plugin-Template 的 universal 调度抽象
  （PlatformDetector / SchedulerAdapter，LMili 统一调度、禁止自建线程）
- 上游无 Folia 适配，调度集中在 `BukkitMethods` 四个方法，本次全部改走适配层；
  Bungee 端未动。

## 改动清单（改 4 个文件，新增 9 个文件，另加本文件）

新增适配层 `bukkit/src/main/java/me/leoko/advancedban/bukkit/lmili/scheduler/`：

- `Platform` / `Cancellable` / `SchedulerAdapter` / `PlatformDetector` /
  `BukkitSchedulerAdapter` / `FoliaSchedulerAdapter` / `LMiliSchedulerAdapter` /
  `Schedulers` 自模板（经 ChestSort 版，含 `runAsyncRepeating`）复制并改包名；
  检测顺序 LMili → Folia → Paper → Bukkit，Java 8 兼容。
- 与模板的差异：`FoliaSchedulerAdapter` 改为反射实现。本插件以
  spigot-api 1.12 provided 编译，直接引用 Folia API 类型需引入
  Paper/Folia API 依赖，会与 spigot-api 的 `org.bukkit` 类重复；
  该类仅在检测到 Folia 后才加载。

调度调用改走适配层：

- `BukkitMethods`：`scheduleAsyncRep` → `runAsyncRepeating`；
  `scheduleAsync` → `runAsyncDelayed`；`runAsync` → `runAsync`；
  `runSync` → `runGlobal`（LMili 无单一主线程，走统一调度；
  调用方为踢人/执行命令类操作）。
- `listener/ConnectionListener.onJoin` 里一处
  `runTaskLaterAsynchronously` → `runAsyncDelayed`。
- 至此 bukkit 模块内无 `Bukkit.getScheduler()` 直调（适配层内部除外）。

构建与描述文件：

- `bukkit/pom.xml`：新增 `io.github.xucy10:lmili-api:26.2-R0.3`（provided，
  Maven Central）。
- `bukkit/src/main/resources/plugin.yml`：新增 `folia-supported: true` 与
  `mili-supported: true`（上游两者皆无）。
- 新增 `bukkit/src/main/resources/lmili.json`：id `leoko.advancedban`，
  通用插件声明 `"mainClass":"me.leoko.advancedban.bukkit.BukkitMain"`，
  trust `LOCAL`，dependencies `[]`，version `2.3.0`。bundle 模块 shade
  时 bukkit 资源随 jar 进入，lmili.json 在 jar 根目录。

## 已知限制（未改，如实记录）

- 上游本身非 Folia 安全设计（如异步事件里查玩家、踢人路径的线程归属），
  本次只换调度入口，未做逐调用点线程审计；`folia-supported: true`
  按移植标准声明，Folia/LMili 实机行为需验证后才可信。
- `runSync` 在 LMili 上是统一调度而非玩家所属 region 线程，
  `Punishment` 的踢人调用若在 LMili 上有线程归属要求需实机确认。
- core 的数据库层（HikariCP 等 shaded 库）自带线程池，未审查未改；
  bStats 同理。Bungee 端完全未动。

## 验证结果

- 项目构建（Maven）未完成：本机无可用本地仓库缓存，依赖需经代理下载，
  未尝试全量构建。构建命令（有网时）：`mvn -DskipTests package`。
- javac 验证通过（Java 8 目标，`-source 8 -target 8`）：适配层 8 个文件 +
  与改动行同签名的调用 harness，classpath 为 paper-api 26.3 +
  lmili-api 26.2-R0.3（本地 jar），13 个 class。`BukkitMethods` 全文件
  因 core/Vault/bStats/json-simple 依赖未凑齐未单独编译，改动仅为
  四处调度调用替换，签名已由 harness 覆盖。
- 未做 LMili 实机运行验证。
