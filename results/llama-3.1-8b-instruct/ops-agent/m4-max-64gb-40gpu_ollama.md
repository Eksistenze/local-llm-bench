# Apple M4 Max / 64GB / 40 GPU cores

**Model:** llama3.1:8b (8.0B, Q4_K_M)  
**Backend:** ollama  
**Scenario:** ops-agent (conversation)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 575 | 0.86s | 2.55s | 80.3 | **60.1** | 3.41s | 205 |
| 2 | 1,036 | 0.46s | 2.02s | 79.1 | **64.4** | 2.48s | 160 |
| 3 | 1,330 | 0.20s | 1.87s | 78.7 | **71.0** | 2.07s | 147 |
| 4 | 1,714 | 0.36s | 2.00s | 74.7 | **63.2** | 2.36s | 149 |
| 5 | 2,126 | 0.44s | 2.51s | 77.0 | **65.5** | 2.95s | 193 |
| 6 | 2,575 | 0.49s | 1.33s | 76.1 | **55.5** | 1.82s | 101 |
| 7 | 2,812 | 0.19s | 1.79s | 75.9 | **68.8** | 1.98s | 136 |
| 8 | 3,138 | 0.39s | 1.96s | 75.3 | **63.0** | 2.35s | 148 |

**Total prefill:** 3.4s  
**Total generation:** 16.0s  
**Total time:** 19.4s  
**Avg generation tok/s:** 77.1  
**Avg effective tok/s:** 63.8  
