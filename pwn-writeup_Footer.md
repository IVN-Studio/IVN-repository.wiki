### **课题名称：基于 Raft 算法的分布式键值存储系统（Java实现）**

#### **一、 项目总览**

本项目旨在使用 Java 语言，从零开始实现 Raft 分布式共识算法，并在此基础上构建一个强一致性的分布式键值存储服务。该项目不依赖于任何现有的 Raft 实现库（如 Apache Ratis），旨在深入理解算法本质。

#### **二、 技术栈选型建议**

*   **语言**： **Java 11+** (充分利用 `CompletableFuture`, `var` 等现代特性)
*   **网络通信**：
    *   **首选：gRPC** - 提供高效的 HTTP/2 通信和强大的 IDL（接口定义语言）支持，能自动生成客户端和服务端代码，大大简化 RPC 开发。
    *   **备选：Netty** - 更底层，提供极高的灵活性和性能，但需要自己定义和解析消息协议。
*   **并发控制**： `synchronized`, `ReentrantLock`, `Atomic*` 类（如 `AtomicInteger`），以及 `ExecutorService` 线程池。
*   **持久化存储**：
    *   使用 **LevelDB** 或 **RocksDB** (通过 `org.rocksdb.RocksDB`) 来持久化 Raft 日志和状态。它们是嵌入式 KV 存储，性能极高，非常适合此场景。
    *   **简化方案**：将日志序列化后直接写入文件，使用 `RandomAccessFile` 进行管理。
*   **构建工具**： **Maven** 或 **Gradle**
*   **测试**： **JUnit** 进行单元测试，可能需要用到 **TestContainers** 进行集成测试（模拟多个节点）。

#### **三、 系统架构与模块设计**

建议将系统分为以下清晰的核心模块：

1.  **Raft Core Module**：
    *   **职责**： 纯粹实现 Raft 算法逻辑（状态机、RPC 处理、超时计时器等）。
    *   **核心类**：
        *   `RaftNode`: 主类，维护节点状态（`role`, `currentTerm`, `votedFor`, `log[]`, `commitIndex` 等）。
        *   `RaftState`: 定义持久化和非持久化状态。
        *   `RpcClient`: 用于向其他节点发送 `RequestVote` 和 `AppendEntries` 请求。
        *   `RpcServer`: 用于接收并处理来自其他节点的 RPC 请求。
        *   `ElectionTimer`: 一个独立的线程，管理选举超时。
        *   `HeartbeatTimer`: (可选) 领导者用于管理心跳发送的定时器。

2.  **Communication Module**：
    *   **职责**： 基于 gRPC 或 Netty，实现节点间的网络通信。定义 RPC 的请求和响应体（Protobuf 格式如果使用 gRPC）。

3.  **Storage Module**：
    *   **职责**： 封装对 Raft 日志和元数据（当前任期、投票记录）的持久化操作。
    *   **核心接口**： `LogStorage` (提供 `appendEntry`, `getEntry`, `deleteRange` 等方法) 和 `MetaStorage`。

4.  **KV Service Module**：
    *   **职责**： 建立在 Raft 核心之上的业务层。将客户端的 `PUT`/`GET` 请求转化为 Raft 日志条目。
    *   **核心类**：
        *   `DistributedKVStore`: 对外提供服务的接口。
        *   `KVStateMachine`: 实现状态机接口，在 Raft 提交（commit）日志后，应用日志中的命令到内存的 `HashMap` 中。

5.  **Client Module**：
    *   **职责**： 提供一个简单的客户端（CLI 或 HTTP Server）来与集群交互。
    *   **关键点**： 客户端需要能够发现集群的当前领导者（通常通过重试和转发机制）。

#### **四、 实现里程碑（分期计划）**

**Phase 1: 搭建基础框架和RPC通信（2-3周）**
1.  搭建 Maven/Gradle 项目结构，引入 gRPC 等依赖。
2.  使用 Protobuf 定义 `RequestVoteRpc` 和 `AppendEntriesRpc` 的消息格式。
3.  实现基础的 `RpcService` 和 `RpcClient`，能够完成节点间的通信。

**Phase 2: 实现Raft算法核心（3-4周）**
1.  实现 `RaftNode` 的核心状态和角色（Follower, Candidate, Leader）转换。
2.  **实现领导者选举逻辑**：编写 `ElectionTimer`，实现 `RequestVoteRpc` 的请求和响应处理。
3.  **实现日志复制逻辑**：编写 `HeartbeatTimer`，实现 `AppendEntriesRpc` 的请求和响应处理（包括心跳和日志复制）。
4.  实现简单的内存日志存储。

**Phase 3: 实现持久化和KV存储（2周）**
1.  将日志和元数据的存储改为基于 LevelDB/RocksDB 或文件。
2.  创建 `KVStateMachine`，将已提交的 Raft 日志应用到内存的 KV 数据库中。
3.  提供基本的 `get(key)` 和 `put(key, value)` API。`put` 操作需要先通过 Raft 共识。

**Phase 4: 测试、故障模拟与优化（2-3周）**
1.  编写测试，验证无故障情况下的正确性。
2.  **模拟故障**：通过手动关闭节点、使用代码设置网络延迟或丢包，测试：
    *   领导者宕机后的重新选举。
    *   网络分区后的可用性和一致性（脑裂问题）。
    *   节点重启后的日志恢复。
3.  **(可选)性能优化**：实现日志压缩（Log Compaction）/快照（Snapshot）机制，防止日志无限增长。

#### **无、 预期成果**

1.  一个可运行的、包含 3 个节点的分布式 KV 存储集群。
2.  可以通过客户端进行基本的 `put` 和 `get` 操作。
3.  能够演示集群在节点宕机后自动恢复选举和继续服务的能力。
4.  完整的源代码、详细的文档（README.md，包含架构图、部署说明）和测试报告。