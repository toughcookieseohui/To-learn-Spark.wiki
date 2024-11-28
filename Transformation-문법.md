#### flatMap
- 각 요소에 대해 0개 이상의 결과를 반환할 수 있도록 하며, 결과가 여러 개의 요소로 "평평하게(flatten)" 만둚. map과 비슷하지만, flatMap은 여러 개의 항목을 반환할 수 있음
- Ex : `new_rdd = rdd.flatMap(lambda x: x.split(" "))`
#### map(func)
- RDD의 모든 요소에 대해 주어진 함수를 적용하여 새로운 RDD를 반환
- Ex : `new_rdd = rdd.map(lambda x: x + 2)`
#### filter(func)
- 조건을 만족하는 요소만 필터링하여 새로운 RDD를 반환
- Ex : `new_rdd = rdd.filter(lambda x: x > 5)`
#### reduceByKey
- 키별로 데이터를 집계하거나 결합하는 연산. 주로 (key, value) 쌍을 다룰 때 유용
- Ex : `new_rdd = rdd.reduceByKey(lambda a, b: a + b)`
#### groupByKey()
- 키별로 데이터를 그룹화. 하지만 reduceByKey보다 성능이 떨어질 수 있어 주의해서 사용
- Ex : `grouped_rdd = rdd.groupByKey()`
#### sortByKey()
- 키를 기준으로 데이터를 정렬
- Ex : `sorted_rdd = rdd.sortByKey()`
#### distinct()
- 중복된 데이터를 제거하여 새로운 RDD를 반환
- Ex : `new_rdd = rdd.distinct()`
#### union()
- 두 RDD의 데이터를 중복 없이 합쳐서 새로운 RDD를 생성
- Ex : `union_rdd = rdd1.union(rdd2)`