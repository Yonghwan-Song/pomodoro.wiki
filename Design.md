# Cache Storage와 IndexedDB를 앱에서 어떻게 활용하고 있는지에 대해

## Cache Storage
기본적으로, app에서 발생하는 모든 HTTP Get Request에 대한 successful response는 cache storage에 저장하고 있습니다.
**List of Urls for GET HTTP Requests**
```
Origin === "https://pomodoro-apis.onrender.com"

Origin + 
         "/users/:userEmail",
         "/pomos/:userEmail",
         "https://pomodoro-apis.onrender.com/recordOfToday",
```

### 목적
HTTP Request를 최대한 덜 보내서 서버쪽 리소스를 아끼고, client입장에서는 더 빠른 시간 내에 원하는 데이터를 가져오기 위해 (Cache Storage는 user의 브라우저 내에 있기 때문에 사실상 데이터 packet의 여정이 존재하지 않는다)