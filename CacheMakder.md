# 기능
서버로 부터 업데이트를 수행하거나 기존에 존재하는 캐시를 이용하여 Analyze를 위한 캐시를 만드는 모듈

# 컨스트럭터
CacheMaker(String dateString, Context context)

서버 최종 업데이트 시간 dateString과 context를 받는다. 그 후 fetchFromFile()을 수행하여 캐시를 작성한다.

# 메서드
## JSONObject getByAppId(String key)

* Argument

key는 App Id 입니다.

* Retrun

App Id에 따른 캐시 JSONObject를 반환합니다. 이 내부에는 Application에 해당하는 헤더 정보, HookTarget 등이 있습니다.

* Error

이 메서드는 기타 에러가 발생할 경우 Null을 반환합니다.

## void printCacheData()
이 함수는 인수와 반환값이 없습니다. Log 에 캐시 내부 데이터와 최종업데이트 날짜를 기록합니다.

## 

# TODO
오프라인일 때에 가지고 있는 캐시 데이터가 있을 경우 기존 캐시 데이터 사용하도록 구현.