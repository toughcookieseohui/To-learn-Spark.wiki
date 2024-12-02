### RDD API
- Transformation 

| 연산          | 설명                                                | 사용 예시                              |
|---------------|-----------------------------------------------------|----------------------------------------|
| `map`         | 각 요소를 변환하여 새로운 RDD 생성                   | `rdd.map(lambda x: x * 2)`             |
| `filter`      | 조건에 맞는 요소만 걸러 새로운 RDD 생성              | `rdd.filter(lambda x: x % 2 == 0)`     |
| `flatMap`     | 각 요소를 여러 요소로 변환하여 새로운 RDD 생성       | `rdd.flatMap(lambda x: [x, x+1])`      |
| `distinct`    | 중복 요소를 제거한 새로운 RDD 생성                   | `rdd.distinct()`                       |
| `union`       | 두 RDD를 합쳐 하나의 RDD 생성                        | `rdd1.union(rdd2)`                     |
| `join`        | 두 Key-Value RDD를 조인하여 새로운 RDD 생성          | `rdd1.join(rdd2)`                      |

- Action (결과 반환 연산)

| 연산              | 설명                                         | 사용 예시                              |
|-------------------|----------------------------------------------|----------------------------------------|
| `collect`         | 모든 데이터를 리스트로 반환                   | `rdd.collect()`                        |
| `count`           | RDD의 요소 개수를 반환                       | `rdd.count()`                          |
| `first`           | RDD의 첫 번째 요소 반환                      | `rdd.first()`                          |
| `take`            | 지정된 개수만큼의 요소 반환                  | `rdd.take(5)`                          |
| `reduce`          | 요소를 누적 연산하여 단일 값 반환            | `rdd.reduce(lambda x, y: x + y)`       |
| `saveAsTextFile`  | RDD 데이터를 텍스트 파일로 저장               | `rdd.saveAsTextFile("output.txt")`     |

***
### DataFrame API
- Transformation 

| 연산             | 설명                                           | 사용 예시                              |
|------------------|-----------------------------------------------|---------------------------------------|
| `select`         | 특정 열을 선택                                | `df.select("name", "age")`            |
| `filter`         | 조건에 맞는 행만 필터링                       | `df.filter(df["age"] > 30)`           |
| `groupBy`        | 특정 열을 기준으로 그룹화                     | `df.groupBy("age").count()`           |
| `withColumn`     | 새로운 열 추가                                | `df.withColumn("new_col", df["age"] + 10)` |
| `join`           | 두 DataFrame을 조인하여 새로운 DataFrame 생성 | `df1.join(df2, df1["id"] == df2["id"])` |
| `distinct`       | 중복 제거                                     | `df.distinct()`                       |

- Action (결과 반환 연산)

| 연산             | 설명                                           | 사용 예시                              |
|------------------|-----------------------------------------------|---------------------------------------|
| `show`           | DataFrame의 데이터를 출력                     | `df.show()`                           |
| `count`          | DataFrame의 행 개수를 반환                    | `df.count()`                          |
| `collect`        | 모든 데이터를 리스트로 반환                   | `df.collect()`                        |
| `first`          | DataFrame의 첫 번째 행 반환                  | `df.first()`                          |
| `write`          | 데이터를 파일에 저장                          | `df.write.csv("output.csv")`          |
| `take`           | 지정된 개수만큼의 행 반환                    | `df.take(5)`                          |

***
### RDD vs DataFrame
- RDD는 비구조화 데이터를 처리하는 저수준 API로, 데이터 처리의 세부적인 제어가 가능
- DataFrame은 구조화 데이터를 처리하며, Catalyst Optimizer를 통해 성능을 최적화
- 각 작업의 특성과 목적에 따라 적합한 API를 선택하여 효율적인 데이터 처리를 수행할 수 있음
