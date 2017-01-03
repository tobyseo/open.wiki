### NiFi

데이터의 **분산**, **처리**를 위한 시스템

- 데이터 라우팅, 변형을 위한 _**방향성 그래프**_ 지원

- 데이터 흐름의 생성, 모니터링, 제어를 위한 _**웹 기반 UI**_ 제공

- 런타임에 데이터 흐름을 변경하고 동적으로 데이터 우선순위 지정할 수 있음, _**Highly configurable**_

- 전체 시스템의 데이터를 추적하는 _**Data Provenance**_

- 커스텀 구성요소(components) 개발을 통한 _**쉬운 확장**_

--

### 용어

- FlowFile
  - 시스템을 통해 이동하는 데이터의 단위
  - 내용과 속성(key/value쌍)들, 두 부분으로 이루어짐

- Processor
  - 작업을 수행, FlowFile에 접근 가능

- Connection
  - Processors 간의 연결
  - 동적으로 우선순위 변경이 가능한 큐들

- Process Group
  - processor 들과 그 connection 들의 집합
  - input ports 를 통해 데이터를 받고, output ports 를 통해 데이터를 전송

--

