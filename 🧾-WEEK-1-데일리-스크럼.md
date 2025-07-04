## 팀별 Github URL

| 팀원명 | 링크 | 메일주소 |
| --- | --- | --- |
| 박상화 | https://github.com/iamsage9346 | iamsage9346@gmail.com |
| 김재혁 | https://github.com/jaehyeok-code | jaehyeok.ethan@gmail.com |
| 김영민 | https://github.com/roode1017 | roode1017@soongsil.ac.kr |
| 김동현 | https://github.com/Kimdonghyeon6306 | dhok324@naver.com |
| 정호종 | https://github.com/LteFroggy | zac0328@gmail.com |
| 하민성 | https://github.com/codesche | codesche@gmail.com |

## 미팅 (오전, 오후)

- 오전 9:40 - 오전 10:40
- 오후 5:00 - 오후 5:50

## MoodBook 팀 공용 스페이스 링크

[https://www.notion.so/quiettcoding/MoodBook-Secret-Space-225de3f7e3a8809f9f05de9aa60d0879?pvs=13](https://www.notion.so/MoodBook-Secret-Space-225de3f7e3a8809f9f05de9aa60d0879?pvs=21)

## Github Organization 프로젝트 + Github Wiki 생성

https://github.com/orgs/moodbook-space/repositories

- frontend repository
- backend repository

## 디스코드 웹훅 적용

- Github push, commit, issue
    - [https://velog.io/@min_jae/Github-Webhook으로-변경내용을-디스코드로-받아보자](https://velog.io/@min_jae/Github-Webhook%EC%9C%BC%EB%A1%9C-%EB%B3%80%EA%B2%BD%EB%82%B4%EC%9A%A9%EC%9D%84-%EB%94%94%EC%8A%A4%EC%BD%94%EB%93%9C%EB%A1%9C-%EB%B0%9B%EC%95%84%EB%B3%B4%EC%9E%90)

## 일감 분류

- 와이어프레임
- 요구사항 명세서 작성 - 기능 리스트
    - [https://www.notion.so/quiettcoding/225de3f7e3a88000b950e86e73e717eb](https://www.notion.so/225de3f7e3a88000b950e86e73e717eb?pvs=21)
- ERD

## 참고 정보

- Bio-RESEARCH ai
    - https://bio-research.ai/
    - 독서 키워드… - TreeMap

## 개발 환경

| 팀원명   | 개발환경                                                                 | OS         | IntelliJ | PC 사양                                |
|--------|--------------------------------------------------------------------------|------------|----------|----------------------------------------|
| 박상화  | 언어: Java 17<br>IDE: IntelliJ, VSCode<br>node: 22.17.0<br>형상관리: Github | M4 MacOS   | Ultimate | ram : 24GB<br>ssd : 1TB                |
| 김재형  | 언어: Java 17<br>IDE: IntelliJ, VSCode<br>형상관리: Github                 | Intel MacOS| Ultimate | RAM: 32GB,<br>SSD: 1TB                 |
| 김영민  | 언어: Java : 17<br>IDE: vscode, intellij<br>node : 22.14<br>형상관리: Github | Windows 11 | Ultimate | RAM : 16GB<br>SSD : 256GB +500GB 추가 예정 |
| 김동현  | 언어 : java : 17<br>IDE : VS Code 1.101.2, IntelliJ 2025.1.3<br>Node : 22.17.0<br>형상관리 : Github | M4 MacOS   | Ultimate | RAM :24GB<br>SSD : 512GB              |
| 정호중  | 언어 : Java 17.0.15<br>IDE : IntelliJ 2025.1.2, VS Code 1.101.2<br>Node : v22.17.0 | M1 MacOS   | Ultimate | RAM : 8GB<br>SSG : 512GB              |
| 하미선  | 언어: Java 17<br>IDE: IntelliJ, VSCode<br>node: 22.16.0<br>형상관리: Github | M2 MacOS   | Ultimate | RAM: 16GB<br>SSG: 512GB               |


## 과제

| 팀원 | 할 일 |
| --- | --- |
| **하민성** | **팀 공용 스페이스, 레포지토리별 Github Project 생성 (프로젝트 관리), react install test** |
| 김재혁 | React 세팅 및 테스트, Git 컨벤션 자료 정리 |
| 김영민 | 환경 세팅, 이론 프로젝트 이해  |
| 김동현 | Node 설치, React 테스트,Intellij Ultimate로 변경 |
| 박상화 | Node 설치, React 테스트 |
| 정호종 | Node 설치, React Install Test |

## 아이디어 추천

1. 밀리의 서재 - 자체 AI 
2. open ai api 사용 (동현님)
3. 네이버 실시간 검색어 - 감정 키워드
4. 스포티파이, 넷플릭스 (상화님)
    1. 금요일, 집중할 시간
        1. 감정 정리
        2. 슬라이드 형태
    2. 상단 메뉴
        1. 실시간 검색어
        2. 감정
5. 재혁님 아이디어
    1. GPT 아이디어
        1. 내가 읽어야 하는 책 자연어로 추천해줘
        2. 연동 
6. Main 화면
    1. 스포티파이 UI 참고
    2. 링크
        1. https://open.spotify.com/

## 상화님 작성하신 내용 (필드명)

```markdown
| 필드명               | 설명                                   |
| ----------------- | ------------------------------------ |
| titleInfo     | 도서 제목                                |
| authorInfo    | 저자명                                  |
| pubInfo       | 출판사                                  |
| pubYearInfo   | 출판연도                                 |
| isbn          | ISBN                                 |
| classNo       | KDC(한국십진분류법) 분류 번호                   |
| regDate       | 국립중앙도서관 등록일                          |
| nation        | 출판 국가                                |
| mediaName     | 자료 유형 (도서, 전자책 등)                    |
| vol           | 권/호 정보 (있는 경우)                       |
| controlNo     | 국립중앙도서관 고유 제어 번호                     |
| docType       | 문서 유형 (단행본, 연속간행물 등)                 |
| publisher     | 출판사 이름 (pubInfo와 유사하지만 더 상세한 경우도 있음) |
| subject       | 주제어 (주제분류)                           |
| originalTitle | 원제 (번역서의 경우)                         |
| language      | 언어 정보                                |
| location      | 자료 위치 (국내외 여부)                       |
```

## 메인 서비스

[https://www.notion.so/quiettcoding/2-226de3f7e3a8805cad96dbdccd496f7a](https://www.notion.so/2-226de3f7e3a8805cad96dbdccd496f7a?pvs=21)

## 공용 화이트보드 - Excaildraw

https://excalidraw.com/#room=e4e323176d378e9ddf98,t526wfwKqGS09pQMoy2aGg

![image.png](attachment:70bafac5-c953-424f-9c82-f561cc8bfd6b:image.png)

