# QML
- 기본 구조는 `React` 폴더 구조를 차용했습니다.
- 항상 더 나은 구조를 위해 고민하고 있습니다.
- 함께 최적의 방안을 찾아 나가면 좋을 것 같습니다.
- 참고하면 좋은 내용
    - [QML-Coding-Guide](https://github.com/Furkanzmc/QML-Coding-Guide)


## 폴더 구조 및 파일명
- 기본
    - 폴더명은 kebab-case
    - 파일명은 snake_case
- pages
    - 세부 경로 및 페이지는 폴더로
    - 내부 루트 파일명은 `index.qml`
    - 컴포넌트 파일명은 PascalCase

## 컴포넌트 구성
- `index.qml`에서 전체 레이아웃을 볼 수 있어야 함
- 레이아웃을 해칠 정도로 길어지는 내용은 별도 컴포넌트로 분리해야 함 (ex. 반복문이 많은 표)
- 부모 → 자식에서 전달하는 내용은 변수 외에 자제할 것
    
## `Connections`의 위치
- 전역에 선언에서 상태 변경
- 나머지 컴포넌트가 해당 상태를 내려받아서 사용

## 아이콘
- [Google Material Icons](https://fonts.google.com/icons?icon.query=flight&icon.size=24&icon.color=%23e8eaed) 사용
- 메테리얼 이름을 파일명으로 사용
- svg로 사용
- assets/icons 에 바로 넣거나 적절한 폴더를 만들어서 넣어야 함