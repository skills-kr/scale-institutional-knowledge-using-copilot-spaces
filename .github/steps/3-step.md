## 3단계: 프로젝트 관리 프로세스 개선을 위한 이슈 및 Pull Request 생성

이 단계에서는 반복적인 프로세스 개선을 연습합니다:

1. 이슈 템플릿을 사용하여 프로젝트 관리 프로세스의 페르소나/역할에 대한 개선 사항을 문서화하는 GitHub 이슈 생성
2. GitHub Copilot의 코딩 에이전트를 사용하여 이러한 개선 사항을 구현하는 Pull Request 자동 생성

이것은 완전한 개선 워크플로우를 보여줍니다: 갭 식별 (이슈) → 솔루션 구현 (Pull Request) → 추적 가능성 유지 (Copilot Space에 연결).

### 📖 이론: 반복적 프로세스 개선

효과적인 프로세스 발전은 가벼운 주기를 따릅니다:

- 현재 문서와 실제 실행 상황 검토
- 갭, 모호성, 또는 누락된 페르소나/역할 식별
- 필요 사항을 구조화된 이슈로 기록 (문제 설명 + 근거)
- PR에서 개선 사항 설계 및 구현 (문서, 템플릿, 체크리스트)
- 명확한 설명과 연결된 아티팩트를 통한 변경 사항 전달
- 채택 상황 측정 및 새로운 인사이트 발생 시 재검토

> [!IMPORTANT]
> Copilot 무료 플랜을 사용 중이거나 프리미엄 사용량 할당에 영향을 우려하는 경우, 가능하다면 **0x** 모델 또는 **Auto**를 사용하세요. 이 모델들은 프리미엄 요청 단위를 소비하지 않습니다. 자세한 내용은 [GitHub Copilot 플랜](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans)과 [Copilot 요청](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)을 참조하세요.

### ⌨️ 활동: 이슈 템플릿 첨부 및 프로세스 개선용 이슈 생성

   <img width="50%" alt="copilot-spaces-yours" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-yours.png" />

1. <img width="5%" alt="add-files-plus" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-files-plus.png" /> 을 클릭하고 **Files** 옵션을 선택하여 리포지토리의 파일을 대화에 추가합니다:

   <img width="50%" alt="copilot-spaces-chat-plus" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-chat-plus.png" />
   <img width="30%" alt="add-files" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-files.png" />

1. 리포지토리를 선택하거나 검색창에 리포지토리 이름을 복사하여 붙여넣습니다:

   > ```text
   > {{full_repo_name}}
   > ```

   <img width="40%" alt="add-sources-repository" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-sources-repository.png" />

1. 새 Copilot Space 대화에 이슈 템플릿을 선택합니다.

   `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`

     <img width="30%" alt="add-issue-template" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-issue-template.png" />

1. Copilot Space에서 새 대화를 시작하고, 다음 프롬프트를 사용하여 프로젝트 관리 프로세스 문서의 페르소나/역할 관련 갭을 식별하고 필요한 개선 사항을 요약하는 이슈를 생성합니다. 첨부된 이슈 템플릿을 프롬프트에 참조하세요.

   <img width="40%" alt="copilot-spaces-chat" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-chat.png" />

  > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
  >
  > ```prompt
  > Use the attached issue template
  > - Identify potential new personas/roles that could be added to the project management processes documentation
  >   to enhance clarity and accountability.
  > - Create an issue titled "Adding more personas and roles to the project management processes"
  >    that outlines the need to expand the defined roles and responsibilities in the project management documentation.
  > - Make sure the new roles/personas have descriptions of their responsibilities and how they interact with existing roles.
  > - The issue should detail why this is important, potential personas to add, and how it will improve project outcomes.
  > - add to the process document `docs/octoacme-roles-and-personas.md`
  > ```

   <details>
   <summary> 📷 이슈 초안 스크린샷 보기</summary>

   <img width="50%" alt="personas-roles-issue-draft" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/personas-roles-issue-draft.png" />

   </details>
   링크를 복사하거나 새 탭에서 열어 새로 생성된 이슈를 확인할 수 있습니다

   <details>
   <summary> 📷 생성된 이슈 스크린샷 보기</summary>

   <img width="50%" alt="personas-roles-issue-created" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/personas-roles-issue-created.png" />

   </details>

### ⌨️ 활동: 이슈 첨부 및 Pull Request 생성

_현재 Copilot Space 대화에서 다음 프롬프트를 사용하세요:_

동일한 Copilot Space 대화에서 다음을 수행합니다:

1. 이 활동에서는 이전 활동에서 생성한 이슈를 첨부합니다
2. 이슈를 코딩 에이전트에 할당하여 `docs/` 폴더의 페르소나/역할 문서를 업데이트하는 Pull Request를 생성합니다
3. 이전 활동에서 생성한 이슈의 URL을 복사하여 붙여넣습니다.

> [!NOTE]
> 아래 이슈가 첨부하려는 이슈와 일치하는지 확인하세요
> Copilot이 대화를 시작하지 않도록 **\<SHIFT\> + \<ENTER\>**를 누르세요

   이슈가 제대로 첨부되지 않은 경우, 대화에 이슈 참조를 직접 입력할 수도 있습니다:

   이슈 목록 확인: [https://github.com/{{full_repo_name}}/issues](https://github.com/{{full_repo_name}}/issues)

   ```text
   @{{full_repo_name}}/issues/#
   ```

   (예: 이슈가 #4이면, `@{{full_repo_name}}/issues/4`를 입력합니다)

   <img width="40%" alt="repository-issue-pr-creation" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/repository-issue-pr-creation-step3.png" />

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > - Using the github-coding-agent tool create a pull request that implements process improvements
   >   based on the analysis we did earlier.
   > - The improvements should address gaps or inefficiencies identified in the project management documentation.
   > - The pull request should include updates to existing docs or new templates/checklists as needed.
   > - All documents should be in the `docs/` folder
   > - Add this pull request to the attached issue.
   > - Add {{login}} as a reviewer for this pull request
   > ```

4. **코딩 에이전트 허용**: 프롬프트가 나타나면 **Allow**를 선택하여 코딩 에이전트가 리포지토리에서 작업할 수 있도록 합니다

   <img width="50%" alt="copilot-coding-agent-allow" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-coding-agent-allow.png" />

5. **진행 상황 모니터링**: Copilot 코딩 에이전트가 Pull Request를 작성 중이라는 알림을 받게 됩니다.

   코딩 에이전트의 진행 상황을 확인하는 두 가지 방법이 있습니다

   #### 방법 1: 리포지토리에서 Pull Requests 확인

   리포지토리로 이동하여 **Pull requests**를 클릭하고 해당 Pull Request를 선택하여 진행 상황을 확인합니다:

      <img width="70%" alt="pull-requests" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/pull-requests.png" />

   #### 방법 2: Copilot Space 왼쪽의 Agent sessions에서 확인

   왼쪽의 **Agent sessions**에서 Copilot 코딩 에이전트의 진행 상황을 추적하고 세부 정보를 확인할 수 있습니다. 세션을 클릭하여 에이전트가 수행하는 작업의 세부 정보를 확인합니다.

      <img width="40%" alt="agent-session" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/agent-sessions-2.png" />

   세션 세부 정보 하단의 **View pull request** 링크를 클릭하여 에이전트가 작업 중인 Pull Request에 접근할 수 있습니다.

      <img width="40%" alt="view-pull-request" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/view-pull-request.png" />

6. **오픈 Pull Request 확인**: **Copilot Space**에서도 Pull Request 상태를 확인할 수 있습니다.

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > check open pull requests
   > ```

   <img width="40%" alt="check-open-prs" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/check-open-prs-3.png" />

> [!NOTE]
> 코딩 에이전트는 일반적으로 작업을 완료하는 데 5-15분이 걸립니다. Pull Request 내에서 Copilot 코딩 에이전트가 수행하는 작업을 추적하려면 **View session** <img width="10%" alt="view-session" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/view-session.png" /> 을 클릭하여 진행 상황을 실시간으로 확인할 수 있습니다.

7. **리뷰 및 머지**: Pull Request가 준비되면:

   a. **리뷰 제출**: 댓글을 남기고(선택사항), **Approve**를 클릭한 후 **Submit review**를 누릅니다

      <img width="70%" alt="add-review" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-review.png" />

      <img width="50%" alt="submit-review" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/submit-review.png" />

   b. **머지**: **Ready for review**를 선택한 후, **Merge pull request**를 클릭하고 **Confirm merge**를 누릅니다

      <img width="50%" alt="ready-for-review" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/ready-for-review.png" />
      <img width="50%" alt="merge-pull-request" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/merge-pull-request.png" />

<details>
<summary>문제가 있나요? 🤷</summary>

- 분석에서 식별된 가장 영향력 있는 개선 사항에 집중하세요
- 템플릿, 체크리스트 추가 또는 기존 프로세스 명확화를 고려하세요
- 일반적인 개선 사항에는 역할 명확화, 커뮤니케이션 프로토콜, 의사결정 프레임워크가 포함됩니다
- 예시 추가나 단계 명확화 같은 작은 개선도 가치가 있습니다

</details>
