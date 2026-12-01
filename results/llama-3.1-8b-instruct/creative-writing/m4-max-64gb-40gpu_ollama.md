# Apple M4 Max / 64GB / 40 GPU cores

**Model:** llama3.1:8b (8.0B, Q4_K_M)  
**Backend:** ollama  
**Scenario:** creative-writing (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 57 | 0.12s | 4.84s | 80.0 | **78.0** | 4.96s | 387 |
| 2 | 60 | 0.06s | 6.26s | 79.8 | **79.1** | 6.33s | 500 |
| 3 | 58 | 0.11s | 4.32s | 80.0 | **78.0** | 4.43s | 346 |

**Total prefill:** 0.3s  
**Total generation:** 15.4s  
**Total time:** 15.7s  
**Avg generation tok/s:** 79.9  
**Avg effective tok/s:** 78.4  
