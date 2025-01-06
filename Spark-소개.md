### Spark의 장점
- 기존에 Hadoop보다 10배에서 100배까지 빠름, 디스크가 아닌 메모리 사용하기 때문
- 대부분의 빅데이터 작업을 Spark를 통해서 함
- DAG(Directed Acyclic Graph)를 통해서 work flow를 최적화할 수 있음
- Python, Java, Scala 다양한 언어로 사용 가능
- RDD(Resilient Distributed Dataset)으로 구성되어 있어, 즉  데이터셋이지만
 여러 개의 노드로 분배되어 있어 한 노드가 망가지더라도 데이터를 계속 사용할 수 있음

### Spark의 구성요소
![image](https://github.com/user-attachments/assets/56d434a6-be4b-420e-b631-2e8aee0571a3)
- 이미지 출처 : https://spark.apache.org/docs/latest/cluster-overview.html
- **Master Node** : Spark 클러스터에서 작업을 제어하고 관리하는 노드로, 클러스터의 중심 역할을 함, Master Node에는 드라이버 프로그램이 실행됨
- **Driver Program** : 사용자 애플리케이션이 실행되는 영역, Spark Context를 통해 클러스터와 연결하고 작업을 시작하며, DAG를 통해 작업을 계획하고 각 작업을 여러 단계로 나누어 Cluster Manager에 전달 
- **Spark Context** : Cluster Manager에게 신호를 보냄, 이 신호를 통해 클러스터 내에서 작업을 실행할 준비를 하게 됨
- **Cluster Manager** : Standalone, YARN, Mesos와 같은 리소스 관리자를 의미, 리소스를 관리하고 Executor에 작업을 할당할 환경을 제공
- **Worker Node** : 실제 작업이 수행되는 노드, 여러 개의 Worker Node가 모여 클러스터를 형성함
- **Executor** : 각 Worker Node에서 Task를 수행하는 프로세스를 의미, CPU와 1:1로 연결되어 Task가 병렬로 수행됨, 주로 Spark 애플리케이션의 계산을 담당

### 시험 준비하며 헷갈렸던 점
**Driver의 역할**
- Driver는 사용자가 작성한 코드를 받아 Job을 생성하고, 이를 여러 Stage와 Task로 나눕니다.
- 생성된 Task를 Executor에게 직접 분배합니다.
- 결과적으로 Task 분배는 Driver의 역할입니다.

**Cluster Manager의 역할**
- Cluster Manager는 클러스터 내 리소스 관리와 Executor 생성을 담당합니다.
- Driver가 작업을 실행하려고 요청하면, Cluster Manager는 사용 가능한 리소스를 찾아서 Executor를 할당합니다.
- 하지만, Cluster Manager는 Task를 직접 분배하지 않습니다. Task 분배는 Driver가 관리합니다.

**Executor의 역할**
- Executor는 Driver로부터 받은 Task를 실행합니다.
- 실행 결과를 Driver로 다시 반환합니다.