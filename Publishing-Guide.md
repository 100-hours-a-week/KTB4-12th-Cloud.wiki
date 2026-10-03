# Wiki 게시 가이드

현재 `wiki/`는 검토 가능한 게시 원고입니다. GitHub Wiki는 본 저장소와 별도의 Git 저장소이므로
첫 Wiki 페이지를 GitHub UI에서 만든 뒤 별도로 Clone해야 합니다.

## 1. 최초 한 번만 GitHub에서 준비

1. Cloud Repository의 `Wiki` 탭을 엽니다.
2. 첫 페이지를 만들고 저장합니다. 페이지 제목은 `Home`으로 둡니다.
3. Wiki Clone URL이 생겼는지 확인합니다.

## 2. 로컬에서 Wiki 저장소 받기

**실행 위치: Mac, `KTB-Final-Project` Directory**

```bash
# GitHub Wiki는 본 저장소와 별도 저장소이므로 형제 Directory로 Clone합니다.
git clone \
  https://github.com/100-hours-a-week/KTB4-12th-Cloud.wiki.git \
  KTB4-12th-Cloud.wiki
```

## 3. 원고 복사 후 검토

**실행 위치: Mac, `KTB-Final-Project` Directory**

```bash
# Cloud 저장소에서 검토한 Markdown 원고만 Wiki 저장소로 복사합니다.
cp KTB4-12th-Cloud/wiki/*.md KTB4-12th-Cloud.wiki/

# Secret·개인 IP가 섞이지 않았는지와 변경 파일을 게시 전에 확인합니다.
git -C KTB4-12th-Cloud.wiki status --short
git -C KTB4-12th-Cloud.wiki diff --check
```

## 4. 게시

아래 `push`는 GitHub의 공개 Wiki를 실제로 변경합니다. 내용과 공개 범위를 확인한 뒤 실행합니다.

**실행 위치: Mac**

```bash
# 검토가 끝난 Wiki 원고를 하나의 변경 이력으로 기록합니다.
git -C KTB4-12th-Cloud.wiki add .
git -C KTB4-12th-Cloud.wiki commit -m "docs: 선잘알 Cloud Wiki V1 구성"

# 이 명령부터 GitHub Wiki 독자에게 변경사항이 공개됩니다.
git -C KTB4-12th-Cloud.wiki push origin HEAD
```

GitHub는 `_Sidebar.md`와 `_Footer.md`를 각각 Wiki의 사용자 정의 Sidebar와 Footer로 사용합니다.
페이지 파일명은 제목과 URL에 영향을 주므로 현재 영문 파일명을 유지하는 편이 안전합니다.

## 참고 문서

- [GitHub Docs: Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
- [GitHub Docs: Creating a footer or sidebar](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)
- [Github Wiki 활용하기](https://velog.io/@shyuuuuni/Github-Wiki-%EC%BB%A4%EC%8A%A4%ED%85%80-%ED%95%98%EA%B8%B0)
