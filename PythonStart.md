
Python是一门简洁而又容易使用的语言. 它也特别被设计适合用于教学. 如果你使用过 PyTurtor (http://www.pythontutor.com/) 的程序执行可视化, 就会发现程序执行的效果如此方便直观, 对比传统教学方法(黑板/PPT)的程序可视化简直弱爆了 .

由于Python 2.7 库函数较为丰富, 所以我们的学习中会基于2.7版本进行. 主要参考教程为 [廖雪峰Python2.7](http://www.liaoxuefeng.com/wiki/001374738125095c955c1e6d8bb493182103fac9270762a000/001374738150500472fd5785c194ebea336061163a8a974000). 廖雪峰的教程内容比较详细, 看不懂的或高级的部分可以暂时跳过. 但是每个部分应该都完成代码的运行和测试, 积累个人的 [兵器库](https://github.com/chenzheng128/ArsenalPython) （关于兵器库理念，参考[[输入输出| InputOuput]]) . 

另外, 为了使用Python的强大扩展库, 后续会需要安装一些扩展库(Library), 例如作矩阵处理的Numpy等, 作交互式数据分析的 ipython notebook/pandas. 这些库安装在不同的平台上安装会困扰到大家. 因此我们推荐大家下载安装 [Anaconda Scientific Python Distribution] (https://store.continuum.io/cshop/anaconda/) (输入两遍邮件就可以免费下载). 它是专门集成一组作科学计算/研究/教学的Python扩展安包, 只要装了它, 你除了拥有Python的运行环境外, 还拥有了[超过300+个强大的扩展库](http://docs.continuum.io/anaconda/pkg-docs). 要知道这些库一个一个安装和编译的话绝对像噩梦一样, Anacoda这样的好东东实在是造福大众.

关于编辑器, 刚开始推荐使用 Atom (_貌似Sublime项目已死_) 或是 Notepad++, 或是任何一款记事本工具都可以, 学习阶段足够用了.  

后期的开发工具使用主要依据大家的研究方向, 
* 中型/大型项目(SDN Ryu控制器, Django Web ...)： 推荐使用 PyCharm (Community版本不用注册；专业版可以用edu.cn信箱免费申请，很强大；Edu版本可以类似Codecademy方式学习ide环境编程 ). 
* 数据交互式分析, 或[编程教学](http://blog.jobbole.com/50927/), [高数学习](http://nbviewer.ipython.org/github/chenzheng128/pythonNotebook/blob/master/lab_sympy.ipynb)与文档记录, 强烈推荐 ipython notebook