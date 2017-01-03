### NiFi

데이터의 **분산**, **처리**를 위한 시스템

- 데이터 라우팅, 변형을 위한 _**방향성 그래프**_ 지원

- 데이터 흐름의 생성, 모니터링, 제어를 위한 _**웹 기반 UI**_ 제공

- 런타임에 데이터 흐름을 변경하고 동적으로 데이터 우선순위를 조정할 수 있음, _**Highly configurable**_

- 전체 시스템의 데이터를 추적하는 _**Data Provenance**_

- 커스텀 구성요소(components) 개발을 통한 _**쉬운 확장**_

--

### 용어

- FlowFile
  - 시스템을 통해 이동하는 데이터의 단위
  - 두 부분으로 이루어짐, 내용과 속성(key/value쌍)들
  - Expression Language 로 속성 값 제어 가능

- Processor
  - 작업을 수행, FlowFile에 접근 가능(수집, 변형, 저장)

- Connection
  - Processors 간의 연결(FlowFile 전달)
  - 동적으로 우선순위 변경이 가능한 큐들

- Process Group
  - processor 들과 그 connection 들의 집합
  - input ports 를 통해 데이터를 받고, output ports 를 통해 데이터를 전송

--

### NiFi - UI

실제 UI의 동작을 보며 설명

- processor 들을 드래그엔 드롭하여 흐름을 생성
- 실시간으로 구성요소 들을 시작,중단, 설정 가능
- 에러, 에러 메시지를 볼 수 있음
- 데이터 흐름의 통계와 상태를 볼 수 있음
- 공통되는 processor 와 connection 의 템플릿 생성 가능

--

### NiFi - Provenance (기원,출처,유래)

- 데이터가 시스템을 통해 흐를 때 데이터의 각 지점을 추적
- 보여주기 위하여 기록, 색인, 이벤트 생성
- 해당 시점의 속성들과 내용을 보여줌
  - View Details
  - Show Lineage

--

### NiFi - Queue 우선 순위 설정

- connection 별로 우선 순위 설정
- 데이터에서 무엇이 중요한지 지정 - 시간, 도착 순서, 데이터 중요도
- 많은 connection 을 하나의 연결로 내려보내(Funnel 이용), 데이터셋 들의 우선 순위를 조정
- 필요하다면 prioritizer를 직접 개발 가능

--

### NiFi - Architecture

![](https://camo.githubusercontent.com/4122e51b8ac15fce3aa5dd5e008ad3b2e8a9ddf4/68747470733a2f2f6e6966692e6170616368652e6f72672f646f63732f6e6966692d646f63732f68746d6c2f696d616765732f7a65726f2d6d61737465722d6e6f64652e706e67)

![](https://camo.githubusercontent.com/4122e51b8ac15fce3aa5dd5e008ad3b2e8a9ddf4/68747470733a2f2f6e6966692e6170616368652e6f72672f646f63732f6e6966692d646f63732f68746d6c2f696d616765732f7a65726f2d6d61737465722d6e6f64652e706e67)

