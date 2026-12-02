# Python 环境与工具概念笔记（conda / pip / 库 / 环境）

> 整理自搭建 AI 学习环境过程中的讲解，配套手册第 8 章。
> 本机环境：Miniconda 装在 `D:\miniconda`；学习环境 `ai-study`（Python 3.11.18）；笔记目录 `D:\ai-study-notes`。

---

## 一、什么是库

**库（Library，也叫 Package 包）**：别人写好、打包好的一段段现成代码和功能，安装后直接调用，不用自己从零写。

- 比喻：做饭不用自己种麦子、磨面粉，买现成食材和半成品加工即可；库就是程序员的"现成工具包 / 预制件"。
- 一个库常包含多个**模块（Module）**，也就是里面一个个具体的 `.py` 文件。
- **依赖（Dependency）**：某个库运行时还需要别的库配合，安装工具会自动一并装上（如 scikit-learn 依赖 numpy、scipy、joblib）。

### 本机已装的 5 个基础库

| 库 | 版本 | 现成功能 |
|---|---|---|
| numpy | 2.4.6 | 数组、矩阵运算（数值计算基础） |
| pandas | 3.1.2 | 表格数据处理（读 Excel/CSV、筛选、统计） |
| matplotlib | 3.11.2 | 画折线图、柱状图、散点图等 |
| scikit-learn | 1.9.1 | 传统机器学习算法（分类、回归、聚类等） |
| scipy | 1.17.1 | 科学计算、统计、拟合、优化 |

### 怎么用一个库

两步：**先导入，再调用**。

```python
import numpy as np          # 导入 numpy，起别名 np
arr = np.array([1, 2, 3])  # 调用 numpy 的数组功能
print(arr.mean())          # 求平均值
```

- `import`：把库搬进当前代码；
- `np.array(...)`：调用库里现成的函数，不用自己写数组怎么存、怎么算平均。

---

## 二、conda 是什么

**conda**：Anaconda 出品的开源"包管理器 + 环境管理器"，用来安装、更新、卸载软件包，并把不同项目隔离开。Python / 数据科学领域最常用，也能管理非 Python 依赖。

- **软件管家**：帮你下载安装 Python 和各种库，不用自己去网站找；
- **隔离抽屉**：每个项目放在独立环境里，库版本互不打架，改坏了也不污染系统。

### conda 的两个发行版

| 名称 | 特点 | 适合 |
|---|---|---|
| Anaconda Distribution | 大而全，预装 600+ 数据科学包，体积几个 GB | 不想自己装库的人 |
| Miniconda | 精简版，只带 conda + Python + 基础依赖，其余按需装 | 从零搭、想干净可控的学习环境（本机用这个） |

### conda 能做的事

- 建 / 删 / 切换环境；
- 安装、卸载、更新库；
- 导出环境清单（`environment.yml`），换电脑时一键还原同样环境；
- 跨 Windows / Mac / Linux 使用。

### conda 和 Python 的区别

- **Python**：运行代码的解释器，真正执行程序；
- **conda**：帮你安装和管理 Python 及各种库的工具，本身不是 Python。
- 比喻：Python 是发动机，conda 是选发动机、配零件、分车库的维修管理员。

---

## 三、pip 是什么

**pip**：Python 官方的包管理器，只管 Python 包，从 PyPI（Python 官方仓库 pypi.org）下载安装。

- 不能自己建环境，必须依附已有环境（conda 环境或 venv）；
- 安装的是 wheel 包，轻、快；复杂的非 Python 底层依赖需要自己兜。

---

## 四、conda 和 pip 的区别

| 对比项 | conda | pip |
|---|---|---|
| 是什么 | 包 + 环境管理器 | Python 包管理器 |
| 能否建隔离环境 | ✅ 能（`conda create -n`） | ❌ 不能，依附已有环境 |
| 只管 Python 包吗 | 不是，也能带 C 库、Qt、MKL 等 | 只装 Python 包 |
| 下载来源 | Anaconda 官方源 / conda-forge | PyPI（pypi.org） |
| 包形态 | 预编译二进制，体积大、依赖打包全 | wheel 安装包，轻、快 |
| 依赖求解 | 全但慢，偶尔求解很久 | 快，复杂依赖需自己兜 |

### 通俗分工

- **conda**：先盖一间独立房间（环境），再往里搬东西；
- **pip**：只在已经盖好的房间里搬 Python 家具，不能自己盖房间。

一句话：**conda 管"在哪个房间"，pip 管"这个房间里放什么 Python 包"。**

### 混用规则（要记住）

- ✅ 推荐搭配：conda 建环境，Python 包用 pip 装；
- ❌ 不要重复装同一个包：同一环境里，某库已用 conda 装过就别再用 pip 装，反之亦然，否则容易版本打架；
- 以后装新 Python 库：先看装没装过，没装就在 `(ai-study)` 下用 `pip install 库名`；
- 环境本身的增删（建环境、删环境、换 Python 版本）才用 conda。

---

## 五、环境与库的关系

- `ai-study` 环境是一个独立房间，**库就是放进这个房间里的工具包**；
- 换个环境（如 base）看不到这些包，互不影响；
- base 是 conda 自带的默认环境，平时学习不要往里面装库。

---

## 六、本机常用命令速查

### 环境操作（conda）

```bash
# 查看已有环境
conda env list

# 激活 / 退出环境
conda activate ai-study
conda deactivate

# 查看当前 Python 版本
python --version
```

### 装库（pip，在 ai-study 环境下）

```bash
# 安装基础科学计算库
pip install numpy pandas matplotlib scikit-learn scipy

# 查看已装的包
pip list

# 验证能否导入并看版本
python -c "import numpy, pandas, matplotlib, sklearn, scipy; print(numpy.__version__, pandas.__version__, matplotlib.__version__, sklearn.__version__, scipy.__version__)"
```

### 本次踩坑记录

- conda 新版需先接受服务条款（`conda tos accept`），否则报 `CondaToSNonInteractiveError`。
- 本机 Anaconda 官方源（repo.anaconda.com）下载大包多次 `HTTP 000 CONNECTION FAILED`，后改用 **pip 从 PyPI 安装**成功。
- 以后同类 Python 包优先 pip；conda 官方源不通时，PyPI 是另一条独立线路。
- cmd 跨盘符切换目录必须加 `/d`：`cd /d D:\ai-study-notes`。

---

## 七、Markdown 是什么

- Markdown 是一种**纯文本排版格式**，文件以 `.md` 结尾；
- 用简单符号写标题、列表、表格、代码块，VS Code、Obsidian 都能打开；
- 适合存学习笔记、知识点、命令速查，长期保存、不被平台锁死。
