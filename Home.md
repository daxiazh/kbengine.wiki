# KBEngine

## 2015-12-27
--------
#### **machine**
1. main.cpp

>  声明了一堆的接入BaseApp、cellApp等的接口定义。是声明在对应的命名空间的

```c++
#undef DEFINE_IN_INTERFACE
#include "baseappmgr/baseappmgr_interface.h"
#define DEFINE_IN_INTERFACE
#include "baseappmgr/baseappmgr_interface.h"

#undef DEFINE_IN_INTERFACE
#include "cellappmgr/cellappmgr_interface.h"
#define DEFINE_IN_INTERFACE
#include "cellappmgr/cellappmgr_interface.h"
...
...

```

> 加载 KBMachine 配置

```c++
inline void loadConfig()
{
	Resmgr::getSingleton().initialize();

	// "../../res/server/kbengine_defs.xml"
	g_kbeSrvConfig.loadConfig("server/kbengine_defs.xml");

  // 覆盖 res/server/kbengine_defs.xml 中的引擎默认配置
	// "../../../assets/res/server/kbengine.xml"
	g_kbeSrvConfig.loadConfig("server/kbengine.xml");
}
```

> 组件进程启动时，传入的参数 --cid 指的是组件的id，必须唯一

> 设置环境变量，还没看懂是为什么？但这里只是设置影响本进程的环境变量
```
template <class SERVER_APP>
int kbeMainT(int argc, char * argv[], COMPONENT_TYPE componentType,
			 int32 extlisteningPort_min = -1, int32 extlisteningPort_max = -1, const char * extlisteningInterface = "",
			 int32 intlisteningPort = 0, const char * intlisteningInterface = "")
{
	setEvns();
    ...
    ...
}
```

