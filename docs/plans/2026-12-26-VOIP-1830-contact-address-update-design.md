# VOIP-1830: 연락처 주소의 name, detail 수정과 안내 정정

## 0. 착수 검토

티켓 내용은 유효합니다. 확인 기준은 이 저장소의 main(797426f)과 서버 저장소 main(voipbin/monorepo#1896 반영)입니다.

- `update_contact_address` 는 `name`, `detail` 인자를 받지 않습니다. MCP 호출에 `name` 을 넣으면 오류 없이 버려지고 빈 본문이 전송됩니다(Python 직접 호출은 `TypeError`).
- `create_contact` 설명의 "주소 저장에 실패해도 연락처를 만들고 성공으로 답한다" 는 문단은 서버의 현재 동작과 다릅니다.
- `is_primary` 를 "종류별" 로 설명한 곳이 세 곳입니다. 서버는 연락처 전체에서 하나만 유지합니다.
- 두 주소 도구의 인자를 사용하는 다른 코드는 VoIPBin 저장소에 없습니다.

## 1. 서버 계약

| 동작 | 서버 |
|---|---|
| 생성 | 연락처, 주소, 태그를 한 트랜잭션으로 저장 |
| 생성의 주소 충돌 | 삭제되지 않은 다른 연락처의 주소, 미연결 주소, 요청 안 중복은 409 `ADDRESS_ALREADY_EXISTS`, 아무것도 저장하지 않음 |
| 생성의 공백뿐인 target | 그 주소만 건너뛰고 성공 |
| 태그 | 존재 여부를 검사하지 않음. 같은 ID 는 한 번 저장 |
| 수정 | `target`, `name`, `detail`, `is_primary`. 생략은 유지, 빈 문자열 `name`, `detail` 은 비우기 |
| 수정의 오류 | 빈 target 400, 255자 초과 400, 연락처나 주소 없음 404, 다른 주소가 가진 target 409(요청 전체 미저장) |
| primary | 연락처당 최대 하나. true 로 주면 이전 primary 해제 |

## 2. 결정

- D1. `update_contact_address` 에 `name`, `detail` 을 `str | None = None` 으로 더합니다. `None` 은 보내지 않고 `""` 는 그대로 보냅니다. 인자 순서는 `add_contact_address` 와 같은 `target, name, detail, is_primary` 입니다. MCP 호출은 이름으로 인자를 넘기고 Python 호출처는 시험뿐입니다.
- D2. 도구에서 값을 따로 검사하지 않습니다. 서버가 400, 404, 409 로 답하고 그 사유가 그대로 전달됩니다.
- D3. 설명은 아래 문장으로 바꿉니다.
- D4. `Args:` 앞에 놓는 새 서버 사실 문단은 기존 관례대로 `PINNED_CLAIMS` 에 원문 그대로 고정합니다. 고정 문장 뒤에는 `Args:` 나 `Example:` 만 올 수 있으므로 `create_contact` 는 2.1 의 문단 하나를, `update_contact_address` 는 2.3 의 요약 줄을 뺀 두 문단을 한 항목으로 고정합니다. `Args:` 안의 문장과 `is_primary` 문장은 golden 으로 보호합니다. 고정 개수 표는 `contacts.create_contact` 2, `contacts.update_contact_address` 1 이 됩니다.
- D5. 버전은 올리지 않습니다. 이 저장소는 버전 올림을 별도 PR 로 하고 `v<버전>` GitHub release 가 PyPI 배포를 실행합니다.
- D6. README 는 도구 이름만 나열하므로 바꾸지 않습니다. `docs/plans` 의 이전 문서는 당시 기록이라 바꾸지 않습니다. `add_contact_address` 의 type 설명("Any other value is rejected")은 이번 범위가 아니어서 바꾸지 않습니다.

### 2.1 `create_contact` 설명

`is_primary` 키:

> Optional boolean; marks the contact's primary address. A contact has at most one across all types; if several are marked, the last one wins.

best-effort 문단 대신(바로 뒤는 `Example:`):

> The contact, its addresses and its tags are saved together or not at all. An address that is already registered (on another contact that has not been deleted, or on an address not linked to any contact), or that is listed twice in this call, is refused with a 409 ADDRESS_ALREADY_EXISTS and no contact is created. An address whose name, detail or target is over 255 characters is a 400 and also creates nothing. The one exception is a target made only of spaces: that address is skipped and the rest is saved. Tag IDs are not checked for existence; a repeated ID is stored once.

### 2.2 `add_contact_address` 의 `is_primary`

> Whether this becomes the contact's primary address. A contact has at most one primary address across all types.

### 2.3 `update_contact_address` 설명

> Update one of a contact's addresses.
>
> Only the arguments you pass are sent; an argument you leave out keeps its current value. Passing an empty string for name or detail clears it. Target, name and detail are limited to 255 characters.
>
> The address type cannot be changed: to change it, delete the address and add it again. A new target that is already registered (on another address of yours, including one not linked to any contact) is refused with a 409 ADDRESS_ALREADY_EXISTS, and nothing in the request is saved. An address left on a deleted contact does not count.
>
> Args:
>     contact_id: The UUID of the contact.
>     address_id: The UUID of the address to update.
>     target: The phone number (E.164) or email address. It cannot be blank.
>     name: Label for this address.
>     detail: Free-text detail for this address.
>     is_primary: True makes this the contact's primary address. A contact has at most one primary address across all types, so the previous one loses the flag. False clears the flag and promotes no other address.

## 3. 배포 순서와 호환

- 서버 변경 전의 API 는 수정 요청의 `name`, `detail` 을 버리고 200 으로 답합니다. 따라서 이 변경의 release 는 서버 배포 뒤에 합니다.
- 자체 호스팅 서버를 `VOIPBIN_API_BASE_URL` 로 쓰는 경우 voipbin/monorepo#1896 이 반영된 서버가 필요합니다. PR 본문에 적습니다.
- 기존 호출(`target`, `is_primary`)의 요청 본문은 바뀌지 않습니다.
- 되돌리기는 이 변경의 revert 입니다. 저장 데이터나 설정 변경은 없습니다.

## 4. 검증 기준

- 수정 전 코드에서 실패해야 하는 시험: `name`, `detail` 전송(직접 호출과 `mcp.call_tool` 경로), 빈 문자열 전송, 생성 설명의 409, `is_primary` 를 설명하는 세 곳 각각의 "across all types".
- 회귀 방지 시험: 생략한 인자를 보내지 않음(`is not None` 검사를 없애는 변이로 검출력 확인).
- 전체 pytest, `ruff check --select E4,E7,E9,F`, `uv lock --check`, `scripts/fault_matrix.py`.

## 5. 구현 설계

### 5.1 `src/voipbin_mcp/tools/contacts.py`

1. `create_contact`: 주소 키 `is_primary` 설명을 2.1 로 바꾸고, "Addresses and tags given here are written on a best-effort basis ..." 문단 전체를 2.1 의 새 문단으로 바꿉니다.
2. `add_contact_address`: `is_primary` 설명을 2.2 로 바꿉니다.
3. `update_contact_address`: 시그니처를 `(contact_id, address_id, target=None, name=None, detail=None, is_primary=None)` 로 바꾸고, 본문의 (키, 값) 목록에 `name`, `detail` 을 더합니다. 설명은 2.3 으로 바꿉니다.

### 5.2 `tests/test_tools_contract.py`

- `PINNED_CLAIMS` 에 두 항목을 더합니다.
  - `contacts.create_contact`: 2.1 문단. 근거 `bin-contact-manager/pkg/contacthandler/contact.go:84,103; address_validate.go:19,59; bin-contact-manager/pkg/dbhandler/contact_create.go:32,115`.
  - `contacts.update_contact_address`: 2.3 의 두 문단. 근거 `bin-contact-manager/pkg/contacthandler/contact.go:325; address_validate.go:19,59; bin-contact-manager/pkg/dbhandler/address.go:518; bin-common-handler/pkg/requesthandler/contact_addresses.go:85`.
- `test_the_set_of_pinned_tools_is_itself_pinned` 의 기대 표를 갱신합니다.
- `test_create_contact_warns_addresses_are_best_effort` 를 "409 이고 연락처를 만들지 않음" 시험으로 바꿉니다("best-effort" 가 없음도 확인).
- `TestUpdateAddressLimitations` 를 `TestUpdateAddressLabels` 로 바꿉니다.
  - `name`, `detail` 이 본문에 그대로 실림(직접 호출).
  - 빈 문자열이 그대로 실림.
  - `mcp.call_tool` 경로에서도 `name` 이 실림.
  - 생략한 `name`, `detail` 은 본문에 없음.
- `is_primary` 를 설명하는 세 도구마다 "across all types" 가 있고 "of its type" 이 없음을 확인하는 매개변수 시험을 더합니다. 줄바꿈에 영향받지 않도록 `normalised_doc` 으로 비교합니다.
- `test_add_address_sends_name_and_detail` 의 "unlike the update path" 주석을 지웁니다.

### 5.3 golden

`python scripts/update_golden_docstrings.py` 로 다시 만들고, 바뀐 항목이 `create_contact`, `add_contact_address`, `update_contact_address` 셋뿐인지 확인합니다.

### 5.4 순서

1. 새 시험과 고정 항목을 먼저 넣고 현재 코드에서 실패를 확인합니다.
2. `contacts.py` 를 고치고 golden 을 다시 만듭니다.
3. 4절의 검증을 실행합니다. 근거 파일 경로는 서버 main 을 푼 복사본을 `VOIPBIN_MONOREPO` 로 지정해 확인합니다.
