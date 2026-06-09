# skill-proj

一组用于「一键初始化新项目脚手架」的 skill，当前包含：

- **[init-py-project](./init-py-project/SKILL.md)** — Python 3.9+ 项目脚手架（setuptools + pytest + ruff，F5 调试开箱即用）
- **[init-cpp-project](./init-cpp-project/SKILL.md)** — 现代 C++17 项目脚手架（`src/include/` 布局 + GoogleTest via FetchContent + F5 调试）

两个 skill 既兼容 **Claude Code** 也兼容 **opencode**（frontmatter 格式遵循 opencode 的 skill 规范）。

## 仓库结构

```
skill-proj/
├── README.md
├── LICENSE
├── .gitignore
├── init-py-project/             # 源文件
│   ├── SKILL.md
│   └── references/
├── init-cpp-project/            # 源文件
│   ├── SKILL.md
│   └── references/
├── init-py-project.skill        # 打包后的可分发 zip
└── init-cpp-project.skill       # 打包后的可分发 zip
```

## 安装到 Claude Code

把任一 skill 目录直接放到 `~/.claude/skills/` 下即可，Claude Code 会自动加载：

```bash
cp -R init-py-project ~/.claude/skills/
cp -R init-cpp-project ~/.claude/skills/
```

## 安装到 opencode

opencode 会从多个位置自动扫描 `**/SKILL.md`（递归），可任选一种：

```bash
# 方式 A：项目级（仅当前项目可见）
mkdir -p .opencode/skill
cp -R init-py-project .opencode/skill/
cp -R init-cpp-project .opencode/skill/

# 方式 B：用户级（所有项目可见）
mkdir -p ~/.config/opencode/skill
cp -R init-py-project ~/.config/opencode/skill/
cp -R init-cpp-project ~/.config/opencode/skill/
```

或者在 `opencode.json` 里通过 `skills.paths` 指向本仓库：

```json
{
  "skills": {
    "paths": ["<本仓库的绝对路径>"]
  }
}
```

## 重新打包 `.skill` 文件

`.skill` 本质是 zip，包含 skill 源目录的完整结构。任何能产出 zip 的方式都行，仓库内附带了一个可重复使用的脚本思路：

```bash
cd <本仓库>
zip -r init-py-project.skill init-py-project -x "*/__pycache__/*" "*/.DS_Store"
zip -r init-cpp-project.skill init-cpp-project -x "*/__pycache__/*" "*/.DS_Store"
```

更稳妥的方式是使用 Claude Code 自带的 `skill-creator` 技能里的 `package_skill.py`，它会做格式校验：

```bash
python -m scripts.package_skill <skill_dir> <output_dir>
```

## 兼容性说明

- **Claude Code**：skill 由 `<name>/SKILL.md` + 任意资源文件组成，自动从 `~/.claude/skills/` 加载
- **opencode**：同样的目录布局即可，frontmatter 必须含 `name` 和 `description` 两个字段。opencode 文档里强调 description 要 front-load 触发关键词，本仓库的两个 skill 都遵循

两个 skill 的 frontmatter 都通过实测在 opencode 1.16.2 上加载成功。

## 修改建议

skill 主体（`SKILL.md`）应控制在 500 行以内；超出的话把细节拆到 `references/` 子目录里再用相对路径引用。模板文件也放在 `references/` 下，命名用 `xxx-template.{md,toml,txt,json}` 的形式，方便从 SKILL.md 中 `Read` 时一眼看出用途。

## License

MIT — 详见 [LICENSE](./LICENSE)
