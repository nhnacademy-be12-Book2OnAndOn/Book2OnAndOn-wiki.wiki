# Code Convention

> 참고
> 
> 
> [GitHub - JunHoPark93/google-java-styleguide: Google의 Java StyleGuide를 번역한 문서 📝](https://github.com/JunHoPark93/google-java-styleguide?tab=readme-ov-file)
> 

### Google Java Style Guide 요약

**1. 개요**

- 이 문서는 구글의 Java 언어 코딩 표준을 정의합니다. 자바 소스는 본 문서의 규칙을 지켜야 Google Style로 간주됩니다.
- 포매팅 같은 심미적 요소뿐 아니라 관습과 코딩 규칙도 포함하며, 실행 불가능한 조언은 지양합니다.

**1.1 용어 노트**

- "class": 일반 클래스, enum, 인터페이스, 애노테이션 타입을 포괄
- "member": 중첩 클래스, 필드, 메서드, 생성자 등 최상위 내용(초기화·주석 제외)
- "comment": 구현 주석을 의미. 문서 주석은 "Javadoc"으로 표기

**1.2 가이드 노트**

- 예제 코드는 Google Style이지만 우아함을 보장하지 않습니다. 예제의 추가 포매팅 선택은 규칙이 아닙니다.

---

### 2. 소스 파일 기본

**2.1 파일명**

- 최상위 클래스명과 동일한 대소문자 이름 + .java 확장자

**2.2 인코딩**

- UTF-8

**2.3 특수 문자**

- 공백: ASCII space 0x20만 사용. 탭으로 들여쓰기 금지
- 특수 이스케이프: `\b`, `\t`, `\n`, `\f`, `\r`, `\"`, `\'`, `\\` 권장
- Non-ASCII: 실제 유니코드 문자 또는 동등 이스케이프 사용. 문자열 밖 유니코드 이스케이프와 주석은 비권장

예시:

| 예제 | 설명 |
| --- | --- |
| `String unitAbbrev = "μs";` | 최적: 주석 없이도 명확 |
| `String unitAbbrev = "\\u03bcs"; // "μs"` | 허용. 굳이 필요하진 않음 |
| `String unitAbbrev = "\\u03bcs"; // Greek letter mu, "s"` | 허용. 다소 부자연스럽고 실수 위험 |
| `String unitAbbrev = "\\u03bcs";` | 비권장: 독자가 의미 파악 어려움 |
| `return '\\ufeff' + content; // byte order mark` | 좋음: 인쇄 불가 문자는 이스케이프 + 필요 시 주석 |

<aside>
💡

non-ASCII를 못 다루는 툴 때문에 코드를 어렵게 만들지 말 것. 문제가 있는 툴을 고치는 편이 맞습니다.

</aside>

---

### 3. 소스 파일 구조

순서:

1. 라이선스/저작권
2. package 구문
3. import 구문
4. 정확히 하나의 최상위 클래스
- 패키지·임포트는 줄 바꿈하지 않음. 열 제한(4.4)의 예외 대상
- 와일드카드 import 사용 금지. static과 non-static은 블록을 나누고 각 블록은 ASCII 순서 정렬
- 클래스당 최상위 클래스는 하나
- 클래스 본문은 논리적 순서를 따를 것. 오버로드 멤버는 서로 인접 배치

---

### 4. 포매팅 규칙

**4.1 괄호**

- if/else/for/do/while는 한 줄이어도 중괄호 사용
- 비어있지 않은 블록은 K&R 스타일 사용
- 빈 블록은 `void m() {}` 같이 간결 형식 허용. 단, 멀티 블록 구문 내 간결 빈 블록은 금지

예:

```
void doNothing() {}

void doNothingElse() {
}

try {
  doSomething();
} catch (Exception e) {} // 금지
```

**4.2 들여쓰기**

- 블록 시작 시 +2 스페이스

**4.3 구문 당 한 줄**

- 한 구문(statement) 끝에는 줄 바꿈

**4.4 열 제한**

- 100자. 예외: 개행 불가 URL, package/import, 쉘 명령 주석

**4.5 줄 바꿈 가이드**

- 높은 문법 레벨에서 줄 바꿈
- 비대입 연산자는 연산자 앞에서 바꿈. 대입은 보통 연산자 뒤에서 바꿈 허용
- 여는 괄호 직전, 콤마 뒤 연결 등 일반 원칙 준수
- 람다 화살표 인접 위치에서는 줄 바꿈 지양
- 줄 바꿈 시 들여쓰기 지속은 최소 +4 스페이스

**4.6 공백**

- 수직 공백: 멤버·초기화 사이 1줄. 필요 시 논리적 구획에도 사용
- 수평 공백: 키워드 뒤 여는 괄호, 닫는 중괄호 뒤, 이항·삼항 연산자 양쪽 등 필수 위치에만 단일 공백 사용. `::`와 `.` 주변은 공백 금지
- 가로 맞춤(수평 정렬)은 선택. 유지보수 비용 고려

**4.7 선택 괄호**

- 연산자 우선순위로 혼동 여지가 있으면 괄호로 명시적 그룹화 권장

**4.8 특수 구조**

- Enum: 상수 뒤 개행은 선택. 메서드 없는 enum은 배열 초기화 스타일 허용
- 변수 선언: 정의당 하나. 지역변수는 사용 지점 근처에서 선언
- 배열: 초기화는 block-like로 포맷 가능. C 스타일 대괄호 위치 금지(`String[] args`만 허용)
- switch: 라벨은 들여쓰기 규칙 준수. fall-through에는 주석. 기본적으로 default 필요(완전한 enum 처리 예외)
- 애노테이션: 클래스·메서드·생성자 위에 한 줄씩. 매개 없는 단일 애노테이션은 한 줄 병기 가능
- 구현 주석: 둘러싼 코드와 같은 들여쓰기. 박스 아트 금지
- 접근 제한자 나열 순서 참고: `public protected private abstract default static final transient volatile synchronized native strictfp`
- 숫자 리터럴: long 접미사는 대문자 L 사용

---

### 5. 네이밍

- 공통: ASCII 문자·숫자 중심, 필요 시 `_`. 언더스코어 접두·접미 규칙 사용 안 함
- 패키지: 전부 소문자 연결. 예: `com.example.deepspace`
- 클래스: UpperCamelCase. 보통 명사형. 테스트 클래스는 `FooTest`, `FooIntegrationTest`
- 메서드: lowerCamelCase. 보통 동사형. 테스트 메서드는 필요 시 스네이크 구분 허용
- 상수: CONSTANT_CASE. 진정한 상수에만 적용
- 상수 아님 필드: lowerCamelCase
- 파라미터·지역변수: lowerCamelCase
- 타입 변수: 단일 대문자(E, T, X, T2) 또는 `NameT`
- 캐멀 규칙: 두문자어는 일반 규칙에 따라 `XmlHttpRequest`, `newCustomerId`, `supportsIpv6OnIos`

---

### 6. 프로그래밍 관례

- @Override: 가능하면 항상 붙임(부모 @Deprecated 예외)
- 예외 처리: 빈 catch 금지. 불가피하면 주석으로 의도 명시
- 정적 멤버 참조: 인스턴스가 아니라 클래스명으로 호출

---

### 7. Javadoc

- 기본 형태는 `/** ... */`. 한 줄 설명은 한 줄 블록 허용
- 문단은 빈 줄로 구분. 블록 태그(@param, @return, @throws, @deprecated)는 빈 설명 금지. 길면 다음 줄을 4칸 들여쓰기
- 각 Javadoc은 간단한 요약 문장으로 시작. "Returns ..." 같은 완전한 문장 권장
- 최소 범위: public class와 그 public/protected 멤버. 자명한 접근자 등은 예외 가능하나 개념적 정보는 누락 금지

---

## 우테코 포매터 파일

```xml
This XML file does not appear to have any style information associated with it. The document tree is shown below.
<code_scheme name="WootecoStyle">
<script/>
<option name="OTHER_INDENT_OPTIONS">
<value>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
<option name="USE_TAB_CHARACTER" value="false"/>
<option name="SMART_TABS" value="false"/>
<option name="LABEL_INDENT_SIZE" value="0"/>
<option name="LABEL_INDENT_ABSOLUTE" value="false"/>
<option name="USE_RELATIVE_INDENTS" value="false"/>
</value>
</option>
<option name="INSERT_INNER_CLASS_IMPORTS" value="true"/>
<option name="CLASS_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="NAMES_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="PACKAGES_TO_USE_IMPORT_ON_DEMAND">
<value/>
</option>
<option name="IMPORT_LAYOUT_TABLE">
<value>
<package name="" withSubpackages="true" static="true"/>
<emptyLine/>
<package name="" withSubpackages="true" static="false"/>
</value>
</option>
<option name="RIGHT_MARGIN" value="120"/>
<!--  <option name="RIGHT_MARGIN" value="100" />  -->
<option name="JD_ALIGN_PARAM_COMMENTS" value="false"/>
<option name="JD_ALIGN_EXCEPTION_COMMENTS" value="false"/>
<option name="JD_P_AT_EMPTY_LINES" value="false"/>
<option name="JD_KEEP_EMPTY_PARAMETER" value="false"/>
<option name="JD_KEEP_EMPTY_EXCEPTION" value="false"/>
<option name="JD_KEEP_EMPTY_RETURN" value="false"/>
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="0"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<option name="BLANK_LINES_AFTER_CLASS_HEADER" value="0"/>
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="SPACE_BEFORE_ARRAY_INITIALIZER_LBRACE" value="true"/>
<codeStyleSettings language="JAVA">
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<!--  <option name="BLANK_LINES_AFTER_CLASS_HEADER" value="1" />  -->
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_RESOURCES" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="PARENT_SETTINGS_INSTALLED" value="true"/>
<indentOptions>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
</indentOptions>
</codeStyleSettings>
</code_scheme>This XML file does not appear to have any style information associated with it. The document tree is shown below.
<code_scheme name="WootecoStyle">
<script/>
<option name="OTHER_INDENT_OPTIONS">
<value>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
<option name="USE_TAB_CHARACTER" value="false"/>
<option name="SMART_TABS" value="false"/>
<option name="LABEL_INDENT_SIZE" value="0"/>
<option name="LABEL_INDENT_ABSOLUTE" value="false"/>
<option name="USE_RELATIVE_INDENTS" value="false"/>
</value>
</option>
<option name="INSERT_INNER_CLASS_IMPORTS" value="true"/>
<option name="CLASS_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="NAMES_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="PACKAGES_TO_USE_IMPORT_ON_DEMAND">
<value/>
</option>
<option name="IMPORT_LAYOUT_TABLE">
<value>
<package name="" withSubpackages="true" static="true"/>
<emptyLine/>
<package name="" withSubpackages="true" static="false"/>
</value>
</option>
<option name="RIGHT_MARGIN" value="120"/>
<!--  <option name="RIGHT_MARGIN" value="100" />  -->
<option name="JD_ALIGN_PARAM_COMMENTS" value="false"/>
<option name="JD_ALIGN_EXCEPTION_COMMENTS" value="false"/>
<option name="JD_P_AT_EMPTY_LINES" value="false"/>
<option name="JD_KEEP_EMPTY_PARAMETER" value="false"/>
<option name="JD_KEEP_EMPTY_EXCEPTION" value="false"/>
<option name="JD_KEEP_EMPTY_RETURN" value="false"/>
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="0"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<option name="BLANK_LINES_AFTER_CLASS_HEADER" value="0"/>
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="SPACE_BEFORE_ARRAY_INITIALIZER_LBRACE" value="true"/>
<codeStyleSettings language="JAVA">
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<!--  <option name="BLANK_LINES_AFTER_CLASS_HEADER" value="1" />  -->
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_RESOURCES" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="PARENT_SETTINGS_INSTALLED" value="true"/>
<indentOptions>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
</indentOptions>
</codeStyleSettings>
</code_scheme>This XML file does not appear to have any style information associated with it. The document tree is shown below.
<code_scheme name="WootecoStyle">
<script/>
<option name="OTHER_INDENT_OPTIONS">
<value>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
<option name="USE_TAB_CHARACTER" value="false"/>
<option name="SMART_TABS" value="false"/>
<option name="LABEL_INDENT_SIZE" value="0"/>
<option name="LABEL_INDENT_ABSOLUTE" value="false"/>
<option name="USE_RELATIVE_INDENTS" value="false"/>
</value>
</option>
<option name="INSERT_INNER_CLASS_IMPORTS" value="true"/>
<option name="CLASS_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="NAMES_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="PACKAGES_TO_USE_IMPORT_ON_DEMAND">
<value/>
</option>
<option name="IMPORT_LAYOUT_TABLE">
<value>
<package name="" withSubpackages="true" static="true"/>
<emptyLine/>
<package name="" withSubpackages="true" static="false"/>
</value>
</option>
<option name="RIGHT_MARGIN" value="120"/>
<!--  <option name="RIGHT_MARGIN" value="100" />  -->
<option name="JD_ALIGN_PARAM_COMMENTS" value="false"/>
<option name="JD_ALIGN_EXCEPTION_COMMENTS" value="false"/>
<option name="JD_P_AT_EMPTY_LINES" value="false"/>
<option name="JD_KEEP_EMPTY_PARAMETER" value="false"/>
<option name="JD_KEEP_EMPTY_EXCEPTION" value="false"/>
<option name="JD_KEEP_EMPTY_RETURN" value="false"/>
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="0"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<option name="BLANK_LINES_AFTER_CLASS_HEADER" value="0"/>
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="SPACE_BEFORE_ARRAY_INITIALIZER_LBRACE" value="true"/>
<codeStyleSettings language="JAVA">
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<!--  <option name="BLANK_LINES_AFTER_CLASS_HEADER" value="1" />  -->
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_RESOURCES" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="PARENT_SETTINGS_INSTALLED" value="true"/>
<indentOptions>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
</indentOptions>
</codeStyleSettings>
</code_scheme>
```

---

### 포매터 적용 방법 가이드

1. IntelliJ 좌측 상단의 Settings 메뉴 선택
2. Editer → CodeStyle → Java 선택
3. Scheme 옆에 …
4. 그 후 IntelliJ IDEA code style XML 선택 → 포매터 파일 넣기
5. 코드 저장할 때 마다 포매터 작동 방법
Tools - Actions on Save → Reformat code, Optimize imports 체크
