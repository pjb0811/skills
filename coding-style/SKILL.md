---
name: coding-style
description: "Repo-agnostic coding conventions: (A) follow a repository's existing conventions; (B) bulk-rename files or folders (e.g. to kebab-case) without breaking imports; (C) comments as present-tense constraints; (D) boolean names; (E) braces on every if/else; (F) subcomponents as sibling files with a pure index.ts barrel; (G) blank lines between statement groups; (H) code order inside components and hooks; (I) split crowded folders by feature; (J) long Tailwind class lists in cn(); (K) arrow functions, named exports, no enum, handleX handlers; (L) what to clean up first in a refactoring backlog. Use when writing or editing code in any repository, naming things, restructuring a component or folder, or choosing the next cleanup or refactoring task, or when the user says '코딩 스타일대로', '컨벤션 맞춰줘', '주석 정리', '케밥 케이스로 바꿔줘', '폴더 정리', '클래스명이 길어', '뭐부터 정리할까', '리팩터링 순서', 'what should I clean up first'."
---

# Coding Style

저장소 전반에서 일관된 방식으로 코드를 다루기 위한 절차 모음. 여러 개의 독립된 하위 절차로 구성되며, 새로운 상황이 생기면 이 파일에 섹션을 추가해서 계속 확장한다.

> **이 파일의 명령어·스니펫(perl 변환식, Node 치환 정규식 등)은 예시다.** 더 나은 도구·방법이 있으면 그걸 쓴다. 바꿀 수 없는 것은 **지켜야 할 결과와 검증 기준**이다 — deepest-first 순서, `git mv` 로 히스토리 보존, 경로 세그먼트 경계를 지키는 치환, typecheck/lint/build 로 확인. 반대로 **취향 규칙**(명명·배럴·주석·boolean 이름·중괄호·빈 줄·서브컴포넌트 구조·컴포넌트 내부 순서·기능 단위 하위 폴더·긴 클래스명·함수와 export 작성 방식·정리 순서)은 사용자가 정한 결정이므로 "더 나은 방법"으로 대체하지 않는다.

- **A. 기존 컨벤션 파악하고 따르기** — 코드를 작성/수정하기 전에 항상 먼저 확인
- **B. 네이밍 컨벤션 일괄 변경** — 디렉토리/파일명 케이스 컨벤션을 바꿔야 할 때
- **C. 주석 작성** — 코드 주석을 새로 쓰거나 기존 주석을 다시 쓸 때
- **D. boolean 이름 짓기** — boolean 값·상태·prop·판별 함수의 이름을 정할 때
- **E. 조건문은 항상 중괄호 블록으로** — `if`/`else`를 새로 쓰거나 고칠 때
- **F. 서브컴포넌트가 있는 컴포넌트의 파일 구조** — 서브컴포넌트를 가진 컴포넌트를 만들거나 정리할 때
- **G. 문장 덩어리 사이 빈 줄** — 함수·블록 안에 문장을 새로 쓰거나 고칠 때
- **H. 컴포넌트 내부 코드 순서** — 함수 컴포넌트·커스텀 훅을 새로 쓰거나 구조를 고칠 때
- **I. 커진 폴더를 기능 단위 하위 폴더로 나누기** — 한 폴더에 파일이 평평하게 쌓여 구조가 안 보일 때
- **J. 긴 클래스명** — Tailwind 클래스가 길어지거나 조건부·변형 클래스를 조합할 때
- **K. 함수·export·타입 작성 방식** — 함수·컴포넌트·타입을 새로 쓰거나, export 방식·핸들러 이름을 정할 때
- **L. 정리 대상과 순서를 정하는 기준** — 정리·리팩터링할 것이 여러 개라 무엇부터 할지 정할 때

---

## A. 기존 컨벤션 파악하고 따르기

새 코드를 작성하거나 기존 코드를 수정하기 전에, 이 저장소가 실제로 쓰고 있는 디렉토리 구조·코딩 컨벤션을 먼저 파악하고 그것을 따른다. 일반적으로 "옳다"고 알려진 스타일이나 다른 프로젝트에서 익힌 습관보다 **이 저장소의 기존 패턴이 항상 우선**한다.

### A1. 컨벤션 문서 탐색

작업 대상 저장소 루트(또는 서브패키지 루트)에서 아래를 순서대로 확인한다:

- `CLAUDE.md`, `AGENTS.md` — 있으면 최우선 소스. 명시적으로 작성된 규칙이므로 그대로 따른다. 단, 실제 코드와 어긋나면 낡은 것이므로 A4 를 따른다.
- `README.md` / `CONTRIBUTING.md`의 "Development" / "코딩 컨벤션" 관련 섹션
- `docs/` 하위의 스타일 가이드 (`STYLE_GUIDE.md`, `CONVENTIONS.md` 등)
- `.cursor/rules`, `.windsurfrules` 같은 다른 AI 툴용 규칙 파일 (있다면 이 프로젝트에 실제로 통용되는 규칙일 가능성이 높음)

이미 세션 컨텍스트에 CLAUDE.md 등이 로드돼 있다면 이 단계는 건너뛰고 그 내용을 바로 쓴다.

### A2. 포매터/린터 설정 확인

문서에 없는 세부 규칙(따옴표, 세미콜론, 들여쓰기, trailing comma 등)은 추측하지 말고 설정 파일에서 확인한다:

- `.prettierrc*`, `.editorconfig`, `eslint.config.*`/`.eslintrc*`
- 단, **중괄호(`curly`)·빈 줄(`padding-line-between-statements`, `newline-before-return`)은 ESLint 설정만 근거로 본다.** Prettier 는 이 항목을 강제하지 않으므로(중괄호를 넣지 않고, 빈 줄은 보존만 한다) Prettier 설정만 있으면 "설정 없음"이다.
- `package.json`의 `prettier`/`eslint` 필드

### A3. 이웃 파일로 패턴 추론

문서화되지 않은 부분(디렉토리 배치, 네이밍, export 방식, 함수/컴포넌트 작성 패턴 등)은 같은 종류의 기존 파일 2~3개를 열어 실제 패턴을 확인한다:

- 같은 계층/카테고리의 다른 컴포넌트·모듈·훅 파일
- 최근에 추가된 파일일수록 현재 컨벤션을 더 잘 반영할 가능성이 높음 (git log로 최신 파일 확인 가능)
- 파일 배치(어느 디렉토리에 두는지), import 순서, 네이밍 컨벤션, 주석 스타일, 에러 처리 패턴까지 함께 관찰

### A4. 충돌 시 우선순위

1. 이 세션에서 사용자가 명시적으로 준 지시
2. 현재 유효하고 해당 코드에 적용되는 저장소 컨벤션 문서 (CLAUDE.md 등)
3. 적용되는 포매터/린터 설정 — 코드가 반드시 통과해야 하는 제약이다. 2번 문서와 충돌하면 아래 문단대로 설정을 통과하게 쓰고 불일치를 알린다
4. 이웃 파일에서 관찰한 실제 패턴
5. (위 어느 것도 없을 때만) 언어/프레임워크의 일반적인 관용 스타일 — 이 경우 어떤 근거로 그 스타일을 골랐는지 짧게 언급한다

문서가 실제 코드·도구와 어긋나고 낡았음이 근거로 확인되면 최신 실제 상태를 따르고, 문서가 낡았다는 점을 근거(`path:line`, 설치 버전, `git log` 날짜)와 함께 사용자에게 짚어준다. 코드 컨벤션뿐 아니라 저장소에 커밋된 라이브러리 사용법 스킬(설치 버전과 대조)·경로·절차에도 같은 기준을 적용한다. "오래돼 보여서"라는 인상만으로 문서를 무시하지 않고, 요청 없이 문서를 고치지 않는다. 대조 기준은 전역 지침의 "저장소 문서·스킬이 낡았을 때"에 있다.

문서가 현재 유효한데 적용되는 포매터/린터 설정과 충돌하면, 코드는 설정을 통과하도록 작성하고 문서와 설정의 불일치를 사용자에게 알린다. 이때 문서를 낡았다고 단정하거나 어느 한쪽을 조용히 무시하지 않으며, 문서나 설정 자체는 요청 없이 바꾸지 않는다.

**예외 — 중괄호와 빈 줄:** 저장소 ESLint 설정이나 스타일 문서가 정하지 않았으면 4번(이웃 파일)보다 **섹션 E·G 의 기본값이 우선**한다. 이웃 파일이 `if (!el) return;` 처럼 중괄호를 생략하고 있어도 새로 쓰거나 고친 코드에는 중괄호를 넣는다. 저장소가 그 룰을 끄도록 명시했으면(`'curly': 'off'` 등) 저장소 결정을 따른다. 손대지 않은 주변 코드는 스타일만 이유로 고치지 않는다.

### A5. 적용

파악한 컨벤션을 코드 작성/수정에 그대로 적용한다. 새로운 스타일을 도입하지 않는다 — 같은 목적을 기존 패턴으로 달성할 수 있으면 그쪽을 택한다.

### A 엣지 케이스

- **저장소에 해당 종류의 파일이 전혀 없음(이 카테고리의 첫 파일)**: 억지로 흉내 낼 기존 패턴이 없으므로, 컨벤션 문서의 일반 원칙(네이밍, 포맷 등)만 적용하고 언어/프레임워크의 표준 관용구를 따른다.
- **문서와 이웃 파일의 패턴이 서로 다름**: 더 최근에 수정된 쪽(git log 기준)을 우선하고, 필요하면 사용자에게 어느 쪽이 맞는지 확인한다.
- **모노레포에서 서브패키지마다 컨벤션이 다름**: 루트 문서와 서브패키지 자체 문서(예: `packages/foo/CLAUDE.md`)가 둘 다 있으면 서브패키지 쪽이 더 구체적이므로 우선한다.

---

## B. 네이밍 컨벤션 일괄 변경 (예: PascalCase → kebab-case)

디렉토리(또는 파일)명을 다른 케이스 컨벤션으로 안전하게 일괄 변환하는 절차. import가 깨지지 않고, git 히스토리(rename 추적)도 보존한 채로 진행한다.

### B0. 사전 확인

- **무엇을 바꾸는지 범위를 명확히 한다**: 디렉토리명만 바꾸는지, 파일명도 포함하는지. 기존 코드가 `{name}/index.ts` 구조라면 파일명(`index.ts`)은 안 바뀌고 디렉토리명만 바뀐다. 폴더명과 같은 이름의 파일(`{name}/{name}.tsx`)이면 파일명도 함께 바꾼다.
- **export/식별자 이름은 그대로 둔다**: 폴더명 변경과 그 폴더가 export하는 JS/TS 식별자(컴포넌트명, 함수명 등)는 별개다. 바꾸는 대상은 **경로 문자열**뿐이지 `export default Foo`의 `Foo` 자체가 아니다 (다른 케이스 컨벤션 규칙이 명시적으로 있지 않는 한).
- **public API 표면 확인**: `package.json`의 `exports` 필드처럼 외부에 노출된 subpath가 있다면, 그 키(`"./Foo"`)까지 바꾸면 breaking change가 된다. 내부 경로 값만 바꾸고 키는 유지할지, 아니면 키까지 포함해 의도적으로 breaking change를 낼지 사용자에게 확인한다.

### B1. 대상 디렉토리 목록화 (깊이 내림차순)

중첩된 디렉토리가 있으면 **가장 깊은 것부터** 처리해야 한다. 얕은 디렉토리를 먼저 리네임하면 그 하위 경로가 통째로 바뀌어서 이후 처리 대상 경로가 무효화된다.

```bash
find <root> -mindepth <N> -type d | awk -F'/' '{print NF, $0}' | sort -rn | cut -d' ' -f2-
```

### B2. 케이스 변환 함수

PascalCase/camelCase → kebab-case 예시:

```bash
to_kebab() {
  echo "$1" | perl -pe 's/([a-z0-9])([A-Z])/$1-$2/g; $_ = lc($_);'
}
```

`FloatButton` → `float-button`, `TextArea` → `text-area`, `ColorPicker` → `color-picker` 처럼 동작한다. 변환 결과가 원본과 같으면(이미 목표 컨벤션이면) 스킵한다. 다른 방향의 변환(kebab→camel 등)이 필요하면 같은 자리에 해당 변환 로직으로 바꿔 쓴다.

### B3. 대소문자만 다른 리네임은 2단계로 처리 (필수)

**Windows(NTFS)와 macOS(APFS 기본값)는 대소문자를 구분하지 않는 파일시스템**이라, `git mv Button button`처럼 대소문자만 다른 리네임은 "Permission denied" 또는 "이미 존재함" 에러로 실패하거나, 파일시스템 레벨에서 무시될 수 있다. 임시 이름을 경유해서 2번 이동한다:

```bash
git mv "$dir" "$parent/__tmprename__${base}"
git mv "$parent/__tmprename__${base}" "$parent/$kebab"
```

이걸 대소문자 변경이 포함된 모든 리네임에 일괄 적용하면 안전하다 (하이픈 추가만으로 이름이 달라지는 경우는 1단계로도 되지만, 구분해서 처리하느니 전부 2단계로 통일하는 게 간단하고 안전하다).

### B4. import/export 경로 일괄 수정

디렉토리를 다 옮기고 나면 상대 경로로 그 디렉토리를 참조하던 모든 `import`/`export ... from`/`require()` 문자열이 깨진다. 이름 기반 치환은 위험하다 — 예를 들어 `Button`을 아무 데서나 치환하면 `FloatButton`처럼 그 이름을 포함하는 **다른** 이름까지 잘못 건드릴 수 있다.

**경로 세그먼트 경계를 지키는 치환**을 쓴다: 슬래시(`/`)나 따옴표(`'`/`"`) 사이에 정확히 그 이름 하나만 있을 때만 바꾼다. Node 스크립트로 처리하는 걸 권장한다 (정규식 하나로 모든 `from '...'` / `require('...')`을 찾아, 경로를 `/`로 split한 뒤 각 세그먼트를 매핑 테이블과 정확히 일치할 때만 치환):

```js
const importRe = /(from\s+|require\()(['"])(\.[^'"]*)\2/g;
// 매치된 specifier를 '/'로 split → 각 세그먼트가 매핑 테이블에 있으면 교체 → 재조합
```

이 방식이면 이름 충돌(같은 leaf 이름이 여러 부모 아래 중복되는 경우 등)이나 부분 문자열 오염(`Button` vs `FloatButton`) 걱정 없이 안전하게 처리된다.

**주의**: 매핑 테이블은 이번에 실제로 리네임한 디렉토리 이름만 포함해야 한다. 우연히 같은 이름을 가진, 리네임 범위 밖의 다른 디렉토리(예: 컴포넌트 트리 밖의 provider 폴더)까지 잘못 바뀔 수 있으니, 스크립트 실행 후 typecheck에서 나오는 에러를 반드시 하나하나 확인한다.

### B5. 흩어진 하드코딩 경로 확인

`import`문 말고도 빌드 설정(`tsdown.config.ts`, `vite.config.ts`, `rollup` entry 등), `package.json`의 `exports`/`main`/`types`, 코드 제너레이터 템플릿에 리네임 대상 경로가 하드코딩돼 있을 수 있다. 저장소 전체에서 검색해서 놓친 게 없는지 확인한다.

### B6. 검증

- typecheck (`tsc -b` 등) — 대소문자 전용 파일시스템에서는 "Already included file name ... differs ... only in casing" (TS1261) 에러로 남은 불일치를 정확히 잡아준다. 이 에러 목록이 곧 안 고친 곳의 체크리스트다.
- lint, build까지 전체 실행해서 최종 확인한다.
- 스토리북 등 glob 기반 설정(`stories: ['../stories/**/*.stories.tsx']`)은 와일드카드라 대소문자 변경에 영향받지 않는다 — 별도 수정 불필요.

### B 엣지 케이스

- **같은 leaf 이름이 여러 부모 아래 중복됨** (예: `Item`이 `Menu/Item`, `List/Item`에 각각 존재): 이름 기반 매핑이라도 세그먼트 경계를 지키면 문제없다 — 어차피 같은 변환 함수를 적용하므로 결과가 항상 일관된다.
- **범위 밖인데 이름이 겹치는 디렉토리가 있음**: 매핑 테이블에 포함하지 말고, 혹시 스크립트가 잘못 건드렸으면 typecheck 에러로 발견해서 되돌린다.
- **public export 이름까지 바꿔야 하는지 애매함**: 추측하지 말고 사용자에게 breaking change 여부를 확인한다.

---

## C. 주석 작성

주석은 **지금 코드를 처음 읽는 사람**을 위해 쓴다. 이 코드를 고친 당시의 리뷰어가 아니다. 과거에 무엇이 잘못됐고 어떻게 고쳤는지는 git 기록과 이슈에 이미 남아 있다. 영어가 모국어가 아닌 사람이나 번역 도구로 읽는 사람도 바로 이해할 수 있어야 한다.

### C1. 규칙

1. **무엇을 하는지 먼저** 1~2문장으로 쓴다. 이름과 코드만 봐도 분명하면 주석을 달지 않는다.
2. **이유는 코드만 보면 잘못 고치기 쉬울 때만** 쓴다. 과거 이야기가 아니라 지금 지켜야 할 제약을 현재형으로 쓴다 ("Don't add `onChange` here: a callback must come from the current render (#336).").
3. **과거 이야기는 이슈 번호 하나로** 대신한다. "used to", "previously", "the previous implementation", "before #N", "no longer", "any more" 같은 표현을 쓰지 않는다. `(#450)`이면 충분하다.
4. **평이한 단어와 짧은 문장**을 쓴다. 관용 표현("funnelled", "churn", "dead end", "for free")은 피한다.
5. **공개 API 주석은 완전하게 둔다.** props, 공개 인터페이스의 필드, 반환 타입 설명은 사용자를 위한 계약이므로 값, 기본값, 상호작용을 빠짐없이 쓴다. 과거 이야기만 뺀다.
6. **벤치마크 수치, 검토했다 버린 대안, 다른 파일의 옛 버전 이야기**는 주석에 남기지 않고 PR이나 이슈에 쓴다.

### C2. 예시

```ts
// 전: 과거 이야기가 대부분이다
// Uncontrolled usage (`<Live.Dnd />` with no `value`) used to read
// nothing but DEFAULT_TEMPLATE forever: every edit committed through
// useSectionDocument writes into PreviewContext, but this component
// never read `code` back — so the section a reader just dragged in
// vanished on the very next render. ...
const value = _value === undefined ? code : _value;

// 후: 지금 무엇을 하는지
// The host's `value` when it passes one (controlled), otherwise the
// provider's code. An empty string counts as a value, as in `Live.Preview`.
const value = _value === undefined ? code : _value;
```

```ts
// 전: 이유를 이야기로 설명한다
// Deliberately no `onChange`: a callback belongs to the render that made
// it, not to the parse. Keeping the two in one memo is what caused #336 —
// editing another section leaves `selectedCode` ... identical, so the memo
// was reused and handed back callbacks still bound to the previous document ...

// 후: 지켜야 할 제약과 이슈 번호
// One entry per bound property, from `fields` alone. Don't add `onChange`
// here: a callback must come from the current render, and this memo can
// outlive it (#336).
```

### C3. 기존 주석을 다시 쓸 때

- **코드는 바꾸지 않는다.** 주석만 바꾸는 PR에 동작 변경을 섞지 않는다.
- **코드가 그대로인지 확인한다.** 수정 전후 파일을 주석 없이 트랜스파일해서 비교한다(예: TypeScript `transpileModule`에 `removeComments: true`). 출력이 같아야 한다.
- **실제 코드와 어긋난 주석은 이번에 고친다.** 다시 쓰다 보면 예전 버전을 설명하는 주석이 나온다. 코드를 읽고 지금 동작에 맞게 쓴다.
- **줄 수와 과거 이야기 표현 수를 전후로 세어** PR에 적는다.
- **영역 단위로 PR을 나눈다.** 한 PR에 리뷰할 수 있는 만큼만 넣는다.

### C 엣지 케이스

- **우회 코드(workaround)**: 외부 라이브러리 버그 때문에 이상해 보이는 코드는 이유를 남긴다. 다만 "무엇을 우회하는지"와 "없애도 되는 조건"을 현재형으로 쓰고, 발견 경위는 이슈로 보낸다.
- **이슈 번호가 없는 과거 이야기**: 이야기를 지우고 제약만 남긴다. 제약도 없다면 주석을 지운다.
- **저장소 언어**: 주석 언어는 저장소 관례(기존 주석)를 따른다. 판단할 주석이 없으면 영어로 쓴다. 한국어 설명이 필요하면 코드가 아니라 문서(`README.ko.md`, `ARCHITECTURE.ko.md` 등)에 둔다. 한국어 주석을 쓰는 저장소에도 C1의 규칙을 같은 취지로 적용한다("예전에는", "이제는" 같은 과거 이야기 표현 금지).

---

## D. boolean 이름 짓기

boolean은 쓰이는 자리에 따라 이름 짓는 방식이 다르다. React 문서, React와 주요 라이브러리가 돌려주는 값(`useTransition`의 `isPending`, TanStack Query의 `isLoading`, dnd-kit의 `isOver`), HTML 속성이 모두 이 방식을 따른다. 저장소에 다른 규칙이 문서로 정해져 있으면 그쪽을 따른다(섹션 A).

### D1. 규칙

| 자리                       | 형태                                    | 예                                                  |
| -------------------------- | --------------------------------------- | --------------------------------------------------- |
| 값, 상태, 반환 객체의 필드 | `is`/`has`/`can`/`should` + 형용사·분사 | `const [isOpen, setIsOpen]`, `isMobile`, `hasError` |
| 컴포넌트 prop, HTML 속성   | 접두사 없는 형용사                      | `open`, `disabled`, `checked`, `autoHeight`         |
| 판별 함수                  | `isX(value)`, `hasX(value)`             | `isPlainObject(value)`, `isVisuallyHidden(style)`   |

- prop은 `open`, 그 prop으로 만든 내부 상태는 `isOpen`으로 둔다. 이름이 겹치지 않으니 `_open`, `openProp` 같은 별칭이 필요 없다.
- prop이 처음 한 번만 쓰이는 초기값이면 `defaultOpen`처럼 `default` 접두사를 붙인다(React의 `defaultValue`, `defaultChecked`).
- `_`로 시작하는 이름은 "쓰지 않는 변수"로 남겨 둔다. ESLint `no-unused-vars`는 흔히 `^_`를 무시하도록 설정하므로, 쓰는 변수에 `_`를 붙이면 나중에 안 쓰게 됐을 때 경고가 나오지 않는다.

### D 엣지 케이스

- **공개 API 이름은 바꾸지 않는다.** 규칙과 다른 공개 이름이 있어도 메이저 버전 전에는 그대로 두고, 내부 변수만 규칙을 따른다.
- **외부 라이브러리가 정한 이름**은 그대로 쓴다.
- **접두사 없는 이름이 boolean으로 읽히지 않을 때**(`empty`, `primitive`, `quoted`)는 특히 `is`를 붙인다. 값인지 boolean인지 이름만으로 알 수 있어야 한다.
- **기존 이름을 이 규칙에 맞추려고 일괄 변경하지 않는다.** 새로 쓰거나 고치는 코드에 적용한다. 일괄 변경은 사용자가 요청할 때만 한다.

---

## E. 조건문은 항상 중괄호 블록으로 작성

사용자가 명시적으로 정한 개인 전역 규칙: **중괄호 없는 한 줄짜리 `if`/`else`를 쓰지 않고, 문장이 하나뿐이어도 항상 `{ }` 블록으로 감싼다.** 이 규칙은 A4의 "저장소 기존 패턴 우선" 원칙보다 우선한다 — 저장소에 중괄호 없는 `if`가 섞여 있어도 새로 쓰거나 직접 고치는 조건문에는 이 규칙을 적용한다.

### E1. 적용 범위

- 새로 작성하는 `if` / `else if` / `else` 블록:

  ```ts
  // 지양
  if (!user) return null;

  // 지향
  if (!user) {
    return null;
  }
  ```

- 기존 코드를 고치면서 그 조건문 자체(조건식이나 분기 로직)를 건드리면 함께 중괄호로 정리한다.
- 조건문은 그대로 두고 근처 코드만 고칠 때는 이 규칙 때문에 diff를 넓히지 않는다. 일괄 정리 PR은 사용자가 요청할 때만 만든다.

### E2. 대상이 아닌 것

- 삼항 연산자 (`cond ? a : b`)
- 논리 연산자 단축 평가 (`cond && doSomething()`)
- `switch`의 `case` 라벨

### E3. 저장소 린트 규칙과 충돌할 때

저장소 린트 설정(예: ESLint `curly`를 다른 옵션으로 설정)이 이 스타일을 에러로 잡으면 저장소 설정을 따르고, 충돌한다는 사실을 사용자에게 알린다.

---

## F. 서브컴포넌트가 있는 컴포넌트의 파일 구조

`Checkbox.Group`, `Error.Boundary`처럼 서브컴포넌트를 갖는 컴포넌트는 서브컴포넌트마다 **파일 하나만 감싼 중첩 폴더**(`group/index.tsx`)를 만들지 않고 **같은 depth의 형제 파일**로 두며, `index.ts`는 로직 없는 **순수 배럴**로 둔다. 컴포넌트 폴더가 커져 여러 기능이 섞이면 기능 단위 하위 폴더로 나눈다(섹션 I) — 이 절은 그것을 막지 않는다. 저장소마다 이 구조를 이미 쓰는지가 다르므로, 작업 전에 대상 저장소의 기존 서브컴포넌트 폴더를 보고 지금 상태를 확인한다(섹션 A3). 저장소에 다른 규칙이 문서로 있으면 그쪽을 따른다(섹션 A).

### F1. 구조

```
checkbox/
├── checkbox.tsx  # 메인 구현 (서브컴포넌트 부착 로직 없음)
├── group.tsx     # 서브컴포넌트 — 원래 export 이름 그대로 (Group)
└── index.ts      # 순수 배럴, 구현 없음
```

- 폴더·파일명은 kebab-case, export 식별자(컴포넌트·Props)는 PascalCase를 유지한다. 둘은 별개다.
- 서브컴포넌트 파일명은 접두어 없이 짧은 이름을 쓴다(`group.tsx`). `checkbox/group.tsx`와 `radio/group.tsx`처럼 겹쳐도 폴더 경로가 구분해 준다.
- 서브컴포넌트가 없는 단순 컴포넌트는 폴더 없이 `{kebab-name}.tsx` 파일 하나로 둔다.
- 서브컴포넌트에 또 서브컴포넌트가 있으면 같은 규칙을 재귀 적용한다(`menu/item/item.tsx` + `menu/item/label.tsx` + `menu/item/index.ts`).

### F2. 배럴은 교차 타입 캐스팅으로 부착한다

import한 바인딩에 `Main.Sub = Sub`를 바로 대입하면 `TS2339: Property 'Sub' does not exist` 에러가 난다. TypeScript의 expando property 지원은 같은 파일에서 선언한 함수에만 적용되기 때문이다:

```ts
// checkbox/index.ts
import { Checkbox as CheckboxImpl, type CheckboxProps } from './checkbox';
import { Group } from './group';

type CheckboxComponent = typeof CheckboxImpl & { Group: typeof Group };

export const Checkbox = CheckboxImpl as CheckboxComponent;

Checkbox.Group = Group;

export type { CheckboxProps };
```

- 구현 파일(`checkbox.tsx`)의 export 식별자는 그대로 둔다. 배럴에서 붙이는 `CheckboxImpl` 별칭은 합성용 변수 `Checkbox`와 이름이 겹치지 않게 하려는 것뿐이다.
- export 는 named 로 쓴다(섹션 K2). Props 타입은 배럴끼리 `export *` 로 모여도 겹치지 않게 `CheckboxProps` 처럼 컴포넌트 이름을 붙인다.
- 정적 합성이 없으면 배럴은 재export 한 줄이면 된다: `export { Frame, type FrameProps } from './frame';`
- 이미 default export 로 배럴을 쓰는 저장소(`export default Checkbox`)는 K2 엣지 케이스대로 그 공개 API 를 유지한다.
- 내부에서만 쓰이거나 subpath로 직접 import되는 하위 파일은 억지로 배럴에 재export하지 않는다.

이 구조를 쓰는 이유:

- 서브컴포넌트를 `group/index.tsx`처럼 중첩 폴더에 두면 부모를 `import Checkbox from '..'`로 역참조하게 되어 폴더 이동에 약하고 순환 참조처럼 보인다. 형제 파일은 `./checkbox`로 참조한다.
- `index.tsx`가 구현까지 맡으면 에디터 탭과 스택 트레이스에 `index.tsx`만 여러 개 떠서 구분이 안 된다.

### F3. 기존 중첩 구조를 이 구조로 옮길 때

섹션 B 절차(깊은 것부터, `git mv`, 경로 세그먼트 치환, typecheck 검증)를 따르고 그룹마다 다음을 더한다:

1. `git mv Parent/SubPart/index.tsx Parent/sub-part.tsx`로 서브컴포넌트를 부모 레벨로 올리면서 kebab-case로 바꾼다.
2. `git mv Parent/index.tsx Parent/parent-name.tsx`로 부모 구현을 옮긴다.
3. 옮긴 부모 구현에서 합성 대입문(`X.Y = Z;`)과 그 재export만 지운다. **렌더링에 실제로 쓰는 import는 남긴다**(예: `editor.tsx`가 `<Core />`를 렌더링하거나, `Layout`이 `child.type === Sider`로 타입을 확인하는 경우).
4. F2 패턴으로 새 `index.ts`를 쓴다.
5. 그룹 안의 상대 경로를 고친다. 부모 관계(`..`, `../field`)가 형제 관계(`./error`, `./field`)로 바뀐다.
6. 마지막으로 그룹 디렉토리 이름을 kebab-case로 바꾼다.
7. typecheck/lint/test/build 후, 각 `index.ts`를 직접 읽어 원래 합성되던 정적 프로퍼티와 재export 타입이 모두 남아 있는지 확인한다.

### F 엣지 케이스

- **JSX가 없는 하위 모듈**(`createContext`만 있는 파일 등)은 확장자를 `.ts`로 바꿔도 된다.
- **`.astro` 컴포넌트**는 배럴 재export 문법이 달라서 F2 패턴을 그대로 쓰지 않는다. `.tsx`/`.ts` 컴포넌트에만 적용한다.
- **기존 코드를 소급해서 일괄 변경하지 않는다.** 범위(컴포넌트 하나인지 전체 재정렬인지)를 사용자에게 확인한 뒤 F3를 따른다.

---

## G. 문장 덩어리 사이 빈 줄

사용자가 정한 개인 전역 규칙(ESLint `padding-line-between-statements`, `newline-before-return` 에 해당): 의미가 바뀌는 경계에 빈 줄을 넣어 덩어리를 끊는다. 섹션 E 와 마찬가지로 A4의 "이웃 파일 우선"보다 우선한다.

### G1. 빈 줄을 넣는 경계

- 선언·계산 → 그 값을 쓰는 코드
- 연속된 가드절 사이
- 블록 안의 부수효과(로그 등) → `return`
- `return` 문 앞 (블록의 첫 문장이면 제외)

```ts
// 지양
const handler = handlers[eventName];
if (typeof handler !== 'function') {
  console.warn(`No handler for "${eventName}"`);
  return;
}

// 지향
const handler = handlers[eventName];

if (typeof handler !== 'function') {
  console.warn(`No handler for "${eventName}"`);

  return;
}
```

### G2. 지킬 것

- 빈 줄은 1줄만 쓴다(2줄 이상은 Prettier 가 압축한다).
- **한 덩어리로 읽히는 문장들은 붙여 둔다.** 모든 문장 사이에 빈 줄을 넣으면 경계 표시가 의미를 잃는다.
- 적용 범위는 섹션 E 와 같다. 새로 쓰거나 고친 코드에만 적용하고, 손대지 않은 주변 코드는 이 규칙 때문에 diff 를 넓히지 않는다. 저장소 린트 설정과 충돌하면 저장소 설정을 따르고 사용자에게 알린다.

---

## H. 컴포넌트 내부 코드 순서

사용자가 정한 개인 전역 규칙이다. React 공식 규칙([Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks))은 훅을 최상위에서 early return 보다 먼저 호출하라는 것만 정하고, `eslint-plugin-react` 의 `react/sort-comp` 는 클래스 컴포넌트의 메서드 순서에만 적용된다. 함수 컴포넌트 안의 순서를 정하는 표준 린트 규칙은 없으므로(2026-10 확인) 아래 순서를 기본값으로 쓴다. 저장소 린트 설정이나 스타일 문서가 다른 순서를 정했으면 그쪽을 따른다(섹션 A4).

### H1. 순서

1. **외부 훅** — context, router, 데이터 조회, 커스텀 훅
2. **상태·ref** — `useState`, `useReducer`, `useRef`
3. **파생 값** — 계산 값, `useMemo`
4. **함수** — 이벤트 핸들러, `useCallback`
5. **이펙트** — `useEffect`, `useLayoutEffect`
6. **early return**
7. **JSX 반환**

그룹 사이에는 빈 줄을 한 줄 넣는다(섹션 G 의 "선언 → 그 값을 쓰는 코드" 경계).

```tsx
export const SearchPanel = ({ initialQuery, onSelect }: SearchPanelProps) => {
  const router = useRouter();
  const { data: items = [] } = useSearchItems();

  const [query, setQuery] = useState(initialQuery);
  const inputRef = useRef<HTMLInputElement>(null);

  const filtered = useMemo(
    () => items.filter(item => item.name.includes(query)),
    [items, query],
  );

  const handleSelect = useCallback(
    (id: string) => {
      onSelect(id);
      router.push(`/items/${id}`);
    },
    [onSelect, router],
  );

  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  if (filtered.length === 0) {
    return <EmptyState />;
  }

  return (
    <SearchList
      inputRef={inputRef}
      items={filtered}
      query={query}
      onQueryChange={setQuery}
      onSelect={handleSelect}
    />
  );
};
```

함수 형태·export·핸들러 이름(`handleSelect`)은 섹션 K 를 따른다.

### H2. 순서보다 먼저 지킬 것

순서는 취향이지만 아래 둘은 동작 조건이라 순서와 충돌하면 이쪽이 우선이다.

- **모든 훅 호출은 early return 보다 앞에 둔다.** Rules of Hooks 위반이며, 렌더마다 훅 호출 수가 달라져 React 가 에러를 낸다.
- **쓰기 전에 선언한다.** 이펙트·`useMemo`·`useCallback` 의 의존성 배열은 렌더 중에 평가되므로, 거기 넣는 값과 함수는 그보다 위에 선언해야 한다(아래에 있으면 `const` 가 초기화되기 전이라 ReferenceError). 커스텀 훅이 상태를 인자로 받는 경우처럼 그룹 순서와 데이터 의존이 어긋나면, 의존하는 쪽을 뒤로 보낸다.

### H 엣지 케이스

- **적용 범위**: 새로 쓰거나 구조를 크게 고치는 컴포넌트에 적용한다. 손대지 않은 컴포넌트를 순서만 이유로 재정렬하지 않는다(diff 와 blame 을 흐린다). 일괄 재정렬은 사용자가 요청할 때만 하고, 동작 변경과 같은 커밋에 섞지 않는다.
- **커스텀 훅**: 같은 순서를 쓰고, 마지막 반환이 JSX 대신 값이다.
- **클래스 컴포넌트**: 이 절 대신 `react/sort-comp` 의 기본 순서를 따른다.

---

## I. 커진 폴더를 기능 단위 하위 폴더로 나누기

사용자가 정한 개인 전역 규칙이다. 한 폴더에 컴포넌트·훅·유틸·테스트가 평평하게 쌓여 한눈에 구조가 보이지 않으면, **화면 영역이나 사용자 기능 단위**로 하위 폴더를 만든다. 기술 유형(`components/`, `hooks/`, `utils/`, `types/`)으로 나누지 않는다 — 한 기능을 고칠 때 여러 폴더를 오가게 되고, 폴더 이름이 무엇을 하는 코드인지 말해 주지 않는다(FSD 가 `hooks`·`types` 같은 세그먼트명을 피하는 것과 같은 이유). 저장소에 다른 구조 규칙이 문서로 있으면 그쪽을 따른다(섹션 A).

섹션 F 의 "서브컴포넌트는 형제 파일로"는 **파일 하나만 감싼 폴더**(`group/index.tsx`)를 만들지 말라는 규칙이다. 이 절의 기능 폴더는 여러 파일을 묶으므로 그 규칙과 충돌하지 않는다.

### I1. 나눌 때

- 폴더 안에 **서로 다른 화면 영역이나 기능이 두 개 이상** 섞여 있다. 파일 이름의 공통 접두어(`item-*`, `use-dnd-items`, `items-*`)나 서로만 import 하는 파일 묶음이 단서다.
- 점검 신호(규칙이 아니다): 테스트를 뺀 소스 파일이 10개를 넘으면 위 조건에 해당하는지 본다. 개수만으로 나누지 않는다 — 한 기능만 있는 폴더는 커도 그대로 둔다.

### I2. 나누는 기준과 이름

- **하위 폴더 하나 = 화면 영역 하나 또는 사용자 기능 하나.** 그 영역의 컴포넌트와, 그 영역에서만 쓰는 훅·유틸·타입·테스트를 함께 넣는다.
- **이름은 그 영역·기능의 이름**을 kebab-case 로 쓴다(`items/`, `fields/`, `selection/`). 그 영역을 대표하는 컴포넌트가 있으면 폴더명과 같은 이름으로 둔다(`items/items.tsx`, 전역 지침의 "폴더명 = 파일명 반복"). 훅·유틸 묶음처럼 대표 파일이 없는 폴더(`state/`)는 그대로 둔다.
- **테스트는 대상 파일과 같은 폴더**로 옮긴다. 여러 영역을 함께 검증하는 테스트는 부모 폴더에 남긴다.
- **부모 폴더 루트에 남기는 것**: 진입 컴포넌트(`panel.tsx`), 공개 배럴 `index.ts`, 여러 하위 폴더가 함께 쓰는 타입·유틸.
- **파일이 하나뿐인 영역은 폴더를 만들지 않는다**(배럴 규칙의 "단일 파일만 감싸는 폴더 금지"). 루트에 두고, 같은 영역 파일이 생기면 그때 폴더로 묶는다.

### I3. import 와 배럴

- **하위 폴더에 `index.ts` 를 둘지는 저장소 관례를 따른다.** 같은 저장소에 이미 나뉜 하위 폴더가 있으면 그 방식을 본다(섹션 A3).
- 관례가 없으면 **하위 폴더 배럴을 두지 않고 파일을 직접 import 한다**(`./items/use-dnd-items`). 부모 폴더 안에서만 쓰이는 묶음에 배럴을 두면 파일 수와 순환 참조 위험만 늘어난다.
- 하위 폴더에 배럴을 두는 저장소라면, 폴더 밖에서 쓰는 것만 재export 하고, 폴더 안 파일끼리는 자기 `index.ts` 를 거치지 않고 파일을 직접 import 한다(자기 배럴을 거치면 순환 참조가 생기기 쉽다).
- **하위 폴더끼리의 의존은 한 방향**으로 둔다. 두 폴더가 서로를 import 하면, 함께 쓰는 부분을 부모 루트로 올린다.
- 부모 폴더의 `index.ts` 가 공개하는 것은 바꾸지 않는다. 배치만 바뀌고 공개 API 는 그대로여야 한다.

### I4. 기존 폴더를 옮길 때

섹션 B 절차(`git mv` 로 히스토리 보존, 경로 세그먼트 경계를 지키는 import 치환, typecheck 검증)를 따르고 다음을 더한다:

1. **import 관계부터 확인한다.** 파일 이름만 보고 묶지 않는다. 각 파일이 누구를 import 하고 누구에게 import 되는지 보고, 영역을 나눈 안을 사용자에게 먼저 보인다.
2. **폴더 밖에서 하위 경로로 직접 가져오는 곳**을 찾는다(`git grep -n "<폴더 경로>/" -- src`). 테스트 파일이나 다른 컴포넌트가 `panel/children` 처럼 직접 import 하면 함께 고친다. `package.json` `exports` 에 노출된 경로면 섹션 B0 대로 breaking change 여부를 사용자에게 확인한다.
3. **배치만 바꾸는 커밋**으로 낸다. 동작 변경, export 식별자 이름 변경, 리팩터링을 섞지 않는다. 폴더로 옮기면서 파일명에서 폴더명과 겹치는 접두어를 빼는 것(`select-multiple.tsx` → `select/multiple.tsx`)은 배치에 포함된다(섹션 F 의 짧은 서브컴포넌트 파일명).
4. typecheck/lint/test/build 를 돌리고, 부모 `index.ts` 의 공개 export 가 전과 같은지 직접 읽어 확인한다.

### I 엣지 케이스

- **소급해서 일괄 재배치하지 않는다.** 새로 만드는 폴더와, 사용자가 요청했거나 지금 작업으로 크게 손대는 폴더에 적용한다.
- **어느 영역에도 딱 속하지 않는 파일**(행 단위 컨트롤 등): 쓰는 영역이 하나면 그 폴더로, 둘 이상이면 부모 루트에 둔다.
- **FSD 프로젝트**: 슬라이스·세그먼트 구조가 우선이다. 이 절은 세그먼트(`ui/` 등) 안이 커졌을 때 그 안을 나누는 데만 쓴다.

---

## J. 긴 클래스명

사용자가 정한 개인 전역 규칙이다. Tailwind 유틸리티 클래스가 길어지거나 조건부·변형 클래스를 조합할 때 적용한다. 저장소 린트 설정이나 스타일 문서가 다르게 정했으면 그쪽을 따른다(섹션 A4).

### J1. 정렬과 줄바꿈은 Prettier 플러그인에 맡긴다

- 클래스 순서는 `prettier-plugin-tailwindcss`, 긴 클래스 문자열의 줄바꿈은 `prettier-plugin-classnames`가 맡는다. 두 플러그인을 함께 쓰려면 `prettier-plugin-merge`를 마지막에 둔다. 손으로 순서를 바꾸거나 문자열 안에서 줄을 나누지 않는다.
- 저장소의 클래스 함수(`cn`, `cva` 등)를 두 플러그인 옵션에 등록한다. 등록하지 않으면 JSX `className` 속성 안의 문자열만 처리되고, JSX 밖의 호출(`const BASE = cn(...)`, `cva(...)`)은 정렬도 줄바꿈도 되지 않는다.
- Tailwind v4 에서는 `tailwindStylesheet`에 CSS 진입 파일(`@import "tailwindcss"`와 `@theme`이 있는 파일)을 지정한다. 지정하지 않으면 플러그인이 테마 토큰 클래스(`text-foreground`, `bg-destructive` 등)를 모르는 클래스로 보고 맨 앞으로 보낸다. 경로는 Prettier 설정 파일 기준이다.

  ```json
  {
    "tailwindStylesheet": "./src/globals.css",
    "tailwindFunctions": ["cn", "cva"],
    "customFunctions": ["cn", "cva"]
  }
  ```

- 함수 호출이 아닌 자리(변형 맵 객체의 문자열 값 등)는 어떤 옵션으로도 처리되지 않는다. J4를 따른다.

### J2. `cn()` 인자를 역할별로 나눈다

고정 클래스가 한 줄(`printWidth`)에 들어가지 않으면 `className` 문자열 하나로 두지 않고, `cn()`의 인자로 **관심사별 문자열**을 하나씩 둔다. 인자 순서는 아래와 같다.

1. **고정 클래스**: 관심사마다 문자열 하나. 레이아웃·간격 → 테두리·모양 → 색·글꼴 → 전환·상호작용 순으로 둔다.
2. **변형 맵 조회**: `variantClasses[variant]`, `sizeClasses[size]`
3. **조건부 클래스**: `isActive && 'bg-blue-50 text-blue-700'`, 두 갈래면 삼항식
4. **바깥에서 받은 `className`**: 항상 마지막. tailwind-merge 는 충돌하는 클래스 중 뒤의 것을 남기므로, 사용하는 쪽이 덮어쓸 수 있다.

**마지막 인자 뒤에 `//`를 붙인다.** Prettier 는 인자가 `printWidth` 안에 들어가면 한 줄로 합치는데, 줄 주석이 있으면 인자마다 한 줄을 유지한다. 문자열 안의 순서는 J1 의 플러그인이 정렬하고, 한 문자열이 길면 그 문자열만 줄바꿈된다.

```tsx
// 지양: 관심사가 한 문자열에 섞여 있고, 짧아지면 Prettier 가 인자를 한 줄로 합친다
<button className={cn('inline-flex items-center gap-x-2 rounded-lg border px-4 py-2 text-sm transition-colors', isActive && 'bg-blue-50', className)} />

// 지향
<button
  className={cn(
    'inline-flex items-center gap-x-2 px-4 py-2',
    'rounded-lg border',
    'text-sm',
    'transition-colors',
    sizeClasses[size],
    isActive && 'bg-blue-50',
    className, //
  )}
/>
```

- 고정 클래스가 한 줄에 들어가고 조건도 없으면 `className="..."` 문자열 하나로 둔다.
- JSX 밖에서 정의하는 상수도 같은 방식으로 쓴다(`const BUTTON_BASE = cn(..., //)`).

### J3. 반복되는 조합과 변형

- 같은 조합이 두 곳 이상에 나오면 상수로 뺀다(`const BUTTON_BASE = cn(...)`).
- `variant`, `size` 같은 변형 축은 `Record<Variant, string>` 변형 맵으로 둔다. 축이 여러 개이고 축끼리의 조합 규칙이 있으면 `cva`를 쓴다. 저장소가 이미 쓰는 방식이 있으면 그것을 따른다(섹션 A3).

### J4. 변형 맵 값은 짧게 둔다

변형 맵의 값은 J1 의 도구가 정렬하지도 줄바꿈하지도 않는다. 값은 한 줄에 들어가게 두고, 길어지면 값을 `cn()`으로 감싸 J1·J2 가 적용되게 한다.

```ts
const variantClasses: Record<Variant, string> = {
  primary: cn(
    'bg-blue-600 text-white',
    'hover:bg-blue-700 focus-visible:outline-blue-600', //
  ),
  ghost: 'bg-transparent text-gray-700',
};
```

### J5. 클래스명을 문자열 조각으로 만들지 않는다

`` `bg-${color}-500` ``처럼 클래스명을 조각으로 조합하지 않는다. Tailwind 는 소스 코드에서 완성된 클래스명만 찾아 CSS 를 만들므로, 조합한 클래스는 스타일이 생성되지 않는다. 가능한 값을 모두 완성된 클래스명으로 적은 맵을 쓴다(`{ blue: 'bg-blue-500', red: 'bg-red-500' }`).

### J 엣지 케이스

- **적용 범위**: 새로 쓰거나 고치는 코드에 적용한다. 기존 코드에 `//`를 붙이거나 인자를 나누려고 일괄 변경하지 않는다. 일괄 정리는 사용자가 요청할 때만 하고, 동작 변경과 같은 커밋에 섞지 않는다.
- **플러그인이나 옵션이 없는 저장소**: J1 설정을 저장소에 추가할지 사용자에게 제안한다. 추가하면 기존 파일이 다시 포맷될 수 있으므로, `prettier --list-different`로 바뀌는 파일을 먼저 세어 함께 알린다. 특히 `tailwindStylesheet`를 처음 지정하면 테마 토큰이 들어간 클래스 전체가 다시 정렬되어 diff 가 커진다. 설정 추가와 전체 재포맷은 다른 변경과 섞지 않고 별도 PR 로 낸다.
- **`cn`이 없는 저장소**: 이 절을 위해 새로 만들지 않는다. 조건부·변형 클래스가 필요해질 때 저장소 관례(`clsx` 등)를 따르고, 없으면 사용자에게 묻는다.

---

## K. 함수·export·타입 작성 방식

사용자가 정한 개인 전역 규칙이다. pjb0811 저장소 코드(2021~2026)를 비교해, 많이 쓰던 방식이 아니라 이유가 분명한 쪽을 골랐다(2026-12 정리). 섹션 E·G 와 마찬가지로 A4의 "이웃 파일 우선"보다 우선하고, 저장소 린트 설정이나 스타일 문서가 다르게 정했으면 그쪽을 따른다.

### K1. 함수는 화살표 함수로 쓴다

모듈 최상위 함수와 직접 쓰는 컴포넌트·훅은 `const name = () => {}` 로 쓴다. `function` 선언과의 차이는 작아서, 이미 대부분의 코드가 쓰는 화살표로 통일한다.

```tsx
// 지양
export function formatSize(bytes: number) { ... }
export function FileRow({ file }: FileRowProps) { ... }

// 지향
export const formatSize = (bytes: number) => { ... };
export const FileRow = ({ file }: FileRowProps) => { ... };
```

대상이 아닌 것:

- shadcn 처럼 외부에서 가져와 관리하는 코드(`core/` 래퍼 등). 원본 형태를 유지해야 다음 갱신 때 비교가 쉽다.
- 프레임워크 진입 파일(Next `page.tsx`·`layout.tsx`, 라우트 모듈)은 프레임워크 문서와 저장소의 기존 형태를 따른다.
- 화살표로 쓸 수 없는 함수: `function*` 제너레이터, 오버로드 시그니처, `this` 를 쓰는 함수.
- `.tsx` 의 제네릭 컴포넌트는 `<T,>(props: Props<T>) => ...` 처럼 쉼표를 붙여 JSX 로 읽히지 않게 한다.

### K2. export 는 named 로 쓴다

- 컴포넌트·훅·유틸·타입 모두 named export 로 쓰고, 배럴도 named 로 재export 한다.
- 이유: default export 는 import 하는 쪽이 이름을 마음대로 붙여 같은 대상이 파일마다 다른 이름으로 불리고, 이름 변경·자동 import 가 덜 정확하며, `export *` 로 재export 되지 않아 배럴마다 `export { default as X }` 를 따로 써야 한다.
- 프레임워크가 default 를 요구하는 자리만 default 로 쓴다: Next `page`·`layout`·`route` 등 진입 파일, `React.lazy` 로 불러오는 모듈, 설정 파일(`vite.config.ts` 등).

K2 엣지 케이스:

- **공개 API 의 export 방식은 바꾸지 않는다.** 패키지가 default 로 내보내는 것을 named 로 바꾸면 소비자 import 가 깨지는 브레이킹 체인지다. 메이저 버전에서 사용자가 정할 때만 바꾼다.
- **저장소 문서가 default 를 정해 둔 경우**(예: "훅은 default export")는 그 문서를 따르고, 이 규칙과 다르다는 점을 사용자에게 알린다. 문서를 고칠지는 사용자가 정한다.
- 기존 default export 파일을 고칠 때 export 방식까지 바꾸면 그 파일을 import 하는 곳이 모두 diff 에 들어간다. export 방식 변경은 동작 변경과 섞지 않고 별도 커밋으로 낸다.

### K3. props 는 매개변수 자리에서 구조 분해한다

```tsx
// 지양
export const Field = (props: FieldProps) => {
  const { binding, onChange } = props;

// 지향
export const Field = ({ binding, onChange }: FieldProps) => {
```

- 시그니처만 봐도 무엇을 쓰는지 보이고, 기본값을 그 자리에 둘 수 있다(`({ size = 'md' }: ButtonProps)`).
- 나머지를 그대로 넘길 때는 `({ className, ...props }: ButtonProps)` 로 받는다.

### K4. 타입

- 객체 모양은 `interface`, 유니온·교차·매핑·유틸리티 타입 같은 조합은 `type` 으로 쓴다.
- `enum` 을 쓰지 않는다. 문자열 리터럴 유니온(`type Side = 'left' | 'right'`)이나 `as const` 객체와 거기서 뽑은 타입으로 쓴다. `enum` 은 런타임 코드를 만들어 TypeScript `erasableSyntaxOnly`·Node 타입 제거·Babel 단독 변환과 맞지 않는다.

### K5. 이벤트 핸들러 이름

| 자리 | 형태 | 예 |
| --- | --- | --- |
| 핸들러를 받는 prop | `onX` | `onSelect`, `onOpenChange` |
| 컴포넌트·훅 안에서 구현하는 핸들러 | `handleX` | `handleSelect`, `handleKeyDown` |

- 이름만으로 밖에서 받은 것(prop)인지 안에서 만든 것인지 구분된다. prop `onSelect` 를 감싸는 함수도 예외 없이 `handleSelect` 다.
- JSX 에 바로 쓰는 짧은 인라인 화살표(`onChange={e => setText(e.target.value)}`)는 이름을 붙이지 않아도 된다.

### K6. 기본값·비동기·조건식

- 기본값은 `??` 로 준다. `||` 는 `0`·`''`·`false` 도 버리므로, 그 값들을 일부러 버릴 때만 쓴다(`Number(x) || 0` 으로 `NaN` 을 0 으로 바꾸는 경우).
- Promise 는 `.then()` 체인 대신 `async`/`await` 로 쓴다.
- 삼항을 중첩하지 않는다. 분기가 셋 이상이면 early return, 룩업 객체, 또는 `if` 로 나눈다.

  ```tsx
  // 지양
  const placeholder = kind === 'url' ? urlText : kind === 'email' ? emailText : telText;

  // 지향
  const PLACEHOLDERS = { url: urlText, email: emailText, tel: telText };
  const placeholder = PLACEHOLDERS[kind];
  ```

### K 엣지 케이스

- **적용 범위**: 섹션 E·G 와 같다. 새로 쓰거나 고친 코드에만 적용하고, 손대지 않은 코드를 이 규칙 때문에 바꾸지 않는다. 일괄 변경은 사용자가 요청할 때만 하고, 동작 변경과 같은 커밋에 섞지 않는다.
- **외부 라이브러리·프레임워크가 정한 형태**(타입 확장용 `interface` 선언 병합, 프레임워크가 요구하는 export 이름과 방식)는 그대로 쓴다.
- **린트로 강제할 수 있는 규칙**은 문서보다 저장소 ESLint 설정으로 강제하는 편이 정확하다: 중괄호(섹션 E) `curly: ['error', 'all']`, 중첩 삼항 `no-nested-ternary`, `enum` 금지 `no-restricted-syntax`(`TSEnumDeclaration`). 저장소에 설정이 없으면 추가를 제안만 하고, 추가는 기존 코드 수정과 함께 별도 PR 로 낸다.

---

## L. 정리 대상과 순서를 정하는 기준

정리·리팩터링할 것이 여러 개일 때 무엇을 먼저 할지 정하는 기준이다. 번호순이나 쉬운 순으로 고르면, 진행 중이던 큰 작업이 반쯤 끝난 채 남거나 곧 바뀔 이름에 맞춰 고친 코드를 다시 고치게 된다. 버그 수정과 기능 추가의 우선순위에는 적용하지 않는다.

### L1. 먼저 종류를 나눈다

작업량, 난이도, 이슈 번호는 순서의 기준이 아니다(사용자가 "작은 것부터"라고 하면 그대로 따른다). 작업마다 아래 종류를 먼저 정한다.

| 종류 | 뜻 | 다루는 방법 |
| --- | --- | --- |
| **핵심** | 저장소가 지켜야 하는 불변 조건과 주된 동작 | 남기고 단단하게 한다. 같은 일을 하는 경로가 둘이면 하나로 합친다 |
| **기준 없이 쌓인 코드** | 같은 일을 두 번 구현한 것, 한 함수·파일이 여러 책임을 진 것, 한 규칙이 여러 곳에 흩어진 것 | 핵심이 정한 경계 위에서 합치거나 나눈다 |
| **경계를 넘는 의존** | 핵심이 사용처의 이름·키·화면·도메인 예시를 알거나, 사용처가 핵심의 내부에 손대는 것 | 방향을 바로잡는다. 핵심은 사용처를 모르고, 사용처가 주입한다 |
| **쓰는 곳이 없는 공개 표면** | 아무도 쓰지 않는 prop·옵션·export | 고치기 전에 없앨지부터 정한다. 쓰인 적 없는 조합은 검증된 적도 없다 |

공개 표면을 없애는 것은 브레이킹 체인지다. 저장소 안에 쓰는 곳이 없어도 외부 소비자가 있을 수 있으므로, 없앨지와 시점은 사용자가 정한다.

### L2. 순서를 정하는 규칙

1. **경계를 먼저 정한다.** 무엇이 핵심이고 무엇이 사용처의 몫인지에 다른 작업이 달려 있다.
2. **곧 바뀔 이름과 선언을 먼저 확정한다.** 그 이름을 읽는 코드는 그다음에 고친다. 순서가 반대면 같은 코드를 두 번 옮긴다.
3. **파일의 주석·이름 정리는 그 파일을 다시 쓰는 작업 뒤에 한다.**
4. **큰 함수와 폴더는 의존하는 구조가 정해진 뒤에 나눈다.** 다른 작업과 모두 충돌하는 파일 이동은 마지막에 한 번에 한다(섹션 I4).
5. **같은 파일을 건드리지 않는 작업은 서로 기다리게 하지 않는다.** 순서를 매기지 말고 독립된 작업으로 표시한다.
6. **주입 지점은 필요한 사용처가 있을 때만 만든다.** 사용처로 옮기려면 주입 지점이 필요하지만, 쓸 곳이 아직 없으면 계획만 이슈에 적고 미룬다.

### L3. 제안하거나 이어서 할 때

- 기준을 먼저 말하고 작업마다 종류를 붙인다. 크기는 추정이라고 밝히고, 코드를 다시 읽지 않았으면 "이슈 본문 기준"이라고 쓴다.
- 다음 번호로 기계적으로 넘어가지 않는다. 진행 중이던 더 큰 작업이 끝났는지 먼저 확인하고, 남았으면 이어서 할지 묻는다.
- 오래된 이슈를 적힌 대로 따르지 않는다. 지금 코드와 대조해 이미 해결된 부분을 빼고, 이슈 본문을 현재 상태로 고치자고 제안한다.
- 여러 파일이나 작업에 걸친 결정은 기록할 곳(관련 이슈나 저장소 지침 문서)을 제안한다. 문서는 사용자가 요청할 때만 만들거나 고친다. 파일 하나에만 걸린 제약이면 주석으로 충분하다(섹션 C).

예시:

```text
기준: 경계 → 이름 → 구조 → 이동. 크기는 이슈 본문 기준 추정.

1. [경계를 넘는 의존] 핵심에서 화면 이름을 빼고 사용처가 넘기게 한다 (중간)
2. [핵심] 저장 경로 두 개를 하나로 합친다 (큼, 1에 의존)
3. [기준 없이 쌓인 코드] 합친 파일의 큰 함수를 나누고 주석을 정리한다 (중간, 2에 의존)
독립: [쓰는 곳이 없는 공개 표면] 옵션 `legacyMode` 를 없앨지 결정 필요
```

### L 엣지 케이스

- **두 종류에 걸친 작업**은 앞선 쪽으로 본다: 경계 결정 > 핵심 > 기준 없이 쌓인 코드 > 경계를 넘는 의존 > 쓰는 곳이 없는 공개 표면. 이것은 종류를 고르는 순서이고, 실제 작업 순서는 L2 의 의존 관계로 정한다.
- **저장소 문서나 이슈가 순서를 정해 두었으면** 그쪽을 따른다. 문서가 지금 코드와 맞는지는 확인한다.
- **작업이 하나뿐이거나 서로 무관한 작은 정리**면 분류와 표를 만들지 않고 바로 한다.
