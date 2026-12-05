---
description: 모든 코드 및 홈페이지 작업을 GitHub(main 브랜치)를 거쳐 관리하고 Firebase Hosting으로 자동 배포하는 워크플로 규칙
---

# GitHub 중심 작업 규칙 (필수)

이 워크스페이스(`장기요양`)에서 코드, 설정, 웹페이지 등을 작성하거나 수정할 때는 **항상 GitHub를 거쳐 작업**해야 합니다.

## 1. 작업 전 동기화
- 파일을 수정하기 전에 `git status`로 현재 상태를 확인하고, 원격 저장소(`origin`)가 연결되어 있다면 `git pull --rebase origin main`으로 최신 변경 사항을 먼저 반영합니다.
- PowerShell 환경에서 `git` 명령어가 PATH에 없는 경우 `C:\Program Files\Git\cmd\git.exe`를 사용하거나 세션 PATH에 `C:\Program Files\Git\cmd`를 추가합니다.

## 2. 개인정보 및 보안 보호 (최우선)
- 요양원 어르신 관련 문서(`*.pdf`, `*.xlsx`, `*.xls`, `*.csv`, `*.hwp`, `*.hwpx`, `*.docx`) 및 API 키/비밀번호/서비스 계정 키는 **절대 Git에 커밋하거나 GitHub에 푸시하지 않습니다.**
- 커밋 전 반드시 `git status`로 스테이징될 파일 목록을 점검합니다.

## 3. 작업 완료 후 GitHub 반영 (main 브랜치 간편 흐름)
- 모든 코드/콘텐츠 수정 및 검증이 끝나면 반드시 다음 순서로 GitHub에 반영합니다:
  1. 변경 사항 확인 (`git status`, `git diff`)
  2. 작업 대상 파일 스테이징 (`git add ...`)
  3. 변경 내용을 알기 쉬운 커밋 메시지로 커밋 (`git commit -m "..."`)
  4. 원격 저장소 `main` 브랜치에 푸시 (`git push origin main`)

## 4. Firebase Hosting 배포 (`woori-19938`)
- 기본 Firebase 프로젝트는 `woori-19938` (`https://woori-19938.web.app`)입니다.
- GitHub Actions(`.github/workflows/firebase-hosting-merge.yml`)가 설정되어 있으면 `main` 브랜치 푸시 시 자동으로 배포됩니다.
- 자동 배포 워크플로가 아직 없거나 긴급 확인이 필요한 경우에만 `firebase deploy --only hosting --project woori-19938`을 안내하거나 실행합니다.

## 5. 정리·점검 보고서 기본 출력 양식 (한글 2020 필수)
- 사용자가 케어포 점검, 누락 정리, 현황 보고서 등 문서 정리 작업을 요청할 때는 **별도 언급이 없어도 기본 출력 양식으로 한컴오피스 한글 2020 호환 파일(`.hwpx`, OWPML/KS X 6101 표준)**을 요청된 로컬 폴더에 함께 생성합니다.
- 표가 많은 점검 보고서는 **A4 가로(Landscape, `landscape="NARROWLY"`, `width="59528"`, `height="84188"`)**, `맑은 고딕` 글꼴, 표 제목줄 페이지 반복(`repeatHeader="1"`), 하단 쪽번호 자동 표시 등 바로 인쇄·보고 가능한 서식을 적용합니다.
- 어르신 실명·호실이 포함된 한글 파일(`.hwp`, `.hwpx`) 및 상세 명단은 개인정보 보호 원칙에 따라 **반드시 `.gitignore`로 차단해 로컬 PC에만 보관**하고, GitHub 저장소에는 개인정보를 완전히 제거한 **비식별 요약 리포트(`reports/*.md`)**만 커밋·푸시합니다.
