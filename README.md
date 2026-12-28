# pebview

TinyPHP 的 webview GUI 库：一套代码创建原生窗口、加载 HTML 页面，
并让 JavaScript 与 TinyPHP 双向调用（`window.xxx()` 异步互调）。

## 环境要求

- llvm + clang（构建 C++ 载荷，链接必须用 clang）
- Windows：WebView2 Runtime（Win10/11 自带 Edge 即含）
- Linux：WebKitGTK（`webkit2gtk-4.1`）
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

class DoubleIn  { public int $n = 0; }
class DoubleOut { public int $v = 0; }

function main(): void
{
    $w = new Window(false);

    $w->bind("double", function (Event $e): void {
        // 参数：JS 传单个对象 → 剥外层 [] 后交给 Json 库落到具体类型
        $raw = $e->argsJson();
        $in:DoubleIn = Json::decode($raw) or { $e->retError("bad args"); return; };

        $out = new DoubleOut();
        $out->v = $in->n * 2;

        $e->ret(Json::encode($out));        // 回包 → JS 侧 await 得到 {"v":42}
        // 或 $e->retError("msg")           // → await 抛出
        // 或 $e->eval("console.log(1)")    // → 主动执行页面 JS
    });

    $w->setHtml(<<<'HTML'
<!DOCTYPE html><html><body><script>
(async () => {
    const r = await window.double({n: 21});   // r = {v: 42}
    document.title = JSON.stringify(r);
})();
</script></body></html>
HTML);

    $w->run();
    $w->destroy();
}
```

约定与行为：

- **参数**：JS 侧传**单个值**（推荐对象，多参数打包进字段）；`argsJson()` 返回
  去掉外层 `[]` 的 JSON 文本，用 `Json::decode` 落到具体 `class`/`struct`。
  零参数调用返回 `""`，无需 decode。
- **回包**：`ret($json)` 传 JSON 文本（`Json::encode(...)` 的输出）；
  不调用 `ret` 则该次 `await` 永不 settle（fire-and-forget 场景）。
- **回调线程**：回调在**独立工作线程**执行——TP 侧耗时操作（计算、sleep、IO）
  不会阻塞页面事件循环；`Event::ret` / `eval` 可在该线程直接调用。
- **闭包捕获**：回调闭包可 `use` 捕获变量与对象，随回调过桥，无需手动注册。

## API

### `Pebview\Window`

| 方法 | 说明 |
| --- | --- |
| `new Window(bool $debug)` | 创建窗口；`true` 打开 devtools |
| `setTitle(string $title): !self` | 窗口标题（链式） |
| `setSize(int $w, int $h, Hint $hint): !self` | 窗口尺寸与提示 |
| `navigate(string $url): !self` | 导航到 URL |
| `setHtml(string $html): !self` | 直接加载 HTML 内容 |
| `initJs(string $js): !self` | 页面加载前注入 JS |
| `evalJs(string $js): !self` | 执行页面 JS |
| `bind(string $name, fn(Event): void $func): !self` | 注册 `window.name` 全局函数 |
| `unbind(string $name): !self` | 解绑 |
| `run(): void` | 进入事件循环（阻塞至窗口关闭） |
| `terminate(): void` | 请求退出 `run()`（任意线程可调） |
| `destroy(): void` | 销毁窗口（幂等；退出前调用一次） |

### `Pebview\Event`（bind 回调参数）

| 成员 | 说明 |
| --- | --- |
| `argsJson(): string` | 本次调用的参数 JSON（剥外层 `[]`；零参数为 `""`） |
| `ret(string $json): void` | 成功回包（JSON 文本） |
| `retError(string $msg): void` | 错误回包（JS 侧 `await` 抛出） |
| `eval(string $js): void` | 在页面上下文执行 JS |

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
