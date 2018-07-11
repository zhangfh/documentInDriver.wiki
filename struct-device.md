/**
 * struct device -基本设备结构体
 * @parent:设备的父设备，设备之间是联系到一起的。大部分情况下，父设备会是一个
			总线或者主机控制器，如果父设备是空，此设备就是顶端设备，通常情况
			下这是你不想要的情况
 * @p:存储了关于设备的驱动核心部分的私有数据，详细内容可查看device_private
 * @kobj: 一种最高等级的抽象类，用于派生其他类别
 * @init_name:	设备初始化的名称
 * @type:	设备类型，它定义了设备类型并且传递了典型特有信息
 * @mutex:	用于同步驱动用的自旋锁
 * @bus:	设备所在总线类型
 * @driver:	哪种设备分配给它了
 * @platform_data: 针对设备的平台数据；
					例如：对于定制板上面的设备，像典型的嵌入式和SOC硬件，
					linux惊颤使用platform_data去指定特定的扳级数据结构去
					描述设备和连线方式。那样可以包含什么端口可用，芯片的变量
					，哪个GPIO引脚工作于复用功能，等等。这样就减少了BSP并且
					最小化使用关于特定板级的驱动的 #ifdefs
 * @power: 用于设备电压管理，更多信息查看Documentation/power/devices.txt
 * @pm_domain:	系统挂起，休眠，重启期间，提供执行的回调函数。
 * @numa_node:	NUMA node this device is close to.
 * @dma_mask:	Dma mask (if dma'ble device).
 * @dma_mask:	DMA屏蔽码
 * @coherent_dma_mask: 像dma_mask，但是开辟像在64位地址连续分配不是所有硬件都支持
					  这是利用它开辟连续内存
 * @dma_parms:	一个低等级的驱动可以用它去告诉IO内存管理模块关于段的限制
 * @dma_pools:	DMA池
 * @dma_mem:	内部连续内存覆盖
 * @archdata:	用于特定架构
 * @of_node:	连接设备树节点
 * @devt:	用于创建sysfs的dev目录
 * @id:		设备实例
 * @devres_lock: 用于保护设备资源的自旋锁
 * @devres_head: 设备的资源链表
 * @knode_class: 这个节点用于添加设备到类链表
 * @class:	设备类
 * @groups:	可选的属性群
 * @release: 用于回调释放设备。它必须被相应的设备分配器调用（例如，发现设备的总线驱动）
 * LINUX 系统中的人设设备都被设备结构体实例画，设备结构体包换设备模块的信息，在
 子系统中，情况有所不同。一个设备被裸设备结构体代表的情况是非常少见的。由此，像kobject
 这种结构体，经常嵌入到更高等级的能代表设备的结构体。
 */
struct device {
	struct device		*parent;
 
	struct device_private	*p;
 
	struct kobject kobj;
	const char		*init_name; /* initial name of the device */
	const struct device_type *type;
 
	struct mutex		mutex;	/* mutex to synchronize calls to
					 * its driver.
					 */
 
	struct bus_type	*bus;		/* type of bus device is on */
	struct device_driver *driver;	/* which driver has allocated this
					   device */
	void		*platform_data;	/* Platform specific data, device
					   core doesn't touch it */
	struct dev_pm_info	power;
	struct dev_pm_domain	*pm_domain;
 
#ifdef CONFIG_NUMA
	int		numa_node;	/* NUMA node this device is close to */
#endif
	u64		*dma_mask;	/* dma mask (if dma'able device) */
	u64		coherent_dma_mask;/* Like dma_mask, but for
					     alloc_coherent mappings as
					     not all hardware supports
					     64 bit addresses for consistent
					     allocations such descriptors. */
 
	struct device_dma_parameters *dma_parms;
 
	struct list_head	dma_pools;	/* dma pools (if dma'ble) */
 
	struct dma_coherent_mem	*dma_mem; /* internal for coherent mem
					     override */
#ifdef CONFIG_CMA
	struct cma *cma_area;		/* contiguous memory area for dma
					   allocations */
#endif
	/* arch specific additions */
	struct dev_archdata	archdata;
 
	struct device_node	*of_node; /* associated device tree node */
 
	dev_t			devt;	/* dev_t, creates the sysfs "dev" */
	u32			id;	/* device instance */
 
	spinlock_t		devres_lock;
	struct list_head	devres_head;
 
	struct klist_node	knode_class;
	struct class		*class;
	const struct attribute_group **groups;	/* optional groups */
 
	void	(*release)(struct device *dev);
}