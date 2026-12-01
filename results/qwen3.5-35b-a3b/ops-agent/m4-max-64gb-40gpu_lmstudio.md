# Apple M4 Max / 64GB / 40 GPU cores

**Model:** mlx-community/qwen3.5-35b-a3b  
**Backend:** lmstudio  
**Scenario:** ops-agent (conversation)  

| Turn | Context | Prefill | Gen | Gen tok/s | Effective tok/s | Total | Output |
|-----:|--------:|--------:|----:|----------:|----------------:|------:|-------:|
| 1 | 575 | 0.54s | 4.00s | 121.2 | **106.9** | 4.54s | 485 |
| 2 | 1,295 | 0.62s | 3.67s | 123.8 | **105.9** | 4.29s | 454 |
| 3 | 1,877 | 0.40s | 3.97s | 119.5 | **108.6** | 4.37s | 475 |
| 4 | 2,495 | 0.70s | 4.01s | 119.1 | **101.3** | 4.71s | 477 |
| 5 | 3,155 | 0.63s | 4.04s | 119.4 | **103.3** | 4.67s | 482 |
| 6 | 3,882 | 0.57s | 3.26s | 121.4 | **103.2** | 3.84s | 396 |
| 7 | 4,406 | 0.45s | 4.06s | 121.2 | **109.2** | 4.50s | 492 |
| 8 | 5,086 | 0.63s | 4.07s | 114.2 | **98.9** | 4.70s | 465 |

**Total prefill:** 4.5s  
**Total generation:** 31.1s  
**Total time:** 35.6s  
**Avg generation tok/s:** 120.0  
**Avg effective tok/s:** 104.6  
