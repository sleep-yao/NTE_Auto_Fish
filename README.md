# NTE_Auto_Fish
异环自动钓鱼
app在app/build/intermediates/apk/debug/app-debug.apk下面可以下载使用

下载源码修改，记得适配android studio的内容修改
1.0 修改编译项内容testOnly，保留此项将导致无法直接安装apk

v1.1 bug:黄色黄昏判断导致一直处在捕鱼流程，修复：使用绿色消失判断
     bug:金色鱼时动画过长，导致下一次捕鱼流程数秒还在按捕鱼键，修复：延长等待时间

v1.2 优化:复用点击指示器悬浮窗，避免反复addView/removeView导致InputChannel泄漏警告(部分情况程序crash)
     优化:检测帧不再每帧创建Bitmap，改为复用像素buffer数组读取扫描行，消除per-frame GC分配
     优化:检测循环复用DetectionResult对象(reusableResult)，zero-allocation per frame
     优化:lastValidResult由对象引用改为基础类型字段，修复复用对象引用别名bug
     优化:debug overlay添加200ms节流，减少WindowManager不必要重绘(减少绘制损耗)
