### 상품 검색의 중요성
 사용자가 이커머스 서비스를 이용하는데 있어서 가장 중요한 부분이 무엇일까?

 물론 모든 기능이 중요하고 빠른 속도를 요하지만 그중에서도 `상품 목록 조회`가 상당히 중요하다고 볼 수 있다.

 많은 사용자들이 키워드를 입력하고 해당하는 상품들의 목록 중 사진, 가격 등 각자의 조건에 맞는 상품에 대해 상세 조회를 한다.

 따라서 사용자 친화적인 서비스를 만들기 위해서는 검색의 정확성과 속도가 중요하다 생각하고 검색 성능에 대한 향상을 위해 노력했다.


***
### ❓ 왜 Full-Text-Search를 사용했는가?
 SQL의 %LIKE% 연산자는 문자열 패턴에 대해서만 매칭을 한다.

 또한 인덱스를 타지 못하고 매 요청마다 수천만건의 데이터에 대해 Full-Table-Scan이 일어나는데, 이는 상품 조회에 맞지 않는 설계라고 생각했다.

 반면 Full-Text-Search는 역색인과 인덱스 사용이 가능해 조회에 빠르고 형태소를 분리하여 저장하기 때문에 검색의 질도 %LIKE% 보다 높다. 

 때문에 MVP 과정에서 Full-Text-Search를 사용했다.



***
### ❓ 왜 PostgreSQL을 사용했는가?
 PostgreSQL의 옵티마이저는 다른 연산자들과 같이 Full-Text-Search도 하나의 비용으로 계산하여 처리하기 때문에 실행 계획이 안정적이다.

 반면 MySQL의 경우 Full-Text-Search를 특수 연산자로 취급해 limit이 바뀌거나 데이터의 양이 변경될 때마다 실행계획이 쉽게 바뀌는 문제가 생기게 된다.

 따라서 Full-Text-Search를 사용하기로 정했기 때문에 PostgreSQL을 선택하게 되었다.

***
### API분리를 활용한 성능 향상
 아래 코드는 검색어가 있을 때의 상품 검색 로직이다.

 검색어와 필터링 조건들을 파라미터 값으로 받고 해당하는 상품들을 리스트로 반환하는 구조이다.
``` java
    private List<Product> searchWithKeyword(String keyword,
                                            List<Long> categoryIds,
                                            List<Long> brandIds,
                                            Pageable pageable,
                                            ProductSort productSort) {
        String processedQuery = preprocessKeyword(keyword);

        StringBuilder sql = new StringBuilder("""
            SELECT p.*
            FROM product p
            INNER JOIN product_search_document psd ON p.id = psd.product_id
            WHERE psd.search_vector @@ to_tsquery('simple', :query)
            AND ts_rank(psd.search_vector, to_tsquery('simple', :query)) >= 0.3
            """);

        if (categoryIds != null && !categoryIds.isEmpty()) {
            sql.append(" AND p.category_id IN :categoryIds");
        }
        if (brandIds != null && !brandIds.isEmpty()) {
            sql.append(" AND p.brand_id IN :brandIds");
        }

        sql.append(" ORDER BY ");
        sql.append(buildNativeOrderClause(productSort));

        Query query = em.createNativeQuery(sql.toString(), Product.class);
        query.setParameter("query", processedQuery);

        if (categoryIds != null && !categoryIds.isEmpty()) {
            query.setParameter("categoryIds", categoryIds);
        }
        if (brandIds != null && !brandIds.isEmpty()) {
            query.setParameter("brandIds", brandIds);
        }

        return query
                .setFirstResult((int) pageable.getOffset())
                .setMaxResults(pageable.getPageSize())
                .getResultList();
    }
```
 브랜드/카테고리 리스트 반환 로직은 위와 유사하게 DISTINCT와 JOIN을 사용해 구현했다.

 전체 상품 개수는 COUNT(*) 쿼리로 별도 처리하였다.

 아래는 상품 검색 흐름도이다.
 

<img width="994" height="629" alt="image" src="https://github.com/user-attachments/assets/03d77a7a-8c26-42cd-bf93-549abba742c6" />


 위 흐름도와 같이 해당 과정을 하나의 트랜잭션 단위로 묶어 하나의 API로 호출하여 사용하였다.

 상품을 반환하는 로직이 끝나도 다른 로직의 실행이 끝날 때까지 기다려야 하기 때문에 한번의 호출에도 실행 시간이 오래 걸릴 수밖에 없다.

 따라서 검색 API의 속도를 향상시키기 위해 프론트에서 비동기적으로 각각의 API를 동시에 호출하도록 프로세스를 변경하였다.

 이와 함께 무한 스크롤 방식을 도입하여 COUNT 쿼리를 실행하지 않도록 로직을 변경하여 코드적으로 성능을 향상시켰다.

***

### HikariCP 튜닝을 이용한 성능 향상

 위에서 작성한 상품 검색 API에 대한 성능 테스트를 진행하였다.

``` text
목표 :

VUS : 100

P95 < 2s

Duration : 1m

Sleep : 1s

상품 데이터 개수 : 1000만

사용자 시나리오 : 1분동안 100명의 사용자가 1초 간격으로 검색어를 포함한 상품 검색 API 를 호출

```

 아래는 성능테스트에 대한 그라파나 지표이다.


<img width="994" height="354" alt="image" src="https://github.com/user-attachments/assets/1cb8d3e8-6a1c-49ae-8a56-09dfc2cbc7d6" />

 P95가 26s를 넘기고 있고 에러도 치솟고 있다.


<img width="917" height="259" alt="image" src="https://github.com/user-attachments/assets/b0197570-5912-4863-bced-ed9adff384ec" />

 위 지표를 보면 active HikariCP 풀이 10개이고 pending 되는 HikariCP 풀이 86개까지 오르는 걸 볼 수 있다.

 정리하자면 HikariCP Pool 기본값이 10개인데 요청이 너무 많아서 대기하다 오류가 나게 된 것이다.

 HikariCP Pool이 적어서 문제라면 늘리면 되지 않는가?

 기본값 10에서 50으로 늘렸다.


<img width="994" height="348" alt="image" src="https://github.com/user-attachments/assets/15bfe725-b808-48ba-b88c-4af019f59079" />


 P95가 `26.16s`에서 `3.12s`로 8.4배 빨라진 걸 확인할 수 있다.

 하지만 아직 목표한 P95에 도달하지 못하였고 만족할 수 있는 수치가 아니다.


***


### 쿼리 튜닝을 이용한 성능 향상

#### 1) Work_mem 을 늘린다

 아래의 코드는 `니트`라는 검색어로 상품을 검색했을 때의 쿼리와 그 실행계획이다.
``` sql
explain analyze
SELECT p.*
FROM product p
INNER JOIN product_search_document psd
  ON p.id = psd.product_id
WHERE psd.search_vector @@ to_tsquery('simple', '니트')
  AND ts_rank(psd.search_vector, to_tsquery('simple', '니트')) >= 0.3
ORDER BY
  ts_rank(psd.search_vector, to_tsquery('simple', '니트')) DESC,
  p.review_count DESC,
  p.id DESC
LIMIT 10;
```

<img width="994" height="500" alt="image" src="https://github.com/user-attachments/assets/4b27df8f-7f28-4da8-a452-56a431f6541f" />


 위의 실행 계획을 보면 `Worker 0` 과 `Worker 1` 에서 메모리가 부족하여 디스크 I/O 가 일어나는 걸 확인할 수 있다.
 
 메모리가 부족하여 문제가 생긴다면 메모리를 늘리면 되지 않는가?

 검색 로직을 실행할 때 PostgreSQL의 `work_mem`을 기본값인 4MB에서 8MB로 늘렸다.


<img width="994" height="500" alt="image" src="https://github.com/user-attachments/assets/45374996-43c5-4ff3-af2f-560446878b07" />


 메모리를 늘렸지만 오히려 느려졌다.

 그 이유는 메모리가 늘어나서 디스크 I/O 는 막았지만, 정렬 알고리즘이 기존 `External Merge Sort` 에서 `Quick Sort`로 변경되었다.

 정렬 알고리즘이 변경된 이유가 뭘까?

 정렬은 기본적으로 메모리를 사용하는데 메모리가 적으니 `External Merge Sort`를 사용한 것이고, 메모리가 늘어났으니 디스크를 사용하지 않는 `Quick Sort`를 사용한 것이다.

 기본적으로 `Quick Sort`는 빠른 정렬이다.

 하지만 `ts_rank`라는 동적인 값에 대한 정렬과 너무 많은 양의 데이터를 정렬하는데 있어 `External Merge Sort`방식이 더 안정적이었던 것이다.

 그러면 옵티마이저가 정한 정렬 방식이 아니라 내가 지정한 정렬 방식을 사용하면 안되나?

 정렬 방식을 강제할 수 있지만 옵티마이저는 데이터 통계, 메모리 양, CPU 등 시스템 상태를 고려하여 최적의 정렬 방식을 선택한다.

 하지만 사용자가 수동으로 방식을 바꾸게 되면 이 쿼리에 대해서는 빨라질 수 있지만, 다른 쿼리나 데이터 변화 시 느려지거나 메모리 고갈이 일어날 수 있다.

 그러면 정렬할 데이터의 양이 많아서 문제가 생긴다면 데이터의 양을 줄인다면 어떨까?

#### 2) 일부만 추출해서 정렬한다

 앞선 쿼리 실행 계획을 보면 정렬을 하는 `Product`의 개수가 3만9천개 이상이었다.

 이 많은 상품들을 정렬을 하는데 너무 많은 시간이 들었기 때문에 비지니스 로직을 변경하여 유사도 점수가 높은 상위 1000개의 상품만 뽑아서 보여주는 로직으로 변경을 하였다.

 아래의 코드는 `니트`라는 검색어로 상품을 검색했을 때의 변경된 쿼리와 그 실행계획이다.
``` sql
explain analyze
WITH top_matches AS (
    SELECT
        psd.product_id,
        ts_rank(psd.search_vector, to_tsquery('simple', '니트:*')) AS rank
    FROM
        product_search_document psd
    WHERE
        psd.search_vector @@ to_tsquery('simple', '니트:*')
        AND ts_rank(psd.search_vector, to_tsquery('simple', '니트:*')) >= 0.3
    ORDER BY
        rank DESC
    LIMIT 1000
)
SELECT
    p.*
FROM
    top_matches tm
INNER JOIN
    product p ON p.id = tm.product_id
WHERE
    1 = 1
ORDER BY
    tm.rank DESC,
    p.review_count DESC,
    p.id DESC
FETCH FIRST 10 ROWS ONLY;
```

<img width="994" height="500" alt="image" src="https://github.com/user-attachments/assets/3c8ad5c0-da32-4543-aa18-b9841834d352" />

 
 위 쿼리 실행 계획에서의 실행 시간을 보면 153ms로 기존 362ms 보다 약 2.3배 빨라졌다.

 개별 쿼리의 실행 시간은 많이 성공적이다.

 아래는 위에서 실행했던 부하 테스트를 실행했을 때의 그라파나 지표이다.


<img width="994" height="343" alt="image" src="https://github.com/user-attachments/assets/b0286232-055d-4d3e-ab56-e9ce376801d3" />


 앞서 개별 쿼리 실행시간은 이전보다 약 2.3배 빨라졌는데 P95를 보게 되면 4.35s로 오히려 증가한 걸 볼 수 있다.

 왜 부하 테스트에서의 성능이 감소했을까?

 그 이유는 다음과 같다.

 아래는 성능 테스트시 PostgreSQL의 CPU 사용률을 나타내는 그래프이다.

<img width="485" height="220" alt="image" src="https://github.com/user-attachments/assets/397d4a90-2393-420e-9b0c-4e983528d96a" />

 위 그래프와 같이 성능테스트를 실행할 때 PostgreSQL의 CPU 사용률이 800%까지 치솟게 된다.

 결국 개별 쿼리의 실행 시간은 향상되었지만 DB내에서 동적 연산과 그 결과를 정렬하는 과정이 일어나면서 동시에 많은 요청을 처리할 때 CPU 과부하가 걸려 성능이 나빠지게 된 것이다.

 그러면 동적 연산을 제외하고 Full-Text-Search에서 제공하는 형태소 분석기만을 사용해서 상품 검색을 구현해보자.


<img width="994" height="351" alt="image" src="https://github.com/user-attachments/assets/b7a52d76-062b-485d-a71d-9fb610540a26" />

 P95가 207ms로 기존 3.12s 보다 15.1배 향상된 걸 볼 수 있다.

 P95도 목표치에 도달했고 성능 지표만 봤을 때는 만족스러운 결과일 수 있다.

 하지만 검색 결과에 대한 정확도가 현저히 떨어지는 이 결과를 과연 검색이라고 받아들일 수 있을까?

 사용자에게 정확한 검색 결과와 빠른 검색 속도까지 제공하기 위해서는 Full-Text-Search만으로는 부족하다는 것을 느꼈고 더 넓은 검색 엔진의 필요성을 느꼈다.

 때문에 RDB에서의 검색이 아닌 ElasticSearch로 마이그레이션을 하기로 결정했다. 