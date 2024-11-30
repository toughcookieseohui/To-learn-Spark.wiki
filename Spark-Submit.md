### Spark Command 종류
- master : 클러스터 매니저 지정 (여러 개 옵션)
  - `--master yarn`
- deploy-mode : 드라이버 실행 위치 지정 (2개 옵션)
  - Ex : `--deploy-mode cluster`
  - Ex : `--deploy-mode client`
- driver-memory : 드라이버 메모리 크기 설정 
  - `--driver-memory 8g`
- executor-memory : executor 메모리 크기 설정 
  - `--executor-memory 16g`
- executor-cores : executor에서 사용할 CPU 코어 수 설정 
  - `--executor-cores 2`
- class : 애플리케이션의 메인 클래스 지정 
  - `--class org.apache.spark.examples.SparkPi`

### Pyspark Command 추가 

### --master 옵션
- 정의 : Spark가 작업을 어디서 실행할지를 지정하는 설정. Spark 작업은 혼자(local) 또는 여러 컴퓨터로 이루어진 클러스터에서 실행될 수 있는데, 이 옵션은 어느 환경에서 작업을 수행할지 Spark에 알려주는 역할을 함
- local : 현재 컴퓨터에서 실행 (테스트/개발용) 
  - Ex : `spark-submit --master local my_spark_app.py`
- yarn : Hadoop 클러스터에서 실행 
  - Ex : `spark-submit --master yarn my_spark_app.py`
- mesos : Mesos 클러스터에서 실행 
  - Ex : `spark-submit --master mesos://<mesos-master-url> my_spark_app.py`
- spark:// : Standalone Spark 클러스터에서 실행 
  - Ex : `spark-submit --master spark://<spark-master-url>:7077 my_spark_app.py`
- k8s : Kubernetes 클러스터에서 실행 
  - Ex : `spark-submit --master k8s://<k8s-api-server-url> my_spark_app.py`