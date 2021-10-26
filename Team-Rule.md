# 1. 프로젝트 진행 시간표

### 시간표

- 09:00 - 12:00
    - 회의 09:00 - 09:30
        - 어제 했던 걸 공유
        - 할 일 공유
    - 할 일
        - 전날 추가 작업 부분
        - 오늘 할 일
- 13:00 - 18:00
    - 회의 - 코드 리뷰가 필요할 때
        - 코드 리뷰
            - Local Git에서 개발 완료 후 merge할 때
            - Error 해결 방법 공유
    - 할 일
    - 오늘 한 것 정리
        - 1차 devlog를 올리는 시간은 18:00
        - 막히는 부분 정리
        - 완성한 부분 공유
- 일을 정하고 쌓여있으면 주말에도 작업하기
- 토요일은 휴식일

# 2. 프로젝트 규칙

- GitHub에 이슈 템플릿에 올리기
    - 정리해서 이슈 올리기
    - 해결되면 해결 방법 올리기
- 문제나 건의 사항 있을 시 수시로 회의
- 브랜치 관련 규칙
    - main, dev / 개인 작업시 feature를 사용 (담당 태스크 관련해서 브랜치명 작성)
    - 예: `feature/login`

- PR로 팀원 모두 확인 하고 merge 하기
- 커밋 메세지 컨벤션 따르기
    - [https://blog.ull.im/engineering/2019/03/10/logs-on-git.html](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)
- Git Rule
    - .gitignore 사용

## **PR 형식**

- PR 제목

`[Client] / #88 / edit: readme`

- PR 본문
- 아래 형식을 복사해 Github Pull Request 의 템플릿으로 지정 후 해당 본문은 삭제하시면 됩니다.

### PR 타입(하나 이상의 PR 타입을 선택해주세요)

- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치

ex) feature/login -> dev

### 변경 사항

ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과

ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.`

# 3. 환경 변수 통일

- .env file 사용
- .env.production file 사용
- Airbnb 코드 규칙
- 프로그램, 라이브러리, 프레임워크 등 버전 통일
    - Node 16.12.0
    - npm 8.1.0

# 4. 코드 스타일 컨벤션

- Error Handling 하기
- 화살표 함수
- the style of writing
    - 변수 - camelCase
        - 명사로 하기
    - 함수 - camelCase
        - 앞에 동사쓰기
        - return 값이 boolean이면 앞에 is 붙이기
    - 컴포넌트 - PascalCase
    - 파일 - snake_case
- 주석으로 간단한 설명
    - 함수 마다 기능
    - file 마다 module의 흐름
- HTML, CSS
    - scss : <Login /> components → login_modal

- 축약어 e.g.) image img, source src 허용 - 추가할 축약어를 이야기 후 추가

    - 축약어 예시
        
        PR - Pull Requests<br />
        Image - img<br />
        Source - src<br />Index - idx
        
# 5. 파일 구조

- 디렉토리, 파일 컨벤션 따르기
    - 프레임 워크 별 기본 구성 따라가기
- 파일 컨벤션 [https://google.github.io/styleguide/jsguide.html#file-name](https://google.github.io/styleguide/jsguide.html#file-name)
    - snake_case

- src/ components, pages, styles, utils, assets
    
    public/ images/
    

# 6. 커뮤니케이션

- 의견 적극적으로 내기
- 선전에 협의 되지 않은 기능 말없이 추가하지 않기
- 디스코드 상시 연락 가능하게 알림(모바일 포함) 설정
- 불가피한 개인 사정의 경우 미리 공지
- 용어를 정확하게 결정하고 사용
- 무언가 했으면 목적을 이야기하기
- 좁혀지지 않는 다른 의견이 생겼을 때는 다수결에 따른다
- 팀원 간 불화가 생겼을 때는, 서로 잠시 생각할 시간을 가진 뒤, 당일 안에 서로의 입장을 차분히 대화로 해결한다, 해결이 안될 시 다른 팀원들의 객관적인 의견을 수용한다
- 혹 감정적인 일이 생겨도, 공동의 프로젝트 완료를 위해 끝까지 최선을 다한다 