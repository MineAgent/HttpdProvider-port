# MGHttpdProvider — Minecraft 客户端共享 HTTP 服务（NeoForge / Minecraft 1.21.1）

在 `127.0.0.1:3420` 上起**一个** HTTP 服务，供多个客户端模组挂载各自的路径前缀：

| 前缀 | 模组 | 内容 |
| --- | --- | --- |
| `/ctl` | [mcctl](https://github.com/MineAgent/mcctl) | 控制：按键 / 鼠标 / 视角 / 截图 / Baritone / 聊天 |
| `/aif` | [AdvancedInfoFetcher](https://github.com/MineAgent/AdvancedInfoFetcher) | 只读状态：坐标 / 背包 / 聊天 / 声音 / 世界 |
| `/op` | [Craft Command](https://github.com/MineAgent/cmdCraft) | 容器操作：合成 / 快捷栏 / 熔炉 / 箱子 / 转向 |

```
GET  :3420/           当前可用的 endpoint 列表（本服务自己提供）
GET  :3420/ctl/       mcctl 使用说明
POST :3420/ctl/       执行 mcctl 命令
GET  :3420/ctl/prtsc  当前帧 PNG
GET  :3420/ctl/mouse  当前光标位置
GET  :3420/aif/info   玩家状态
GET  :3420/aif/...    AdvancedInfoFetcher 的其它只读接口
GET  :3420/op/        Craft Command 使用说明
POST :3420/op/        执行一条容器操作命令（合成/背包/熔炉/箱子/转向）
```

`GET /` 只列出**当前真的挂载了**的 endpoint：没装 mcctl 就不会有 `/ctl` 那几行。

```bash
curl http://127.0.0.1:3420/
```

> 这是 **NeoForge / Minecraft 1.21.1** 版本。Fabric / Minecraft 26.2–26.3 版本在
> [MineAgent/HttpdProvider](https://github.com/MineAgent/HttpdProvider)，两个 jar 的 API 相同，
> 但装载器不同，不能混用。

## 窗口标题里的端口（1.1.0）

服务正常起来后，游戏窗口标题会被追加 ` - 3420`：

```
Minecraft 1.21.1 - 3420
```

这样一眼就能看出这个实例是不是**这一个**在提供 `127.0.0.1:3420`：端口被别的实例占着、本模组没起来时，
标题原样不动（`HttpdProvider.isRunning()` 为 false，`WindowTitle.decorate` 直接返回原字符串）。
多开时只有真正绑到端口的那一个带后缀，另一个实例看着自己的日志就知道是被占了。

实现上**没有任何平台分支**，也不需要额外依赖：

* 写标题只依赖 Minecraft 的 `Window#setTitle`；1.21.1 的窗口后端是 GLFW，代码里没有
  `glfwSetWindowTitle` 调用，也没有 `user32!SetWindowText`、X11/Wayland 分支。
* 光调用一次不够：Minecraft 每次进出世界都会重新算一遍标题（`Minecraft#updateTitle` → `Window#setTitle`），
  会把后缀盖掉。所以用一个 Mixin（`com.example.httpd.mixin.WindowTitleMixin`，Mixin 由 NeoForge 自带）
  在 `Window#setTitle` 的参数上做一次改写：**所有**标题设置都从这里过，
  后缀不会被覆盖，重复设置也不会叠加（已经以 `" - 3420"` 结尾就不再追加）。
* 窗口标题可能在入口点之前就算好了，窗口也是用它创建的，所以 `start()` 成功后会把一次 `updateTitle()`
  排到渲染线程上（`WindowTitle.refresh()` → `Minecraft#execute`），在第一个 tick、窗口已经有时执行：
  标题界面就带后缀，不用等进世界。标题操作本来就只能在主线程做（GLFW 的要求），这样也顺带满足了。

## 如何接入这个 lib（写自己的模组）

一句话：在自己的 `@Mod` 客户端入口里调一次 `HttpdProvider.register(...)`，剩下的（起服务、
路由、`GET /` 索引、关游戏时的清理）都由 provider 负责。下面是完整步骤。

### 1. 拿到 API jar

API 只有两个类：`com.example.httpd.HttpdProvider`（注册入口 + `HttpdProvider.Endpoint`）和
`com.example.httpd.PathHandler`（你要实现的接口）。`HttpdProvider.isRunning()` 是 public 的
（服务是否正在监听；窗口标题那段逻辑用它判断要不要加后缀）。自己构建 provider：

```bash
git clone https://github.com/MineAgent/HttpdProvider-port
cd HttpdProvider-port && ./gradlew build
# -> build/libs/httpdprovider-1.0.0.jar
```

把 `httpdprovider-1.0.0.jar` 复制进你的仓库（惯例是 `libs/`），作为 **`compileOnly`** 依赖 ——
不要把 provider 打进你的 jar，NeoForge 会从 `mods/` 加载真正的那一份。

### 2. build.gradle

```groovy
plugins {
    id 'net.neoforged.moddev' version '2.0.141'
}

neoForge {
    version = '21.1.268'      // NeoForge for Minecraft 1.21.1
}

dependencies {
    // provider 的 API, 只编译时用
    compileOnly files('libs/httpdprovider-1.0.0.jar')
}
```

只要 NeoForge，**不需要任何其它前置**（provider 自己也不依赖别的模组）。

### 3. neoforge.mods.toml 里声明依赖

```toml
[[dependencies.mymod]]
modId = "httpdprovider"
type = "required"
versionRange = "[1.0,)"
ordering = "NONE"
side = "CLIENT"
```

写上 `httpdprovider` 之后，玩家只装你的模组、没装 provider 时 NeoForge 会直接报缺少依赖，
而不是运行到一半才发现没人监听 3420。

### 4. 入口里注册一个前缀

一个模组用一个前缀，把前缀 / 名字 / 索引条目做成 endpoint 类的常量（三个现有模组都是这个写法）：

```java
package com.example.mymod;

import com.example.httpd.HttpdProvider;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.fml.common.Mod;

@Mod(value = "mymod", dist = Dist.CLIENT)
public final class MyMod {
	public MyMod() {
		HttpdProvider.register(MyEndpoint.PREFIX, MyEndpoint.NAME, MyEndpoint.ENDPOINTS, new MyEndpoint());
	}
}
```

```java
public static final String PREFIX = "/my";
public static final String NAME = "MyMod — 一句话说明";
public static final List<HttpdProvider.Endpoint> ENDPOINTS = List.of(
		new HttpdProvider.Endpoint("GET", "/my/", "使用说明"),
		new HttpdProvider.Endpoint("POST", "/my/", "执行命令 (text/plain, UTF-8)"));
```

* 端口是固定的 `127.0.0.1:3420`，不要自己传端口。
* 注册顺序无关紧要：服务在第一次 `register` 时启动，provider 的入口点也会确保它启动。
* `register` 时端口被占用（例如开了两个游戏）只会记一条 `error` 日志，不会让游戏崩。
* 客户端模组请用 `dist = Dist.CLIENT`，服务端不会加载这些类。

### 5. 实现 PathHandler

```java
public final class MyEndpoint implements PathHandler {
	@Override
	public void handle(HttpExchange exchange, String path) throws IOException {
		try {
			if (!"/".equals(path)) {
				respond(exchange, 404, "no endpoint at /my" + path + "\n\n" + Help.text());
				return;
			}

			switch (exchange.getRequestMethod()) {
				case "GET", "HEAD" -> respond(exchange, 200, Help.text());
				case "POST" -> handlePost(exchange);
				case "OPTIONS" -> { /* Allow 头 + 204 */ }
				default -> { /* Allow 头 + 405 */ }
			}
		} catch (Exception e) {
			LOG.warn("request failed", e);
			respond(exchange, 500, "internal error: " + e + "\n");
		}
		// provider 在 handle 返回后关闭 exchange, 这里不要自己 close
	}
}
```

要点：

* `path` 是**去掉你的前缀之后**的子路径，总是以 `/` 开头：请求 `/my` 和 `/my/` 到这里都是 `"/"`，
  `/my/info` 到这里是 `"/info"`。
* **前缀按路径边界匹配**：只有 `/my` 本身和 `/my/...` 会到你这里。`/myinfo` **不是** `/my` 下的路径，
  provider 直接回 `404`，不会把它切成 `/info` 交给你。（`HttpServer` 的 context 匹配是裸字符串前缀，
  provider 在分发前自己挡掉了这种请求；别指望靠意外拼写兜住 endpoint。）
* 每次请求都由你写响应（`sendResponseHeaders` + body）；provider 只负责 `exchange.close()`。
* 你在 `handle` 里抛异常也不会让服务挂掉：provider 记一条日志并尝试回 500。不过响应头已经发出去时
  它写不了正文，所以最好还是自己 try/catch。

### 6. 线程规则（最容易踩的坑）

`handle` 跑在 provider 的 HTTP 线程池上（`httpd-http`，daemon），**不是**游戏线程：不能在这里直接
读游戏状态，更不能碰容器 / GUI。需要 `Minecraft` 状态时，把工作丢到客户端线程，HTTP 线程等结果：

```java
Minecraft client = Minecraft.getInstance();          // static, 任何线程都能读
if (client == null) { respond(exchange, 409, "client not running\n"); return; }

CompletableFuture<String> result = new CompletableFuture<>();
client.execute(() -> {                               // 在客户端(渲染)线程上执行
	try {
		result.complete(readGameState());
	} catch (Throwable t) {
		result.completeExceptionally(t);
	}
});

String body = result.get(3, TimeUnit.SECONDS);       // HTTP 线程阻塞等待
```

* `Minecraft#isSameThread()` 可以用来兼容"调用方本来就在游戏线程上"的情况。
* **一定要有超时**：客户端卡住或正在退出时，不能把 HTTP 线程永久挂死（`/aif` 用 3 秒，
  `/op` 的合成用大约 2 分钟）。
* 只读快照建议在客户端线程上一口气拼好字符串再回传；增量队列（聊天、声音这类）用 `synchronized`
  的缓冲区，让 HTTP 线程直接 drain，不必等下一个 tick（见 `/aif` 的 `LineBuffer`）。
* 需要多个 tick 才完成的任务（例如 `/op` 的合成）不要让 HTTP 线程空转：任务自己记住一个
  "完成回调 / latch"，由客户端 tick 驱动，完成时唤醒 HTTP 线程。

### 7. 不要自己起服务，也不要把非 daemon 线程留给别人

* 服务只有 3420 这一份，由 provider 启动；你自己 `new HttpServer` 只会端口冲突。
* **你自己的线程必须是 daemon，或者退出时收干净**：1.21.1 的原版最后会 `System.exit(0)`（见下节），
  但不要依赖它——崩溃路径、嵌入式启动或将来版本都可能不同。provider 只负责自己那个
  `HTTP-Dispatcher`，**不会**替你收尾，也**不会**用 `System.exit` 去掩盖别人的线程泄漏。
* 只有确实持有需要释放的资源时（例如 mcctl 按着不放的按键、`/op` 里已经在跑的 tick 任务），
  才加一个 `Runtime.getRuntime().addShutdownHook(...)` 做清理；正常退出时的服务 teardown 交给 provider。

### 8. 约定与建议

* **前缀**：短、全小写、以 `/` 开头，注意 `TreeMap` 是排好序的，`GET /` 索引按前缀字母序展示。
* **`GET <前缀>/`**：返回使用说明纯文本 —— 人、脚本、agent 都靠它，务必写。
* **`POST <前缀>/`**：请求体是纯文本命令（`text/plain; charset=utf-8`），响应正文也用纯文本。
* **状态码**：`200` 成功、`400` 参数/命令错误、`404` 前缀下没有该路径、`405` 方法不允许、
  `409` 客户端没启动/没进世界、`413` 请求体过大、`500` 内部错误、`504` 超时。
  让调用方只看状态码就能分支，正文给人看。
* **限制请求体**：边读边限长（`/ctl` 用 64KB，`/op` 用 16KB），超了回 `413`。
* **索引**：`ENDPOINTS` 里列的每一行都会出现在 `GET /` 里，别漏；也别列没实现的路径。
* **别名路径**：给常用 endpoint 加 `.txt` / 简写别名（如 `/aif/inv`、`/ctl/mouse.txt`）很便宜，
  手工 curl 时很省事。
* **不要缓存**：provider 在把请求交给 handler **之前**就设好 `Cache-Control: no-store`，所以每个响应
  （包括 `404` / `405` 这些它自己回的）都带；你自己再设一遍也无害。

### 9. 现有实现可以抄

| 模组 | 前缀 | 入口 / endpoint | 值得参考的地方 |
| --- | --- | --- | --- |
| mcctl | `/ctl` | `McCtlClientMod` / `ControlEndpoint` | POST 命令 + JSON 回执、同步等待、PNG 与光标等二进制/只读 GET |
| AdvancedInfoFetcher | `/aif` | `AdvancedInfoFetchMod` / `InfoEndpoint` | 只读 GET、`CompletableFuture` hop 到客户端线程、增量队列 drain |
| Craft Command | `/op` | `CraftCmdMod` / `OpEndpoint` | 复用 Brigadier 命令树、异步任务完成后才回响应 |

脱离游戏先验证路由、索引和前缀边界（不需要 Minecraft）：

```bash
# provider 用 log4j2 记日志；脱离游戏跑时把 Minecraft 自带的那份 log4j-api 放进 classpath 即可
# （没有 log4j-core，log4j 会退回到 SimpleLogger，stderr 上有一行
#  "Log4j API could not find a logging provider." 属正常，provider 那几行不打印，
#  但下面这些结果照常在 stdout）。
LOG4J_API=$(ls ~/.minecraft/libraries/org/apache/logging/log4j/log4j-api/*/log4j-api-*.jar | head -1)

javac --release 21 -encoding UTF-8 -cp "$LOG4J_API" -d /tmp/httpd-verify \
  src/main/java/com/example/httpd/{HttpdProvider,PathHandler}.java tools/VerifyProvider.java
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyProvider          # 自检，全过才退 0
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyProvider --serve  # 保持服务，手动 curl
```

退出时的线程语义（谁负责收谁的线程、以及"不掩盖别人"意味着什么）也能脱离游戏验证，
见下面[「退出时只收拾自己的摊子」](#退出时只收拾自己的摊子)。

（你自己的 endpoint 如果依赖 Minecraft，可以像 mcctl 的 `tools/LoaderSmokeTest.java` 那样，
用真实的 Minecraft 运行时 classpath 起一个"没有游戏"的 JVM 来加载入口点并 curl；本仓库验证
`ClientExitWatcher` 不需要 Minecraft 类型，见 `tools/VerifyExitWatcher.java`。）

## 退出时只收拾自己的摊子

`com.sun.net.httpserver` 的服务带一个非 daemon 的 `HTTP-Dispatcher` 线程，是**本模组自己**留下的。
1.21.1 的原版退出路径是 `Main` 依次调用 `Minecraft.run()` → `stop()` → `destroy()`，`destroy()` 里
直接 `System.exit(0)`；所以正常 quit 不会被这个线程拖住，JVM 的 shutdown hook 执行
`HttpdProvider.stop()`（`HttpServer#stop(0)`），`HTTP-Dispatcher` 随之消失。

`ClientExitWatcher` 作为**不经过 `destroy()` 的退出路径**的兜底（渲染线程提前结束、嵌入式/测试启动，
或将来原版改了退出流程）仍然保留：渲染线程结束后它只做一件事——停掉自己的服务。它不调用
`System.exit`。渲染线程本身是这样拿到的：1.21.1 的 `Minecraft#getRunningThread()` 是 `protected`，
没有公开等价物，所以 `ClientExitWatcher` 不依赖任何 Minecraft 类型，而是由模组入口在**第一个
client tick**（`ClientTickEvent.Post`）调 `ClientExitWatcher.captureClientThread()` 把当前线程记下来；
watcher 只等这个线程对象结束。这样它也能在脱离游戏的 JVM 里被测试。

**它不调用 `System.exit`，也不去动别人的线程。** 1.21.1 上别的模组留下的非 daemon 线程同样不会让
进程挂着（原版最后会 `System.exit(0)`）；在其它版本/启动方式下如果 JVM 真的因为别人的线程退不掉，
那是对方的 bug，本模组不去掩盖。

* `ClientExitWatcher` 是 **daemon** 线程，它自己绝不会成为 JVM 退不掉的原因；provider 的
  `httpd-http` 线程池也是 daemon；唯一非 daemon 的自家线程就是那个 `HTTP-Dispatcher`，而它会被
  `stop()` 收掉。`ProviderThreads` 就是用来核对这一点的（见下）。
* 正常 quit 时原版的 `destroy()` → `System.exit(0)` 会直接结束进程，watcher 往往来不及打出
  `client exited, stopping the HTTP server`（log4j 已经开始关闭）；这不影响结果，验收以「退出码 0、
  端口释放、`crash-reports/` 不新增」为准。

1.0.1 起的一处细节仍然保留：退出处理在 `HttpdProvider.start()` **之前**安装，端口被占用（第二个游戏
实例）时也照常生效——`HttpdProvider::stop` 是幂等的，本模组没起服务时 teardown 什么也不做。

不需要启动客户端也能验证（`tools/VerifyExit.java` 查线程面，`tools/VerifyExitWatcher.java` 跑真的
`ClientExitWatcher`）：

```bash
LOG4J_API=$(ls ~/.minecraft/libraries/org/apache/logging/log4j/log4j-api/*/log4j-api-*.jar | head -1)

# 1) 线程面：JDK 真的留非 daemon 的 HTTP-Dispatcher、provider 的池是 daemon、stop() 能收干净
javac --release 21 -encoding UTF-8 -cp "$LOG4J_API" -d /tmp/httpd-verify \
  src/main/java/com/example/httpd/{HttpdProvider,PathHandler,ProviderThreads}.java tools/VerifyExit.java
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyExit          # 全部 ok 才退 0

# 2) 真 watcher：clean 应约 0.5 s 自然退出（码 0），foreign 必须活到 3 s 且不掩盖
javac --release 21 -encoding UTF-8 -cp "$LOG4J_API" -d /tmp/httpd-verify \
  src/main/java/com/example/httpd/{HttpdProvider,PathHandler,ProviderThreads,ClientExitWatcher}.java \
  tools/VerifyExitWatcher.java
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyExitWatcher clean
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyExitWatcher foreign
```

`foreign` 模式的期望输出（`foreign-worker` 代表别的模组的泄漏）：

```
MARK teardown ran
MARK non-daemon threads at 1 s: [DestroyJavaVM, foreign-worker]   ← 自家的 HTTP-Dispatcher 已经没了
MARK this mod's own dispatcher is gone
MARK still alive after 3 s - the JVM was not ended for us          ← 没有强制退出，没掩盖
```

同样的 `foreign` 场景下，把 1.1.1 的无条件 `System.exit(0)` 放回去，进程会在 ~0.5 s 就结束、上面后三行
永远不会出现——那就是"掩盖"。`clean` 模式下没有任何别人的线程，约 0.5 s 自然退出、码 `0`，说明本模组的
线程确实收干净了（如果没收干净，JVM 会一直挂着，直到测试自己的 3 秒看门狗报警）。

## 构建 / 安装

需要 JDK 21（Minecraft 1.21.1 / NeoForge 21.1 要求）。

```bash
./gradlew build      # 产物: build/libs/httpdprovider-1.0.0.jar
```

构建使用 [ModDevGradle](https://projects.neoforged.net/neoforged/moddevgradle)（`net.neoforged.moddev`）
+ NeoForge `21.1.268`，版本号都在 `gradle.properties` 里。第一次构建会按 NeoForge 的依赖清单下载
Minecraft 1.21.1 与 NeoForge 开发环境。

`./gradlew build` 已在本机实测通过（Gradle 9.2.0 / JDK 21 / ModDevGradle 2.0.141，约 14 分钟，
产物与 `sourcesJar` 都正常）。本机直连 `maven.neoforged.net` 会被 DNS 污染/重置，构建时临时用了
BMCLAPI 镜像 + 本地 SOCKS 代理；仓库里的 `build.gradle` / `settings.gradle` 仍是标准配置，网络正常的
机器不需要这些额外设置。

把 jar 放进 `.minecraft/mods/`，再放上要用的模组（mcctl / AdvancedInfoFetcher / Craft Command）。
启动后日志里会有：

```
[00:20:14] [Render thread/INFO]: MGHttpdProvider listening on http://127.0.0.1:3420
[00:20:14] [Render thread/INFO]: registered /aif (AdvancedInfoFetcher — 只读状态 (坐标/背包/聊天/声音/世界))
[00:20:14] [Render thread/INFO]: registered /ctl (mcctl — 客户端远程控制 (按键/鼠标/视角/截图/Baritone))
[00:20:14] [Render thread/INFO]: registered /op (Craft Command — 客户端容器操作 (合成/背包/熔炉/箱子/转向))
[00:20:18] [Render thread/INFO]: window title now carries the " - 3420" suffix
```

最后一行是启动后刷标题时打的；标题后缀只依赖 `Window#setTitle`，不读原生窗口标题。

已在 **Minecraft 1.21.1 + NeoForge 21.1.268** 的真实客户端（Linux，Xvfb + Mesa llvmpipe）验证：
服务监听、`GET /` 索引、`/ctl` 挂载、窗口标题后缀（`Minecraft NeoForge* 1.21.1 - 单人游戏 - 3420`）
都正常；连 mcctl 的 `GET /ctl/mouse`、`/ctl/prtsc` 也通过。退出时进程退出码 `0`、`3420` 释放、
`crash-reports/` 不新增（1.21.1 原版 `Minecraft.destroy()` 会 `System.exit(0)`，shutdown hook 停服务，
`ClientExitWatcher` 是兜底，详见下文）。

### 日志去哪了

provider 用游戏自带的 log4j2（`LogManager.getLogger("httpd")`；log4j-api 随 Minecraft 一起来，
`build.gradle` 不用加依赖），所以这几行经过 Minecraft 的根 logger，**同时进控制台 stdout 和
`logs/latest.log`**。1.1.0 及以前用的是 `java.util.logging`：它的默认 handler 只写 stderr，又不经过
log4j，于是控制台和 latest.log 里都看不到"到底注册了哪几个前缀"——排查"模组挂上没有"时很别扭，
1.1.1 换掉了。

mcctl、AdvancedInfoFetcher 和 Craft Command 都通过 `neoforge.mods.toml` 的 `dependencies`
依赖本模组（`httpdprovider`，`[1.0,)`），只装它们、不装本模组时 NeoForge 会直接报缺少依赖。

## 目录

```
src/main/java/com/example/httpd/
  HttpdProviderMod.java   NeoForge 客户端入口 (@Mod), 启动服务 + 装上退出处理 (+ 窗口标题后缀)
  HttpdProvider.java      服务 / 前缀路由 / GET / 索引 / 注册 API / isRunning()
  PathHandler.java        模组实现的接口 (exchange, 去掉前缀的子路径)
  ClientExitWatcher.java  守候渲染线程, 客户端退出后停掉自己的服务 (不结束 JVM, 不掩盖别人的线程)
  ProviderThreads.java    核对"还活着的非 daemon 线程里有没有自己的" (无 Minecraft 依赖)
  WindowTitle.java        窗口标题后缀 (GLFW) + 启动后刷一次标题
  mixin/WindowTitleMixin.java  Window#setTitle 的参数改写 (标题每次变化都带上后缀)
src/main/resources/
  META-INF/neoforge.mods.toml  模组元数据 (@Mod 发现 / mixins / dependencies)
  httpdprovider.mixins.json    Mixin 配置 (client 侧 WindowTitleMixin)
tools/VerifyProvider.java 脱离游戏自检路由/索引/前缀边界/no-store (--serve 可手动 curl)
tools/VerifyExit.java     脱离游戏验证线程面 (JDK dispatcher / daemon 池 / stop() / ProviderThreads)
tools/VerifyExitWatcher.java  在普通 JVM 里跑真的 ClientExitWatcher (clean | foreign)
```

脱离游戏验证路由层（不需要 Minecraft，退出监听只在入口点里碰）：

```bash
LOG4J_API=$(ls ~/.minecraft/libraries/org/apache/logging/log4j/log4j-api/*/log4j-api-*.jar | head -1)

javac --release 21 -encoding UTF-8 -cp "$LOG4J_API" -d /tmp/httpd-verify \
  src/main/java/com/example/httpd/{HttpdProvider,PathHandler}.java tools/VerifyProvider.java
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyProvider          # 自检路由/索引/前缀边界/no-store
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyProvider --serve  # 保持服务，手动 curl
curl http://127.0.0.1:3420/           # 索引
curl http://127.0.0.1:3420/one/echo   # 前缀分发
curl http://127.0.0.1:3420/oneside    # 404：/one 的兄弟路径不属于 /one
```

退出时的线程语义也能脱离游戏验证（`VerifyExit` 查线程面，`VerifyExitWatcher` 跑真的
`ClientExitWatcher`）：

```bash
javac --release 21 -encoding UTF-8 -cp "$LOG4J_API" -d /tmp/httpd-verify \
  src/main/java/com/example/httpd/{HttpdProvider,PathHandler,ProviderThreads,ClientExitWatcher}.java \
  tools/VerifyExit.java tools/VerifyExitWatcher.java
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyExit
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyExitWatcher clean
java -cp "/tmp/httpd-verify:$LOG4J_API" VerifyExitWatcher foreign
```

## 安全说明

服务只绑定 `127.0.0.1`，仅本机可访问；没有鉴权（本机任何时候都能控制游戏），
如果不需要请删除模组或关闭游戏。

## 版本

* **1.0.0（NeoForge 1.21.1）** — 首个 NeoForge 版本：从 Fabric 版 1.2.1 移植，API、路由与
  退出语义保持一致。装载器换成 NeoForge（`@Mod(dist = CLIENT)` + `META-INF/neoforge.mods.toml`，
  Mixin 由 NeoForge 提供），JDK 21。退出监听改为在第一个 client tick 记录渲染线程
  （1.21.1 的 `Minecraft#getRunningThread()` 是 protected），`ClientExitWatcher` 因此不再依赖
  Minecraft 类型，`tools/stub/` 里的桩类也随之删除。窗口标题后缀只依赖 `Window#setTitle`。
  Fabric 上游的版本历史（1.0–1.2.1）见
  [MineAgent/HttpdProvider](https://github.com/MineAgent/HttpdProvider)。

## 许可证

LGPL-3.0-only：完整文本见 [`LICENSE`](LICENSE)，其中引用的 GPL-3.0 见 [`LICENSE.GPL-3.0`](LICENSE.GPL-3.0)。
源码文件头部标有 `SPDX-License-Identifier: LGPL-3.0-only`。
