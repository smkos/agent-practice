# Commit Convention

## 기본 형식

```
<type> <subject>

<body>
```

- 헤더(type)는 `<`, `>` 문자로 감싸서 표기 (예: `<fix>`)
- Commit Message는 한글로 작성

## Type 종류

| Type | 설명 |
|------|------|
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 코드 포맷팅, 세미콜론 등 (기능 변경 없음) |
| refactor | 코드 리팩토링 |
| test | 테스트 코드 추가/수정 |
| chore | 빌드 설정, 패키지 매니저 등 기타 변경 |

## 작성 규칙

- Commit Message는 한글로 작성
- 헤더는 `<type>` 형태로 `<`, `>` 문자를 사용 (예: `<fix>`)
- subject는 50자 이내로 간결하게 작성
- subject 끝에 마침표를 붙이지 않음
- subject는 명령형으로 작성 ("추가함" X → "추가" O)
- body는 필요한 경우에만 작성하며, 무엇을/왜 변경했는지 설명

## 예시

```
<fix> 긴급 Fix
```

```
<feat> 로그인 페이지 추가

이메일/비밀번호 기반 로그인 폼 구현
```

```
<fix> 회원가입 시 이메일 중복 체크 오류 수정
```
