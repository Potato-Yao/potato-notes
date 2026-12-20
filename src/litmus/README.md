# Litmus

这里记录Litmus开发过程中重要的技术和工程实现。仓库可见`https://github.com/litmusd`。

Litmus的目标是提供蚁群式的mc bots，不同bot各自有其职业、记忆、技能等，bots协同工作，帮助玩家进行基地建设、仓库维护等工作。litmus bot的定位类似于coding harness，其只负责实现玩家的想法、帮助玩家游戏，并不具备自进化或精密的内部行为。

Litmus的主体是单个bot控制器和多bot协调引擎，主要实现在位于`litmus-mods`中的`litmus-server`，以及`litmus-engine`和`litmus-brain`。此外还有一些辅助mod用来丰富游戏效果、改善mc服务器性能。

本项目的核心特点是极其充分的性能优化，在缓存命中、并发控制、网络通信等方面都进行了非常深入的设计和优化。本项目的设计目标是能在有6个AMD R9 9950X物理核、24GB内存的条件下流畅运行有2个玩家和30个bot的1.19.4版本mc服务器。
