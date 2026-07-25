# NTE_Auto_Fish
异环自动钓鱼
app在app/build/intermediates/apk/debug/app-debug.apk下面可以下载使用

下载源码修改，记得适配android studio的内容修改
1.0 修改编译项内容testOnly，保留此项将导致无法直接安装apk

v1.1 bug:黄色黄昏判断导致一直处在捕鱼流程，修复：使用绿色消失判断
     bug:金色鱼时动画过长，导致下一次捕鱼流程数秒还在按捕鱼键，修复：延长等待时间
