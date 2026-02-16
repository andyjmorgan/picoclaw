# PicoClaw Message Loop

```mermaid
flowchart TD
    subgraph Channels["Channels (Telegram, Discord, Slack, ...)"]
        TG[Telegram]
        DC[Discord]
        SL[Slack]
        OT[Other Channels]
    end

    subgraph Bus["MessageBus (bus.go)"]
        IB["inbound chan\n(buffer: 100)"]
        OB["outbound chan\n(buffer: 100)"]
    end

    subgraph MainLoop["AgentLoop.Run() — loop.go:152-192"]
        CONSUME["ConsumeInbound(ctx)\nBlocks until message arrives"]
        ROUTE{"msg.Channel\n== 'system'?"}
        SYSMSG["processSystemMessage()\nloop.go:278-328\nRoute async task results"]
        PROCESS["processMessage()\nloop.go:245-276"]
    end

    subgraph RunAgent["runAgentLoop() — loop.go:332-408"]
        RECORD["Record last active channel\nfor heartbeat"]
        TOOLCTX["Update tool contexts\n(channel, chatID)"]
        LOAD["Load session history\n& summary"]
        BUILD["ContextBuilder.BuildMessages()\nSystem prompt + summary +\nhistory + user message"]
        SAVE_USER["Save user message\nto session"]
        LLM_LOOP["runLLMIteration()"]
        HANDLE_EMPTY{"Response\nempty?"}
        DEFAULT["Use default response"]
        SAVE_ASST["Save assistant message\nto session"]
        SUMMARIZE{"History > 20 msgs\nor > 75% context?"}
        SUMMARIZE_GO["Summarize session\n(goroutine)"]
    end

    subgraph LLMLoop["runLLMIteration() — loop.go:412-569"]
        ITER_START["iteration++\n(max: 20)"]
        BUILD_TOOLS["Build tool definitions\nfrom ToolRegistry"]
        CALL_LLM["provider.Chat()\nmessages + tools → LLM"]
        CHECK_TOOLS{"Response has\ntool calls?"}
        DONE["Return finalContent\n& iteration count"]

        subgraph ToolExec["Tool Execution Loop"]
            ASST_MSG["Append assistant message\nwith tool calls to history"]
            FOR_EACH["For each tool call"]
            EXECUTE["registry.ExecuteWithContext()\ntools/registry.go"]
            FOR_USER{"ForUser content\n& not Silent?"}
            SEND_PARTIAL["Send partial result\nto user immediately"]
            APPEND["Append tool result\n(ForLLM) to messages"]
            SAVE_TOOL["Save tool result\nto session"]
        end
    end

    subgraph Response["Response Delivery"]
        DUP_CHECK{"MessageTool\nalready sent\nresponse?"}
        PUBLISH["PublishOutbound()\nChannel + ChatID + Content"]
        SKIP["Skip\n(avoid duplicate)"]
    end

    subgraph Async["Async Subagent (spawn tool)"]
        SPAWN["SpawnTool.Execute()"]
        GOROUTINE["Goroutine: RunToolLoop\nwith own ToolRegistry"]
        SYS_PUBLISH["PublishInbound()\nchannel='system'"]
    end

    subgraph Heartbeat["HeartbeatService"]
        HB_TICK["Tick every N minutes"]
        HB_READ["Read HEARTBEAT.md"]
        HB_PROCESS["ProcessHeartbeat()\nloop.go:232-243\n(NoHistory=true)"]
    end

    %% Channel → Bus → Main Loop
    TG & DC & SL & OT -->|"HandleMessage()\nPublishInbound()"| IB
    IB --> CONSUME
    CONSUME --> ROUTE

    %% Routing
    ROUTE -->|YES| SYSMSG
    ROUTE -->|NO| PROCESS
    PROCESS --> RECORD

    %% runAgentLoop flow
    RECORD --> TOOLCTX
    TOOLCTX --> LOAD
    LOAD --> BUILD
    BUILD --> SAVE_USER
    SAVE_USER --> LLM_LOOP
    LLM_LOOP --> HANDLE_EMPTY
    HANDLE_EMPTY -->|YES| DEFAULT
    HANDLE_EMPTY -->|NO| SAVE_ASST
    DEFAULT --> SAVE_ASST
    SAVE_ASST --> SUMMARIZE
    SUMMARIZE -->|YES| SUMMARIZE_GO
    SUMMARIZE -->|NO| DUP_CHECK

    SUMMARIZE_GO --> DUP_CHECK

    %% LLM Iteration loop
    LLM_LOOP -.-> ITER_START
    ITER_START --> BUILD_TOOLS
    BUILD_TOOLS --> CALL_LLM
    CALL_LLM --> CHECK_TOOLS
    CHECK_TOOLS -->|"NO — final answer"| DONE
    CHECK_TOOLS -->|YES| ASST_MSG
    ASST_MSG --> FOR_EACH
    FOR_EACH --> EXECUTE
    EXECUTE --> FOR_USER
    FOR_USER -->|YES| SEND_PARTIAL
    FOR_USER -->|NO| APPEND
    SEND_PARTIAL --> APPEND
    APPEND --> SAVE_TOOL
    SAVE_TOOL -->|"Next tool call"| FOR_EACH
    SAVE_TOOL -->|"All tools done"| ITER_START

    %% Response delivery
    DUP_CHECK -->|"Already sent"| SKIP
    DUP_CHECK -->|"Not sent"| PUBLISH
    PUBLISH --> OB
    OB -->|"SubscribeOutbound()"| Channels

    %% Async subagent path
    EXECUTE -.->|"spawn tool"| SPAWN
    SPAWN --> GOROUTINE
    GOROUTINE -->|"On completion"| SYS_PUBLISH
    SYS_PUBLISH --> IB

    %% System message routes back
    SYSMSG -.->|"Log result\n(subagent uses message tool)"| SKIP

    %% Heartbeat
    HB_TICK --> HB_READ
    HB_READ --> HB_PROCESS
    HB_PROCESS -.->|"Calls runAgentLoop\nwith NoHistory=true"| TOOLCTX

    %% Styling
    classDef busStyle fill:#4a9eff,stroke:#2d7cd6,color:#fff
    classDef loopStyle fill:#ff9f43,stroke:#e17f2e,color:#fff
    classDef toolStyle fill:#26de81,stroke:#1db569,color:#fff
    classDef asyncStyle fill:#a55eea,stroke:#8345c9,color:#fff
    classDef channelStyle fill:#778ca3,stroke:#5a6f82,color:#fff
    classDef decisionStyle fill:#fed330,stroke:#d4ac0d,color:#333

    class IB,OB busStyle
    class CONSUME,ITER_START,BUILD_TOOLS,CALL_LLM,DONE loopStyle
    class EXECUTE,FOR_EACH,ASST_MSG,APPEND,SAVE_TOOL toolStyle
    class SPAWN,GOROUTINE,SYS_PUBLISH asyncStyle
    class TG,DC,SL,OT channelStyle
    class ROUTE,CHECK_TOOLS,FOR_USER,HANDLE_EMPTY,DUP_CHECK,SUMMARIZE decisionStyle
```
