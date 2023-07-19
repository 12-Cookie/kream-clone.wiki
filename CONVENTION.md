Welcome to the kream-clone wiki!
# 1. Git
## git commit convention
### 제목
제목은 간단하게 해당 커밋의 목적을 요약해서 작성합니다.

```Feat: "로그인 함수 추가"```

1. 50자 이내
2. 시작할 때는 대문자로 시작 (보통 Fix, Add, Change 등의 명령어로 시작)
3. 마칠 때 마침표 등의 특수문자 없이 작성,
4. 개조식으로 작성
5. “타입: 내용” 의 형식으로 작성
```
Feat : 새로운 기능 추가
Fix : 버그 수정
Env : 개발 환경 관련 설정
Style : 코드 스타일 수정 (세미 콜론, 인덴트 등의 스타일적인 부분만)
Refactor : 코드 리팩토링 (더 효율적인 코드로 변경 등)
Design : CSS 등 디자인 추가/수정
Comment : 주석 추가/수정
Docs : 내부 문서 추가/수정
Test : 테스트 추가/수정
Chore : 빌드 관련 코드 수정
Rename : 파일 및 폴더명 수정
Remove : 파일 삭제
```

## Branch Naming
```
feature/#이슈번호
```

# 2. 브랜치 전략
### `main 브랜치`
소비자가 사용하는 제품이 존재하는 (배포될 코드가 있는) 브랜치

개발 자체는 feature 브랜치에서 진행
- PR받는 브랜치: feature/#이슈번호

### `feature/#이슈번호 브랜치`
특정한 기능 (단위 기능) 을 구현하는 브랜치

기능 구현이 완료되면, main 브랜치로 pr 
- PR나가는 브랜치: main
