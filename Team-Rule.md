1. Commit ****메시지 규칙**** 
    - Pascal Case, 띄어쓰기
    - [`Front]_(Tag)_Task(내용)`
        
        ex) `[Front]_Feat_기능 구현` 
        
    - [`Back]_(Tag)_Task(내용)`
        
        ex) `[Back]_Fix_서버 쪽 에러 수정`
        
    - 태그 활용

      태그이름 | 설명
      -- | --
      Feat | 새로운 기능을 추가할 경우
      Fix | 버그를 고친 경우
      Design | CSS 등 사용자 UI 디자인 변경
      !HOTFIX | 급하게 치명적인 버그를 고치는 경우
      Refact | 코드 리팩토링
      Comment | 필요한 주석 추가 및 변경
      Update | 정상적으로 동작하는 코드를 보완하거나 수정
      Docs | 문서를 수정한 경우
      Env | 환경 설정 관련 (패키지, 모듈 수정)
      Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는 경우
      Remove | 파일 혹은 폴더를 삭제하는 작업만 수행한 경우

2. Lint 규칙
    - space는 두 칸, 탭 사용 x
    - 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
    - var 는 사용하지 않습니다.
    - 키워드 다음엔 스페이스 하나를 띄워주세요.
    - 문장 끝에는 세미 콜론 마무리
    - 괄호 및 줄 띄움 등은 merge 시 다같이 보면서 진행
        
        > [https://standardjs.com/rules.html](https://standardjs.com/rules.html) 참조
        > 
    - 변수 이름 - CamelCase
    - 파일 & 생성자 이름 - Pascal-case
    - node & npm version 통일 (lts 기준으로)

3. 환경변수
    - Node v16.14.0
    - npm v8.5.0
    - .env file 사용

4. 브랜치 이름 형식
    - main / dev / feature
    
5. PR 형식
    - 코드 컨벤션 지키기
    
    - "Just line change" : 줄바꿈과 같이 아주 단순한 변경사항
    
    - "[WiP] Work in Progress" : 코드 작성 중일때  타이틀 앞에 추가, 작업 완료 후 삭제
    
    - "review-needed" : 작성중인 코드가 완료 후 태그 설정
    
    - PR 제목
        
        `[Client] / # 88 / edit: readme`
        
    - PR 본문 (아래의 형식을 GitHub PR의 템플릿으로 지정 후 해당 본문 삭제 후 사용
        
        ```jsx
        ### PR 타입(하나 이상의 PR 타입을 선택해주세요)
        - [] 기능 추가
        - [] 기능 삭제
        - [] 버그 수정
        - [] 의존성, 환경 변수, 빌드 관련 코드 업데이트
        ### 반영 브랜치
        ex) feat/login -> dev
        ### 변경 사항
        ex) 로그인 시, 구글 소셜 로그인 기능 추가
        ### 테스트 결과
        ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정삭적으로 동작해야합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플 API를 첨부할 수 있습니다.
        ```
        

6. Issue 형식
    - Issue 제목
        
        `[title] / body`
        
    - Issue 본문

       ```jsx
          ### Issue 타입(하나 이상의 Issue 타입을 선택해주세요)
          -[] 기능 추가
          -[] 기능 삭제
          -[] 버그 수정
          -[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

          ### 상세 내용
          ex) Github 소셜 로그인 기능이 필요합니다.

          ### 예상 소요 시간
          -[] `0.5h`
          -[] `1h`
          -[] `1.5h`
          -[] `2h`
          -[] `2.5h`
          -[] `3h`

          ### 라벨
          - 예상 소요 시간: `E: 1h`
          - 그룹: `client`, `server`
          - 긴급도: `High`, `Middle`, `Low`
          ```

7. 팀원들 간 협의를 통해 추가할 사항
    - 의사소통 규칙
        - 매너있게 소통하기
    - 휴식 규칙
        - 50분 코딩, 10분 휴식
        - 점심 : 12 ~ 13시 (1시간)
    - 미팅 시간
        - 10:00 게더타운 입장
        - 17:00 ~ 18:00 git merge / push 시간