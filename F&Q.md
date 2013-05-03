# Frequently Asked Questions #

下面是常见的一些问题和解答：
  
  * 这份模板有什么用处？
  
    这就牵扯到Word和LaTeX的区别了，简单来说，如果你用Word排版，你往往需要亲自调整文档中的每一个细节，包括字体字号、行距边距、页眉页脚、图题序号……等等等等。而这份模板已经帮你设定好了这些格式，而且不容易被修改，你要做的只是修改模板里的正文内容，然后使用LaTeX编译一下，就可以生成一份格式上符合学校的要求的论文，省下了你大量的排版时间。
	
  * 学校允许提交PDF文档吗？
  
    对于研究生论文和博士生论文，华南师范大学图书馆的（[学位论文提交系统](http://lib.scnu.edu.cn/lunwen/xueweilunwen.htm)）有说明：“如果使用特殊字库或使用TEX套装软件的用户，请转为pdf格式后上传。”因此，使用本模板生成的PDF文件是可以允许提交的。
	
  * 我没有学过LaTeX，该怎么入门？
  
    你可以看看我整理的[LaTeX资源集合](http://josephpan.net/blog/?p=178)，另外浙大理学院数学系也提供了一个非常不错的[入门网站](http://www.math.zju.edu.cn/ligangliu/LaTeXForum/)。不过，如果你的要求只是写好论文，推荐你先从修改那篇示例论文thesis.tex开始，那么你花在学习LaTeX的时间可能只需要一个下午。
	
  * 单面和双面打印有什么区别?
  
    双面打印的时候，要保证每一章的首页放在正面，即奇数面。因此，如果一章结束了，而新的一章刚好落在偶数页时，将会作空页处理，以保证每一章的首页达到要求。单面打印则没有这个要求，因为每一页都是落在正面的。
	
  * 什么是盲评？
  
    为了保证论文质量，每年各个高校都会有一部分论文会被抽中送给其他高校的教授评审，这一部分的论文是不能带有作者的信息的，使用本模板时如果带上盲评选项，将在封面、页眉等地方去掉作者的相关信息，但注意：这个功能并不会检查正文中的内容，所以使用者在使用盲评选项生成论文之后仍要做仔细检查！
	
  * TTF和OTF有什么区别？
  
    TTF(TrueType Font)是苹果最早推出的字体方案，后来Apple把TrueType授权给了微软。微软后来为了打破Apple的垄断，又和Adobe联合开发了更加先进的OTF方案。因此，Adobe一直使用的是OTF方案。而因为微软已经TTF字体上花了重本，因此微软的字体有很多依然还是一直沿用下来的TTF。这也是为什么Windows下的字体大多是以ttf为后缀，而Adobe的字体大多是以otf为后缀。
	
  * 要编译这份模板需要什么软件？
  
    需要你的电脑配置好LaTeX相关宏包。Windows下推荐安装MikTeX，CTeX或者TeXLive 2011，Ubuntu下推荐安装TeXLive 2011。
	
  * 编译时提示字体缺失
  
    请确保你的系统中带有编译这份文档所需要的字体：
	
    * 如果使用TTF字体方案，请确保c:/windows/fonts/目录下有以下几个文件：simkai.ttf、simhei.ttf、SIMLI.TTF、simsun.ttc、SIMYOU.TTF、simfang.ttf，如果没有就到周围的同学里拷一份。然后，如果你使用的是Windows 7或者Windows Vista，或者拷贝的字体来自Windows 7或Windows Vista，请在thesis.tex文件里的模板选项中添加[[vista]]选项。
    * 如果使用OTF字体方案，请确保c:/windows/fonts/目录下有四个"Adobe"开头的字体。如果没有，请到 [这个链接](http://ishare.iask.sina.com.cn/f/23186570.html) 下载。
    * Linux(Ubuntu)下的具体步骤请参见附带的readme文件。
	
  * 文献库打开是乱码？
  
      推荐使用JabRef来编辑Ref目录下的refs.bib文献库。可以解决中文乱码问题。使用方法：首先打开JabRef，然后打开论文模板的ref文件夹里的那个文献数据库refs.bib。每次要引用文献时，就在Google Scholar上搜索这个文献，Google Scholar的结果可以包含这篇文献的bib的下载地址（在google scholar的preference中选中显示bibtex import），然后可以直接下载下来这个bib，然后在JabRef里import进来（Ctrl+i），保存一下，然后在要引用的地方加一句 `\cite{文献Bibtexkey}` 或者 `\upcite{文献Bibtexkey}` ，然后bibtex一次, xelatex两次即可。
