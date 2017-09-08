## 常用快捷键

|快捷键|介绍|
|----|-----|
|<kbd>Ctrl</kbd>+<kbd>1</kbd>|快速修复（最经典的快捷键,就不用多说了，可以解决很多问题，比如import类、try catch包围等）|
|<kbd>Ctrl</kbd>+<kbd>Y</kbd>|重做（与撤销Ctrl+Z相反）|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>|格式化当前代码|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>|添加类的import导入|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd>|组织类的import导入（既有Ctrl+Shift+M的作用，又可以帮你去除没用的导入，很有用）|
|<kbd>Alt</kbd>+<kbd>/</kbd>|内容辅助（帮你省了多少次键盘敲打，太常用了）|
|<kbd>Ctrl</kbd>+<kbd>D</kbd>|删除当前行或者多行|
|<kbd>Alt</kbd>+<kbd>↓</kbd>|当前行和下面一行交互位置（特别实用,可以省去先剪切,再粘贴了）|
|<kbd>Alt</kbd>+<kbd>↑</kbd>|当前行和上面一行交互位置（同上）|
|<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>↓</kbd>|复制当前行到下一行（复制增加）|
|<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>↑</kbd>|复制当前行到上一行（复制增加）|
|<kbd>Shift</kbd>+<kbd>Enter</kbd>|在当前行的下一行插入空行（这时鼠标可以在当前行的任一位置,不一定是最后）|
|<kbd>Ctrl</kbd>+<kbd>/</kbd>|注释当前行,再按则取消注释|

## 选择

|快捷键|介绍|
|----|-----|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>↑</kbd>|选择封装元素|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>←</kbd>|选择上一个元素|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>→</kbd>|选择下一个元素|
|<kbd>Shift</kbd>+<kbd>←</kbd>|从光标处开始往左选择字符|
|<kbd>Shift</kbd>+<kbd>→</kbd>|从光标处开始往右选择字符|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>←</kbd>|选中光标左边的单词|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>→</kbd>|选中光标又边的单词|

## 移动
|快捷键|介绍|
|----|-----|
|<kbd>Ctrl</kbd>+<kbd>←</kbd>|光标移到左边单词的开头，相当于vim的b|
|<kbd>Ctrl</kbd>+<kbd>→</kbd>|光标移到右边单词的末尾，相当于vim的e|

## 搜索
|快捷键|介绍|
|----|-----|
|<kbd>Ctrl</kbd>+<kbd>K</kbd>|参照选中的Word快速定位到下一个（如果没有选中word，则搜索上一次使用搜索的word）|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd>|参照选中的Word快速定位到上一个|
|<kbd>Ctrl</kbd>+<kbd>J</kbd>|正向增量查找（按下Ctrl+J后,你所输入的每个字母编辑器都提供快速匹配定位到某个单词|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd>|反向增量查找（和上条相同,只不过是从后往前查）|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>|列出所有包含字符串的行|
|<kbd>Ctrl</kbd>+<kbd>H</kbd>|打开搜索对话框|
|<kbd>Ctrl</kbd>+<kbd>G</kbd>|工作区中的声明|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>|工作区中的引用|

## 导航
|快捷键|介绍|
|----|-----|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd>|搜索类（包括工程和关联的第三jar包）|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>|搜索工程中的文件|
|<kbd>Ctrl</kbd>+<kbd>E</kbd>|快速显示当前Editer的下拉列表（如果当前页面没有显示的用黑体表示）|
|<kbd>F4</kbd>|打开类型层次结构|
|<kbd>F3</kbd>|跳转到声明处|
|<kbd>Alt</kbd>+<kbd>←</kbd>|前一个编辑的页面|
|<kbd>Alt</kbd>+<kbd>→</kbd>|下一个编辑的页面（当然是针对上面那条来说了）|
|<kbd>Ctrl</kbd>+<kbd>PageUp/PageDown</kbd>|在编辑器中，切换已经打开的文件|

## 调试
|快捷键|介绍|
|----|-----|
|<kbd>F5</kbd>|单步跳入|
|<kbd>F6</kbd>|单步跳过|
|<kbd>F7</kbd>|单步返回|
|<kbd>F8</kbd>|继续|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>|显示变量的值|
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>|在当前行设置或者去掉断点|
|<kbd>Ctrl</kbd>+<kbd>R</kbd>|运行至行(超好用，可以节省好多的断点)|

## 重构（一般重构的快捷键都是Alt+Shift开头）
|快捷键|介绍|
|----|-----|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>|重命名方法名、属性或者变量名 （尤其是变量和类的Rename,比手工方法能节省很多劳动力）|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>|把一段函数内的代码抽取成方法 （这是重构里面最常用的方法之一了）|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>|修改函数结构（比较实用,有N个函数调用了这个方法,修改一次搞定）|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd>|抽取本地变量|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>|把Class中的local变量变为field变量 （比较实用的功能）|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd>|合并变量（可能这样说有点不妥Inline）|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>|移动函数和变量（不怎么常用）|
|<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd>|重构的后悔药（Undo）|

## 其他
|快捷键|介绍|
|----|-----|
|<kbd>Alt</kbd>+<kbd>Enter</kbd>|显示当前选择资源的属性，通常用来查看文件在windows中的实际路径|
|<kbd>Ctrl</kbd>+<kbd>↑</kbd>|文本编辑器|
|<kbd>Ctrl</kbd>+<kbd>↓</kbd>|文本编辑器|
|<kbd>Ctrl</kbd>+<kbd>M</kbd>|最大化当前的Edit或View （再按则反之）|
|<kbd>Ctrl</kbd>+<kbd>O</kbd>|快速显示 OutLine（不开Outline窗口的同学，这个快捷键是必不可少的）|
|<kbd>Ctrl</kbd>+<kbd>T</kbd>|快速显示当前类的继承结构|
|<kbd>Ctrl</kbd>+<kbd>W</kbd>|关闭当前Editer（windows下关闭打开的对话框也是这个，还有qq、旺旺、浏览器等都是）|
|<kbd>Ctrl</kbd>+<kbd>L</kbd>|文本编辑器|
|<kbd>F2</kbd>|显示工具提示描述|










