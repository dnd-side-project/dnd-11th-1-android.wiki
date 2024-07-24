# 메이트립 Wiki

## 1. 프로젝트 세팅
1. 아키텍쳐 : MVI, Clean Architecture, Multi Module, DI(hilt)
2. 라이브러리
    1. 네트워크 통신 - Retrofit
    2. 비동기 처리 - Coroutine
    3. 뷰 처리 - Jetpack Compose
    4. 이미지 처리 - Coil
    5. test code - junit, mock…
3. 최소 버전 - 26 (Android), Gradle 8.6


## 2. 브랜치 전략
<img src="https://github.com/user-attachments/assets/58ce0df4-72f5-4b45-a780-a4068b4102ff" width="600">

* release : 배포
* develop : 메인
* feature : 기능 개발
* bugfix : 오류 수정
* hotfix : 긴급 수정
* refactor : 리팩토링


## 3. 커밋 컨벤션
```kotlin
# 제목은 최대 50글자까지 아래에 작성: ex) feat: Add Key mapping  

# 본문은 아래에 작성  

# 꼬릿말은 아래에 작성: ex) Github issue #23  

# --- COMMIT END ---  
#   <타입> 리스트  
#   feat        : 기능 (새로운 기능)  
#   fix         : 버그 (버그 수정)  
#   refactor    : 리팩토링  
#   design      : CSS 등 사용자 UI 디자인 변경  
#   comment     : 필요한 주석 추가 및 변경  
#   style       : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)  
#   docs        : 문서 수정 (문서 추가, 수정, 삭제, README)  
#   test        : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)  
#   chore       : 기타 변경사항 (빌드 스크립트 수정, assets, 패키지 매니저 등)  
#   init        : 초기 생성  
#   rename      : 파일 혹은 폴더명을 수정하거나 옮기는 작업만 한 경우  
#   remove      : 파일을 삭제하는 작업만 수행한 경우  
# ------------------  
#   제목 첫 글자를 대문자로  
#   제목은 명령문으로  
#   제목 끝에 마침표(.) 금지  
#   제목과 본문을 한 줄 띄워 분리하기  
#   본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.  
#   본문에 여러줄의 메시지를 작성할 땐 "-"로 구분  
# ------------------  
#   <꼬리말>  
#   필수가 아닌 optioanl  
#   Fixes        :이슈 수정중 (아직 해결되지 않은 경우)  
#   Resolves     : 이슈 해결했을 때 사용  
#   Ref          : 참고할 이슈가 있을 때 사용  
#   Related to   : 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)  
#   ex) Fixes: #47 Related to: #32, #21  
```

## 4. 모듈 구조
<img width="576" alt="프로젝트 모듈 구조" src="https://github.com/user-attachments/assets/bfc4148b-4bae-4ce5-859b-5ed08e197ee3">