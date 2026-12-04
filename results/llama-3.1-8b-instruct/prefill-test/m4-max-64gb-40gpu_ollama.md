# Apple M4 Max / 64GB / 40 GPU cores

**Model:** llama3.1:8b (8.0B, Q4_K_M)  
**Backend:** ollama  
**Scenario:** prefill-test (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 655 | 0.91s | 0.81s | 80.1 | **37.8** | 1.72s | 65 |
| 2 | 1,453 | 1.78s | 1.90s | 79.0 | **40.8** | 3.67s | 150 |
| 3 | 3,015 | 4.14s | 1.98s | 75.6 | **24.5** | 6.12s | 150 |
| 4 | 8,496 | 17.36s | 2.34s | 64.0 | **7.6** | 19.71s | 150 |

**Total prefill:** 24.2s  
**Total generation:** 7.0s  
**Total time:** 31.2s  
**Avg generation tok/s:** 74.7  
**Avg effective tok/s:** 16.5  
