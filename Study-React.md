- 클래스에서 this.props.변수를 사용하고, <컴포넌트명 data={값}/>이렇게 전달받는다. 클래스 쪽에선 이 값을 건드리지 않는다.
- 컴포넌트는 그냥 함수들 모음, 이 함수들에서 props과 state에 접근 가능함, render는 HTML을 렌더링.

#### props와 state
- props과 state는 비슷하지만 props은 부모에 의해서만 변경, state는 자식에 의해서 변경 가능함.
- state는 되도록 쓰지말고, 필요한 경우 최상위 컴포넌트 하나에 모아두기.