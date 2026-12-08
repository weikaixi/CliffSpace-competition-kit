# CliffSpace competition kit

活性悬崖分子优化项目的学生比赛工具与协议索引。

## 下载

- **[完整可运行 skill 与 ChEMBL 37 数据](fxa-cliff-skill-ChEMBL37.zip)**：解压后包含 `SKILL.md`、案例数据、脚本和示例，适合直接开始操作。
- **[源码工具包](CliffSpace-source-kit.zip)**：保留 `skills/fxa-cliff-skill/` 目录、环境依赖、化学处理和检查程序，以及当前图版协议索引。
- [当前图版协议](current-figure-protocol.md)：当前6张主图与6张附图的设置、指标和分析集合。
- [图表目录及中文图注](figure-index.csv)。

## 学生快速开始

1. 下载完整 skill 压缩包并解压，进入 `fxa-cliff-skill`。
2. 准备 Python 3.12，安装依赖：

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/test_pipeline.py
```

3. 为起点生成参考案例输入：

```bash
python scripts/cliff.py prompt --smiles "CCOc1ccccc1" --out prompt.json
```

4. 将 `SKILL.md` 和 `prompt.json` 提供给助手。得到 `proposal.json` 后验证：

```bash
python scripts/cliff.py validate --proposal proposal.json --out validated.json
```

规则迁移基线：

```bash
python scripts/cliff.py propose --smiles "CCOc1ccccc1" --k 10 --out baseline_candidates.json
```

## 版本对应

工具包对应原始 FXa 80:20 分组演示协议；当前定稿图采用20轮60:40实验设置，见上方协议文档。14项化学、数据来源与分组隔离检查已通过。

19页中文报告、6张主图与6张附图另由项目组比赛资料包提供。

## 数据来源

公共数据来自 EMBL-EBI ChEMBL 37；数据及派生数据按 CC BY-SA 3.0 标注来源。

- https://chembl.github.io/chembl-licensing/
- https://creativecommons.org/licenses/by-sa/3.0/
