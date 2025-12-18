### ElasticSearch로 마이그레이션

 첫 ElasticSearch를 활용한 상품 검색 은 `bool`쿼리의 `should`절에 검색 관련 쿼리(상품 이름, 카테고리 이름, 브랜드 이름 등)와 인기도 부스팅(리뷰 수, 좋아요 수)을 위한 `range`쿼리를 함께 포함하였다.



``` text
목표 :                                            Test 환경 :
                                 
VUS : 100                                         WAS : EC2 / m5a.xlarge(4CPU, 16GIB)  

P95 : 2s                                          ElasticSearch : EC2 / m5.large(2vCPU, 8GIB)

Sleep : 1s ~ 3s                                       

상품 데이터 개수 : 1000만

사용자 시나리오 : 1m : (0 ~ 50) -> 2m : (50 ~ 100) -> 3m : (100 ~ 100) -> 1m : (100 ~ 0)
```