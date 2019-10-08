# A damn simple classic paxos demo

单进程python程序, 实现一个paxos instance的写入和读取

- 5个Acceptor 线程

  每个线程使用2 个 `Queue.Queue` 进行和Proposer的双向通信,
  一个收request, 一个发response, 用来模拟类似阻塞的socket的实现.

  只需要在内存中存储信息, 模拟paxos中依赖的可靠磁盘存储.

- 3个Proposer 线程

  启动后各自尝试使用paxos写入一个值(例如分别是0, 1, 2).

  > Proposer 可能需要几轮paxos才能达成一致,
  > 达成一致后可能写入的不是自己想要的值.

  Proposer 写入结束后读取写入的值, 打印出来.
  3个Proposer应该打印出一样的值.

- 设计消息结构

  以满足paxos的正确性要求, 例如round number(ballot number)单调唯一等.

  传输时为了简化直接把`dict`或`tuple`扔`Queue`里.

- Proposer的处理逻辑

- 在Proposer发送和接受消息时随机丢弃消息, 模拟请求丢失和应答丢失的情况.

- Acceptor的处理逻辑

- 代码贴基hub供大家review学习
