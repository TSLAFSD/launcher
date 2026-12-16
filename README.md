# launcher · Astra + Orbit

[**런처 ZIP 다운로드**](https://github.com/TSLAFSD/launcher/archive/refs/heads/main.zip)

하나의 HTML 파일로 동작하는 오프라인 업무 런처입니다. 외부 라이브러리나 별도의 서버가 필요 없습니다.

## 다운로드 및 실행

1. 저장소 상단의 **Code → Download ZIP**을 누르고 압축을 풉니다.
2. **Astra-Orbit.html**을 Chrome 또는 Edge에서 엽니다.
3. 상단에서 **Astra**와 **Orbit**을 전환합니다. 설정에서 테마, 모션, 사이드바 표시를 변경할 수 있습니다.

기본 설정은 미리보기입니다. 예시 도구 12개를 선택하면 연결 예정 경로가 표시됩니다. 개별 업무 프로그램은 포함되어 있지 않습니다.

## 프로그램 연결

내 PC에 저장한 HTML을 UTF-8 텍스트 편집기로 열고, 상단의 `const apps` 배열을 수정하세요.

```text
작업 폴더/
├── Astra-Orbit.html
└── project/
    └── index.html
```

예를 들어 위 폴더 구성이라면 첫 번째 항목의 `path` 값은 `"./project/index.html"`입니다.

- `id`는 도구마다 고유한 양의 정수를 사용합니다.
- `group` 값은 협업 1, 데이터 2, 문서 3입니다.
- `name`, `en`, `desc`는 도구 이름, 영문 이름, 설명입니다.
- 연결을 마치면 `const DEMO = true;`를 `const DEMO = false;`로 변경하고 저장합니다.

실제 사내 경로나 업무 데이터는 로컬 사본에서만 관리하세요.

## 사용법

Astra에서는 카드를 클릭해 실행합니다. Orbit에서는 아이콘을 선택한 뒤 **도구 실행**을 누르거나 아이콘을 더블 클릭합니다. 즐겨찾기와 설정은 브라우저 로컬 저장소에 보관되며, 브라우저 정책이나 파일 위치에 따라 유지되지 않을 수 있습니다.

| 단축키 | 기능 |
| --- | --- |
| Alt + M | Astra와 Orbit 전환 |
| Ctrl + K | 검색 |
| Ctrl + , | 화면 설정 |
| ↑ / ↓ | 도구 선택 |
| Enter | 선택한 도구 실행 |
| Esc | 창 닫기 또는 검색 지우기 |
