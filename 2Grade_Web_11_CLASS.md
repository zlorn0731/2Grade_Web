# 👨‍💻웹 표준 기술

## 문서 객체 모델
- 문서 객체 모델의 기본 용어와 개념
- 문서 객체 선택
- 문서 객체 조작
- 이벤트

### 문서 객체 모델의 기본 용어와 개념

#### 문서 객체 모델 기본 용어
- 문서 객체(Document Object)
  - HTML 태그를 자바스크립트에서 사용할 수 있는 객체로 만든 것
  - 즉, HTML의 요소가 자바스크립트에서는 문서 객체
  - '문서 객체를 조작한다'는 말은 결국 '태그를 조작한다'는 의미
- 코드 10-1 dom_basic.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Document Object Model</title>
        <script>

        </script>
    </head>
    <body>
        <h1>Header</h1>
        <p>Lorem ipsum dolor sit amet</p>
    </body>
</html>
```
- 노드(Node)
  - 트리의 각 요소
    - (1) 요소 노드(Element node) : <h1> 태그와 <script> 태그처럼 요소를 생성하는 노드
    - (2) 텍스트 노드(Text node) : 화면에 출력되는 문자열
    - Cf. 텍스트 노드를 갖지 않는 태그도 있음
    ```text
    <br>
    <hr>
    <img src = "rintiantta.png">
    ```
```text
            ↓------------[html]-----------↓
            ↓                             ↓
          [head]--------------↓        [body]------------------↓
            ↓                 ↓           ↓                    ↓
          [title]         [script]      [h1]                  [p]
            ↓                             ↓                    ↓
["Document Object Model"]            ["Header"]    ["Lorem ipsum dolor amet"]
```
- 웹 브라우저는 웹 페이지 실행 시, HTML 파일을 분석 후 화면에 표시
  - 정적 생성 : 웹 페이지를 처음 실행할 때 HTML 태그로 적힌 문서 객체를 생성하는 것
  - 동적 생성 : 웹 페이지를 실행 중에 자바스크립트를 사용해 문서 객체를 생성하는 것
- 문서 객체 모델 (Document Object Model, DOM)
  - 웹 브라우저가 HTML 파일을 분석하고 출력하는 방식
  - ⭐ 자바스크립트에서 문서객체 실행 : 요소(element)를 선택(select)하고 조작(manipulate)
 
#### 예제 10-1 : 실행 순서에 따른 문서 객체 사용 오류
1. 문서 객체 사용 오류
- 코드 10-2 dom_fault.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Document Object Model</title>
        <script>
            // h1 태그의 배경 색을 변경
            document.querySelector('h1').style.backgroundColor = 'red';
            // h2 태그의 글자 색상을 변경
            document.querySelector('h2').style.color = 'red';
        </script>
    </head>
    <body>
        <h1>Process - 1</h1>
        <h2>Process - 2</h2>
    </body>
</html>
```
  - null에서 style이라는 속성을 읽을 수 없다는 의미
  - 이는 웹 브라우저가 위쪽에서 아래쪽으로 코드를 차근차근 실행하기 때문에 script 태그를 읽을 때는 h1 태그와 h2 태그가 생성되어 있지 않아 발생하는 문제

2. 해결방법 1 : script 태그 위치 옮기기
- 가장 간단한 해결 방법은 [코드 10-3]과 같이 script 태그를 h1 태그와 h2 태그 아래에 삽입하는 
- 코드 10-3 dom_correct.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Document Object Model</title>
    </head>
    <body>
        <h1>Process - 1</h1>
        <h2>Process - 2</h2>
        <script>
            // h1 태그의 배경 색을 변경
            document.querySelector('h1').style.backgroundColor = 'red';
            // h2 태그의 글자 색상을 변경
            document.querySelector('h2').style.color = 'red';
        </script>
    </body>
</html>
```

3. 해결방법 2 : 이벤트 활용하기
- 코드 10-5 dom_event.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Document Object Model</title>
        <script>
            window.onload = function () {
                // h1 태그의 배경 색상을 변경
                document.querySelector('h1').style.backgroundColor = 'red';
                // h2 태그의 글자 색상을 변경
                document.querySelector('h2').style.color = 'red';
            };
        </script>
    </head>
    <body>
        <h1>Process - 1</h1>
        <h2>Process - 2</h2>
    </body>
</html>
```

### 문서 객체 선택

#### '문서 객체를 선택한다'
- '문서 객체를 선택한다'
  - 이미 존재하는 HTML 태그를 자바스크립트에서 문서 객체로 변환하는 것
- 문서객체를 선택하는 메서드 ⭐
- 
| 구분 | 메서드 | 설명 |
|---|---|---|
| 1개 선택 | document.getElementById(아이디) | 아이디로 1개 선택 |
| 1개 선택 | document.querySelector(선택자) | 선택자로 1개 선택 |
| 여러 개 선택 | document.getElementsByName(이름) | name 속성으로 여러 개 선택 |
| 여러 개 선택 | document.getElementsByClassName(클래스) | class 속성으로 여러 개 선택 |
| 여러 개 선택 | document.querySelectorAll(선택자) | 선택자로 여러 개 선택 |

#### 예제 10-2 : 문서 객체 선택
1. getElementById() 메서드를 사용해 문서 객체 1개 선택하기
- 코드 10-6 select_id.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>DDM Basic</title>
        <script>
            // 이벤트를 연결
            window.onload = function () {
                // 문서 객체를 선택
                let header = document.getElementById('header');

                // 문서 객체를 조작
                header.style.color = 'orange';
                header.style.background = 'red';
                header.innerHTML = 'From JavaScript';
            };
        </script>
    </head>
    <body>
        <h1 id="header">Header</h1>
    </body>
</html>
```
2. querySelector() 메서드를 사용해 문서 객체 1개 선택하기
- 코드 10-7 select_query.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>DDM Basic</title>
        <script>
            // 이벤트 연결
            window.onload = function () {
                // 문서 객체를 선택
                let header = document.querySelector('h1');

                // 문서 객체를 조작
                header.style.color = 'orange';
                header.style.background = 'red';
                header.innerHTML = 'From JavaScript';
            };
        </script>
    </head>
    <body>
        <h1>Header</h1>
        <h1>Header</h1>
        <h1>Header</h1>
    </body>
</html>
```
3. querySelectorAll() 메서드를 사용해 문서 객체 여러 개 선택하기
- 코드 10-8 select_all.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>DDM Basic</title>
        <script>
            // 이벤트 연결
            window.onload = function () {
                // 문서 객체를 선택
                let headers = document.querySelectorAll('h1');

                for (let i = 0; i < headers.length; i++) {
                    // 변수 선언
                    let header = headers[i];
                    // 문서 객체를 조작
                    header.style.color = 'orange';
                    header.style.background = 'red';
                    header.innerHTML = 'From JavaScript';
                }
            };
        </script>
    </head>
    <body>
        <h1>Header</h1>
        <h1>Header</h1>
        <h1>Header</h1>
    </body>
</html>
```

### 문서 객체 조작

#### 글자 조작
- SPA(Single Page Application)
  - 웹 페이지를 처음 읽어 들일 때 틀만 읽어 들이고, 이후 자바스크립트 문서 객체를 조작하여 내용을 바꾸는 형태의 웹 페이지
  - 최신 웹 페이지 소스 코드의 HTML 태그에 내용이 없는 경우가 다수 존재
```text
[유튜브 소스 코드 예시1]

<div class="video-skeleton">
    <div class="video-details">
        <div class="thumbnail skeleton-bg-color"></div>
        <div class="details">
            <div class="video-title text-shell skeleton-bg-color"></div>
            <div class="video-meta text-shell skeleton-bg-color"></div>
        </div>
    </div>
</div>
```
```text
[유튜브 소스 코드 예시2]

<div id="info-container">
    <div id="primary-info" class="skeleton-light-border-bottom">
        <div id="title" class="text-shell skeleton-bg-color"></div>
        <div id="info">
            <div id="count" class="text-shell skeleton-bg-color"></div>
            <div class="flex-1"></div>
            <div id="menu">
                <div class="menu-button skeleton-bg-color"></div>
                <div class="menu-button skeleton-bg-color"></div>
                <div class="menu-button skeleton-bg-color"></div>
                <div class="menu-button skeleton-bg-color"></div>
                <div class="menu-button skeleton-bg-color"></div>
            </div>
        </div> 
    </div>
    <div id="secondary-info" class="skeleton-light-border-bottom">
        <div id="top-row">
            <div id="video-owner" class="flex-1">
                <div id="channel-icon" class="skeleton-bg-color"></div>
                <div id="upload-info" class="flex-1">
                    <div id="owner-name" class="text-shell skeleton-bg-color">
                    </div>
                    <div id="published-date" class="skeleton-bg-color">
                    </div>
                </div>
            </div>
            <div id="subscribe-button" class="skeleton-bg-color"></div>
        </div>
    </div>
</div>
```
- 글자 속성을 사용하여 문서 객체 내부에 있는 글자를 조작 가능
  - 글자 속성
  - 
  | 속성 | 설명 |
  |---|---|
  | textContent | 문서 객체 내부 글자를 순수 텍스트 형식으로 가져오도록 변경 |
  | innerHTML | 문서 객체 내부 글자의 HTML 태그를 반영해 가져오도록 변경 |

#### 예제 10-3 : 내부 글자 변경
- 코드 10-9 control_text.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>DDM Basic</title>
        <script>
            // 이벤트 연결
            window.onload = function () {
                // 변수 선언
                let output = '';
                for (let i = 0; i < 10; i++) {
                    output += '<h1>Header - ' + i + '</h1>';
                }

                // 문서 객체 내부의 글자를 변경
                document.body.textContent = output;
                // innerHTML 속성을 사용
                // document.body.innerHTML = output;
            };
        </script>
    </head>
    <body>
        
    </body>
</html>
```

#### 스타일 조작
- 자바스크립트로 CSS 속성 값을 추가, 제거, 변경 가능
  - 1. 자바스크립트는 특수 문자 '-'을 식별자에 사용할 수 없으므로 오류 출력
  ```html
  let header = document.getElementById('header');
  header.style.background-color = 'red';
  ```
  - 2. -로 연결된 단어의 첫 글자를 대문자로 변경
  ```html
  let header = document.getElementById('header');
  header.style.backgroundColor = 'red';
  ```
- 자바스크립트의 스타일 식별자로 변환
  - 특수 문자 '-'을 식별자에 사용할 수 없음
  - -로 연결된 단어의 첫 글자를 대문자로 변경
  - 단, 문자열을 사용해 스타일 속성에 접근할 경우, 두 가지 모두 사용 가능
    - document.body.style['backgroundColor'] = 'red';
    - document.body.style['background-color'] = 'red';
  - 스타일 식별자 변환
  - 
  | 스타일시트의 스타일 속성 | 자바스크립트의 스타일 식별자 |
  |---|---|
  | background-image | backgroundImage |
  | background-color | backgroundColor |
  | box-sizing | boxSizing |
  | list-style | listStyle |

#### 예제 10-4 : 스타일 조작
- 코드 10-10 control_style.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>DDM Basic</title>
        <script>
            window.onload = function() {
                // 문서 객체를 추가
                let output = '';
                for (let i = 0; i < 256; i++) {
                    output += '<div></div>';
                }
                document.body.innerHTML = output;

                // 문서 객체 선택
                let divs = document.querySelectorAll('div');
                for (let i  = 0; i < divs.length; i++) {
                    // 변수 선언
                    let div = divs[i];

                    // 스타일 적용
                    div.style.height = '2px';
                    div.style.background = 'rgb(' + i + ',' + i + ',' + i + ')';
                }
            };
        </script>
    </head>
    <body>

    </body>
</html>
```

#### 속성 조작
- 문서 객체의 속성 조작 메서드
  - setAttribute(), getAttribute() 메서드 사용하여 문서객체 속성을 조작
  - 
  | 메서드 | 설명 |
  |---|---|
  | setAttribute(속성 이름, 속성 값) | 속성 지정 |
  | getAttribute(속성 이름) | 속성 추출 |
  - 웹 표준에서 지정한 속성은 다음 방법으로 직접 접근 가능
  ```text
  image src = 'rint.png'
  alert(image.src)
  ```
  - 웹 표준에서 지정하지 않은 속성의 경우 반드시 속성 조작 메서드 사용
  ```text
  (ex) data-role 속성
- (참고) jQuery Mobile 코드
```html
<body>
    <div data-role="page">
        <div data-role="header"></div>
        <div data-role="content">

        </div>
        <div data-role="footer"></div>
    </div>
</body>
```

pg23
