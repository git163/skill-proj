# Python 编码规范

基于 PEP 8，并补充团队特定约定。

## 命名

| 类别         | 命名风格              | 例子                       |
|--------------|-----------------------|----------------------------|
| 模块 / 文件  | `snake_case`          | `image_loader.py`          |
| 包           | `snake_case`          | `image_bs/`                |
| 函数         | `snake_case`          | `load_image(path)`         |
| 变量         | `snake_case`          | `image_path`               |
| 类           | `PascalCase`          | `ImageLoader`              |
| 异常         | `PascalCase` + `Error`| `ImageLoadError`           |
| 常量         | `UPPER_SNAKE_CASE`    | `MAX_IMAGE_SIZE`           |
| 私有         | 前缀 `_`              | `_cache`, `_internal_fn`   |

## 风格

- 遵循 PEP 8（行宽 100，4 空格缩进）
- 使用 type hints（`def load(path: str) -> np.ndarray:`）
- 字符串用双引号，文档字符串用三双引号
- 优先使用 stdlib，第三方库选择主流稳定的（避免冷门依赖）
- import 顺序：标准库 → 第三方 → 项目内，组间空一行

## 注释和文档

- **代码注释和文档用中文**（符合项目规则 #3）
- docstring 简洁明了，使用中文
- 类型注解本身就是文档，避免在 docstring 中重复签名

```python
def resize_image(path: str, size: tuple[int, int]) -> np.ndarray:
    """读取图片并缩放到指定尺寸。

    Args:
        path: 图片文件路径。
        size: 目标尺寸 (宽, 高)。

    Returns:
        缩放后的图片数组。

    Raises:
        ImageLoadError: 当文件无法读取或不是有效图片时。
    """
```

## 日志

- **日志消息用英文**（符合项目规则 #3）
- 使用 `logging` 模块，不用 `print`
- 循环内不要打 INFO 级别日志（影响查看）
- 异常日志要带上堆栈（`logger.exception` 或 `exc_info=True`）

```python
import logging
logger = logging.getLogger(__name__)

def process_batch(items: list[Item]) -> None:
    logger.info("Start processing batch, total=%d", len(items))
    for item in items:
        try:
            _process_one(item)
        except ValueError as e:
            logger.warning("Skip invalid item, id=%s, err=%s", item.id, e)
```

## 异常处理

- 抛出具体的异常类型，不用裸 `Exception`
- 捕获时用具体异常类，不要 `except:` 或 `except Exception:`
- 自定义异常继承标准异常类
- 异常信息要清晰，能定位问题

```python
class ImageLoadError(Exception):
    """图片加载失败。"""


def load_image(path: str) -> np.ndarray:
    if not os.path.exists(path):
        raise FileNotFoundError(f"Image not found: {path}")
    try:
        return _read(path)
    except IOError as e:
        raise ImageLoadError(f"Failed to read image: {path}") from e
```

## 通用代码

- **通用工具封装为类或函数**，方便其他项目移植（项目规则 #6）
- 模块顶部提供简短的使用示例
- 避免硬编码路径、URL、配置项

```python
# image_bs/loader.py

class ImageLoader:
    """统一图片加载接口。"""

    SUPPORTED_FORMATS = {".jpg", ".jpeg", ".png", ".bmp", ".webp"}

    def load(self, path: str) -> np.ndarray:
        """加载图片并返回 RGB 数组。"""
        ...


# 使用示例:
# loader = ImageLoader()
# img = loader.load("photo.jpg")
```

## 项目结构

```
project/
├── src/
│   └── <package_name>/
│       ├── __init__.py
│       ├── core.py
│       └── utils.py
├── tests/
│   └── <module_name>/
│       ├── __init__.py
│       └── test_core.py
├── docs/
├── pyproject.toml
├── README.md
└── CLAUDE.md
```

## 测试

- 框架：pytest
- 文件命名：`test_<模块名>.py`，放于 `tests/<模块名>/` 目录
- 测试函数命名：`test_<功能>_<场景>`，例如 `test_load_image_returns_rgb_array`
- 一个测试函数只测一个行为
- 临时文件用 `tmp_path` fixture，不要用固定路径

## 反模式（避免）

- 裸 `except:` 或 `except Exception:` 吞掉错误
- 循环内打 INFO 级别日志
- 用 `print` 替代 `logging`
- 重复造轮子（标准库有的功能就别自己写）
- 在 docstring 里重复类型签名
- 修改测试用例让失败的测试通过
