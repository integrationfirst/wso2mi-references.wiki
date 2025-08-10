## Log HTTP header and body
Normally, the log console of WSO2 MI will show like this:
<img width="1913" height="259" alt="image" src="https://github.com/user-attachments/assets/2f5add73-b155-463c-8430-bea85e8add4f" />

## How to fix it
### Enable enough log debug
```
# Enable DEBUG this for HTTP LOG PAYLOAD
logger.synapse-transport-http-wire.name=org.apache.synapse.transport.http.wire
logger.synapse-transport-http-wire.level=DEBUG

logger.httpclient-wire.name = org.apache.http.wire
logger.httpclient-wire.level = DEBUG

logger.httpclient-wire-content.name=httpclient.wire.content
logger.httpclient-wire-content.level=DEBUG
```

### Remove the header Content-Encoding 
<img width="1318" height="581" alt="image" src="https://github.com/user-attachments/assets/c4348eea-1fcf-42ca-977c-e564a6423034" />
