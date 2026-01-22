#  0 概要

这边文章 主要是说明 

1 handler remote 是个什么东西

2 是什么样的机制 让pitaya 能成功地加载handler 并可以接受网络请求

3 上层项目是怎么包装了一层自动加载handler remote的方法
   
【避免去直接 Register】

第一个问题先跳过吧

第二个问题 我们可以知道

handler 和 remote 都是 component

但是他们生效 是通过 包装成service 并且通过反射 解开每一个方法

然后塞进了 pool里面【等待网络消息的呼唤】
 
AI给出了比较 专业的说法

handler 和 remote 本质上都是 component

它们真正“生效”不是因为 struct 存在，而是因为：

被包装成 Service

通过反射解析出所有合法的方法（handlers / remotes）

把这些方法注册进 pool

网络消息到来时，由 router / rpc 调度到 pool 中的函数执行


# 1 具体解析
拿 BigMapBattleHandler 举例

````markdown
// MapHandler 地图处理器
type BigMapBattleHandler struct {
	component.Base
	app        pitaya.Pitaya
	mapService *service.MapService
}
````

其实 mapService  在这里不不必要的 暂时不管

# 1 init

````markdown
// init 函数：注册 Handler 到全局注册表
func init() {
	Register("BigMapBattleHandler", func(app pitaya.Pitaya, sf *service.ServiceFactory, rf *repository.RepositoryFactory) {
		handler := NewBattleHandler(app, sf.Map())
		app.Register(handler,
			component.WithName("bigmapbattle"),
			component.WithNameFunc(strings.ToLower),
		)
		logrus.Infof("BigMapBattleHandler 已注册到 Pitaya")
	})
}
````

这个init是包加载过程的钩子：

具体的解释是

只要 handler 包被 import，就会触发init钩子

PS：
Go 的包初始化流程（语言层保证）

Go 的规则是：

先初始化依赖包

再初始化当前包

顺序执行当前包内的所有 init()

也就是会执行

````markdown
func init() {
	Register("BigMapBattleHandler", func(app pitaya.Pitaya, sf *service.ServiceFactory, rf *repository.RepositoryFactory) {
		handler := NewBattleHandler(app, sf.Map())
		app.Register(handler,
			component.WithName("bigmapbattle"),
			component.WithNameFunc(strings.ToLower),
		)
		logrus.Infof("BigMapBattleHandler 已注册到 Pitaya")
	})
}
````

此时并没有注册到 Pitaya 只是 往 handlerRegistry 里塞了一个“延迟执行的注册函数”


````markdown
func Register(name string, registerFunc HandlerRegisterFunc) {
	handlerRegistry.Register(name, func(ctx *handlerContext) {
		registerFunc(ctx.app, ctx.serviceFactory, ctx.repoFactory)
	})
}
````

# 2

handlerRegistry  是什么？




# 3

handler 本身嵌入了 component.Base

所以我们可以说 handler 是一种 component

我们研究一下 component_test.go

可以知道 app 本身有两种component 一种叫 handler 一种叫 remote

这个和pomelo的思想是一致的

研究这个代码

````markdown
func TestRegister(t *testing.T) {
	config := config.NewDefaultPitayaConfig()
	app := NewDefaultApp(true, "testtype", Cluster, map[string]string{}, *config).(*App)
	b := &component.Base{}
	app.Register(b)
	assert.Equal(t, 1, len(app.handlerComp))
	assert.Equal(t, regComp{b, nil}, app.handlerComp[0])
}

func TestRegisterRemote(t *testing.T) {
	config := config.NewDefaultPitayaConfig()
	app := NewDefaultApp(true, "testtype", Cluster, map[string]string{}, *config).(*App)
	before := app.remoteComp
	b := &component.Base{}
	app.RegisterRemote(b)
	assert.Equal(t, len(before)+1, len(app.remoteComp))
	assert.Equal(t, regComp{b, nil}, app.remoteComp[len(before)])
}

func TestStartupComponents(t *testing.T) {
	app := NewDefaultApp(true, "testtype", Standalone, map[string]string{}, *config.NewDefaultPitayaConfig()).(*App)

	app.Register(&MyComp{})
	app.RegisterRemote(&MyComp{})
	app.startupComponents()
	assert.Equal(t, true, app.handlerComp[0].comp.(*MyComp).running)
}

func TestShutdownComponents(t *testing.T) {
	app := NewDefaultApp(true, "testtype", Standalone, map[string]string{}, *config.NewDefaultPitayaConfig()).(*App)

	app.Register(&MyComp{})
	app.RegisterRemote(&MyComp{})
	app.startupComponents()

	app.shutdownComponents()
	assert.Equal(t, false, app.handlerComp[0].comp.(*MyComp).running)
}

````

可以知道 Register RegisterRemote 就是把 handler 和 remote 这样的com 注册到app里

也就是说 append 到 app.handlerComp app.remoteComp 

关于这个的底层实现 其实可以多插一句

````markdown
// Register register a component with options
func (app *App) Register(c component.Component, options ...component.Option) {
	app.handlerComp = append(app.handlerComp, regComp{c, options})
}

// RegisterRemote register a remote component with options
func (app *App) RegisterRemote(c component.Component, options ...component.Option) {
	app.remoteComp = append(app.remoteComp, regComp{c, options})
}
````

为什么要接住 append的返回值？
因为append的注释都说了

````markdown
// The append built-in function appends elements to the end of a slice. If
// it has sufficient capacity, the destination is resliced to accommodate the
// new elements. If it does not, a new underlying array will be allocated.
// Append returns the updated slice. It is therefore necessary to store the
// result of append, often in the variable holding the slice itself:
//
//	slice = append(slice, elem1, elem2)
//	slice = append(slice, anotherSlice...)
//
// As a special case, it is legal to append a string to a byte slice, like this:
//
//	slice = append([]byte("hello "), "world"...)
````
因为底层的数组可能会被偷偷替换  或者说因为要扩容

至于append string... 嗯  这里先不展开了 之后另外单独说

回到Register RegisterRemote

原则上 同一个com 可以同时注册为 handler 和 remote

【但是我们上层应该不会允许这么做 因为这样会比较恶心】

【除非。。。。 好吧】



看看startupComponents

````markdown
func (app *App) startupComponents() {
	// handler component initialize hooks
	for _, c := range app.handlerComp {
		c.comp.Init()
	}

	// handler component after initialize hooks
	for _, c := range app.handlerComp {
		c.comp.AfterInit()
	}

	// remote component initialize hooks
	for _, c := range app.remoteComp {
		c.comp.Init()
	}

	// remote component after initialize hooks
	for _, c := range app.remoteComp {
		c.comp.AfterInit()
	}

	// register all components
	for _, c := range app.handlerComp {
		if err := app.handlerService.Register(c.comp, c.opts); err != nil {
			logger.Log.Errorf("Failed to register handler: %s", err.Error())
		}
	}

	// register all remote components
	for _, c := range app.remoteComp {
		if app.remoteService == nil {
			logger.Log.Warn("registered a remote component but remoteService is not running! skipping...")
		} else {
			if err := app.remoteService.Register(c.comp, c.opts); err != nil {
				logger.Log.Errorf("Failed to register remote: %s", err.Error())
			}
		}
	}

	app.handlerService.DumpServices()
	if app.remoteService != nil {
		app.remoteService.DumpServices()
	}
}
````

可见 handler 和 remote 实际上也会视作

HandlerService 和 RemoteService的  嗯 可以说 成员或者子策略吧

我们可以先看 HandlerService 
		services         map[string]*component.Service // all registered service


````markdown
// Register registers components
func (h *HandlerService) Register(comp component.Component, opts []component.Option) error {
	s := component.NewService(comp, opts)

	if _, ok := h.services[s.Name]; ok {
		return fmt.Errorf("handler: service already defined: %s", s.Name)
	}

	if err := s.ExtractHandler(); err != nil {
		return err
	}

	// register all handlers
	h.services[s.Name] = s
	for name, handler := range s.Handlers {
		h.handlerPool.Register(s.Name, name, handler)
	}
	return nil
}
````
也就是说 实际上 会包装一个 service 把comp 放进去之后

通过ExtractHandler 把 方法都抽出来 

要具体阅读 ExtractHandler  首先要看 

````markdown
// NewService creates a new service
func NewService(comp Component, opts []Option) *Service {
	s := &Service{
		Type:     reflect.TypeOf(comp),
		Receiver: reflect.ValueOf(comp),
	}

	// apply options
	for i := range opts {
		opt := opts[i]
		opt(&s.Options)
	}
	if name := s.Options.name; name != "" {
		s.Name = name
	} else {
		s.Name = reflect.Indirect(s.Receiver).Type().Name()
	}

	return s
}
````

首先看 Service 的 Type和 Receiver

具体解释一下什么叫 type 和 receiver

comp := &ChatHandler{}
reflect.TypeOf(comp) // *main.ChatHandler

可见 得到的就是 类名 【当然 在go里这么说政治不正确了】

reflect.ValueOf(comp)

得到的是 真实的实例

用来：

调用方法

作为 method 的 receiver（接收者）

reflect.ValueOf(comp).MethodByName("Join").Call(...)

emmmmmm

````markdown
// TypeOf returns the reflection [Type] that represents the dynamic type of i.
// If i is a nil interface value, TypeOf returns nil.
func TypeOf(i any) Type {
	return toType(abi.TypeOf(i))
}



// ValueOf returns a new Value initialized to the concrete value
// stored in the interface i. ValueOf(nil) returns the zero Value.
func ValueOf(i any) Value {
	if i == nil {
		return Value{}
	}
	return unpackEface(i)
}

````
多说两句话

reflect.Value 不是“值”，而是：
````markdown
type Value struct {
	ptr unsafe.Pointer
	typ *rtype
	flag flag
}
````
所以实际上是一个指向原对象的指针

以及 元数据 或者说 type 和flag

关于反射的讨论 （包括这个翻译 先到此为止 不然会无穷无尽了）







