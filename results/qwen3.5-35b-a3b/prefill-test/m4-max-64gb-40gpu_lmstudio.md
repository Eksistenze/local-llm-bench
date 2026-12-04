# Apple M4 Max / 64GB / 40 GPU cores

**Model:** mlx-community/qwen3.5-35b-a3b  
**Backend:** lmstudio  
**Scenario:** prefill-test (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 655 | 0.52s | 1.17s | 125.0 | **86.6** | 1.69s | 146 |
| 2 | 1,453 | 0.96s | 1.17s | 125.6 | **69.1** | 2.13s | 147 |
| 3 | 3,015 | 2.08s | 1.20s | 122.5 | **44.9** | 3.27s | 147 |
| 4 | 8,496 | 9.14s | 1.30s | 112.3 | **14.0** | 10.44s | 146 |

**Total prefill:** 12.7s  
**Total generation:** 4.8s  
**Total time:** 17.5s  
**Avg generation tok/s:** 121.3  
**Avg effective tok/s:** 33.4  
