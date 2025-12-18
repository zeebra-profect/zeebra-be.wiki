### ElasticSearch로 마이그레이션

``` text
목표 :                                            Test 환경 :
                                 
VUS : 100                                         WAS : EC2 / m5a.xlarge(4CPU, 16GIB)  

P95 : 2s                                          ElasticSearch : EC2 / m5.large(2vCPU, 8GIB)

Sleep : 1s ~ 3s                                       

상품 데이터 개수 : 1000만

사용자 시나리오 : 1m : (0 ~ 50) -> 2m : (50 ~ 100) -> 3m : (100 ~ 100) -> 1m : (100 ~ 0)
```

 아래는 ElasticSearch를 사용한 검색 성능 테스트에 대한 그라파나 지표이다.
 

<img width="994" height="342" alt="image" src="https://github.com/user-attachments/assets/2a8ea8c6-6aed-45ee-8327-0e5b59b6441c" />

 
 위의 지표에서처럼 P95가 252ms로 Full-Text-Search를 이용해 만든 검색보다 검색 결과의 정확성은 더 높으면서 검색 속도도 빠르게 나왔다.

