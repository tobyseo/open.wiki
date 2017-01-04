### NiFi - Clustering

- 클러스터링을 통해 하나의 인터페이스로 모든 노드의 데이터 흐름 변경 및 모니터링 가능
- Zero-Master 클러스터링 패러다임
- 클러스터의 각 노드는 같은 작업을 수행하지만, 서로 다른 데이터 집합을 처리
![](https://cloud.githubusercontent.com/assets/12323840/21636110/a2da6db0-d2a4-11e6-8d97-b7550160d24f.png)

--

#### Cluster Coordinator
- ZooKeeper가 여러 노드 중 하나를 Cluster Coordinator로 선택
- 모든 노드로부터 상태 정보를 받아 연결을 관리함

#### Primary 노드
- 클러스터당 단 하나의 Primary 노드가 존재
- ZooKeeper에 의해 자동으로 선택되고 이 노드를 통해 Isolated Processors를 실행할 수 있음

#### Isolated Processors
- 모든 노드에서 실행되지 않고 단 하나의 노드(Primary)에서만 실행함

--

#### UI
![](https://cloud.githubusercontent.com/assets/12323840/21637945/8582bada-d2ac-11e6-99fe-836f0479c6fe.png)

--

- 웹 크롤러(Isolated Processor)로부터 데이터를 받아 여러 노드에서 처리 시연

--

### 참고 자료

- https://nifi.apache.org/docs/nifi-docs/html/administration-guide.html#clustering