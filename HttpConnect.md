# 기능
AsyncTask로 백그라운드에서 http로 통신하여 결과값을 string으로 반환합니다.

# constructor
Context를 넘겨주면 ctx 변수에 저장합니다.

# 메서드
* doInBackGround(String... Params)\\
** Argument
Params[0]에 URL을 가지고 있습니다.

** Retrun
URL을 이용하여 통신된 결과 string을 반환합니다.

** Error
IOException이 날 경우 ""를 반환합니다.