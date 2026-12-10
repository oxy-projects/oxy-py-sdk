# Changelog

## 1.2.0

- HTTP 工具迁移到 `httpx2`。调用方传入的 URL、查询参数、请求和响应对象以及捕获的 HTTP 异常须使用 `httpx2` 对应类型。

## 1.1.2 - 2026-11-26

- `hide_error`、`project_path`、`setting.config`、`setting.read` 和 `cached_excel` 支持装饰 `async def`，现有同步调用方式继续可用。
- `hide_error` 可捕获协程执行期间抛出的指定异常。使用默认异常类型时，任务取消继续向外传播。
- 异步 `setting.read` 支持同步或异步的配置提供器及解析器，可直接与异步 `setting.config` 组合。配置缺失时，等待默认值返回后再校验；同步函数使用异步回调会在装饰时触发 `TypeError`。
- 异步 YAML 读取和 Excel 读写在工作线程中执行。异步 Excel 缓存未命中时等待函数返回，写入完成后原子替换目标文件，避免并发读取到不完整的缓存。
- 增加异步异常处理、配置回调组合与默认值校验、Excel 并发写入和失败重试的回归测试。

## 1.1.1 - 2026-11-23

- 修复 HTTP 装饰器 `get`、`get_json`、`post`、`post_json`、`http` 及内部请求函数的 URL 类型声明，支持返回 `str` 或 `RequestUrl` 的无参 callable；现有延迟 URL 的运行行为保持不变。
- 修复 cURL 调试命令缺少 Content-Type、表单被输出为 JSON、Shell 特殊字符未转义及末尾存在多余续行符的问题；调试与实际请求共用参数校验和序列化规则。
- cURL 调试支持二进制请求体，保留换行及 NUL 等原始字节；文本请求体以 `--data-raw` 传递，二进制请求体通过 POSIX `printf` 管道传递。
- 生成命令禁用 URL globbing，HEAD 请求使用 `--head`；移除默认的 `-L`，与 SDK 实际请求默认不跟随重定向的行为一致。
- **调试模式行为修正**：`resp_curl=True` 直接返回命令字符串，不发送 HTTP 请求，也不再执行 `success`、`parser`、`resp_model` 和 `resp_json` 的响应处理。调用方不应依赖旧的 cURL 字符串格式或对调试结果执行业务解析。
- 补充 Shell 执行、JSON / 表单 / 二进制请求体、查询参数、HEAD 和调试响应处理的离线回归测试；完善可选依赖安装及开发验证说明。

## 1.1.0 - 2026-11-16

- **不兼容变更**：`HttpRequestExtra` 参数 `is_resp_json` 更名为 `resp_json`，`is_resp_curl` 更名为 `resp_curl`；旧参数名不再支持，调用方需同步修改关键字参数及属性访问。
- 同步更新内部请求解析、响应 JSON 序列化、cURL 调试处理及相关测试；两个参数的默认值仍为 `False`，功能行为不变。

## 1.0.5 - 2026-11-14

- HTTP 响应模型 `resp_model` 支持 Pydantic `TypeAdapter` 实例，可通过 `TypeAdapter(list[Item])` 等方式校验和转换响应；JSON 字符串使用 `validate_json`，其他输入使用 `validate_python`。
- **返回值行为变更**：直接使用 `RootModel` 作为响应模型时，转换结果自动解包为 `.root`，不再返回 `RootModel` 实例；例如 `RootModel[list[Item]]` 现在直接返回 `list[Item]`，调用方应移除原有的 `.root` 访问。
- 补充列表、空列表、JSON 字符串、标量、可空类型及校验失败的回归测试。

## 1.0.4 - 2026-11-14

- HTTP 响应模型转换支持列表输入，可使用 Pydantic `RootModel[list[...]]` 校验和转换列表响应。
- 未指定响应模型时继续原样返回数据；字典和 JSON 字符串的转换方式保持不变。
- 不支持的输入类型改为抛出 `TypeError`，错误信息包含实际输入类型。

## 1.0.3 - 2026-11-14

- 为 HTTP 装饰器 `get`、`get_json`、`post`、`post_json` 和 `http` 新增 `log` 参数，支持通过 `HttpLogs.DEFAULT`、`HttpLogs.ALL`、`HttpLogs.NONE` 控制请求与成功响应的 DEBUG 日志；默认仅记录请求，HTTP 状态错误仍记录 ERROR 日志。
- 从 `oxy.utils.http` 公开导出 `HttpLogs`，支持 `from oxy.utils.http import HttpLogs`。
- 新增成功响应日志，包含请求 URL、请求数据和解析后的响应数据；响应数据无法 JSON 序列化时回退为原始值。
- 新增 `HttpContext` 类型别名，明确 HTTP 请求上下文和响应解析回调的类型标注。
- 默认日志格式增加线程名称及线程 ID，并调整分隔符；自定义 `fmt` 的用法不变。

## 1.0.2 - 2026-11-13

- 修复 Python 3.15 下导入日志模块时，因依赖 `logging._FormatStyle` 导致的 `ImportError`。
- 使用 `Literal["%", "{", "$"]` 标注日志格式类型，保持现有日志行为和调用方式不变。

## 1.0.1 - 2026-11-13

- **不兼容变更**：导入日志模块不再调用 `logging.basicConfig`，不再自动为根日志器添加控制台处理器或设置 INFO 级别；应用需自行配置日志输出。
- **不兼容变更**：`OxyFormatter` 改为普通文本格式化器，彩色输出移至新增的 `OxyConsoleFormatter`。
- 默认时间格式为 `YYYY-MM-DD HH:MM:SS.mmm`，通过 `%(msecs)03d` 输出毫秒。
- 移除自定义 `formatTime` 实现，改用标准库 `logging.Formatter` 的时间转换及 `datefmt` 行为。
- 需要彩色控制台日志时，从 `oxy.utils.lang.logger._logger` 导入 `OxyConsoleFormatter` 并显式配置处理器；颜色支持需安装 `colorama`。

## 1.0.0 - 2026-11-12

- 首个正式版本，发行包名为 `oxy-py-sdk`，Python 导入包名为 `oxy`。
- 支持 Python 3.15 及以上版本，提供类型标记 `py.typed`。
- 提供日志、集合、日期时间、UUID、路径及 MD5/SHA256 等基础工具。
- 提供 `codec` 可选依赖，支持 DES、RSA 加解密及签名。
- 提供 `data` 可选依赖，支持 DataFrame 拆分及 Excel 文件缓存，包含 pandas、openpyxl。
- 提供 `http` 可选依赖，支持异步 HTTP 请求、请求装饰器及响应处理。
- 提供 `setting` 可选依赖，支持 YAML 配置读写；搭配 `codec` 支持配置文件加解密。
- 支持组合安装可选依赖，或通过 `oxy-py-sdk[all]` 安装全部功能依赖。
- 使用 GitHub Release 触发构建，通过 Trusted Publishing 发布到 PyPI。
- 补充安装示例、发布说明、项目元数据及 MIT 许可证声明。
