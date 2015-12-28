### machine
#### 1. main.cpp

> 组件发现机制: 所有的App(Component)都会实例化Components类,在它里面保存所有其它的组件的操作.在Machine组件中保存了本机注册的所有的组件,如logger组件

```c++
// 描述:  封闭与组件相关的功能
class Components : public Task, public Singleton<Components>
```

> 在Components::process()函数中当 state_==0 时,即第一次执行Components::process()时,除 Machine 组件外其它组件都会自己注册自己到 Machine 组件,以便其它组件发现自己

```c++
bool Components::process()
{
	if(componentType_ == MACHINE_TYPE)
	{
		onFoundAllComponents();
		return false;
	}

	if(state_ == 0)
	{
	      ...
		    ...
			// 向局域网内广播UDP包，提交自己的身份
			Network::BundleBroadcast bhandler(*pNetworkInterface(), nport);

			if(!bhandler.good())
			{
				continue;
			}

			bhandler.newMessage(MachineInterface::onBroadcastInterface);
			MachineInterface::onBroadcastInterfaceArgs24::staticAddToBundle(bhandler, getUserUID(), getUsername(),
				componentType_, componentID_, cidex, g_componentGlobalOrder, g_componentGroupOrder,
				pNetworkInterface()->intaddr().ip, pNetworkInterface()->intaddr().port,
				pNetworkInterface()->extaddr().ip, pNetworkInterface()->extaddr().port, g_kbeSrvConfig.getConfig().externalAddress, getProcessPID(),
				SystemInfo::getSingleton().getCPUPerByPID(), 0.f, (uint32)SystemInfo::getSingleton().getMemUsedByPID(), 0, 0, extraData1_, extraData2_, extraData3_, extraData4_,
				pNetworkInterface()->intaddr().ip, bhandler.epListen().addr().port);

			bhandler.broadcast();
      ...
      ...
```
