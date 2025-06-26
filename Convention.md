## ✒ Commit Convention

`Commit` 내역 만으로 완료한 기능의 히스토리를 파악하기 쉽도록 `Commit Convention`적용.

    [Jira Issue Key] Header: 제목 이름
    - 디테일한 사항들은
    - 이렇게 추가해요

> **[YS-1] Feature: 홈 UI 구현**
>

### Header 목록

|Header|Content|
|:---|:-----|
|**Feature**|새로운 기능, 기능 변경|
|**Fix**|버그 픽스|
|**Refactor**|코드 리팩토링|
|**Style**|코드 스타일 변경 (공백, 포맷 등)|
|**Test**|테스트 코드 추가/수정|
|**Docs**|문서 수정, 주석 추가|
|**Chore**|빌드, 설정, CI 관련 등|

<br>

---

<br>

## ✒ Branch Convention

배포를 최종적인 목표로 설정해 `Git Flow`를 기반으로 브랜치 역할을 분리.

<br>

### 🌿 Branch Naming

|Branch Name|Description|
|:---|:-----|
|**main**|배포(릴리즈) 버전|  
|**dev**|개발중인 branch, feature/bugfix/hotfix의 merge 대상|
|**feature**|기능 단위의 branch|
|**bugfix**|버그 수정|
|**hoxfix**|배포 후 긴급 수정(main에 직접 쏨 merge)|

> **feature/YS-1**
>

<br>

### 📤 Push 순서

> 1. 작업진행
> 2. git pull {remote} dev
> 3. push → pr - dev


※ pull을 할 때에는 rebase를 활용 ( _**git pull —rebase remote [branch]**_ )

```
feature/YS-1
```

---

<br>

## ✒ Pull Request Convention

```
[YS-3/Home] 홈 화면 구현
```
작업 내용, 작업 상세, 결과 하면, Reference 순서로 작성
가능한 결과 화면에 영상 / 이미지을 업로드하여 읽는 이로 하여금 이해하기 쉽도록 한다.