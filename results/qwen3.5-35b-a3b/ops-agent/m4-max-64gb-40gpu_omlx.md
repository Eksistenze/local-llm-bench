# Apple M4 Max / 64GB / 40 GPU cores

**Model:** Qwen3.5-35B-A3B-4bit  
**Backend:** omlx  
**Scenario:** ops-agent (conversation)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 575 | 0.57s | 1.79s | 10.1 | **7.6** | 2.35s | 18 |
| 2 | 1,104 | 0.52s | 2.06s | 9.7 | **7.7** | 2.58s | 20 |
| 3 | 1,545 | 0.48s | 1.50s | 10.0 | **7.6** | 1.98s | 15 |
| 4 | 2,005 | 0.50s | 2.03s | 9.9 | **7.9** | 2.52s | 20 |
| 5 | 2,603 | 0.52s | 2.89s | 9.7 | **8.2** | 3.40s | 28 |
| 6 | 3,301 | 0.72s | 2.27s | 9.7 | **7.4** | 2.99s | 22 |
| 7 | 3,766 | 0.46s | 2.05s | 9.8 | **8.0** | 2.51s | 20 |
| 8 | 4,290 | 0.48s | 2.68s | 9.7 | **8.2** | 3.16s | 26 |

**Total prefill:** 4.2s  
**Total generation:** 17.3s  
**Total time:** 21.5s  
**Avg generation tok/s:** 9.8  
**Avg effective tok/s:** 7.9  
