# Apple M4 Max / 64GB / 40 GPU cores

**Model:** Qwen3.5-35B-A3B-4bit  
**Backend:** omlx  
**Scenario:** creative-writing (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 57 | 0.51s | 2.33s | 9.9 | **8.1** | 2.83s | 23 |
| 2 | 60 | 0.22s | 3.30s | 9.7 | **9.1** | 3.52s | 32 |
| 3 | 58 | 0.14s | 1.91s | 9.9 | **9.3** | 2.05s | 19 |

**Total prefill:** 0.9s  
**Total generation:** 7.5s  
**Total time:** 8.4s  
**Avg generation tok/s:** 9.8  
**Avg effective tok/s:** 8.8  
