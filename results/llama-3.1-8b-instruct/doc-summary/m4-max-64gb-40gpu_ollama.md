# Apple M4 Max / 64GB / 40 GPU cores

**Model:** llama3.1:8b (8.0B, Q4_K_M)  
**Backend:** ollama  
**Scenario:** doc-summary (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 425 | 0.55s | 0.69s | 79.8 | **44.6** | 1.23s | 55 |
| 2 | 612 | 0.48s | 0.83s | 79.6 | **50.6** | 1.30s | 66 |
| 3 | 535 | 0.54s | 0.95s | 80.0 | **50.9** | 1.49s | 76 |
| 4 | 524 | 0.47s | 0.82s | 80.2 | **50.9** | 1.30s | 66 |
| 5 | 1,518 | 1.61s | 0.94s | 72.3 | **26.6** | 2.55s | 68 |

**Total prefill:** 3.6s  
**Total generation:** 4.2s  
**Total time:** 7.9s  
**Avg generation tok/s:** 78.4  
**Avg effective tok/s:** 42.0  
