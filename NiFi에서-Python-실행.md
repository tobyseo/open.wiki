#### ExecuteScript
##### 설정
![](https://cloud.githubusercontent.com/assets/12323840/21537249/e328934c-cdd1-11e6-8a53-d4fcf049718a.png)
- 위의 config 처럼 Property 를 추가하면 스크립트 내에서 바로 사용가능

##### Python Script (출력만 있는 경우)
```python
from org.apache.nifi.processor.io import OutputStreamCallback


class WriteCallback(OutputStreamCallback):

    def __init__(self, content=None):
        self.content = content

    def process(self, out):
        out.write(self.content)


log.info("start")
flowFile = session.create()
log.info("%s\n" % str(config)) # config 는 Processor 설정의 PROPERTIES 에서 설정한 값

writeCallback = WriteCallback("hello world!")
flowFile = session.write(flowFile, writeCallback)
session.transfer(flowFile, REL_SUCCESS)
```
- log.info 로깅을 위한 설정
  - `conf/logback.xml` `<logger name="org.apache.nifi.processors" level="INFO”/>`
- 참고 자료
  - https://my.oschina.net/u/2515462/blog/698524
  - http://codegists.com/snippet/python/nifi-parse-jsonpy_jeffoxenberg_python
  - https://github.com/BatchIQ/nifi-executescript-samples/tree/master/src/test/resources/python
  - http://funnifi.blogspot.kr/2016/02/executescript-processor-hello-world.html