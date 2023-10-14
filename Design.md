# Cache Storage와 IndexedDB 어떻게 사용하고 있는지

## Caching
기본적으로, 모든 get http request의 결과는 cache에 저장된다.

### 목적
HTTP Request를 최대한 덜 보내서 서버쪽 리소스를 아끼고, client입장에서는 더 빠른 시간 내에 원하는 데이터를 가져오기 위해.(Cache Storage는 user의 브라우저 내에 있기 때문에 사실상 데이터 packet의 여정이 존재하지 않는다)

