**本期学习内容来自于: *[莫烦PYTHON](https://morvanzhou.github.io/)***, **由衷感谢老师的Tutorial!!!!**

**内容完全用于个人学习，无商业用途，如有关注，请多多了解 [莫烦PYTHON](https://morvanzhou.github.io/)**. 一位专业的教学up主！

Regular Expression or RegEx, 一种匹配字符的工具
===

在网页爬虫中，我们将会经常运用的一种工具，比如我们要爬取网页中的每一页的标题，做一个开心的标题党， 我们会遇到：

        <title>
           ... I am handsome ...
        </title>

我就能用正则表达式，进行匹配，从而一次性获取成千上万标题信息！

**先看我**
- [简单匹配](#)
- [灵活匹配](#)
- [按类型匹配](#)
- [重复匹配](#)
- [分组](#)
- findall
- replace
- split
- compile