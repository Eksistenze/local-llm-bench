# Apple M4 Max / 64GB / 40 GPU cores

**Model:** mlx-community/qwen3.5-35b-a3b  
**Backend:** lmstudio  
**Scenario:** doc-summary (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 425 | 0.43s | 1.16s | 124.8 | **91.0** | 1.59s | 145 |
| 2 | 612 | 0.38s | 1.16s | 125.9 | **94.6** | 1.54s | 146 |
| 3 | 535 | 0.48s | 1.17s | 124.9 | **88.3** | 1.65s | 146 |
| 4 | 524 | 0.43s | 1.16s | 126.6 | **92.6** | 1.59s | 147 |
| 5 | 1,518 | 0.93s | 1.18s | 124.2 | **69.5** | 2.10s | 146 |

**Total prefill:** 2.7s  
**Total generation:** 5.8s  
**Total time:** 8.5s  
**Avg generation tok/s:** 125.3  
**Avg effective tok/s:** 86.1  
