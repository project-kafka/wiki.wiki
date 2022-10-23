# Git commit convention

프로젝트 진행에 있어 커밋 메시지 파악을 알기 쉽게 하기 위함.


## TYPE

- BREAK: 코드 제거
- REFACTOR: 기능 변경이 없는 코드 개선  
- FEAT: 새 기능 추가 및 기능에 변화
- FIX: 버그 수정
- FORMAT: 코드 formatting 관련
- DOCS: 문서 변경
- TEST: 테스트

## Scope

- 이슈 번호

## Example

한글로 통일

```
TYPE[Scope]: title (간단 명료하게 한글로 ㅎㅎ)

description... (한글)

Linked Issue:
close #1234 
```

## Github commit issue 

- [Github commit doc](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)

-----

# Issue naming

- [TYPE] 이슈에 대한 한 줄 설명
- ex. `[FEAT] 유저, 채팅 내역 관련 테이블 설계 및 JPA 엔티티 구현`

-----

# Branch naming

- feature/#{issue_number}-부가설명
- ex. `feature/#1-implement_sign_up`