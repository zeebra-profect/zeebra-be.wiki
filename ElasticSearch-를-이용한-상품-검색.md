### ElasticSearch로 마이그레이션

``` text
목표 :                                            Test 환경 :
                                 
VUS : 100                                         WAS : EC2 / m5a.xlarge(4CPU, 16GiB)  

P95 : 2s                                          ElasticSearch : EC2 / m5.large(2vCPU, 8GiB)

Sleep : 1s ~ 3s                                   Elastic 구성 : 1 cluster - 1 data node - 1 primary shard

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

 `Search Thread Pool`의 개수는 CPU의 코어 수에 비례하는데 현재 2코어 CPU를 사용하고 있기 때문에 스레드의 개수가 적어진 것이고 사용되는 스레드가 적으니 동시에 처리할 수 있는 작업량도 줄어들었다.

 스레드풀의 설정값을 늘릴 수 있지만 CPU코어가 낮은데 강제로 스레드를 늘린다고 처리량이 빨라지지 않을것이라 생각했고 많은 요청을 분산시키기 위해 노드를 늘리는 방법을 생각했다.

***

### AWS OpenSearch Service로 마이그레이션

 AWS 서버에서 EC2를 띄워 ElasticSearch을 사용한다면 노드의 추가/삭제, JVM Heap, GC 등 수동 관리가 필요하지만 OpenSearch Service 에서는 이러한 관리를 자동으로 해주기 때문에 운영 부담이 훨씬 적다.

 따라서 AWS OpenSearch Service로 마이그레이션을 결정했다.

 ***

### 노드의 개수에 따른 결과

 노드의 개수와 샤드의 배치에 따라 어떻게 결과가 변하는지에 대해 알아보기 위해 몇번의 테스트를 했다.

 [[노드 개수와 샤드 배치에 따른 테스트 | 노드-개수와-샤드-배치에-따른-테스트]]

 #### 1 Coordinator Node - 2 Data Node - 1 Primary shard - 1 Replica shard

 ##### Result : [VUS : 100 -> P95 168.02ms]

 #### 3 Data Node - 3 Primary shard - 1 Replica shard

 ##### Result : [VUS : 100 -> P95 84.75ms]   [VUS : 600 -> P95 2.31ms]

 #### 2 Coordinator Node - 3 Data Node - 3 Primary shard - 1 Replica shard

 ##### Result : [VUS : 600 -> P95 1.22ms]

 #### 5 Data Node - 5 Primary shard - 1 Replica shard

 ##### Result : [VUS : 600 -> P95 1.03ms]


 테스트 결과 기존에 목표한 P95에는 충족하지만 테스트를 하는 동안 상품 데이터 규모가 적다고 판단했다.

 따라서 1억개의 상품 데이터에 대한 부하 테스트를 목표로 클러스터를 구성하였다.

 기존 5개의 데이터 노드에서 1s 정도의 성능을 확인한것과 2개의 코디네이터 노드가 있을 때 성능이 향상되는것을 기반으로 3개의 마스터 노드, 3개의 코디네이터 노드, 6개의 데이터 노드로 클러스터를 구성하였다.

 아래는 클러스터 구성에 대한 아키텍처 다이어그램이다.

<img width="687" height="460" alt="image" src="https://github.com/user-attachments/assets/974fd033-c431-462f-b6b3-c8afe49a7dbb" />

 하지만 데이터의 양이 기존보다 10배 늘어나는것에 비해 노드의 수만 늘리는것 만으로는 부족하다고 생각하여 스케일업까지 설정하였다.

``` text

Test 환경:

WAS : EC2 / m5a.xlarge(4CPU, 16GiB)

Opensearch Service :

Data Node : r7g.4xlarge(16vCPU, 128GIB)

Master Node : c7g.2xlarge(8vCPU, 16GIB)

Coordinator Node : m6g.2xlarge(8vCPU, 32GIB)

```

 데이터 노드는 CPU코어의 수에 비례하게 스레드의 수가 생성되기 때문에 비교적 높은 16코어의 CPU를 사용하였다.

 아래는 해당 클러스터 구성으로 1억개의 상품 데이터에 대한 VUS 600의 부하테스트에 대한 그라파나 지표이다.

<img width="994" height="347" alt="image" src="https://github.com/user-attachments/assets/6d1513bf-1cfa-481a-a0d3-583a9255b737" />

 이렇게 스케일 업과 스케일 아웃을 동시에 하여 1억개의 상품 데이터에 대한 600명 유저의 P95를 2s 이내인 1s 가 나올 수 있게 되었다.