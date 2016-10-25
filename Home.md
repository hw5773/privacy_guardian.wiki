Welcome to the privacy_guardian wiki!

The mighty tool protects your privacy for android.

* Analyze your data between your app and server.
* See what apps are sending your private data.

# Server

## Server Architecture

# Client

## Client Protocol
주소는 Slack 혹은 Trello를 확인해 주세요.

* [[Payload]]
* [[Update Data]]


## Client Architecture
* flow

[payload] -> Analyzer(CacheMaker)

* Depedency

Analyzer <- CacheMaker <- HttpConnect

## Client Classes
[[Classes:템플릿]]를 사용하세요
### [[HttpConnect]]
HttpConnect 모듈은 어떤 것을 하는 모듈이다.
### [[Analyzer]]
payload를 
### [[CacheMakder]]
서버로 부터 업데이트를 수행하거나 기존에 존재하는 캐시를 이용하여 Analyze를 위한 DB를 만드는 모듈