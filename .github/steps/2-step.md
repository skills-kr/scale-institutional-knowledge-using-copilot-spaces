## 2단계: 프로젝트 관리 프로세스 탐색 및 요약, README 생성

이 단계에서는 다음을 수행합니다:

- docs/ 폴더의 프로세스 문서 탐색 (예: project-lifecycle.md, roles-responsibilities.md, communication-plan.md)
- Copilot Space에서 3-4 문단의 요약 생성 (워크플로우, 역할, 커뮤니케이션, 품질)
- 해당 요약을 사용하여 README에 대한 기존 이슈 첨부
- 모든 프로세스 문서에 대한 링크와 간략한 개요를 포함하는 README를 추가하는 Pull Request 생성

### 📖 이론: 이슈 첨부 및 GitHub Copilot 코딩 에이전트에 할당

읽으면서 다음을 주목하세요:

- 엔드투엔드 워크플로우 단계와 핸드오프
- 정의된 역할/페르소나와 책임
- 의사결정 / 에스컬레이션 포인트
- 커뮤니케이션 주기와 채널
- 품질 게이트, 리뷰, 인수 기준

아래 프롬프트를 사용하여:

1. 문서 요약
2. 이전 이슈 첨부
3. docs/ README에 링크 + 개요를 추가하는 PR 생성

활동으로 진행하여 Copilot Space에서 제공된 프롬프트를 실행하세요.

> [!IMPORTANT]
> Copilot 무료 플랜을 사용 중이거나 프리미엄 사용량 할당에 영향을 우려하는 경우, 가능하다면 **0x** 모델 또는 **Auto**를 사용하세요. 이 모델들은 프리미엄 요청 단위를 소비하지 않습니다. 자세한 내용은 [GitHub Copilot 플랜](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans)과 [Copilot 요청](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)을 참조하세요.

### ⌨️ 활동: 프로젝트 관리 프로세스 문서 탐색 및 Copilot Space에서 요약

1. 요약을 생성합니다. OctoAcme가 프로젝트 관리에 사용하는 주요 프로세스를 다루는 3-4 문단이어야 합니다.

   이전 단계에서 생성한 Copilot Space를 엽니다. https://github.com/copilot/spaces 에서 **Yours**를 선택하고 **"OctoAcme Project Management Hub"**를 선택합니다

   <img width="50%" alt="copilot-spaces-yours" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-yours.png" />

2. Copilot Space에서 새 대화를 시작하고 다음을 프롬프트합니다:

   <img width="70%" alt="copilot-spaces-conversation-summary" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-conversation-summary.png" />

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > - Create a 3-4 paragraph summary of the project management processes used by OctoAcme
   >   based on the documentation in the docs folder of this repository.
   > - Focus on key workflows, personas/roles, communication strategies, and quality assurance practices.
   > ```

   <details>
   <summary> 📷 대화 출력 스크린샷 보기</summary>

   <img width="50%" alt="copilot-spaces-conversation-summary-output" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-conversation-summary-output.png" />

   </details>

### ⌨️ 활동: 이슈 첨부 및 Copilot 코딩 에이전트용 Pull Request 생성

이 활동에서는 1단계에서 생성한 이슈를 Copilot Space 대화에 연결하고, 코딩 에이전트를 사용하여 자동으로 Pull Request를 생성합니다.

1. **이슈 번호 확인**: [https://github.com/{{full_repo_name}}/issues](https://github.com/{{full_repo_name}}/issues) 로 이동하여 1단계에서 생성한 이슈 번호를 확인합니다 (프로젝트 관리 문서용 README 생성에 대한 것이어야 합니다)

2. **대화에 이슈 첨부**: Copilot Space에서 다음을 입력합니다 (`#`을 실제 이슈 번호로 교체):

> [!IMPORTANT]
> 아래 이슈 참조를 입력한 후, 메시지를 보내지 않고 대화에 추가하려면 **\<SHIFT\> + \<ENTER\>**를 누르세요.

   ```text
   @{{full_repo_name}}/issues/#
   ```

   (예: 이슈가 #2이면, `@{{full_repo_name}}/issues/2`를 입력합니다)

3. **이슈 첨부 확인**: 대화에 이슈 제목과 세부 정보가 나타나는지 확인합니다

4. **Pull Request 생성**: 이제 다음 프롬프트를 보내 Pull Request를 생성합니다:

   <img width="80%" alt="repository-issue-pr-creation" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/repository-issue-pr-creation-step2.png" />

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > - Using the github-coding-agent tool create a pull request based on the attached issue.
   > - The README should also contain a brief overview of the project management processes
   >   used by OctoAcme based on the summary we just created.
   > - The README should be in the `docs/` folder
   > - Add this pull request to the attached issue.
   > - Add {{login}} as a reviewer for the pull request
   > ```

5. **코딩 에이전트 허용**: 프롬프트가 나타나면 **Allow**를 선택하여 코딩 에이전트가 리포지토리에서 작업할 수 있도록 합니다

   <img width="50%" alt="copilot-coding-agent-allow" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-coding-agent-allow.png" />

6. **진행 상황 모니터링**: Copilot 코딩 에이전트가 Pull Request를 작성 중이라는 알림을 받게 됩니다.

   코딩 에이전트의 진행 상황을 확인하는 두 가지 방법이 있습니다

   #### 방법 1: 리포지토리에서 Pull Requests 확인

   리포지토리로 이동하여 **Pull requests**를 클릭하고 해당 Pull Request를 선택하여 진행 상황을 확인합니다:

      <img width="70%" alt="pull-requests" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/pull-requests.png" />

   #### 방법 2: Copilot Space 왼쪽의 Agent sessions에서 확인

   왼쪽의 **Agent sessions**에서 Copilot 코딩 에이전트의 진행 상황을 추적하고 세부 정보를 확인할 수 있습니다. 세션을 클릭하여 에이전트가 수행하는 작업의 세부 정보를 확인합니다.

      <img width="40%" alt="agent-session-1" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/agent-sessions-1.png" />

   세션 세부 정보 하단의 **View pull request** 링크를 클릭하여 에이전트가 작업 중인 Pull Request에 접근할 수 있습니다.

      <img width="40%" alt="view-pull-request" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/view-pull-request.png" />

7. **오픈 Pull Request 확인**: **Copilot Space**에서도 Pull Request 상태를 확인할 수 있습니다.

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > check open pull requests
   > ```

   <img width="40%" alt="check-open-prs" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/check-open-prs-2.png" />

   Copilot Space의 Pull Request 링크를 클릭하여 PR 세부 정보를 보고 코딩 에이전트의 진행 상황을 모니터링합니다.

> [!NOTE]
> 코딩 에이전트는 일반적으로 작업을 완료하는 데 5-15분이 걸립니다. Pull Request 내에서 Copilot 코딩 에이전트가 수행하는 작업을 추적하려면 **View session** <img width="10%" alt="view-session" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/view-session.png" /> 을 클릭하여 진행 상황을 실시간으로 확인할 수 있습니다.

8. **리뷰 및 머지**: Pull Request가 준비되면:

   a. **리뷰 제출**: 댓글을 남기고(선택사항), **Approve**를 클릭한 후 **Submit review**를 누릅니다

      <img width="70%" alt="add-review" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-review.png" />

      <img width="50%" alt="submit-review" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/submit-review.png" />

   b. **머지**: **Ready for review**를 선택한 후, **Merge pull request**를 클릭하고 **Confirm merge**를 누릅니다

      <img width="50%" alt="ready-for-review" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/ready-for-review.png" />
      <img width="50%" alt="merge-pull-request" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/merge-pull-request.png" />

<details>
<summary>문제가 있나요? 🤷</summary>

- **이슈를 찾을 수 없나요?** 리포지토리의 [이슈 탭](https://github.com/{{full_repo_name}}/issues)에서 1단계에서 생성한 이슈를 확인하세요
- **이슈가 첨부되지 않나요?** `@{{full_repo_name}}/issues/#` 형식을 정확히 사용하고 있는지 확인하세요 (`#`은 실제 이슈 번호)
- **코딩 에이전트가 작동하지 않나요?** 리포지토리에서 Pull Request를 생성할 수 있는 권한이 있는지 확인하세요
- **Pull Request 생성에 실패했나요?** 코딩 에이전트가 작업하려면 이슈가 제대로 첨부되어 있어야 합니다

</details>
