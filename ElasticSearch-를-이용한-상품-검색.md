### ElasticSearch 도입



``` text
목표 :                                                                                    Test 환경 :
                                 
VUS : 100                                                                                 WAS : EC2 / m5a.xlarge(4CPU, 16GIB)  

P95 : 2s                                                                                  ElasticSearch : EC2 / m5.large(2vCPU, 8GIB)

Sleep : 1s ~ 3s                                       

상품 데이터 개수 : 1000만

사용자 시나리오 : 1m : (0 ~ 50) -> 2m : (50 ~ 100) -> 3m : (100 ~ 100) -> 1m : (100 ~ 0)
```