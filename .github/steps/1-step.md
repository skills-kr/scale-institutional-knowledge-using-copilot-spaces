## 1단계: Copilot Space 생성 및 초기 설정

이 단계에서는 Copilot Space를 만들고, OctoAcme의 프로젝트 관리 지식 허브로 활용할 수 있도록 최소한의 컨텍스트를 제공합니다.

### Spaces 사용이 사용량에 미치는 영향은?

Space에서 제출하는 질문은 Copilot Chat 요청으로 계산됩니다.

- Copilot Free 사용자인 경우, 이 사용량은 월별 채팅 한도에 포함됩니다.
- 프리미엄 모델과 함께 Spaces를 사용하는 경우, 프리미엄 사용량 할당에 포함됩니다. 프리미엄 모델에 제출하는 각 질문은 모델의 배율로 곱해진 하나의 프리미엄 요청으로 계산됩니다. 각 모델에 적용되는 배율에 대한 자세한 내용은 [GitHub Copilot의 요청](https://docs.github.com/en/copilot/managing-copilot/understanding-and-managing-copilot-usage/understanding-and-managing-requests-in-copilot#model-multipliers)을 참조하세요.

- [Copilot Spaces 사용하기](https://docs.github.com/en/copilot/how-tos/provide-context/use-copilot-spaces/)

### 📖 이론: Copilot Spaces를 지식 허브로 활용하기

GitHub Copilot Spaces는 프로세스 문서를 저장, 검색 및 정제할 수 있는 협업 환경을 제공하여 팀이 조직의 지식을 중앙화하고 민주화할 수 있게 합니다. 리포지토리를 소스로 연결하면, Copilot Spaces가 문서와 이슈 템플릿을 인덱싱하여 모든 팀원이 쉽게 접근하고 활용할 수 있게 합니다. 이 접근 방식은 특정 개인 의존도를 줄이고, 온보딩을 가속화하며, 프로젝트 관리 프로세스의 일관성과 반복성을 보장합니다.

시작하려면 Copilot Spaces 접근 권한과 프리미엄 요청 단위가 포함된 GitHub Copilot 플랜이 필요합니다. Space에서의 각 프롬프트는 사용량 할당에 포함되므로 플랜의 한도에 주의하세요. 자세한 내용은 [GitHub Copilot 플랜](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans)과 [Copilot 요청](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)을 참조하세요.

> [!IMPORTANT]
> Copilot 무료 플랜을 사용 중이거나 프리미엄 사용량 할당에 영향을 우려하는 경우, 가능하다면 **0x** 모델 또는 **Auto**를 사용하세요. 이 모델들은 프리미엄 요청 단위를 소비하지 않습니다. 자세한 내용은 [GitHub Copilot 플랜](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans)과 [Copilot 요청](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)을 참조하세요.

### ⌨️ 활동: OctoAcme 프로젝트 관리 허브 Copilot Space 생성

1. GitHub Copilot Spaces https://github.com/copilot/spaces 으로 이동합니다 (이 기능에 대한 접근 권한이 있는지 확인하세요)
1. **Create Space** 버튼을 클릭합니다
1. Space 이름을 입력합니다:

   > ```text
   > OctoAcme Project Management Hub
   > ```

1. **Create Space**를 클릭합니다

   <img width="50%" alt="copilot-spaces-create-space" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-create-space.png" />

   설명을 추가합니다:

      > ```text
      > Centralizing and democratizing project management knowledge
      > for the OctoAcme organization
      > ```

      <img width="50%" alt="copilot-spaces-description" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-description.png" />

### ⌨️ 활동: Copilot Space에 지침 추가

1. 새로 생성한 Copilot Space에서 **Instructions** 박스를 찾아 클릭합니다

   <img width="50%" alt="copilot-spaces-instructions" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-instructions.png" />

1. 리포지토리와 그 목적에 대한 컨텍스트를 제공하기 위해 다음 지침을 추가합니다

   > ```markdown
   > ## Program process documents
   >
   > - Stored in `docs/`
   >
   > ### Purpose of this Copilot Space
   >
   > - Centralize scattered project management knowledge in Copilot Spaces
   > - Convert tacit team insights into searchable, versioned artifacts
   > - Give all team members equal access to processes, decisions, and rationale
   > - Connect a repository as a structured knowledge source
   > - Extract, refine, and standardize workflows collaboratively
   > - Feed validated improvements back into living documentation
   > - Accelerate onboarding and reduce single-person dependency risk
   > - Enable consistent, repeatable project execution
   >
   > ## Issue templates for program process documents
   >
   > - Stored in `.github/ISSUE_TEMPLATE/`
   > ```

   완료하면 다음과 같이 보여야 합니다:

   <img width="50%" alt="copilot-spaces-instructions-detail" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/copilot-spaces-instructions-detail.png" />

1. **Save**를 클릭합니다

### ⌨️ 활동: 복제한 리포지토리를 Copilot Space의 소스 리포지토리로 추가

1. 새로 생성한 Copilot Space에서 <img width="15%" alt="add-sources-button" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-sources-button.png" /> 버튼을 찾습니다
1. **Add files from repository**를 클릭합니다
   - 아래에 표시된 이 실습용 GitHub 리포지토리를 복사하여 붙여넣습니다.
   - 검색에 이름을 입력해도 되고, 아래 이름을 복사/붙여넣기 해도 됩니다.

     > ```text
     > {{full_repo_name}}
     > ```

   - 이렇게 하면 Copilot이 리포지토리의 프로젝트 관리 문서와 프로세스에 접근할 수 있습니다

1. `docs`와 `.github/ISSUE_TEMPLATE` 폴더를 선택하고 **Add**를 클릭합니다
1. 소스 목록에 리포지토리가 나타나는지 확인합니다

   <img width="30%" alt="add-sources" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-sources.png" />
   <img width="30%" alt="add-sources-repository" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-sources-repository.png" />
   <img width="30%" alt="add-sources-repository-files" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/add-sources-repository-files.png" />

### ⌨️ 활동: OctoAcme 프로젝트 관리 문서용 README 이슈 생성

- Copilot 대화 인터페이스에서 다음을 프롬프트합니다:

  > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
  >
  > ```prompt
  > Create an issue in the repository {{full_repo_name}} for a README for OctoAcme Project Management Docs
  > that has links to all the docs in the docs folder.
  > - The README should also contain a brief summary of the project management processes used by OctoAcme.
  > - Make sure README, project management processes summary, and links are in the title of the issue.
  > - Use the "Add Content to Project Management Process Docs" template.
  >  - Which process document do you want to update? "<new document>"
  >  - Fill in the other fields
  > ```

**Create** 버튼을 클릭하여 이 이슈를 리포지토리에 추가할 수 있습니다.

<details>
<summary> 📷 이슈 초안 스크린샷 보기</summary>

<img width="50%" alt="readme-issue-drafted" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/readme-issue-drafted.png" />

</details>
링크를 복사하거나 새 탭에서 열어 새로 생성된 이슈를 확인할 수 있습니다

<details>
<summary> 📷 생성된 이슈 스크린샷 보기</summary>

<img width="50%" alt="readme-issue-created" src="https://raw.githubusercontent.com/skills-kr/scale-institutional-knowledge-using-copilot-spaces/main/.github/images/readme-issue-created.png" />

</details>

<details>
<summary>문제가 있나요? 🤷</summary>

- GitHub Copilot Spaces에 대한 접근 권한이 있고 리포지토리가 소스로 추가되었는지 확인하세요
- Copilot이 인덱싱할 수 있도록 리포지토리에 공개적으로 접근 가능해야 합니다
- 리포지토리 인덱싱은 크기에 따라 몇 초에서 몇 분까지 걸릴 수 있습니다

</details>
