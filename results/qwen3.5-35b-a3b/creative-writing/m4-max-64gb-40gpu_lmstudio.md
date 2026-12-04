# Apple M4 Max / 64GB / 40 GPU cores

**Model:** mlx-community/qwen3.5-35b-a3b  
**Backend:** lmstudio  
**Scenario:** creative-writing (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 57 | 0.41s | 16.07s | 119.4 | **116.4** | 16.48s | 1919 |
| 2 | 60 | 0.14s | 16.05s | 124.0 | **123.0** | 16.19s | 1991 |
| 3 | 58 | 0.14s | 15.99s | 119.2 | **118.2** | 16.13s | 1906 |

**Total prefill:** 0.7s  
**Total generation:** 48.1s  
**Total time:** 48.8s  
**Avg generation tok/s:** 120.9  
**Avg effective tok/s:** 119.2  
