# Apple M4 Max / 64GB / 40 GPU cores

**Model:** Qwen3.5-35B-A3B-4bit  
**Backend:** omlx  
**Scenario:** prefill-test (single-shot)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 655 | 0.47s | 0.71s | 11.2 | **6.7** | 1.19s | 8 |
| 2 | 1,453 | 0.98s | 0.87s | 10.4 | **4.9** | 1.85s | 9 |
| 3 | 3,015 | 1.98s | 0.85s | 10.6 | **3.2** | 2.83s | 9 |
| 4 | 8,496 | 8.76s | 0.96s | 10.4 | **1.0** | 9.72s | 10 |

**Total prefill:** 12.2s  
**Total generation:** 3.4s  
**Total time:** 15.6s  
**Avg generation tok/s:** 10.7  
**Avg effective tok/s:** 2.3  
