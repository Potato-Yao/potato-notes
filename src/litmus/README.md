# Litmus

这里记录Litmus开发过程中重要的技术和工程实现。

Litmus的目标是提供蚁群式的mc bots，不同bot各自有其职业、记忆、技能等，bots协同工作，帮助玩家进行基地建设、仓库维护等工作。litmus bot的定位类似于coding harness，其只负责实现玩家的想法、帮助玩家游戏，并不具备自进化或精密的内部行为。

Litmus的主体是单个bot控制器和多bot协调引擎，主要实现在位于`litmus-mods`中的`litmus-server`、`litmus-engine`和`litmus-brain`。此外还有一些辅助mod用来丰富游戏效果。

- [minecraft server与engine之间的通信](communication.md)
