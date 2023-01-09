# Commit Convention

기본적으로 Commit은 아래와 같은 형식을 따라서 작성합니다.

```
<type> [#issue]: <subject> 
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### type
`<type>`에는 다음과 같은 항목을 사용합니다.
```
- feat: 새로운 기능을 추가한 경우
- fix: 버그를 수정한 경우
- docs: 문서를 수정한 경우
- style: 코드 포맷 변경, 세미 콜론 누락, 기타 코드 수정이 없는 경우
- refactor: 코드 리팩토링
- test: 테스트 코드 추가
- settings: 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우
```

### subject
`<subject>`는 다음과 같은 규칙을 따릅니다. 
- 문장은 명사로 끝나야 한다.
- 문장의 끝은 마침표를 사용하지 않는다. 

### body
`<body>`는 다음과 같은 규칙을 따릅니다. 
- 문장은 명사로 끝나야 한다. 
- 작업한 내용에 대해 작성하되 왜 그리고 무엇이 달라졌는지에 대한 내용을 포함한다.

### footer
`<footer>`는 다음과 같은 규칙을 따릅니다. 
- 관련 이슈를 포함해서 작성한다. 
- 이슈가 아직 해결되지 않은 경우: `Related to [#issue]`
- 이슈가 종료된 경우: `Close [#issue]`






