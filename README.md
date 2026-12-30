# pebview

TinyPHP 的 webview GUI 库：一套代码创建原生窗口、加载 HTML 页面，
并让 JavaScript 与 TinyPHP 双向调用（`window.xxx()` 异步互调）。

## 环境要求

- llvm + clang（构建 C++ 载荷，链接必须用 `clang` 命令）：Debian/Ubuntu `sudo apt install clang`，
  Fedora `sudo dnf install clang`；若只装了版本化命令（如 `clang-19`）而无 `clang` 软链，
  安装钩子会先尝试版本化命令编译 `webview.o` 并打印软链指引，但后续 `tphp build --cc clang`
  仍需 PATH 中存在 `clang`
- Windows：WebView2 Runtime（Win10/11 自带 Edge 即含）
- Linux：GTK 3 + WebKitGTK 4.1 开发头，安装：
  - Debian/Ubuntu：`sudo apt install libgtk-3-dev libwebkit2gtk-4.1-dev`
  - Fedora：`sudo dnf install gtk3-devel webkit2gtk4.1-devel`
- macOS：系统 WebKit 框架

## 构建

```bash
# 1) 编译 webview 引擎载荷（一次性；改动 webview/ 源码后重跑）
tphp run scripts/install.tp

# 2) 构建你的应用（必须 --cc clang：引擎载荷是 clang 产物）
tphp build main.tp --cc clang -o app.exe
```

> `install.tp` 按平台分支选择系统库（Windows `-ldwmapi -lcomdlg32 ...`、
> Linux `-lwebkit2gtk-4.1 ...`、macOS `-framework WebKit`）。
> Windows 下 `libc++` 与 `libunwind` 已**静态链入**（`-l:libc++.a` / `-l:libunwind.a`），
> 编译出的 exe 只依赖 Windows 系统 DLL，拷到没有 MSYS2/clang 的机器可直接运行。

## 最小示例

```php
use Pebview\Window;

function main(): void
{
    $w = new Window(false);                 // false = 不开 devtools
    $w->setTitle("Hello")
      ->setHtml("<h1 style='font-family:sans-serif'>Hello TinyPHP</h1>");

    $w->run();                              // 阻塞至窗口关闭
    $w->destroy();
}
```

帧/事件主流程：

```text
new Window(debug)
  ├─ setTitle / setSize / navigate / setHtml / initJs / evalJs
  ├─ bind(name, fn)        // 注册 JS 全局函数（见下）
  ├─ run()                 // 进入事件循环，阻塞至窗口关闭
  ├─ terminate()           // 从任意线程请求退出 run()
  └─ destroy()             // 销毁窗口（幂等，退出前调用一次）
```

## JS ↔ TP 双向绑定

`$w->bind("name", $callback)` 把 TP 闭包注册为 JS 全局函数
`window.name(...)`；JS 侧以 **Promise** 调用，TP 回包后 `await` 得到结果。

```php
use Pebview\Window;
use Pebview\Event;
use Json;

class PairIn  { public $a: int = 0; public $b: int = 0; }
class PairOut { public $v: int = 0; }

function main(): void
{
    $w = new Window(false);

    $w->bind("sum", function ($e: Event): void {
        // JS 侧 window.sum(20, 22, "x")：多个位置参数按下标取值
        $a = $e->argInt(0);               // 20
        $b = $e->argInt(1);               // 22
        $s = $e->argStr(2);               // "x"

        // 嵌套对象/数组用 argJson 取出，再交给 Json 库落到具体类型
        $raw = $e->argJson(3);            // 若 JS 第 4 个参数是 {a:..,b:..}
        $in:PairIn = Json::decode($raw) or { $e->retError("bad args"); return; };

        $out = new PairOut();
        $out->v = $a + $b + $in->a + $in->b;

        $e->ret(Json::encode($out));      // 回包 → JS 侧 await 得到 {"v":44}
        // 或 $e->retError("msg")         // → await 抛出
        // 或 $e->eval("console.log(1)")  // → 主动执行页面 JS
    });

    $w->setHtml(<<<'HTML'
<!DOCTYPE html><html><body><script>
(async () => {
    const r = await window.sum(20, 22, "x", {a:1, b:1});  // r = {v:44}
    document.title = JSON.stringify(r);
})();
</script></body></html>
HTML);

    $w->run();
    $w->destroy();
}
```

约定与行为：

- **参数**：JS 侧 `window.name(...)` 的**任意个位置参数**原样成为 JSON 数组
  （`[]` 为零参数），按**下标**取值：`argCount()` 个数、`argInt(i)` /
  `argFloat(i)` / `argStr(i)` / `argBool(i)` 按类型取标量、`argJson(i)` 取
  任意元素的 JSON 文本（嵌套对象/数组交 `Json::decode` 落类型）。
  类型不符或下标越界按断言 panic（编程错误，不应发生）。
- **回包**：`ret($json)` 传 JSON 文本（`Json::encode(...)` 的输出），**纯字符串用
  `retStr($value)`**（自动转义）——裸字符串（不构成 JSON）会在 TP 侧 panic 断言，
  不会拖到 JS 侧 `JSON.parse` 才报难懂的错；不调用 `ret` 则该次 `await` 永不
  settle（fire-and-forget 场景）。
- **回调线程**：回调在**独立工作线程**执行——TP 侧耗时操作（计算、sleep、IO）
  不会阻塞页面事件循环；`Event::ret` / `eval` 可在该线程直接调用。
- **闭包捕获**：回调闭包可 `use` 捕获变量与对象，随回调过桥，无需手动注册。

## API

### `Pebview\Window`

| 方法 | 说明 |
| --- | --- |
| `new Window($debug: bool)` | 创建窗口；`true` 打开 devtools |
| `setTitle($title: string): !self` | 窗口标题（链式） |
| `setSize($w: int, $h: int, $hint: Hint): !self` | 窗口尺寸与提示 |
| `navigate($url: string): !self` | 导航到 URL |
| `setHtml($html: string): !self` | 直接加载 HTML 内容 |
| `initJs($js: string): !self` | 页面加载前注入 JS |
| `evalJs($js: string): !self` | 执行页面 JS |
| `bind($name: string, $func: fn(Event): void): !self` | 注册 `window.name` 全局函数 |
| `unbind($name: string): !self` | 解绑 |
| `run(): void` | 进入事件循环（阻塞至窗口关闭） |
| `terminate(): void` | 请求退出 `run()`（任意线程可调） |
| `destroy(): void` | 销毁窗口（幂等；退出前调用一次） |

### `Pebview\Event`（bind 回调参数）

| 成员 | 说明 |
| --- | --- |
| `argCount(): int` | 本次调用的参数个数（零参数为 `0`） |
| `argJson($i: int): string` | 第 `$i` 个参数的 JSON 文本（嵌套对象/数组用它） |
| `argInt($i: int): int` | 第 `$i` 个参数按整数取 |
| `argFloat($i: int): float` | 第 `$i` 个参数按小数取（整数亦可） |
| `argStr($i: int): string` | 第 `$i` 个参数按字符串取 |
| `argBool($i: int): bool` | 第 `$i` 个参数按布尔取 |
| `ret($json: string): void` | 成功回包（JSON 文本，`Json::encode(...)` 的输出） |
| `retStr($value: string): void` | 成功回包（纯字符串值，自动转义为 JSON 字符串） |
| `retError($msg: string): void` | 错误回包（JS 侧 `await` 抛出） |
| `eval($js: string): void` | 在页面上下文执行 JS |

### `Pebview\Hint`（`setSize` 尺寸提示）

`Hint::None`（无约束）/ `Hint::Min`（最小尺寸）/ `Hint::Max`（最大尺寸）/
`Hint::Fixed`（固定尺寸）。

## 目录结构

```text
pebview/
├── tphp.json          # 包清单（type: lib, name: Pebview）
├── c.tp               # C 载荷：webview 引擎绑定声明
├── Window.tp          # 窗口类与 bind
├── Event.tp           # 回调事件
├── scripts/
│   └── install.tp     # 编译 webview 引擎载荷（webview.o）
├── webview/           # webview 引擎源码（vendored）
└── webview2/          # WebView2 SDK 头（Windows 后端）
```

## 常见问题

- **`tcc ... unrecognized file type`**：引擎载荷是 clang 的 COFF 产物，
  构建必须带 `--cc clang`（tcc 不认该对象格式）。
- **窗口创建失败（`WebView2 runtime missing?`）**：安装 WebView2 Runtime，
  或确认系统 Edge 可用。
- **修改了 `webview/` 源码后行为没变**：重跑 `tphp run scripts/install.tp`。
- **安装报 `Failed to compile webview.o: exit=127` 或 `clang C++ compiler not found`**：
  系统未安装 clang 或 PATH 中没有 `clang` 命令（`execvp` 找不到程序返回 127）；请安装 clang
  （Debian/Ubuntu `sudo apt install clang`），仅装 `clang-XX` 而未建软链时按提示补 `/usr/local/bin/clang` 软链。
