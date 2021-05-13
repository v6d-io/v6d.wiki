Vineyard社区是[开源软件供应链点亮计划 - 暑期2021][1]的成员，我们为开发者提供一下题目：

### 1. Vineyard Go SDK

+ 难度：中
+ 描述：为Vineyard实现Go SDK，需要支持：
  1. 实现Go版本的Vineyard Client，支持与Vineyard Server之间的IPC通信及内存共享
  2. 实现Go版本的Vineyard ObjectMeta、Object以及Object Builder的API设计，支持用户扩展定义自己的数据类型
  3. 与C++、Python支持的基本数据结构对接，，包括：Scalar、Vector、Tensor、DataFrame，并具备与Go生态中事实上标准的Tensor、DataFrame类型定义的包之间的互操作能力。
+ 项目产出要求：发布Go版本的VIneyard SDK包，能够支持任务描述中包括的功能。

### 2. Vineyard Rust SDK

+ 难度：高
+ 描述：为Vineyard实现Rust SDK，需要支持：
  1. 实现Rust版本的Vineyard Client，支持与Vineyard Server之间的IPC通信及内存共享
  2. 实现Rust版本的Vineyard ObjectMeta、Object以及Object Builder的API设计，支持用户扩展定义自己的数据类型
  3. 与C++、Python支持的基本数据结构对接，包括：Scalar、Vector、Tensor、DataFrame，并具备与Rust生态中事实上标准的Tensor、DataFrame类型定义的包之间的互操作能力。
  4. 指出Rust版本的Arrow的数据类型Build成Vineyard Object，并能从对应类型的Vineyard Object构造为Rust Arrow SDK对应的类型
+ 项目产出要求：发布Rust版本的VIneyard SDK包，能够支持任务描述中包括的功能。

### 3. Vineyard C++/Python SDK支持更丰富的数据类型

+ 难度：低
+ 描述：当前Vineyard的C++/Python SDK中不支持String、Date、Timestamp、以及List、Struct等类型，这对一些Python生态中的应用带来了限制。在Vineyard的SDK中支持这些类型有利于使Vineyard适用于更多场景。
+ 项目产出要求：设计如何支持这些数据类型的proposal，与项目maintainer讨论，通过后完成实现，并评估性能。此外，还需要完善的单元测试以及通过用到这些复杂数据类型的应用进行测试。

### 4. Vineyard支持主流机器学习框架

+ 难度：中
+ 描述：改进Vineyard与机器学习框架Tensorflow和Pytorch的支持，目前Vineyard与机器学习框架中共享Tensor、DataFrame需要通过numpy和pandas，对用户并不友好。通过与深度学习框架的更深度绑定，使得Vineyard中的Object能够更容易地被加载为框架对应的DataLoader或者DataSet，能够使Vineyard与机器学习框架之间的互操作更加自然。
+ 项目产出要求：Tensorflow和Pytorch框架中无缝支持Vineyard Object的DataLoader或DataSet。

### 5. Vineyard Allocator的改进

+ 难度：高
+ 描述：当前Vineyard使用Jemalloc实现了一个可以让用户通过malloc/free直接使用共享内存的allocator，这一机制简化了新的计算引擎和大数据应用适配Vineyard的难度。现有实现方式限制了Jemalloc本身的scalability，使得性能退化。因此，需要对当前Allocator的实现做进一步优化，以达到与原生Jemalloc和glibc的allocator可比的性能指标。
+ 项目产出要求：Vineyard中Allocator的实现得到改善，并通过allocator的benchmark suite来验证效果。

### 6. Vineyard 命令行工具：`vineyard-ctl`

+ 难度：中
+ 描述：在现有的vineyard-cli的基础上，设计和开发更完善的命令行工具 vineyard-ctl，需要包括如下能力：
  1. 对Vineyard中Object的删、查
  2. 发起对Object的迁移
  3. 对部署的系统的监控，包括内存占用等等
  4. 挑战性任务：对节点的scaling
+ 项目产出要求：完成命令行工具 vineyard-ctl，支持上述功能

### 7. Vineyard与监控工具Prometheus的集成

+ 难度：中
+ 描述：Prometheus是Kubernetes生态中系统监控方面事实上的标准工具，与Prometheus集成可以更好地提升用户体验，方便用户运维Vineyard集群。
+ 项目产出要求：Vineyard适配Prometheus，能够在Prometheus中查看Vineyard集群的：
  1. 每个Vineyard Server实例的共享内存的使用水位
  2. 集群中的Object总数，不同类型的Object数等metrics
  3. 并发连接数，不同类型的请求计数及频率
  4. Tracing：分析和记录花费时间较长的请求
  5. Etcd Tracing：分析和记录Vineyard Server与Etcd的交互中花费时间较长的部分


[1]: https://summer.iscas.ac.cn/#/homepage?lang=chi