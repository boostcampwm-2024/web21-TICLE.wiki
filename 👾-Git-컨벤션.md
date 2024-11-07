# 브랜치 전략 - Git Flow

- main: 스프린트 단위의 병합
- develop: CI, 테스트 단위만 수행, PR 단위의 병합
- feature: `feat: {테스크 단위}#{이슈번호}` , 테스트 단위의 브랜치
- fix: 배포 단계에서 발생한 오류에 대한 수정을 담당하는 브랜치
- Git Flow 브랜치 전략
    
    Git Flow는 효과적인 브랜치 관리와 배포를 위해 설계된 Git 브랜치 전략입니다. 이 전략의 주요 특징과 구성 요소는 다음과 같습니다:
    
    ## **주요 브랜치**
    
    [1](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606). **master**: 제품 출시 버전을 관리하는 메인 브랜치입니다. 항상 배포 가능한 상태를 유지합니다[1](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606)[[3](https://f-lab.kr/insight/effective-git-branch-strategy)](https://f-lab.kr/insight/effective-git-branch-strategy).
    2. **develop**: 다음 출시 버전을 위해 개발하는 브랜치입니다. 새로운 기능의 통합이 이루어지는 곳입니다[[1](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606)](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606)[[3](https://f-lab.kr/insight/effective-git-branch-strategy)](https://f-lab.kr/insight/effective-git-branch-strategy).
    
    ## **보조 브랜치**
    
    [1](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606). **feature**: 새로운 기능을 개발하는 브랜치입니다. develop 브랜치에서 분기되어 다시 develop으로 병합됩니다[1](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606)[[3](https://f-lab.kr/insight/effective-git-branch-strategy)](https://f-lab.kr/insight/effective-git-branch-strategy).
    2. **release**: 다음 출시 버전을 준비하는 브랜치입니다. develop에서 분기되어 최종 테스트와 버그 수정 후 master와 develop에 병합됩니다.
    3. **hotfix**: 출시된 제품의 긴급 버그를 수정하기 위한 브랜치입니다. master에서 분기되어 수정 후 master와 develop에 병합됩니다[[1](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606)](https://f-lab.kr/insight/understanding-git-branch-strategies-20240606)[[3](https://f-lab.kr/insight/effective-git-branch-strategy)](https://f-lab.kr/insight/effective-git-branch-strategy).
    
    ## **Git Flow의 작업 흐름**
    
    1. 개발자는 develop 브랜치에서 feature 브랜치를 생성하여 새로운 기능을 개발합니다[[2](https://velog.io/@couchcoding/%EC%B6%A9%EB%8F%8C-%EC%97%86%EB%8A%94-Git%EC%9D%84-%EC%9C%84%ED%95%B4-Git-Flow%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)](https://velog.io/@couchcoding/%EC%B6%A9%EB%8F%8C-%EC%97%86%EB%8A%94-Git%EC%9D%84-%EC%9C%84%ED%95%B4-Git-Flow%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90).
    [2](https://velog.io/@couchcoding/%EC%B6%A9%EB%8F%8C-%EC%97%86%EB%8A%94-Git%EC%9D%84-%EC%9C%84%ED%95%B4-Git-Flow%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90). 완성된 feature는 develop 브랜치로 병합됩니다[2](https://velog.io/@couchcoding/%EC%B6%A9%EB%8F%8C-%EC%97%86%EB%8A%94-Git%EC%9D%84-%EC%9C%84%ED%95%B4-Git-Flow%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B[3](https://f-lab.kr/insight/effective-git-branch-strategy)%B4%EC%9E%90).
    3. 출시 준비가 되면 develop에서 release 브랜치를 생성합니다[[3](https://f-lab.kr/insight/effective-git-branch-strategy)](https://f-lab.kr/insight/effective-git-branch-strategy).
    4. release 브랜치에서 최종 테스트와 버그 수정을 진행합니다[[3](https://f-lab.kr/insight/effective-git-branch-strategy)](https://f-lab.kr/insight/effective-git-branch-strategy).
    5. 테스트가 완료되면 release 브랜치를 master와 develop에 병합합니다[3](https://f-lab.kr/insight/effective-git-branch-strategy).
    6. 출시 후 발견된 긴급 버그는 hotfix 브랜치를 통해 수정합니다.
    
    ## **Git Flow의 장점**
    
    - 체계적인 버전 관리와 배포 프로세스를 제공합니다[[4](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog)](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog).
    - 대규모 프로젝트나 복잡한 개발 환경에 적합합니다[[4](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog)](https://devocean.sk.com/blog/techBoardDetail.do?ID=16[5](https://velog.io/@mw310/Git-Flow-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5)571&boardType=techBlog).
    - 각 브랜치의 역할이 명확하여 코드 관리가 용이합니다[5](https://velog.io/@mw310/Git-Flow-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%8[4](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog)%EB%9E%B5).
    
    ## **Git Flow의 단점**
    
    - 작은 프로젝트에는 과도하게 복잡할 수 있습니다[[4](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog)](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog).
    - 빠른 배포가 필요한 환경에서는 다소 경직된 구조일 수 있습니다[4](https://devocean.sk.com/blog/techBoardDetail.do?ID=165571&boardType=techBlog).
    
    Git Flow는 체계적인 개발과 배포를 원하는 팀에게 적합한 전략입니다. 하지만 프로젝트의 규모와 특성, 팀의 작업 방식을 고려하여 적용 여부를 결정해야 합니다
    
    https://velog.io/@couchcoding/%EC%B6%A9%EB%8F%8C-%EC%97%86%EB%8A%94-Git%EC%9D%84-%EC%9C%84%ED%95%B4-Git-Flow%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90
    
- 참고자료
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2896369f-ef60-4b3e-85c4-25d1f47c8cd9/8767046b-a976-42a9-a6e1-6eaaf211d605/image.png)
    
    출처 : https://www.alexhyett.com/git-flow-github-flow/
    
    > 스쿼시 머지란?
    > 
    
    https://learn.microsoft.com/el-gr/azure/devops/repos/git/merging-with-squash?view=azure-devops-2022
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2896369f-ef60-4b3e-85c4-25d1f47c8cd9/1d5c63b2-b1b4-4a49-b126-6bdfec334986/image.png)
    

```mermaid
graph LR;
  A[main] --> B[develop];
  B --> C[fe-dev];
  B --> D[be-dev];
  B --> E[feat/#1/branch];
  C --> F[feat/#2/branch];
  D --> G[feat/#3/branch];
```

### 브랜치 네이밍

`feat/#{이슈번호}/{브랜치이름(케밥케이스)}`

ex. feat/#2/init-project

# 커밋 전략

```
# <타입> : <제목> 형식으로 작성하며 제목은 최대 50글자 정도로만 입력
# 제목을 아랫줄에 작성, 제목 끝에 마침표 금지, 무엇을 했는지 명확하게 작성

################
# 본문(추가 설명)을 아랫줄에 작성

################
# 꼬릿말(footer)을 아랫줄에 작성 (관련된 이슈 번호 등 추가)

################
# feat: 새로운 기능 추가
# test: 테스트 생성/수정
# fix: 버그 수정
# docs: 문서 수정
# test: 테스트 코드 추가
# refactor: 코드 리팩토링
# design: UI 디자인
# style: 코드 의미에 영향을 주지 않는 변경사항
# chore: 빌드 부분 혹은 패키지 매니저 수정사항
################
```

```bash
touch .gitmessage

// .gitmessage를 커밋 템플릿으로 사용
git config --global commit.template .gitmessage

// 에디터 상에서 커밋메시지를 작성할 수 있게 해주는 명령어
git config --global core.editor "code --wait" 

// 명령어 실행시 에디터에서 커밋메시지 작성 가능
git commit
```

# PR/ISSUE 템플릿

### PR 템플릿

```markdown
<!-- 제목양식을 지켜주세요! [Feat] {제목~~} --> 
<!-- Reviewer, Assignees, Label 붙이기 -->

## 관련 이슈 번호
<!-- 이슈를 닫지 않는다면 이유 작성하기 -->
- close #{이슈번호}

## 작업 내용
- 이거했고
- 저거했다

## PR 포인트

## 고민과 학습내용

## 스크린샷
```

### Issue 템플릿

```markdown
<!-- 제목양식을 지켜주세요! [Feat] {제목~~} --> 
<!-- Assignees, Label 붙이기 -->

## 이슈 설명
```

# 라벨

- 파트 종류
    - FE: 프론트엔드
    - BE: 백엔드
- 작업 종류
    - ✨ Feature: 새로운 기능
    - 🛠️ Fix: 오류 수정
    - 🐞 Bug: 오류 발생
    - ✅ Test: 테스트 코드
    - ♻️ Refactor: 리팩토링
    - 🔨 Config: 환경 설정
    - 📝 Docs: 문서 수정
    - 🎨 Design: UI 디자인
    
- 참고 사진
    
    ![스크린샷 2024-10-28 오후 4.13.14.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2896369f-ef60-4b3e-85c4-25d1f47c8cd9/a10a5973-38ea-4f2f-b5e9-7adb06f11ee4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-10-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.13.14.png)
    
    ![스크린샷 2024-10-28 오후 4.13.17.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2896369f-ef60-4b3e-85c4-25d1f47c8cd9/5746cf95-a69e-4e4c-a04c-d9805ba9d66c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-10-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.13.17.png)
    

# 리뷰

- 최소 몇명 approve?
    - 2명
- 리뷰의 강도
    - 존댓말 사용하기
    - 자유롭게
    - 리뷰 + PR에 소설 쓰지 말기
    - Pn룰 활용:
        - P1: 꼭 반영해 주세요 (Request changes)
        - P2: 적극적으로 고려해 주세요 (Request changes)
        - P3: 웬만하면 반영해 주세요 (Approve)
        - P4: 반영해도 좋고 넘어가도 좋습니다 (Approve)
        - P5: 그냥 사소한 의견입니다 (Approve)
    
    https://blog.banksalad.com/tech/banksalad-code-review-culture/#%EC%BB%A4%EB%AE%A4%EB%8B%88%EC%BC%80%EC%9D%B4%EC%85%98-%EB%B9%84%EC%9A%A9%EC%9D%84-%EC%A4%84%EC%9D%B4%EA%B8%B0-%EC%9C%84%ED%95%9C-pn-%EB%A3%B0
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2896369f-ef60-4b3e-85c4-25d1f47c8cd9/c4959371-500d-40df-9072-4a78fd6e5a5d/image.png)
    
- 리뷰 올리는 시간 `10:00 ~ 00:00`
    - 빠르게 승인 받아야 할 pr은 슬랙에 언급