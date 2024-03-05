# Cache Storage와 IndexedDB를 앱에서 어떻게 활용하고 있는지에 대해

## Example 

[![image](https://github.com/Yonghwan-Song/pomodoro/assets/72689705/fad69a5a-30ac-4194-9d4a-ba51c9ead54d)](https://github.com/Yonghwan-Song/pomodoro/assets/72689705/fad69a5a-30ac-4194-9d4a-ba51c9ead54d)

**Start the timer and navigate to `/statistics`**(this picture below is almost the same as above except that it adds `index.tsx` and excludes the `cache` and `server`)

![어려웠던 점 첫번째(page-navigation)](https://github.com/Yonghwan-Song/pomodoro/assets/72689705/beca3bb9-8ecb-47ca-92a2-dc0044ef32e3)


## Cache Storage
기본적으로, app에서 발생하는 모든 HTTP Get Request에 대한 successful response는 cache storage에 저장하고 있습니다.
**List of Urls for GET HTTP Requests**
```
Origin === "https://pomodoro-apis.onrender.com"

Origin + 
         "/users",
         "/pomos",
         "/recordOfToday",
```

### 사용 목적
HTTP Request를 최대한 덜 보내서 서버쪽 리소스를 아끼고, client입장에서는 원하는 데이터를 더 빨리 가져오기 위해 (Cache Storage는 user의 브라우저 내에 있기 때문에 사실상 데이터 packet의 여정이 존재하지 않는다)

### 선택한 이유

## Indexed DB

### 사용 목적
Main thread와 데이터를 공유하기 위해

### 선택한 이유
브라우저를 껐다가 켜도 앱이 이어서 잘 작동하게 하려면, 브라우저가 꺼져도 data를 계속 가지고 있을 수 있는 Storage가 필요했는데, Indexed DB는 localStorage와 다르게 Main thread와 service worker thread 모두에서 직접 접근해서 조작할 수 있다고 해서 선택하게 되었음.

물론 localStorage에 데이터를 조작하기 위해 service worker에서 message를 보내서 main thread에서 대신 조작하게 할 수 있지만, 직접적인 접근이 용이할 것이라고 생각했습니다.

**약간 어려웠던 점:**
indexed DB관련 api들은 localStorage api와는 다르게 asynchronous task였기 때문에 Main component에서 데이터들을 불러오는데 불편함이 있었습니다. 예를들면, state initializer에 async 함수를 쓸 수 없어서 useEffect를 이용했던 것.

## Service Worker
### 사용 목적
### 선택한 이유