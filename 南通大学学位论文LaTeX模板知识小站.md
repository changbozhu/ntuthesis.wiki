
<h1 align="center">
<img width="70%" src="https://github.com/changbozhu/ntuthesis/blob/master/titlepage.jpg" alt="ntuthesis">
</h1>

# 版权声明

任何个人或组织均可基于此模板进行复制、传播、二次开发，但是必须遵守
[LaTeX项目公共许可证 v1.3c](https://www.latex-project.org/lppl/lppl-1-3c/)  授权，任何违反该许可证使用 `ntuthesis` 的行为均不被允许。

随本项目分发的南通大学logo仅用于制作封面。这些图形南通大学公布的下载站点获取，除裁剪周边空白外，项目维护者未进行任何其他修改。 请注意：相关图形与文字都属于原机构的注册商标，除此模板外，请勿用于其他用途。

`ntuthesis`  模板基于中国科学院大学学位论文[ucasthesis模板](https://github.com/mohuangrui/ucasthesis)进一步开发而来。


# 1. 引言

## 1.1 背景介绍
 `ntuthesis` 模板是专门为应对中文书籍/学位论文/报告等排版设计的LaTeX解决方案，其设计理念在于平衡专业排版需求与用户友好性。`ntuthesis` 将 LaTeX 的复杂性高度封装，开放出简单的接口，以方便用户使用。针对中文排版常见痛点提供开箱即用的解决方案：

- 1. 提供规范的格式一致的制图与排版方案，兼容 LaTeX 中流行广泛的TikZ绘图系统，尤其针对概率与机器学习绘图提供了自定义增强宏包。
- 2. 提供符合规范的数学公式排版方案，专门针对机器学习领域定义了符合一般数学规范的表达式宏包。
- 3. 参考文献基于github开源的国家推荐标准GB/T7714-2015文献引用规范宏包项目：[gbt7714-bibtex-style](https://github.com/zepinglee/gbt7714-bibtex-style)和[biblatex-gb7714-2015](https://github.com/hushidong/biblatex-gb7714-2015)，以兼容BibTeX和biblatex。 **涉及多段文献引用列表，建议使用biblatex实现。**
- 4. 本模板兼顾的操作系统包括Windows，Linux(推荐Ubuntu 及 Deepin)，MacOS，LaTeX编译引擎推荐使用xelatex。支持中文书签、中文渲染、中文粗体显示、拷贝PDF中的文本到其他文本编辑器等特性。
- 5. 针对本套模板的使用方法及命令，本文档提供了详尽的说明。

`ntuthesis` 的目标在于简化报告的撰写，利用 LaTeX 格式与内容分离的特征，模板将格式设计好后，作者可只需关注内容本身，在处理理工类论文、书籍、报告等排版时具有用户友好、高效美观的特点。相比于MS Office/WPS Office，LaTeX可以解放你排版所浪费的宝贵时间。 同时，`ntuthesis` 有着整洁一致的代码结构和扼要的注解。

## 1.2 系统要求

支持的操作系统及 TeXLive版本详细说明如下：

- 1.**Windows**:  `ntuthesis` 仅在 windows + TeXLive 2025 上进行了大部分功能测试。一般情况下，可在Windows 7 8 10和TeXLive 2021-2025组合平台上能够达到与windows~+ TeXLive 2025组合平台差不多的效果 [_footer1]。其他的潜在组合无法合理推测，不建议使用。
- 2.**Linux**:   `ntuthesis` 仅在 linux + TeXLive 2024 上进行了大部分功能测试。一般情况下，可在Ubuntu 20.04-24.04和TeXLive 2021-2025组合平台上能够达到与linux + TeXLive 2024组合平台差不多的效果,可在Deepin V23-25和TeXLive 2021-2025组合平台上能够达到与linux + TeXLive 2024组合平台差不多的效果 [_footer1] 。其他的潜在组合无法合理推测，不建议使用。
- 3.**MacOS X**:  由于没有 macos 的相关设备，所以没有在 macos 上对  `ntuthesis` 做任何测试，未来也不打算在 macos 上做任何适配性测试工作，有兴趣的可以尝试一下。 由于LaTeX的跨平台特性，大部分功能在 macos 上应该是正常的，最有可能出问题的是中/英文字体族的配置。
- 4.**HarmonyOS**:  未来视 HarmonyOS与 LaTeX 兼容情况，适时做出兼容性适配。


事实上，
 `ntuthesis` 模板可以在目前主流的 [LaTeX](https://en.wikibooks.org/wiki/LaTeX/Introduction) 编译系统中使用，如TeXLive和MiKTeX。因CTeX套装已停止维护，**不再建议使用** （请勿混淆CTeX套装与ctex宏包。CTeX套装是集成了许多LaTeX组件的LaTeX编译系统。 [ctex](https://ctan.org/pkg/ctex?lang=en) 宏包如同 `ntuthesis` ，是LaTeX命令集，其维护状态活跃，并被主流的 LaTeX 编译系统默认集成，是几乎所有 LaTeX 中文文档的核心架构）。下表给出了各个操作系统上推荐的 [LaTeX编译系统](https://en.wikibooks.org/wiki/LaTeX/Installation)  和 [LaTeX文本编辑器](https://en.wikibooks.org/wiki/LaTeX/Installation)。


                各操作系统上推荐的编译系统与编辑器
|操作系统|LaTeX编译系统|LaTeX文本编辑器|
|:-----:|:----------:|:------------:|
|Linux|[TeXLive Full](https://www.tug.org/texlive/acquire-netinstall.html) | [Texmaker](http://www.xm1math.net/texmaker/) 或 [TeXstudio](https://www.texstudio.org/) 或 [Visual Studio Code](https://code.visualstudio.com/)|
|Windows | [TeXLive Full](https://www.tug.org/texlive/acquire-netinstall.html) | [Texmaker](http://www.xm1math.net/texmaker/) 或 [TeXstudio](https://www.texstudio.org/) 或 [Visual Studio Code](https://code.visualstudio.com/)|
|MacOS | [MacTeX Full](https://www.tug.org/mactex/) | [Texmaker](http://www.xm1math.net/texmaker/) 或 Texshop|


LaTeX编译系统，如TeXLive（MacTeX为针对MacOS的TeXLive)，用于提供编译环境，LaTeX文本编辑器 (如Texmaker) 用于编辑TeX源文件。请从各软件官网下载安装程序，勿使用不明程序源。LaTeX编译系统和LaTeX编辑器分别安装成功后，即完成了LaTeX的系统配置，无需其他手动干预和配置。若系统原带有旧版的LaTeX编译系统并想安装新版，请**先卸载干净旧版再安装新版**。

## 1.3 问题反馈

请见[问题反馈](https://github.com/changbozhu/ntuthesis/issues/) 

欢迎大家有效地反馈模板不足之处，一起不断改进模板。希望大家向同事积极推广 LaTeX，一起更高效地写论文、书籍、报告等。

## 1.4 模板下载
[changbozhu/ntuthesis](https://github.com/changbozhu/ntuthesis)

[字体下载](https://gofile.me/77KDf/jFhXkred0): `https://gofile.me/77KDf/jFhXkred0`

[_footer1]:所有推测的Linux发行版与TeXLive可能组合均没有进行任何测试，如有测试结果可到讨论区反馈。



# 2. ntuthesis文档类配置
## 2.1 导入ntuthesis.cls文档类及相关配置宏包

```tex
\documentclass[twoside,doctor,academic]{style/ntuthesis}
%- Multiple optional arguments:
%- [<academic|professional>]% 
%- [<bachelor|master|doctor|postdoctoral>]%
%- [<oneside|twoside>]% oneside print, twoside print, or without print
%- [fontset=<adobe|none|...>]% specify font set instead of automatic detection
%- [draft]% show draft version information
%- [scheme=plain]% thesis writing of international students
%- [standard options for ctex book class: draft|paper size|font size|...]%
```
在导入ntuthesis.cls文档类时，提供了下述选项。

- 1 **指定文档类型**：在引入文档类时，可以从两选项 `[<academic|professional>]` 中选一个来指定学位论文的类型，即“学术型academic与“专业型professional”。对于本科毕业设计和博士后报告均选择设置"academic"即可。进一步地，需要通过选项 `[<bachelor|master|doctor|postdoctoral>]` 指定学位论文的申请学位级别，依次对应“本科、硕士、博士、博士后”。这两组选项配合可完全确定学位论文类型与学位级别，也就完全确定了学位论文文档。
- 2 **打印模式**: 在引入文档类时，可以从三选项 `[<oneside|twoside|null>]` 中选一个来指定文档的打印模式。oneside和twoside依次对应单面打印和双面打印。oneside和twoside均没有给出时，null为默认的缺省选项（不需要填写null）采用等边距空白。
- 3 **平台字体族选项**：模板默认自动检测操作系统平台，根据操作系统平台选择字体族，在引入文档类时，不需要指定“fontset”选项。当然，也可以通过选项 `[<fontset=<windows|mac|adobe|none|>]` 强制指定操作系统平台类型以手动确定操作系统平台字体族。详见章节\ref{sec:fontset}。
- 4 **启用手稿模式**：在引入文档类时，填入选项 `[<draft>]` ，模板会启用draft模式编译文档，并在文档第二页打印“Draft Version(日期)”。
- 5 **其它选项**: 其它受ctex book class支持的选项，包括:  `[<draft|paper size|font size|...>]` 。

## 2.2 导入基础配置宏包cnbasesetup.sty
```tex
\usepackage[super,list,table]{style/cnbasesetup}% document settings
%- usage: \usepackage[option1,option2,...,optionN]{style/cnbasesetup}
%- Multiple optional arguments:
%- [bibauto|bibtex|biber]% set bibliography processor and package
%- [<numbers|super|authoryear|alpha>]% set citation and reference style
%   - <numbers>: textual: Jones [1]; parenthetical: [1]
%   - <super>: textual: Jones superscript [1]; parenthetical: superscript [1]
%   - <authoryear>: textual: Jones (1995); parenthetical: (Jones, 1995)
%
%- [lscape]% provide landscape layout environment
%- [color]% provide color support via xcolor package
%- [tikz]% provide complex diagrams via tikz package
%- [table]% provide complex tables via ctable package
%- [list]% provide enhanced list environments for algorithm and coding
%- [math]% enable some extra math packages
%- [xlink]% disable link colors
```

- 1 **指定参考文献处理器**：在引入cnbasesetup宏包时，我们可以通过从三个选项"[bibauto|bibtex|biber]"中选一个来指定学位论文参考文献处理器。
  - 1) "bibtex"选项指定参考文献处理器为bibtex。当参考文献处理器选择为“bibtex”时，在需要的位置直接使用带参考文献库名参数的命令 `\ntuthesisbibliography{<bibname>}` 打印参考文献列表，这里没有文献库扩展名“.bib”。
  - 2) “biber”选项指定参考文献处理器为“biblatex”。当参考文献处理器选择为“biber”时，可以在导言区添加命令 `\addbibresource{<bibname.bib>}` 以指定参考文献库为"bibname.bib"，这个命令需要带上扩展名“.bib”，然后在需要的位置直接使用不带参数的命令 `\ntuthesisbibliography` 打印参考文献列表。
  - 3) “bibauto”为文档自定义的选项，参考文献处理器由 ntuthesis.cls文档类指定。这也是缺省默认的处理器模式， ntuthesis.cls默认配置为biblatex。

  没有明确指定参考文献库名的情况下，模板默认配置参考文献库名为“ref.bib”。
  对于需要打印多段参考文献列表的，只能选择“biber”或“bibauto”作为参考文献处理器，比如引入“综述”及“综述参考文献”。

- 2 **配置参考文献引用风格**: 在引入cnbasesetup宏包时，可通过三个选项 `[<numbers|super|authoryear>]`中选一个来指定参考文献引用风格。(1). `number` ：按出现顺序排序，以数字方式索引引用；(2). `super` ：按出现顺序排序，以数字方式索引引用，并且引用处采用上角标小数字引用；(3). `authoryear` ： 以“作者 年份”方式索引引用;(4). `nsfc`：指定国家自然基金委模板中提到的引用格式，以小括号格式标注文献顺序。
- 3 **局部转置版面宏包**： 参数 `[<lscap>]` 指定文档引入宏包fancyhdr、pdflscape、textpos，提供了landscape环境。
- 4 **颜色宏包**： 参数 `[<color>]` 指定文档引入宏包xcolor，提供丰富的颜色支持。
- 5 **tikz绘图宏包**： 参数 `[<tikz>]` 指定文档引入额外扩展的绘图宏包tikz ，提供绘图支持。
- 6 **table类宏包**： 参数 `[<table>]` 指定文档引入宏包ctable、multirow、longtable、makecell，提供绘图支持。
- 7 **list类宏包**： 参数 `[<list>]` 指定文档引入宏包:
```tex
      \RequirePackage{verbatim}% improve verbatim environment
      \RequirePackage{enumitem}% configure the enumerate environment
      \setlist[enumerate]{wide=\parindent}% only indent the first line
      \setlist[itemize]{wide=\parindent}% only indent the first line
      \setlist{nosep}% default text spacing
      \RequirePackage{listings}% source code
      \RequirePackage{algpseudocode,algorithm,algorithmicx}% algorithm
      \providecommand{\algname}{Algorithm}%
      \def\ALG@name{\algname}% rename label
```
- 8 **math宏包**： 参数 `[<math>]` 指定文档引入额外数学宏包“mathtools”。
- 9 **禁用链接颜色**： 参数 `[<xlink>]` 指定文档禁用链接的颜色。
  

## 2.3 导入模板配置宏包ntuthesissetup.sty
```tex
\usepackage{style/ntuthesissetup}% document settings
```

## 2.4 ntuthesis文档信息配置命令
建议把ntuthesis文档信息配置命令写入文件 `ntuthesis/Frontinfo.tex` 文件内。下面详细列出各个配置命令。

- 1 **`\schoollogo{}`**：配置学校logo。例如：`\schoollogo[width=8.16cm,height=2.34cm]{official/ntu/ntu-logo}` 。
- 2 **`\schoolbadge{}`**: 配置学校校徽。例如： `\schoolbadge[width=3.78cm,height=3.78cm]{official/ntu/ntu-badge}`。
- 3 **`\degree{}`**: 指定学位类别，限填医学博士、工学博士、文学硕士、理学硕士、医学硕士、临床医学专业硕士、工学学士、理学学士等，例如： `\degree{工学博士}`。
- 4 **`\classid{}`**: 中图分类号，例如： `\classid{TP391.4}`。
- 5 **`\confidential{yes|no}{period}`**：指定学位论文是否涉密 `yes|no` 。如果涉密，给出解密周期。对于不涉密论文，可以不进行配置，文档模板默认执行不涉密配置。如果涉密可按样例配置：`\confidential{yes}{2}` ，其中解密周期为2年。
- 6 **`\title{}`**：给定学位论文中文标题，例如：`\title{脉冲神经网络}` 。
- 7 **`\title*{}`**：给定学位论文中文标题，例如：`\title*{Spiking Neural Network}`。
- 8 **`\author{}`**：给定学位论文作者中文名，例如：`\author{朱昌波}`。
- 9 **`\author*{}`**：给定学位论文作者英文名，例如：`\author*{Changbo Zhu}`。
- 10 **`\studentid{}`**：学位论文作者学号，例如：`\studentid{202100111002}`。
- 11 **`\advisor{}`**：指导教师中文名，例如：`\advisor{X**~教授}`。
- 12 **`\advisor*{}`**：指导教师英文名，例如：`\advisor*{Prof.~** X}`。
- 13 **`\coadvisor{}`**：指导教师中文名，例如：`\coadvisor{Y**~副教授}`。
- 14 **`\coadvisor*{}`**：指导教师英文名，例如：`\coadvisor*{Assoc. Prof.~** Y}`。
- 15 **`\major{}`**：一级/二级学科中文专业名称，专业名称需要与学籍信息一致，例如：`\major{模式识别与智能系统}`。
- 16 **`\major*{}`**：一级/二级学科英文专业名称，专业名称需要与学籍信息一致，例如：`\major*{Pattern Recognition and Intelligent Systems}`。
- 17 **`\majorcode{}`**：一级/二级学科专业代码，专业名称需要与学籍信息一致，例如：`\majorcode{081104}`。
- 18 **`\researchfield{}`**：研究领域/研究方向，例如：`\researchfield{认知神经计算}`。
- 19 **`\department{}`**：培养单位/院系，例如：\backslash department\{电气与自动化学院\}。对于两个单位，可按下述格式书写：`\department{电气工程与自动化学院 \\ 神经网络与智能机器人研究所}`。
- 20 **`\completedate{year}{month}{date}`**：指定完成日期，例如：`\completedate{二〇二五}{十二}{二十五}`。
- 21 **`\foundation{}`**：指定支持基金，例如：`\foundation{××科学基金(30000000) \\ ××科学研究基金（WKJ2008-0-000）}`。



## 2.5 中文字体族配置
为了确保字体兼容的稳定性，可以下载已经打包好的 [字体包](https://gofile.me/77KDf/jFhXkred0): https://gofile.me/77KDf/jFhXkred0 ，该字体包提供了本模版兼容的全部字体。下载后，如果是在windows、Linux、MacOS图形界面操作，那么可以把‘Font.zip’文件以“解压到当前文件夹”的方式解压，如果是在Linux、MacOS命令行窗口操作，用下述命令操作 `unzip  Font.zip`，解压完成后，把得到的Font文件移动到模板根目录。


**基于操作系统平台的字体族选择**  一般情况下，不需要特殊配置，采用默认设置即可。
`ntuthesis` 默认自动根据操作系统或平台调用和配置中英文字体族：
- 1. **Windows（fontset=windows）**: 此版本的模版各个功能均基于 windows 11 上测试，如有任何问题可反馈至讨论区， 默认中文为中易字体；
- 2. **MacOS(fontset=mac)**: 本模版各个功能均没有在 MacOS 上测试，也不保证能够通过测试，如用户在该平台遇到任何问题最好自行解决，也鼓励反馈至讨论区， 默认中文为SC 类字体；
- 3. **Linux （fontset=none）**: 此版本的模版各个功能均基于 Deepin V23 上测试，如有任何问题可反馈至讨论区，默认中文为 Fandol 中文字体；
- 4. **Adobe （fontset=adobe）**：默认中文为Adobe 中文字体。

如果想手动调用特定字体族，只须在引入 ntuthesis.cls文档类时，通过给定 `fontset` 选项指定相应的值即可 （需确保当前操作系统或Font文件夹已安装 `fontset=选项` 所需要的相应字体）。 `fontset=选项` 只能够调用 ntuthesis.cls中为不同操作系统平台配置好的默认字体族。事实上，本模版中 `fontset=选项` 参数只能够强制使字体族选择不受操作系统平台影响。也就是说，一般在操作系统平台识别错误时，使用此方法能达到预期的目标。


**基于 ntuthesis.cfg配置字体族** 为了增强字体配置的灵活性，我们在配置文件 ntuthesis.cfg中指定了选项 `fontset=<windows|mac|none>` 所关联到的字体族:

- 1 `\def\ntuthesis@value@zhcn@mainfontfamily@windows{zhongyi}` 把“zhongyi”配置为选项 `fontset=windows` 的字体族;
- 2 `\def\ntuthesis@value@zhcn@mainfontfamily@macos{mac}` 把“mac”配置为选项 `fontset=mac` 的字体族;
- 3 `\def\ntuthesis@value@zhcn@mainfontfamily@none{fandol}` 把“fandol”配置为选项 `fontset=none` 的字体族。


本模版支持的中文字体如下表所列。

|模板中字体名称 |描述 |支持的fontset选项|
|:-----:|:-----:|:-----:|
|windows| Windows系统默认Sim类字体 | windows| 
|zhongyi|中易字体 | windows、none |
|fandol| Fandol字体 | windows、none |
|adobe| Adobe字体 | none |
|mac| MacOS中SC类字体 | mac|



## 2.6 文档内中文字体切换方法
完成字体族配置后，可以通过下表给出的命令选择或切换字体。下表中第一列是字体名称，第二列给出了选择字体的命令，每个字体均给出了两种选择命令方式，第三列呈现所选字体的效果。 **一定要通过观察此表确定字体是否全部正确呈现**。中文没有斜体字体，斜体字体由楷体替代。

```tex
    \def\testtext{字体测试，mathematic数学$f(x)=x^2+\sin(x)$}
    \begin{table}[!hpbt]
    %\bicaption{字体切换命令。}{Font switch commands.}
    \caption{中文字体切换命令}\label{tab:fontswitch_cmd}
    \footnotesize% fontsize
    \setlength{\tabcolsep}{4pt}% column separation
    \begin{center}
    \begin{tabular}{c|l|c}
        \hline
        字体 & 命令 & 效果 \\
        \hline
        \multirow{2}{*}{宋体} & 默认 & \testtext \\
        \cline{2-3} & \verb|{ \rmfamily $\cdots$ }| & { \rmfamily \testtext}\\
        \hline
        \multirow{2}{*}{粗宋体} & \texttt{ \{ \textbackslash bfseries $\cdots$ \} } & {\bfseries \testtext }  \\
        \cline{2-3} & \texttt{\textbackslash textbf\{ $\cdots$ \} } & \textbf{\testtext} \\
        \hline
        \multirow{2}{*}{黑体} & \texttt{ \{ \textbackslash sffamily $\cdots$\}} & {\sffamily \testtext}  \\
        \cline{2-3} & \texttt{\textbackslash textsf\{ $\cdots$ \} } & \textsf{\testtext}\\
        \hline
        \multirow{2}{*}{粗黑体} & \texttt{\{\textbackslash bfseries \textbackslash sffamily $\cdots$ \}} & {\bfseries\sffamily \testtext}  \\
        \cline{2-3} & \texttt{\textbackslash textsf\{\textbackslash bfseries $\cdots$ \}} & \textsf{\bfseries \testtext}\\
        \hline
        \multirow{2}{*}{仿宋} & \texttt{ \{ \textbackslash ttfamily $\cdots$\}} & {\ttfamily \testtext}  \\
        \cline{2-3} & \texttt{\textbackslash texttt\{ $\cdots$ \}} & \texttt{\testtext}\\
        \hline
        \multirow{2}{*}{粗仿宋} & \texttt{\{ \textbackslash bfseries\textbackslash ttfamily $\cdots$\}} & {\bfseries \ttfamily \testtext}  \\
        \cline{2-3} & \texttt{\textbackslash texttt\{\textbackslash bfseries $\cdots$\} } & \texttt{\bfseries \testtext}\\
        \hline
        \multirow{2}{*}{楷体} & \texttt{ \{ \textbackslash kaishu $\cdots$ \} } & {\kaishu \testtext}  \\
        \cline{2-3} & \verb| \textks{$\cdots$} |  &  \textks{ \testtext} \\
        \hline
        \multirow{2}{*}{粗楷体} & \texttt{ \{ \textbackslash bfseries \textbackslash kaishu $\cdots$ \} } & {\bfseries\kaishu \testtext}  \\
        \cline{2-3} & \texttt{\textbackslash textks\{\textbackslash bfseries $\cdots$\} } & \textks{\bfseries \testtext}\\
        \hline
        \multirow{2}{*}{斜体} & \texttt{ \{ \textbackslash itshape $\cdots$ \} } & {\itshape 中文没有斜体，实际为楷体}  \\
        \cline{2-3} & \texttt{\textbackslash textit\{ $\cdots$ \} }   & \textit{中文没有斜体，实际为楷体}\\
        \hline
    \end{tabular}
    \end{center}
    \end{table}
```

## 2.7 英文与数学字体族配置

[XITS](https://github.com/aliftype/xits) 是一款专为数学与科学出版设计的Times风格字体，基于STIX字体开发。其主要使命是通过增强OpenType数学表格功能，提供STIX字体的优化版本，使其能完美兼容支持数学公式的OpenType排版系统（如Microsoft Office 2007以上版本、XeTeX及LuaTeX），实现高质量的数学公式排版。这是模版推荐和默认配置使用的字体。

模版也尝试内置 latin modern 字体，但是本模版对该字体支持还不完善，不推荐使用。

英文与数学字体族的选择与中文字体族配置类似，可以通过  ntuthesis.cls的配置文件  ntuthesis.cfg指定英文与数学字体族。打开ntuthesis.cfg，搜索并定位到代码 `\def\ntuthesis@value@zhcn@mathfontfamily{xits}`，把 `xits` 改成需要的字体族即可，例如latinmodern。

|模板中字体名称 |描述 |
|:-----:|:-----:|
|xits| [XITS](https://github.com/aliftype/xits)字体族 |
|latinmodern | latin modern字体族 |