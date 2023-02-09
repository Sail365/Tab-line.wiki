# 커밋 컨벤션

## 네이밍 컨벤션
### 제목
- 기능
>- feat : 새로운 기능 추가
>- fix : 버그 수정
>- design : UI 디자인 변경 (css 등)
- 개선
>- style : 코드 수정 없음 (세미콜론 누락, 코드 포맷팅 등)
>- refactor : 리펙토링
>- comment : 주석 추가 및 변경
- 기타
>- docs : 문서 수정 (README.md 등)
>- test : 테스트 코드 추가
>- chore : 빌드 업무 수정, 패키지 매니저 수정 (pom.xml 등)
>- rename : 파일명, 폴더명 수정 또는 이동
>- remove : 파일 삭제


### 본문
- 무엇을 왜 했는지 설명
- 한 줄 당 72자 이내로 작성
- 최대한 상세히 작성

### 꼬리말
- 필수가 아닌 optional
- issue tracker ID를 명시하고 싶은 경우에 작성
- 유형: #이슈 번호
> - ex) Fixes: #23
- 유형 종류
>- Fixes: 이슈 수정중 (아직 해결되지 않은 경우)
>- Resolves: 이슈를 해결했을 때 사용
>- Ref: 참고할 이슈가 있을 때 사용
>- Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)



### 예시

```text
// 드로링 기능 추가시
feat: 드로잉 기능 추가

yjs와 canvas를 이용하여 드로잉 기능 구현 완료, 어쩌구저쩌구 72자까지 가능 

Fixex : #33
Related to : #23, #44

```

### 참조 사이트
[git 커밋 컨벤션
](https://velog.io/@wkdgus7113/git-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98)

# 브랜치 컨벤션
> [{이슈 번호: optional}] {그 브랜치에서 하는 작업}/{이름 이니셜}/{기능의 간단한 제목}/
예시 ) feat/ksd/makeDrawing/#33

1. 브랜치에서 하는 작업은 커밋 네이밍 컨벤션의 제목 타입 부분을 참조하여 작성


