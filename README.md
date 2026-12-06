# 해석 의뢰 시스템 (Analysis Request System)

사내 연구소의 **해석(CAE) 의뢰를 등록부터 결재, 진행, 완료까지 한 화면에서 관리**하는 Power Apps Canvas 앱입니다.
Microsoft Teams 탭으로 배포하고 데이터는 SharePoint List에 저장하며, **추가 라이선스 없이** Microsoft 365 기본 범위 안에서만 구현했습니다.

> A Power Apps canvas app that runs a CAE analysis-request workflow (submit → two-step approval → assignment → progress → completion) inside Microsoft Teams. Built only on SharePoint Lists and standard connectors, with no premium licensing.

![칸반 현황판](docs/images/board.png)

> 이 저장소의 화면 이미지는 실제 화면 구성을 **가상 데이터로 재구성한 예시**입니다. 코드와 문서의 이메일·이름·조직명도 모두 예시 값으로 바꿔 두었습니다.

---

## 무엇을 해결하나

해석 의뢰를 메일이나 구두로 주고받으면 다음과 같은 문제가 생기기 쉽습니다.

- 의뢰가 지금 어느 단계에 있는지 요청자가 알기 어렵다
- 누가 언제 승인했는지 기록이 남지 않는다
- 의뢰 내용이 바뀌면 이전 버전과 첨부파일을 추적하기 어렵다
- 해석팀 안에서 누가 어떤 건을 맡고 있는지 한눈에 보이지 않는다

이 앱은 의뢰 한 건을 하나의 카드로 만들고, 상태가 바뀔 때마다 로그와 알림 메일을 남겨 이 문제를 줄입니다.

---

## 주요 기능

| 기능 | 설명 |
|--|--|
| 칸반 현황판 | 시작전 · 진행중 · 완료 3열. 역할에 따라 보이는 건이 달라짐 |
| 2단계 결재 | 요청자 팀장 승인 → 해석팀 승인자가 담당자를 지정하며 승인 |
| 수정 이력 (Revision) | 수정할 때마다 내용 스냅샷과 첨부파일을 버전별로 따로 보관 |
| 진행 관리 | 담당자가 진행률 · 예상 완료일 · 작업 메모를 갱신 |
| 보고서 관리 | 완료 보고서를 별도 List에 보관. 완료 후에도 해석팀이 교체 가능 |
| PDF 의뢰서 출력 | 결재란이 포함된 한 장짜리 PDF를 Power Automate로 생성 |
| 알림 메일 | 등록 · 승인 · 반려 · 배정 · 수정 · 진행 · 담당자 변경 · 완료 시 자동 발송 |
| 프로젝트 연동 | 등록 시 업무 계정과 프로젝트를 조직 공용 목록에서 선택 |
| 조회 필터 | 연도, 검색어(제목 · 요청자 · 의뢰번호), 완료 · 반려 포함 여부 |

<table>
<tr>
<td width="62%"><img src="docs/images/detail.png" alt="의뢰 상세 화면"></td>
<td><img src="docs/images/pdf-output.png" alt="PDF 의뢰서"></td>
</tr>
<tr>
<td align="center">의뢰 상세: 처리 현황 타임라인, 수정 이력, 역할별 처리 영역</td>
<td align="center">PDF 의뢰서 출력 결과</td>
</tr>
</table>

---

## 업무 흐름

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PendingTeamLeader: 의뢰 등록
    PendingTeamLeader --> PendingVAApproval: 팀장 승인
    PendingTeamLeader --> Rejected: 팀장 반려
    PendingVAApproval --> InProgress: 해석팀 승인 + 담당자 지정
    PendingVAApproval --> Rejected: 해석팀 반려
    InProgress --> InProgress: 진행 정보 갱신 / 담당자 변경
    InProgress --> Completed: 보고서 업로드 후 완료
    Completed --> [*]
    Rejected --> [*]
```

| 상태 값 | 화면 표시 | 칸반 열 |
|--|--|--|
| `PendingTeamLeader` | 팀장 승인대기 | 시작전 |
| `PendingVAApproval` | 가상검증 승인대기 | 시작전 |
| `InProgress` | 진행중 | 진행중 |
| `Completed` | 완료 | 완료 |
| `Rejected` | 반려 | 완료 (반려 포함 토글) |

---

## 역할과 권한

| 역할 | 판단 기준 | 볼 수 있는 건 | 할 수 있는 일 |
|--|--|--|--|
| 일반 요청자 | 로그인 사용자 | 본인이 등록했거나 담당하는 건 | 등록, 완료 전 수정, 팀장 승인 전 삭제 |
| 팀장 · 소장 · 이사 | 사용자 목록의 직급 | 본인 건 + 팀원 건 | 팀원 의뢰 승인 · 반려 |
| 해석팀 승인자 | 고정된 이메일 2명 | 전체 | 담당자 지정, 승인 · 반려 |
| 해석팀 팀장 | 고정된 이메일 1명 | 전체 | 진행 중인 건의 담당자 변경 |
| 해석팀 전원 | 사용자 목록의 팀 | 전체 | 제목 수정, 완료 보고서 교체 |
| 담당자 | 의뢰에 지정된 사람 | 본인 담당 건 | 진행 정보 저장, 보고서 업로드, 완료 처리 |

조회 권한과 처리 권한을 분리한 것이 핵심입니다. 해석팀은 서로의 업무를 모두 볼 수 있지만, 승인과 담당자 지정은 정해진 승인자만 할 수 있습니다.

---

## 구조

```mermaid
flowchart LR
    U["사용자<br/>(Teams 탭)"] --> A["Power Apps<br/>Canvas App"]
    A <--> S[("SharePoint Lists<br/>의뢰 · 이력 · 로그 · 보고서 · 사용자")]
    A -->|알림 메일| O["Office 365 Outlook"]
    A -->|PDF 요청| F["Power Automate 흐름"]
    F --> D["OneDrive for Business<br/>HTML → PDF 변환"]
    D -->|공유 링크| A
```

| 구성 요소 | 사용 기술 | 비고 |
|--|--|--|
| 화면 · 로직 | Power Apps Canvas App (Power Fx) | 단일 화면 + 팝업 구조 |
| 데이터 | SharePoint List 6개 | Dataverse 미사용 |
| 알림 | Office 365 Outlook 커넥터 | 표준 커넥터 |
| PDF | Power Automate + OneDrive for Business | 표준 커넥터. Word Online(프리미엄) 미사용 |
| 배포 | Microsoft Teams 탭 | Teams 안의 Power Apps Studio에서 개발 |

자세한 내용은 [docs/architecture.md](docs/architecture.md)를 참고하세요.

---

## 저장소 구성

```
analysis-request-system/
├─ README.md
├─ PowerApps/
│  └─ WorkRequest_Screen.yaml      앱 화면 전체 코드 (Power Apps YAML)
├─ PowerAutomate/
│  ├─ README.md                    PDF 생성 흐름 정의와 앱 호출 코드
│  └─ report_template.html         PDF용 HTML 템플릿
├─ sharepoint/
│  └─ sharepoint_schema.md         SharePoint List 컬럼 정의
├─ docs/
│  ├─ architecture.md              데이터 모델, 저장 흐름, 권한 구조
│  ├─ setup-guide.md               같은 환경을 직접 구성하는 방법
│  ├─ lessons-learned.md           개발하며 부딪힌 제약과 해결 방법
│  └─ images/                      예시 화면
├─ CLAUDE.md                       AI 협업용 프로젝트 컨텍스트
├─ CHANGELOG.md
├─ CONTRIBUTING.md
├─ SECURITY.md
└─ LICENSE.md
```

---

## 직접 구성해 보려면

1. [sharepoint/sharepoint_schema.md](sharepoint/sharepoint_schema.md)대로 SharePoint List를 만듭니다.
2. Teams에서 Power Apps 앱을 만들고 List와 Office 365 Outlook을 데이터로 연결합니다.
3. `PowerApps/WorkRequest_Screen.yaml`을 Studio에 붙여 넣습니다.
4. 코드의 예시 이메일(`@example.com`)을 실제 승인자 · 관리자 주소로 바꿉니다.
5. [PowerAutomate/README.md](PowerAutomate/README.md)대로 PDF 흐름을 만들어 앱에 추가합니다.

단계별 설명과 역할별 테스트 항목은 [docs/setup-guide.md](docs/setup-guide.md)에 있습니다.

---

## 개발하며 배운 것

무료 범위 안에서 만들다 보니 플랫폼 제약을 여러 번 우회해야 했습니다. 같은 문제를 겪는 분께 도움이 될 만한 내용을 [docs/lessons-learned.md](docs/lessons-learned.md)에 정리했습니다.

- Canvas 앱의 `Print()`는 화면 크기를 넘는 문서를 출력하지 못한다
- SharePoint 첨부파일은 List 사이에서 복사할 수 없다
- 컨트롤의 선택값은 `Refresh` 뒤에 사라진다
- Power Automate 파일 액션은 경로가 아니라 파일 Id를 요구한다
- Teams용 Power Apps Studio는 솔루션 안의 흐름만 인식한다

---

## 알려진 한계

- **채번 동시성**: 의뢰번호를 건수 기반으로 만들기 때문에 두 사람이 동시에 등록하면 번호가 겹칠 수 있습니다.
- **고정된 승인자**: 해석팀 승인자와 관리자가 코드에 이메일로 들어 있어, 바뀌면 앱을 수정해 다시 게시해야 합니다.
- **위임(Delegation)**: 일부 필터가 SharePoint로 위임되지 않아 데이터 행 한도(기본 500, 최대 2,000) 안에서만 정확합니다. 연간 건수가 많은 조직에는 맞지 않습니다.
- **첨부 유지**: 의뢰를 수정할 때 이전 버전의 첨부파일은 자동으로 넘어오지 않습니다. 유지하려면 다시 올려야 합니다.

---

## 개발 방식

1인 개발 프로젝트이며, 요구사항을 설명하고 AI(Claude)가 구조와 Power Fx 수식을 제안하는 방식으로 진행했습니다. 세션 간 맥락을 잇기 위해 사용한 컨텍스트 문서를 [CLAUDE.md](CLAUDE.md)에 그대로 두었습니다.

## 라이선스

참고용으로 공개한 저장소이며 오픈소스가 아닙니다. 자세한 조건은 [LICENSE.md](LICENSE.md)를 확인하세요.
