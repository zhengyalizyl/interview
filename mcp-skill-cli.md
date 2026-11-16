# MCP、SKILL、CLI三者的核心区别是什么？在真实智能体项目中如何选型与组合?
1. 本质差异：MCP是基于JSON-RPC的开放协议，由Host-Client-Server三方协作，负责工具发现与上下文交换；Skill是YAML元数据加Markdown指令的目录，模型读取后遵循其工作方法，没有统一的函数入参Schema；CLI是具体程序的可执行入口，通过子进程调用，依赖退出码与稳定输出
2. 解决的问题不同：MCP解决统一接入，Skill解决流程复用，cli解决成熟程序的确定性执行
3. 选型判断：需要跨宿主发现或远程统一接入选MCP；需要沉淀可复用工作方法与按需资料选Skill;需要复用本地成熟程度选CLI
4. 组合关系：Skill可以指导MCP/CLI的使用，CLI可以包装为MCP Tool,MCP server内部也可以调用CLI，三者不互斥

# MCP的STDIO与Streamable HTPP两种Transport有何差异？Bearer方案中401和403分别代表什么、scope起什么作用?
1. 通信机制:STDIO通过本地进程的标准输入/输出交换信息，无网络端口、低延迟，适合同机调用；streamable Http通过独立端口服务的http请求/响应通信，支持远程与多客户端，部分响应可能使用SSE
2. 401:认证失败，即令牌缺失或无效，响应头WWW-Authenticate带invalid_token
3. 403:认证通过但授权不足，即令牌有效单缺少所需scope，错误为insufficient_scope
4. scope的作用：令牌携带的权限集合，服务端在mcp路由前校验其是否包含目标操作（如calculator:excute）,实现最小授权；scope与参数schema、annotation解决的是不同层面的问题

# 描述一个tool从server注册到被模型成功调用的完整链路，tools/list与tools/call各承担什么职责?
1. 注册:server通过registerTool注册名称、描述、zod输入/输出schema、annotation与处理函数
2. 发现：Client调用tool/list获取工具契约，宿主把名称、描述与json schema转换户提供给模型
3. 决策与调用：模型依据描述选择工具并生成tool_call，Client通过tools/call携带名称与参数发起请求
4. 执行与回转：服务端完成schema校验与业务执行，返回content与structuredContent；在agent中该结果成为toolMessage,模型据此继续调用或给出最终回答
5. 职责划分：tool/list负责发现与契约交换，tools/call负责实际执行；错误分为协议参数错误与业务级isError两类


# agent 调用cli时为什么用参数数组加execFile而非拼接shell字符串？规避了哪些风险，还需要哪些配套约束？
1. shell注入风险：拼接字符串会经过shell解释，参数中的分号、管道、反引号、$()等可能被当作额外命令执行、不放开任意shell，从根本上切断注入路径
2. execFile方案：可执行文件与参数数组分离、不经过shell，参数只作为argv原样传递，且固定可执行文件、不放开任意shell，从根本上切断注入路径
3. 配套约束：参数数量上限、退出码检查、超时强制终止、maxBuffer缓冲区上限、ENOENT等错误回灌模型、输出路径拒绝覆盖与扩展名校验
4. 工程收益：权限最小化、行为可审计、失败可诊断。符合生产环境对智能体执行动作的安全要求
