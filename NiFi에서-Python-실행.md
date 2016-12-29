NiFi에서 Python실행
--

##### ExecuteScript 를 통해 사용 가능한 Python Script 예제 (출력만 있는 경우)
```python
from org.apache.nifi.processor.io import OutputStreamCallback


class WriteCallback(OutputStreamCallback):

    def __init__(self, content=None):
        self.content = content

    def process(self, out):
        out.write(self.content)


log.info("start") # 
flowFile = session.create()
log.info("%s\n" % str(config)) # config 는 Processor 설정의 PROPERTIES 에서 설정한 값

writeCallback = WriteCallback("hello world!")
flowFile = session.write(flowFile, writeCallback)
session.transfer(flowFile, REL_SUCCESS)
```
- log.info 로깅을 위한 설정 : `conf/logback.xml` `<logger name="org.apache.nifi.processors" level="INFO”/>`