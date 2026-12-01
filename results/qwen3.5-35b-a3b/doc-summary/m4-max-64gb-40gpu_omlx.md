# Apple M4 Max / 64GB / 40 GPU cores

**Model:** Qwen3.5-35B-A3B-4bit  
**Backend:** omlx  
**Scenario:** doc-summary (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 425 | 0.46s | 0.49s | 12.2 | **6.3** | 0.95s | 6 |
| 2 | 612 | 0.44s | 0.60s | 11.6 | **6.7** | 1.04s | 7 |
| 3 | 535 | 0.48s | 0.57s | 12.4 | **6.7** | 1.04s | 7 |
| 4 | 524 | 0.31s | 0.65s | 10.8 | **7.3** | 0.96s | 7 |
| 5 | 1,518 | 0.78s | 0.71s | 11.3 | **5.4** | 1.49s | 8 |

**Total prefill:** 2.5s  
**Total generation:** 3.0s  
**Total time:** 5.5s  
**Avg generation tok/s:** 11.7  
**Avg effective tok/s:** 6.4  
