问题背景：
此前vLLM的EPLB方案是Stop the world的，在重排专家时是一个阻塞式的同步操作，在EP=32的时候一次交换权重甚至会达到15s，期间无法处理任何请求，服务的SLO会急剧下降,P99时延显著上升
方案设计：
https://github.com/vllm-project/vllm/issues/20805
计算新的专家排布
预先分配buffer用于转移的专家权重。 
使用 cuda.Stream() 异步地将权重移动到buffer。
一次只打乱一层，并分多步进行操作，以降低对TPOT延迟的影响 
将buffer内的experts同步且快速的同步搬到workspace中，并更新单层权重保证精度
最后更新所有层的权重
代码链接：
https://github.com/vllm-project/vllm/pull/22179
 
推荐理由：
1、与同步方案相比，其优势在于：TTFT/TPOT 波动较小。同步方案在重新排序时会阻塞推理过程，导致 TTFT/TPOT 时间增加数百毫秒-数秒。
2、代码难度实现高，要保证每一层专家权重同步后精度对齐，其中涉及cuda.Stream 异步多流、同一layer all_reduce同步以及异步线程的使用等等。
3、在社区影响力比较大，应用场景多


https://github.com/vllm-project/vllm/pull/34861