# 叶志汉（yaLen）

杭州师范大学 · 计算机科学与技术 · LLM Inference & GPU Kernels

我在做大模型推理优化，主要用 nano-vLLM 跑实验，关注 MoE 专家计算、投机解码、KV Cache 和请求调度。

🐍 `Python` · 🔥 `PyTorch` · 🧩 `Triton` · ⚙️ `CUDA C++` · 🐧 `Linux`

[知乎博客](https://yalen404.github.io/blog/)

## 🛠️ project

### nano-vLLM 推理优化。为 nano-vLLM 适配了 Qwen3-30B-A3B，实现了 DFlash 和 DSpark 投机解码与 Chunked Prefill 调度。[项目仓库](https://github.com/yaLen404/nano-vllm-moe-spec)
- **C++11 线程池**。支持固定与动态线程数、有界任务队列、空闲线程回收，以及用 `std::future` 异步取结果。[源码](https://github.com/yaLen404/threadpool-cpp11)
- **图屿笔记**。本地优先的 Electron 笔记工具，左侧用画布连接笔记，右侧直接编辑正文。[代码与截图](https://github.com/yaLen404/tuyu-notes)
- **静态博客**。用 Node.js 做了 Markdown 构建器和本地写作台，支持搜索、公式渲染与实时预览。平时写推理系统、算法竞赛和工程实践。[源码](https://github.com/yaLen404/blog) · [MoE 文章](https://yalen404.github.io/blog/posts/moe/)

## 🏅 竞赛与交流

**ICPC 南京区域赛铜牌**和**浙江省大学生程序设计竞赛银牌**获得者。
