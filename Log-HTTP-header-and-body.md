## Log HTTP header and body
Normally, the log console of WSO2 MI will show like this:
<img width="1913" height="259" alt="image" src="https://github.com/user-attachments/assets/2f5add73-b155-463c-8430-bea85e8add4f" />

## How to fix it
### Enable enough log debug
Enable DEBUG following loggers

```
logger.synapse-transport-http-headers.name=org.apache.synapse.transport.http.headers
logger.synapse-transport-http-headers.level=DEBUG

logger.synapse-transport-http-wire.name=org.apache.synapse.transport.http.wire
logger.synapse-transport-http-wire.level=DEBUG

logger.httpclient-wire.name = org.apache.http.wire
logger.httpclient-wire.level = DEBUG

logger.httpclient-wire-content.name=httpclient.wire.content
logger.httpclient-wire-content.level=DEBUG
```

### Add header Accept-Encoding 

```xml
<header name="Accept-Encoding" action="set" scope="transport" value="none"/>
```
