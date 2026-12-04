# 셀프개통 오류코드 (v1.3)

영업 현장에서 셀프개통 중 뜨는 오류코드를 바로 찾아보는 모바일 페이지입니다.

- 주소: https://fmspalfm-boop.github.io/errorcode/
- 폰에서 열고 "홈 화면에 추가"를 하면 앱처럼 쓸 수 있습니다.
- 한 번 열어두면 신호가 약한 곳에서도 열립니다.

## 내용 고치는 방법

오류 내용은 `data/errors.json` 파일 하나에 모여 있습니다.
이 파일만 고쳐서 Commit 하면 1~2분 뒤 페이지에 반영됩니다.

## 데이터 구조 (`data/errors.json`)

DB 없이 JSON 파일 하나로 관리합니다. 페이지를 열 때 이 파일을 불러와 화면을 그립니다.

| 키 | 뜻 |
|---|---|
| `updated` | 마지막 수정일 |
| `categories` | 진행 단계 분류 목록 (`id`, `name`) |
| `items[].id` | 오류 고유 아이디 (주소에 쓰임, 바꾸지 않기) |
| `items[].category` | 분류 아이디 (`categories`의 `id`) |
| `items[].code` | 오류코드 (없으면 빈칸) |
| `items[].name` | 오류 이름 |
| `items[].message` | 실제 화면에 뜨는 문구 |
| `items[].cause` | 원인 |
| `items[].steps` | 해결 단계 (`actor`: 누가 / `text`: 할 일 / `label`: 담당 이름, 선택) |
| `items[].script` | 고객 안내 멘트 (선택) |
| `items[].badges` | 뱃지 (field, retry, team, paper, cust, no) |
| `items[].request` | 고객센터 전달 문구의 요청 내용 (선택) |
| `items[].keywords` | 검색용 추가 단어 (선택) |
| `items[].note` | 확인 필요 메모, 화면에 보임 (선택) |

`actor` 값: me(현장), cust(고객 본인), prev(이전 통신사), cs(고객센터), ext(외부기관)

© 퍼스트모바일 고객센터 · 무단 배포 금지
