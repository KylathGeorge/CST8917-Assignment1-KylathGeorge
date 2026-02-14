# CST8917 \- Serverless Applications

## Name: Kylath Mamman George

## Date: 10th February 2026

## Assignment 1

## Part 1: Paper Summary

### Main Argument

The argument of this paper is that while serverless computing provides autoscaling, and pay-as-you-go platform, the architectural design seems to fail to meet the needs of modern computing. The paper emphasizes that serverless computing has a “one step forward but two steps back” problem. 

### Key Limitations Identified

There are some key limitations mentioned:

* **Execution Time Constraints:** The functions created have limited lifetimes. For example, AWS instances shuts down after 15 minutes, which means functions are ephemeral and developers have to assume state cannot be recovered between old and new invocations  

* **Communication and network limitations:** The network bandwidth for functions is an order of magnitude slower than an SSD and as compute power goes up, the bandwidth required for each function shrinks because multiple functions share the same VM’s bandwidth.

* **The “data shipping” anti pattern:** Since functions have limited lifetime, they cannot cache data, which means they have to ship data, either moving data from storage to the function or the other way around.

* **Limited hardware access:**  One of the limitations mentioned was having no specialized hardware for functions, and uses more of a timeslice of CPU and RAM.

* **Challenges for distributed computing and stateful workloads:** Distributed computing requires data consistency, Functions requires all data to go through storage and implementing distributed and stateful workloads is slow and expensive.

### Proposed Future Directions

The authors proposed a programmable environment for the cloud that uses the following characteristics:

1. Fluid Code and Data Placement: The infrastructure should be able to ship code to data while maintaining logical separation for elasticity.

2. Heterogeneous Hardware Support: Platforms should allow developers to leverage specialized hardware.  

3. Long-Running, Addressable Virtual Agents: To avoid the cost of repeatedly moving data the cloud should support persistent, nameable software agents that can be addressable with performance matching current standard networks.

4. Disorderly Programming: Instead of making programs follow a strict step by step checklist, we should use a model where data moves freely and triggers work whenever it is ready, making it easier to scale and keep information accurate across many machines.

## Part 2: Azure Durable Functions Deep Dive

### Orchestration Model

Azure durable functions use a three function model. The Client functions trigger the process, the orchestrator functions define the workflow logic using procedural code and the activity functions perform the actual tasks\[1\]. With normal functions, they are glued together using triggers such as a file upload or HTML post. With the Orchestration model, the orchestrator manages the execution flow and dependencies within the code \[2\].  This addresses the concerns brought up in the paper regarding lack of coordination and functions making distributed computing difficult since there is no built in way to manage complex task dependencies\[3\].

### State Management

Azure durable functions solves the statelessness problem using event sourcing. When the orchestrator reaches an await point, it saves its execution history to Azure Storage and shuts down. When the task is completed, the orchestrator wakes up and replays the history to restore its local variables and state to where it left off \[2\] \[4\].

This is a counter to the concern mentioned in the paper about the “Data Shipping” anti-pattern. It is argued that because functions are stateless, developers must manually ship the data to storage and back \[3\]. Azure durable functions automates this by allowing developers to write code as if it were stateful while the framework handles the shipping in the background \[5\].

### Execution Timeouts

Normal Azure Functions have timeouts which are usually 5-10 minutes. Orchestrators can run for days, weeks or even months because they sleep during idle periods and do not consume active execution time while waiting\[6\]. Activity functions are still capped to standard timeouts, but the overall workflow is no longer capped.

The workflow not being capped addresses the paper’s concern of not being able to run long running tasks \[3\].

### Communication Between Functions

Orchestrators communicate with the activity functions using an internal Task Hub powered by storage queues and tables \[7\]. When the orchestrator calls an activity, it drops a message in the queue and then the activity picks it up and returns the result through another queue \[8\].

The paper portrays a concern of functions not being able to talk to each other \[3\], and this method address the paper’s concern of Lack of Direct addressability because the Azure Durable Function creates a virtual addressability where the orchestrator knows how to reach and receive data from the activities automatically.

### Parallel Execution(Fan-out/Fan-in)

This pattern allows the orchestrator to launch multiple activity functions in parallel (fan-out) and then wait for all of them to finish before aggregating the results (fan-in) \[9\]. 

The paper concludes that standard functions are a bad fit for distributed computing because aggregating parallel results is difficult. The fan-in capability provides a structured, scalable way to perform the type of distributed aggregation that was claimed as missing from serverless functions.

## Part 3: Critical Evaluation

I think one of the unresolved limitations would be the data shipping anti-pattern. This is because the Azure Durable Functions makes state management easier through event sourcing but this only solves part of the problem with the performance still being an underlying issue. The I/O bottleneck still remains as the orchestrators and activities communicate by serializing data into JSON and shipping it to the Task Hub, and this could be an I/O bottleneck and data intensive workloads still suffer from the latency of moving these payloads over the network.

Another unresolved limitation would be the limited hardware access. The authors argue that serverless computing needs to embrace specialized hardware to support modern AI and data science. Standard Functions usually run on CPU-based hardware. 

My verdict is that the progress made by serverless computing is more of a workaround rather than a fundamental shift in architecture. The authors seem to envision that serverless computing would be truly programmable, but it still relies on workflows that require steps. Currently Azure Durable Functions solves the programmable gap, but does not solve the performance gap such as the latency for the I/O for heavy workloads.

## AI usage

Google Gemini was used to summarize the paper for Part 1\. It was also used to find out what each of the sections meant for Part 2 to make it easier to find the information I needed to complete Part 2 using the paper.

## References

1. <https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=in-process%2Cnodejs-v3%2Cv1-model\&pivots=csharp>  
2. <https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=in-process%2Cnodejs-v3%2Cv1-model\&pivots=csharp>  
3. Hellerstein et al. (2019): Serverless Computing: One Step Forward, Two Steps Back  
4. <https://mikhail.io/2018/12/making-sense-of-azure-durable-functions/>  
5. Hritcu, C., & Buraga, S. (2005). *A Reference Implementation of ADF (Agent Developing Framework)*. SYNASC. <https://catalin-hritcu.github.io/publications/CHritcu\_SBuraga-ADF\_SYNASC05.pdf>  
6. <https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-timers?tabs=csharp>  
7. <https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-task-hubs?tabs=csharp>  
8. <https://blog.nashtechglobal.com/deep-dive-into-azure-durable-function-internals/>  
9. <https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-cloud-backup?tabs=csharp>