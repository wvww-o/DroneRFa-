# 三人 LaTeX 论文协作

`main.tex` 是编译入口，`sections/` 存放各章，`references.bib` 存放文献，`figures/` 存放插图。模板使用支持中文的 `ctexart`、Fandol 字体、XeLaTeX 和 BibTeX。暂用通用论文样式，确定投稿期刊后由一人统一换用官方模板。

## 1. 三人分别安装和试编译

三人都安装 [VS Code](https://code.visualstudio.com/download)、[Git](https://git-scm.com/install/) 和扩展 **LaTeX Workshop**（`James-Yu.latex-workshop`）。LaTeX 按各自系统安装。

| 系统 | 安装方式 |
| --- | --- |
| Windows | 安装 [TeX Live](https://tug.org/texlive/) 的完整方案。已有 MiKTeX 的成员可继续使用，安装 Strawberry Perl，在 MiKTeX Console 中安装缺失的 `latexmk`、`ctex`、`xecjk` 和 `fandol` 等宏包。 |
| macOS | 安装 [MacTeX](https://tug.org/mactex/) 完整版。若找不到 LaTeX 命令，检查 `/Library/TeX/texbin` 是否在 PATH。 |
| Ubuntu / Debian | 运行 `sudo apt update`，再运行 `sudo apt install git latexmk texlive-xetex texlive-lang-chinese texlive-latex-extra`。 |
| 其他 Linux | 用发行版的软件包管理器安装完整 TeX Live，或使用 [TeX Live 官方安装器](https://tug.org/texlive/)。官方安装器安装结束后，按它的提示将 TeX Live 的 bin 目录加到 PATH。 |

安装后完全退出并重新打开 VS Code。在 VS Code 的终端中逐条检查，三条命令都应显示版本信息。

```sh
git --version
latexmk -v
xelatex --version
```

用 VS Code 的 **文件 → 打开文件夹** 打开含 `main.tex` 的项目根目录。若 VS Code 提示工作区信任，请在确认文件来源后信任该目录，以启用构建。

1. 打开 `main.tex` 或任一章节文件。
2. 打开命令面板（Windows / Linux 用 `Ctrl+Shift+P`，macOS 用 `Cmd+Shift+P`），运行 **LaTeX Workshop: Build LaTeX project**。
3. 运行 **LaTeX Workshop: View LaTeX PDF file**。PDF 位于 `build/main.pdf`。检查引言的引用显示为 `[1]`，末尾出现参考文献。项目配置为手动构建，便于在提交或审查前明确执行一次。

也可以在项目根目录的终端运行同一编译流程。latexmk 会按需运行 BibTeX 并重复编译。

```sh
latexmk -cd -xelatex -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error -outdir=build main.tex
```

如果终端能编译但 VS Code 失败，重启 VS Code 后检查 LaTeX Workshop 的构建输出。如果提示缺少宏包或字体，按日志安装对应组件。参见 [LaTeX Workshop 安装说明](https://github.com/James-Yu/latex-workshop/wiki/Install)和[编译配置](https://github.com/James-Yu/latex-workshop/wiki/Compile)。

## 2. 负责人建立 GitHub 仓库

1. 解压模板，并在含 `main.tex` 的目录试编译。
2. 负责人用自己的账号在 GitHub 创建仓库。未公开论文可选 **Private**。在新建页面保持 README、.gitignore 和许可证三项为空，直接使用模板作为首次提交。复制 **Quick setup** 页显示的 HTTPS 地址。[GitHub 导入本地项目说明](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
3. 在项目根目录逐条运行下列命令。把示例姓名、电邮和仓库地址换成自己的，电邮可用 GitHub **Settings → Emails** 提供的 noreply 地址。通过 Git Credential Manager 的浏览器登录，或先安装 [GitHub CLI](https://cli.github.com/) 并运行 `gh auth login`，选择 GitHub.com、HTTPS 和通过浏览器登录，允许它为 Git 设置认证。[GitHub 身份验证说明](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)

```sh
git init -b main
git config user.name "你的姓名"
git config user.email "你的提交邮箱"
git add .gitattributes .gitignore .vscode README.md main.tex references.bib sections figures
git diff --cached --stat
git commit -m "Initialize LaTeX paper"
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
```

`git add` 选定首次提交的文件，`git commit` 保存版本，`git push` 上传并建立本地 `main` 与远程 `main` 的跟踪关系。命令报错时先处理当前错误，再继续。

4. 在仓库 **Settings → Collaborators → Add people** 邀请另外两位成员。对方接受邀请后即可克隆；组织仓库中需要给负责审查的成员写入权限。
5. 在 **Settings → General → Pull Requests** 启用 **Allow merge commits**，团队统一选择 **Create a merge commit**。将 **Automatically delete head branches** 保持关闭，便于重复使用三个作者分支。[GitHub 合并方式](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-merging-for-pull-requests) · [自动删除分支设置](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)
6. 如果仓库支持分支保护，在 **Settings → Branches → Add branch protection rule** 为 `main` 建规则，启用 **Require a pull request before merging** 和至少 **1** 个批准，并启用 **Do not allow bypassing the above settings**。可启用 **Dismiss stale pull request approvals when new commits are pushed**，让新修改重新获得批准。保持禁止强推和删除。GitHub Free 的公开仓库支持分支保护。私人仓库若无所需套餐，三人按流程执行，由负责人在另一位成员批准后操作合并，所有人都遵守仅通过 PR 更新 `main` 的约定。[GitHub 分支保护与套餐说明](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)

## 3. 每人建立自己的作者分支

两位受邀成员分别在项目存放目录运行以下命令，替换仓库地址和目录名，再在 VS Code 打开克隆后的文件夹。负责人直接使用已有的本地目录。

```sh
git clone https://github.com/OWNER/REPO.git
cd REPO
git config user.name "你的姓名"
git config user.email "你的提交邮箱"
```

三人可先按下表分工，再各自执行后面的命令。负责人可以兼任一位作者。

| 成员 | 个人分支 | 示例负责范围 |
| --- | --- | --- |
| A | `author/a` | 引言、结论 |
| B | `author/b` | 方法 |
| C | `author/c` | 结果、讨论 |

以下以 A 为例。B 和 C 分别将命令中的 `author/a` 替换为 `author/b`、`author/c`。每人只创建一次自己的分支。

```sh
git switch main
git pull --ff-only
git switch -c author/a
git push -u origin author/a
```

## 4. 日常写作、审查和合并

**开写前**，在个人分支上确认工作区干净。若有未提交的改动，先检查并提交自己的改动。拉取个人分支在远程的更新，再合入最新的 `main`。

```sh
git switch author/a
git status
git pull --ff-only
git fetch origin
git merge --ff origin/main
```

`git fetch` 获取远程更新，`git merge` 将远程主稿同步到当前作者分支。若发生冲突，先按下一节处理。

**写完后**，保存文件，编译并查看 PDF。按实际修改的路径逐个添加文件。以下以只改引言为例。

```sh
git status
git diff
git add sections/introduction.tex
git diff --cached
git commit -m "Revise introduction"
git push
```

**在 GitHub 提交 PR**，打开 **Pull requests → New pull request**，选择 **base: main** 和 **compare: author/a**（自己的分支）。填写改动说明、需要审查的问题和编译结果，指定另一位成员审查。审查者在 **Files changed** 检查正文、引用、图表及改动范围，必要时本地构建 PR 分支，再在 **Review changes** 中选择 **Approve** 或 **Request changes**。作者可继续在同一分支提交和推送，已有 PR 会更新。获得至少一位非作者的批准后，负责人使用 **Create a merge commit** 合并。保留个人分支，下轮开写前再次同步 `origin/main`。同一个作者分支一次专注一个开放的 PR，便于集中审查。

## 5. 减少和处理冲突

- 按章节分工。同一章节需要两人编辑时，先在 PR 或聊天里约定段落和编辑顺序。改标题、作者信息、宏包或章节顺序时，由当轮约定的一人编辑 `main.tex`。
- 在 `references.bib` 使用统一且唯一的引用键，例如 `surname2026keyword`。新增文献追加到末尾，避免全文件排序。多人同时追加时若遇到冲突，保留双方的有效条目并检查引用键是否重复。
- 图表放在 `figures/`，使用小写英文文件名，例如 `fig-method-pipeline.pdf`。在正文用 `\includegraphics[width=0.9\linewidth]{fig-method-pipeline.pdf}` 引用。提前约定每张图的负责人；同一张二进制图被两人更新时，需要商定最终文件。
- 每次提交聚焦一项内容，避免顺手格式化整章。正文可按句换行。项目采用 UTF-8 和 LF。Git 会忽略 `build/` 编译产物，并保留 `figures/` 下作为源文件的 PDF 插图。

当 `git merge --ff origin/main` 报冲突时，先运行 `git status` 查看冲突文件。在 VS Code **源代码管理**的合并编辑器中检查 **Current**（当前作者分支）和 **Incoming**（`origin/main`）。与相关作者核对后整理最终内容并保存，检查冲突标记已清除。重新构建 PDF，再将已解决的文件标记为解决并结束合并。以下文件名按实际冲突替换，有多个冲突文件时逐个添加。

```sh
git add sections/introduction.tex
git diff --cached --check
git status
git commit -m "Merge main into author/a"
git push
```

若需要先退出这次尚未提交的合并，可在合并开始前工作区干净的前提下运行 `git merge --abort`，沟通后重新同步。日常同步使用上面的合并命令，避免强制推送和改写已经发布的分支历史。
