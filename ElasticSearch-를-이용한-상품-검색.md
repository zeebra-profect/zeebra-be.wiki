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


<img width="994" height="346" alt="image" src="https://github.com/user-attachments/assets/8589e1e5-ae0b-4791-adfe-df5ae7f6f8b4" />


 ElasticSearch로 마이그레이션을 했지만 목표 P95에 도달하지 못했고 기대한 수치보다 이하이다.

 사실 서버에서 테스트를 하기 이전에 로컬 환경에서의 테스트에서는 P95가 252ms가 나왔었다.

 아래는 ElasticSearch의 `Search Thread Pool`의 개수이다. 

<img width="567" height="500" alt="image" src="https://github.com/user-attachments/assets/98cfa1da-2757-43e9-807f-a1a01524d5f1" />

 이와같이 사용되는 스레드의 개수가 4개이다.

 `Search Thread Pool`의 개수는 CPU의 코어 수에 비례하는데 현재 EC2는 2코어의 CPU를 사용하고 있기 때문에 스레드의 개수가 적어진 것이다.