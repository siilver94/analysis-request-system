# CLAUDE.md — AI 협업용 프로젝트 컨텍스트

이 앱은 Power Fx 문법을 직접 쓰기보다 요구사항을 말로 설명하고 Claude가 구조와 수식을 잡는 방식으로 개발했습니다.
이 문서는 그 과정에서 세션이 바뀌어도 맥락이 끊기지 않도록 유지해 온 컨텍스트 파일입니다.
새 세션을 시작할 때 이 파일과 최신 `PowerApps/WorkRequest_Screen.yaml`을 함께 첨부합니다.

> 공개 저장소용으로 이메일·이름·조직명은 예시 값으로 바꿔 두었습니다.

---

## 1. 프로젝트 기본 정보

- **앱**: 사내 연구소 해석(CAE) 의뢰 현황판
- **플랫폼**: Power Apps Canvas App, Microsoft Teams 탭으로 배포
- **수식 언어**: Power Fx
- **데이터**: SharePoint List만 사용

### 절대 제약 (추가 라이선스 없음)

- Dataverse 사용 불가, SharePoint List만 사용
- 프리미엄 커넥터, HTTP 요청, 유료 기능 제안 금지
- 자동화는 표준 커넥터만 사용 (Office 365 Outlook, OneDrive for Business)
- Word Online 커넥터의 PDF 변환은 프리미엄이라 사용 불가. OneDrive `Convert file`(표준)로 대체

---

## 2. 데이터 소스 (SharePoint List)

| List | 역할 |
|--|--|
| Analysis_Request_DB | 의뢰 메인 (현재 상태). 업무_계정·프로젝트명 포함 |
| Analysis_Request_Revision_DB | 수정 이력 + Revision별 첨부 |
| Analysis_Request_Log_DB | 처리 로그 |
| Analysis_Report_DB | 보고서 전용 (의뢰 첨부와 분리) |
| UserInfo_DB | 사용자 (이름_한글, e-mail, 부문, 팀, 직급2) |
| Project_DB | 조직 공용 프로젝트 목록. 읽기전용 참조 |

컬럼 전체 정의는 `sharepoint/sharepoint_schema.md`를 기준으로 합니다.

- **LogType(Choice)**: Submit, Modify, TeamLeaderApprove, TeamLeaderReject, VAApprove, VAReject, Assign, ProgressUpdate, Complete, AssigneeChanged, TitleChanged.
  새 값을 코드에서 쓰기 전에 SharePoint 선택지에 먼저 추가할 것.
- **Revision_DB의 커스텀 컬럼은 전부 Required 해제**. 첨부 폼이 첨부만 제출하고 나머지는 OnSuccess에서 Patch하기 때문. Title은 건드리지 않음.
- **Project_DB는 공용 리스트**라 이 앱에서 스키마를 바꾸지 않음. 값은 선택 시점에 텍스트로 복사해 저장(스냅샷).

---

## 3. 상태 흐름과 역할

### Status

PendingTeamLeader → PendingVAApproval → InProgress → Completed (어느 승인 단계에서든 Rejected 가능)

### 역할별 처리 영역

| 역할 | 컨테이너 | 표시 조건 |
|--|--|--|
| 일반 의뢰자 | `conRequesterAction` | 본인 의뢰 + 미완료 단계 + `!varIsTeamLeader` |
| 팀장·소장·이사 | `conLeaderAction` | `varIsTeamLeader`(직급2 기준) + PendingTeamLeader. 본인 의뢰도 결재 가능 |
| VA 승인자 | `conVAApproveAction` | `varIsVAApprover`(이메일 고정값 2명). 담당자 지정 + 승인·반려 |
| 담당자 | `conWorkerAction` | InProgress + AssigneeEmail이 본인 |
| 가상검증팀 전원 | (조회·제목 수정·보고서 수정) | `varIsVATeamMember` (`varMyTeam = "가상검증팀"`) |

### 조회 권한과 처리 권한 분리 [중요]

- **조회**: 가상검증팀 전원이 세 갤러리 전체를 열람
- **처리(담당자 지정·승인·반려)**: VA 승인자 2명만
- 갤러리 Items의 최상위 조건은 `varIsAdmin || varIsVATeamMember`. VA 승인자도 가상검증팀 소속이라 별도 분기 없음

---

## 4. 주요 변수

- 사용자: varMyEmail, varMyName, varMyDept, varMyTeam, varMyJobGrade, varMyInfo
- 역할: varIsTeamLeader, varIsVAApprover, varIsVATeamMember, varIsAssigneeManager(가상검증팀 팀장 전용, 진행 중 담당자 변경), varIsAdmin, varVAApprover1Email, varVAApprover2Email
- 선택·모드: varSelectedRequest, varRequestMode(View/New/Edit), varSavedRequestMode, varShowRequestPopup, varSelectedRevision
- 신규 등록: varNewRequestNo, varNewRequestIDKey, varRequesterLeaderInfo
- Revision 저장: varLatestRevision, varNewRevisionNo, varSnapshotTitle, varSnapshotProduct, varSnapshotPart, varSnapshotReason, varSnapshotCondition, varSnapshotWorkCategory, varSnapshotProjectName, varRevisionComment
- 담당자 변경: varOldAssigneeEmail, varOldAssigneeName, varNewAssigneeEmail, varNewAssigneeName (Refresh 전 선캡처용)
- 제목 인라인 수정: varTitleEditMode, varTitleEditInput
- 보고서: varReportRecord, varReportEditMode
- PDF: varPdfResult(흐름 반환값, `.pdflink`), varApproveLog
- 필터: varDateFrom, varDateTo, varPeriodFilter, varIncludeCompleted, varIncludeRejected
- 컬렉션: colPeriodOptions, colWorkCategoryOptions, colProjectList
- 기타: varShowToast, varToastMessage

---

## 5. 이메일 발송 패턴

표준 커넥터 Office 365 Outlook 사용.

    Office365Outlook.SendEmailV2(
        받는사람,
        제목,
        "<div style='font-family:Segoe UI;'> ... HTML 본문 ... </div>",
        { IsHtml: true, Importance: "High" }   // 또는 "Normal"
    )

발송 시점:

| 시점 | 받는 사람 |
|--|--|
| 등록 | 요청자 팀장 |
| 팀장 승인 | VA 승인자 2명, 요청자 |
| 팀장 반려 | 요청자 |
| VA 승인(담당자 지정) | 담당자, 요청자 |
| VA 반려 | 요청자 |
| 의뢰 수정 | 담당자 (지정된 경우) |
| 진행 정보 저장 | 요청자 |
| 담당자 변경 | 새 담당자, 요청자 |
| 작업 완료 | 요청자, 요청자 팀장, 가상검증팀 전원 |

- 본문에 앱 바로가기 링크를 넣지 않음. 앱을 게시할 때마다 URL이 바뀌어 링크가 금방 깨짐.
- 팀 전원 발송은 `ForAll(Filter(UserInfo_DB, 팀 = "가상검증팀"), SendEmailV2(...))`. 소규모 팀 전제.

---

## 6. 의뢰번호 체계 (RequestNo)

형식: `CAE` + 연도 2자리 + 순번 3자리 (예: CAE26001)

`frmAnalysisRequest.OnSuccess`의 신규 등록 블록에서 생성:

    Set(
        varNewRequestNo,
        "CAE" &
        Text(Year(Now()) - 2000, "00") &
        Text(CountRows(Filter(Analysis_Request_DB, Year(SubmittedAt) = Year(Now()))) + N, "000")
    )

- `N`은 시스템 도입 전에 수기로 관리하던 번호에 이어 붙이기 위한 오프셋. 처음부터 쓰면 `1`
- 연도가 바뀌면 순번이 다시 시작. 단, 오프셋을 `1`로 되돌려야 `001`부터 시작함
- 동시 등록 시 번호가 겹칠 수 있음. 소규모 사용을 전제로 감수한 제약

---

## 7. 해석 의뢰서 PDF 출력 (Power Automate)

상세 정의는 `PowerAutomate/README.md`.

- Canvas 앱의 `Print()`는 화면 뷰포트에 묶여 긴 문서 하단이 잘림. AutoHeight, 브라우저 인쇄 모두 실패해 흐름으로 분리
- 흐름 `해석보고서_PDF생성`: Power Apps(V2) 트리거(텍스트 11개) → Create file(HTML) → Convert file(PDF) → Create file(PDF 저장) → Create share link → Respond
- 앱 호출: `btnPrintReport.OnSelect`에서 `'해석보고서_PDF생성'.Run(...)` 후 `Launch(varPdfResult.pdflink)`
- `Convert file`과 `Create share link`의 File에는 Path가 아니라 **Id**
- 공유 범위는 **Organization**
- 흐름은 **솔루션에 포함**되어야 Teams 기반 Studio에서 보임. 앱과 **같은 환경**이어야 함

---

## 8. 기능별 구현 메모

### 진행 중 담당자 변경 (가상검증팀 팀장 전용)

- `varIsAssigneeManager`가 true인 사용자에게만 InProgress 상태에서도 `conVAApproveAction` 표시
- InProgress일 때는 담당자 콤보박스와 `btnChangeAssignee`만 보이고 승인·반려는 숨김
- `btnChangeAssignee`는 **선캡처 패턴 필수**: `drpAssignee.Selected`는 Refresh 뒤 초기화되므로 Patch·메일 전에 변수에 담아 둠
- Patch + 로그(AssigneeChanged) + 새 담당자·요청자 메일

### 제목 인라인 수정 (가상검증팀 전원)

- `Container2`의 연필 아이콘(`iconEditTitle`)으로 `varTitleEditMode` 전환
- `btnTitleSave`: Title Patch + 로그(TitleChanged) + Refresh
- 모든 상태에서 가능

### 업무_계정·프로젝트명 연동

- `OnVisible`에서 `colWorkCategoryOptions`(고정 4개)와 `colProjectList`(Project_DB 필터 결과)를 캐싱
- `drpProjectName.Items`는 선택한 업무_계정으로 `colProjectList`를 필터
- 두 값 모두 `btnRequestSave`에서 필수 검증하고, 스냅샷 변수로 Revision에도 저장

### 완료 건 보고서 수정 (가상검증팀 전원)

- `frmReportView`(FormViewer, 읽기전용)와 `frmReportEdit`(Form, 편집용)를 같은 자리에 두고 `varReportEditMode`로 전환
- FormViewer는 편집 모드가 없고, Attachments 값을 직접 Patch하면 형식 불일치 오류가 나므로 Form + `SubmitForm` 경유

---

## 9. Revision별 첨부파일 분리

### 모델

"Revision 행 = 그 시점에 저장된 버전(텍스트 스냅샷 + 그때 올린 파일)"

    최초 등록  → Rev.1 생성 (LastRevisionNo = 1)
    1차 수정   → Rev.2 생성 (새 텍스트 + 새 첨부)
    현재·최신  = 가장 높은 RevisionNo

- 이미 저장된 SharePoint 첨부는 List 사이에서 복사할 수 없음. 수정 시 파일은 "새로 올리기"
- 첨부는 반드시 Form을 통해 저장 (Patch로 직접 첨부 불가)

### 저장 흐름 (폼 체이닝)

    btnRequestSave.OnSelect
      → 검증 + 스냅샷 변수 저장 + varNewRevisionNo 계산 + SubmitForm(frmAnalysisRequest)
    frmAnalysisRequest.OnSuccess
      → 신규/수정 후처리 Patch + 로그 + 메일 + SubmitForm(frmRevisionAttach)
    frmRevisionAttach.OnSuccess
      → Revision 행 메타 Patch + Refresh + 폼 초기화 + 팝업 닫기 + 토스트

### 관련 컨트롤

- `frmRevisionAttach`: Revision_DB 바인딩, 새 첨부 업로드용
- `frmRequestAttachmentView`: 조회 화면 첨부. Item = `varLatestRevision`
- `frmPrevRevAttachView`: 수정 화면에서 이전 버전 첨부를 읽기 전용으로 표시
- `frmAnalysisRequest` 안의 첨부 DataCard는 `Visible = false`

`varLatestRevision`은 세 갤러리의 클릭 영역 `OnSelect` 맨 앞에서 설정:

    Set(varLatestRevision, LookUp(Analysis_Request_Revision_DB,
        RequestIDKey = ThisItem.RequestIDKey && RevisionNo = ThisItem.LastRevisionNo))

---

## 10. 알려진 패턴과 주의사항

- **컨트롤 Selected 값은 선캡처**: Refresh 뒤 초기화되므로 Patch·메일 전에 변수로 저장
- **FormViewer는 편집 불가**: 편집이 필요하면 Form 컨트롤 + SubmitForm
- **후처리는 OnSuccess에**: SubmitForm 뒤에 이어 쓴 수식은 저장 완료를 기다리지 않음
- **Refresh 후 LookUp**: 최신값이 필요하면 Refresh 다음에 다시 조회
- **Choice 컬럼**: 비교는 `.Value`, Patch는 `{ Value: "..." }`
- **`in` 연산자와 `Year()` 필터는 위임되지 않음**: 데이터 행 한도 안에서만 정확. 건수가 늘면 날짜 범위 비교로 교체 필요
- **흐름**: File은 Id, 공유는 Organization, 솔루션 포함, 앱과 같은 환경

---

## 11. 작업 컨벤션

- 수식 앞에 `=`를 붙이지 않음 (Studio에 그대로 붙여 넣기 위함)
- 수식을 줄 때 적용 위치(컨트롤, 속성, 화면)를 명시
- 수식 아래에 "이 수식이 하는 일"을 한 줄로 요약
- 기존 수식 수정은 부분 diff가 아니라 해당 속성 전체 교체본으로
- 한 번에 하나씩 적용하고 화면으로 확인한 뒤 다음 단계 진행
- `*.msapp`은 커밋하지 않음 (테넌트 정보 포함)

---

## 12. 남은 과제

- 수정 이력에서 Revision을 눌렀을 때 그 시점 첨부파일을 보여 주는 화면
- VA 승인자·관리자 이메일 고정값을 UserInfo_DB 컬럼 기반으로 전환
- 의뢰번호 채번의 동시성 보완
