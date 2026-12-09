# Python的asyncio协程模型与Node.js的Promise、事件循环有什么对应关系?在async函数中直接调用time.sleep会有什么问题？如何处理?
1. 对应关系: 调用async函数得到协程对象，语义上类似promise，但协程创建后不会立即执行需要await、create_task等调度入口；asyncio.gather对应promise.all,用于并发等待一组任务；两者都基于单线程事件循环，适合I/O并发场景
2. 阻塞问题:time.sleep是同步阻塞调用，会阻塞整个事件循环，期间其他协程无法执行，表现为阻塞操作完成前心跳任务没有执行机会
3. 处理方式：异步等待改用asyncio.sleep；必须使用阻塞库时，用asyncio.to_thread卸载到工作线程;CPU密集型计算考虑多线程，阻塞I/O用线程，异步I/O用协程
4. 注意：取消对to_thread的等待，并不代表已经运行的底层线程会被强制终止

# langchain中调用bind_tools之后，工具会被自动执行吗？请描述一次完成的工具调用流程，以及手写agent循环中消息是如何回填的。
1. 职责分离：bind_tools 只是把工具接口和参数 Schema 暴露给模型，模型返回的是 tool_calls 调用请求，工具不会自动执行，执行器需要自行运行对应函数。
2. 完整流程：模型返回包含 tool_calls 的 AIMessage，执行器按名称找到工具并传入参数执行，得到携带 tool_call_id 的 ToolMessage，再把 AIMessage 与 ToolMessage 追加到消息历史，再次请求模型，模型基于工具结果生成最终回答。
3. 回填要点：ToolMessage 的 tool_call_id 必须与 AIMessage 中调用的 id 匹配；工具执行失败时回填失败回执，而不是让程序崩溃或把失败当成正常回答。
4. 安全阀:未知工具与最大步数限制会终止循环，避免无限调用和异常工具名导致的失控

# LangGraph 中 State、Node、Edge 分别承担什么职责？checkpointer、thread_id 与 interrupt 如何配合实现人工审批？Checkpoint 与 Store 有什么区别？
1. 核心职责：State 是贯穿全流程的业务状态，由 TypedDict 定义；Node 是执行节点，返回局部状态更新；Edge 决定下一步走向，条件边依据当前状态动态选择分支。
2. 审批流程：编译图时传入 checkpointer，每次调用携带 thread_id 标识执行线程；节点内调用 interrupt 会暂停执行并返回中断载荷；外部用 Command(resume=...) 携带审批结果，在同一 thread_id 上恢复，节点依据布尔结果走批准或拒绝分支。
3. 恢复语义：中断恢复时节点从头执行；InMemorySaver 仅在当前进程内存活，服务重启即失效，磁盘持久化需要 SQLite 等检查点实现。
4. Checkpoint与store：Checkpoint 保存某个线程的执行状态与恢复点；Store 保存跨线程共享的数据，二者定位不同，不能混用。

# 面对一个 AI 应用需求，什么情况下直接使用厂商 SDK，什么情况下使用 LangChain、LangGraph 或 DeepAgents？FastAPI 在其中承担什么角色？
1. 厂商SDK：少量固定请求、需要直接控制协议时使用，代价是消息组织、工具循环与异常处理都要自行实现。
2. langchain：需要标准工具调用循环、模型厂商抽象与结构化输出时使用，提供统一的消息协议与运行接口。
3. LangGraph：流程需要显式状态、条件分支、并行与中断恢复等确定性编排时使用，代价是需要自行设计状态与流程。
4. deepagent与fastapi：复杂长任务需要规划、虚拟文件系统、子代理、Skills、审批与记忆等 Harness 能力时使用 DeepAgents，它是构建在 LangGraph 之上的智能体执行环境；FastAPI 负责把上述能力封装为 HTTP/SSE 服务，处理协议、生命周期与存储边界。
