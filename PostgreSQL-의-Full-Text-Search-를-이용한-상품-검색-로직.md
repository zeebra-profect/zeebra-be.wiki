### 상품 검색의 중요성
 사용자가 이커머스 서비스를 이용하는데 있어서 가장 중요한 부분이 무엇일까?

 물론 모든 기능이 중요하고 빠른 속도를 요하지만 그중에서도 `상품 목록 조회`가 상당 부분 중요하다고 말할 수 있을것 같다.

 많은 사용자들이 키워드를 입력하고 해당하는 상품들의 목록 중 사진, 가격 등등의 각자의 조건에 충족하는 상품에 대해 상세 조회를 한다.

 따라서 사용자 친화적인 서비스를 만들기 위해서는 검색의 정확성과 속도가 중요하다 생각하고 검색 성능에 대한 향상을 위해 노력했다.


***
### ❓ 왜 Full-Text-Search를 사용했는가?
 SQL의 %LIKE% 연산자는 문자열 패턴에 대해서만 매칭을 한다.

 또한 인덱스를 타지 못하고 매 요청마다 수천만건의 데이터에 대해 Full-Table-Scan이 일어나는데, 이는 상품 조회에 맞지 않는 설계라고 생각했다.

 반면 Full-Text-Search는 역색인과 인덱스 사용이 가능해 조회에 빠르고 형태소를 분리하여 저장하기 때문에 검색의 질도 %LIKE% 보다 높다. 

 때문에 MVP과정에서 Full-Text_Search를 사용했다.



***
### ❓ 왜 PostgreSQL을 사용했는가?
 PostgreSQL의 옵티마이저는 다른 연산자들과 같이 Full-Text-Search도 하나의 비용으로 계산하여 처리하기 때문에 실행 계획이 안정적이다.

 반면 MySQL의 경우 Full-Text-Search를 특수 연산자로 취급해 limit이 바뀌거나 데이터의 양이 바뀜에 따라 실행계획이 쉽게 바뀌는 문제가 생기게 된다.

 따라서 Full-Text-Search를 사용하기로 정했기 때문에 PostgreSQL을 선택하게 되었다.

***
### Full-Text-Search를 이용한 상품 검색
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
 
 아래는 검색한 조건의 상품들에 해당하는 브랜드 목록을 반환하는 코드이다. (카테고리도 아래의 코드와 같은 로직)

``` java
    public List<Brand> filteredBrand(String keyword,
                                     List<Long> categoryIds,
                                     List<Long> brandIds) {
        String processedQuery = preprocessKeyword(keyword);

        StringBuilder sql = new StringBuilder("""
            SELECT DISTINCT b.*
            FROM brand b
            INNER JOIN product_search_document psd ON b.id = psd.brand_id
            WHERE psd.search_vector @@ to_tsquery('simple', :query)
            """);

        if (categoryIds != null && !categoryIds.isEmpty()) {
            sql.append(" AND psd.category_id IN :categoryIds");
        }
        if (brandIds != null && !brandIds.isEmpty()) {
            sql.append(" AND b.id IN :brandIds");
        }

        sql.append(" ORDER BY b.id ASC");

        Query query = em.createNativeQuery(sql.toString(), Brand.class);
        query.setParameter("query", processedQuery);

        if (categoryIds != null && !categoryIds.isEmpty()) {
            query.setParameter("categoryIds", categoryIds);
        }
        if (brandIds != null && !brandIds.isEmpty()) {
            query.setParameter("brandIds", brandIds);
        }

        return query.getResultList();
    }
```

 아래는 검색 결과로 나온 상품들의 전체 개수를 구하는 코드이다.

``` java
    public long countFiltered(String keyword,
                              List<Long> categoryIds,
                              List<Long> brandIds) {
        // 키워드가 없으면 일반 카운트 (QueryDSL)
        if (keyword == null || keyword.isBlank()) {
            Long count = queryFactory
                    .select(product.count())
                    .from(product)
                    .where(
                            findByBrandId(brandIds),
                            findByCategoryId(categoryIds)
                    )
                    .fetchOne();
            return count != null ? count : 0L;
        }

        // 키워드가 있으면 FTS 카운트 (Native Query)
        String processedQuery = preprocessKeyword(keyword);

        StringBuilder sql = new StringBuilder("""
            SELECT COUNT(*)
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

        Query query = em.createNativeQuery(sql.toString());
        query.setParameter("query", processedQuery);

        if (categoryIds != null && !categoryIds.isEmpty()) {
            query.setParameter("categoryIds", categoryIds);
        }
        if (brandIds != null && !brandIds.isEmpty()) {
            query.setParameter("brandIds", brandIds);
        }

        return ((Number) query.getSingleResult()).longValue();
    }
```

 아래의 코드는 상품 아이디와 최저가를 Map으로 가져오는 로직이다.

``` java
    public Map<Long, BigDecimal> lowPriceOfProductList(List<Long> productIds) {
        if (productIds == null || productIds.isEmpty()) {
            return Collections.emptyMap();
        }

        List<Tuple> fetch = queryFactory
                .select(sales.price.min(),
                        productOption.productId)
                .from(productOption)
                .join(sales).on(sales.productOptionId.eq(productOption.id))
                .where(productOption.productId.in(productIds))
                .groupBy(productOption.productId)
                .fetch();

        return fetch.stream()
                .collect(Collectors.toMap(
                        tuple -> tuple.get(productOption.productId),
                        tuple -> tuple.get(sales.price.min())
                ));
    }
```