这是一个用来计算start与stop之间时间长度的一个小工具，内部封装了c++原有的chrono库

# API

开始计时：
```
Timer::start()
```

停止计时：
```
Timer::stop()
```


获取时间：
```
Timer::duration
//实际上Timer::stop()也会返回duration
```