# 👨‍💻웹 표준 기술

## 다양한 레이아웃의 구성과 기능
- 수평, 중앙, One True 정렬 레이아웃
- 요소 배치
- 글자 생략

### 수평, 중앙, One True 정렬 레이아웃

#### 수평 정렬 레이아웃
- float와 overflow 속성을 사용해 레이아웃 만들기
- 수평으로 요소 정렬 시 규칙
  - 자손에게 float 속성을 지정하고, 부모의 overflow 속성에는 hidden 키워드를 적용

#### 예제 7-1 : 수평 정렬 레이아웃
- 코드 7-1 floatWithOverflow_1.html
```html
<head>
    <title>Float With OverFlow</title>
    <style>
        div.container {
            overflow: hidden;  // 부모 감추어 수평 정렬하기
        }

        div.item {
            float: left;  // 자식 왼쪽 정렬하기
            margin: 0 3px;
            padding: 10px;
            border: 1px solid black;
        }
    </style>
</head>
<body>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
    <div class="container">
        <div class="item">메뉴 - 1</div>
        <div class="item">메뉴 - 2</div>
        <div class="item">메뉴 - 3</div>
        <div class="item">메뉴 - 4</div>
    </div>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
</body>
```
- 코드 7-2 floatWithoutOverflow.html
```html
<head>
    <title>Float With OverFlow</title>
    <style>
        div.container {
                            // Overflow 미적용 : 유동요소가 떠다님
        }

        div.item {
            float: left;
            margin: 0 3px;
            padding: 10px;
            border: 1px solid black;
        }
    </style>
</head>
<body>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
    <div class="container">
        <div class="item">메뉴 - 1</div>
        <div class="item">메뉴 - 2</div>
        <div class="item">메뉴 - 3</div>
        <div class="item">메뉴 - 4</div>
    </div>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
</body>
```

#### 참고 clear: both를 사용한 수평 정렬 레이아웃
- overflow속성 이외에도 clear 속성을 활용한 수평 정렬 가능
  - 수평 정렬하고 싶은 대상의 양쪽(앞뒤)에 div 태그를 배치하고 이 태그의 clear 속성을 both로 지정하는 방법
```html
<body>
    <p>Lorem ipsum dolor sit amet.</p>
    <div class="clear"></div>
    <div>
        <div class="item">메뉴 - 1</div>
        <div class="item">메뉴 - 2</div>
        <div class="item">메뉴 - 3</div>
        <div class="item">메뉴 - 4</div>
    </div>
    <div class="clear"></div>  // 수평정렬하고 싶은 대상 아래에 div 태그를 배치
    <p>Lorem ipsum dolor sit amet.</p>
</body>
```
```css
<style>
    div.item {
        float: left;
        margin: 0 3px;
        padding: 10px;
        border: 1px solid black;
    }

    div.clear {
        clear: both;  // clear: both 적용
    }
</style>
```

#### 중앙 정렬 레이아웃
- 특정한 너비의 중앙에 내용이 위치하도록 하는 레이아웃 구성

#### 예제 7-2 : 중앙 정렬 레이아웃
- width 속성을 부여하고 margin 속성을 '0 auto'로 입력
- 코드 7-3 marginWidth.html
```html
<head>
    <title>Margin Width</title>
    <style>
        /* 초기화 */
        * { margin: 0; padding: 0; }

        /* 주제 */
        body {
            margin: 0 auto;  // Body태그에 중앙 정렬 적용
            width: 960px;
        }
    </style>
</head>
<body>
    <h1>Lorem ipsum</h1>
    <h2>Neque porro quisquam est qui...</h2>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
    <p>Proin ut quam feugiat, tincidunt dolor nec, iaculis dui.</p>
</body>
```

#### One True 레이아웃
- One True 레이아웃의 기본 원리
  - "행을 독립적으로 생각해서 공간을 나눔"

#### 예제 7-3 : One True 레이아웃(1)
1. 행 구성하기
```html
<body>
    <div id="top"></div>
    <div id="middle"></div>
    <div id="bottom"></div>
</body>
```
2. 열 구성하기
```html
<body>
    <div id="top"></div>
    <div id="middle">
        <div id="left"></div>
        <div id="right"></div>
    </div>
    <div id="bottom"></div>
</body>
```
3. 레이아웃 구성하기
   - (1) 부모 태그에 고정된 너비를 입력
   - (2) 수평 정렬하는 부모 태그의 overflow 속성에 hidden을 적용
   - (3) 자손 태그에 적당한 너비를 입력하고 float 속성을 적용
- 코드 7-4 oneTrueLayout.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>One True Layout</title>
        <style>
            body {
                width: 500px;
                margin: 10px auto;
            }
            #middle { overflow: hidden; }
            #left { float: left; width: 150px; background: red; }
            #right { float: right; width: 350px; background: blue; }

            #top { background: green; }
            #bottom { background: purple; }
        </style>
    </head>
    <body>
        <div id="top">Lorem ipsum dolor sit amet, consectetur.</div>
        <div id="middle">
            <div id="left">Lorem ipsum dolor sit amet, consectetur.</div>
            <div id="right">Lorem ipsum dolor sit amet, consectetur.</div>
        </div>
        <div id="bottom">Lorem ipsum dolor sit amet, consectetur.</div>
    </body>
</html>
```

### 요소 배치

#### 절대 위치를 사용한 요소 배치
```text
"자손의 position 속성에 absolute를 적용하려면
 부모의 position 속성에 relative를 적용!"
```

#### 예제 7-4 : 절대 위치를 사용해 요소 배치
- 자손의 position 속성에 absolute 키워드를 적용하려면 부모에 height 속성을 입력
- 코드 7-6 absolutePosition.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Absolute Position</title>

        <style>
            #container {
                width: 500px; height: 300px;
                border: 3px solid black;
                overflow: hidden;
                position: relative;
            }
            .circle {
                position: absolute;
                width: 100px; height: 100px;
                border-radius: 50% 50%;
            }
            #red {
                background: red;
                left: 20px; top: 20px;
            }
            #green {
                background: green;
                right: 20px; top: 20px;
            }
            #blue {
                background: blue;
                right: 20px; bottom: 20px;
            }
            #yellow {
                background: yellow;
                left: 20px; bottom: 20px;
            }
        </style>
    </head>
    <body>
        <h1>Dummy Text</h1>
        <div id="container">
            <div id="red" class="circle"></div>
            <div id="green" class="circle"></div>
            <div id="blue" class="circle"></div>
            <div id="yellow" class="circle"></div>
        </div>
        <h1>Dummy Text</h1>
    </body>
</html>
```

#### 요소를 중앙에 배치
1. 중앙 정렬하려는 div 태그의 position 속성을 absolute로 지정
2. left와 top 속성을 모두 50%로 지정
3. 중앙에 정렬하려는 div 태그의 margin-left와 margin-top 속성에 음수 입력
   - 입력하는 값은 div 태그 너비와 높이의 정확히 반이어야 함

#### 예제 7-5 : 요소의 중앙 배치
- 코드 7-7 absolutePosition_align.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Absolute Position</title>
        <style>
            /* 초기화 */
            * { margin: 0; padding: 0; }

            /* 주제 */
            body { background: red; }

            #container {
                /* 색상 및 크기 적용 */
                width: 500px; height: 250px;
                background: orange;

                /* 위치 설정 */
                position: absolute;
                left: 50%; top: 50%;
                margin-left: -250px;
                margin-top: -125;
            }
        </style>
    </head>
    <body>
        <div id="container">
            <h1>요소의 중앙 배치</h1>
        </div>
    </body>
</html>
```

#### 요소를 고정 위치에 배치
- 웹 페이지의 상하좌우에 붙어서 사용자를 따라다니는 요소
  - 고정 바

#### 예제 7-6 : 고정 바 배치
1. position 스타일 속성에 fixed를 적용
2. left 속성, top 속성, right 속성, bottom 속성에 값을 입력해 위치를 설정
3. width 속성과 height 속성으로 크기를 설정
- 코드 7-8 fixedBar.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Fixed Bar</title>
        <style>
            .container {
                margin-top: 50px;
                margin-left: 50px;
            }

            .top_bar {
                background: red;
                position: fixed;
                left: 0; top: 0; right: 0;
                height: 50px;
            }

            .left_bar {
                background: blue;
                position: fixed;
                left: 0; top: 50px; bottom: 0;
                width: 50px;
            }
        </style>
    </head>
    <body>
        <div class="top_bar"></div>
        <div class="left_bar"></div>
        <div class="container">
            <p>Lorem ipsum dolor sit amet.</p>
            <p>Proin ut quam feugiat, tincidunt dolor nec.</p>
            <p>Fusce elementum pretium diam vitae facilisis.</p>
            <p>Mauris non lobortis lectus.</p>
        </div>
    </body>
</html>
```

### 글자 생략

#### 글자 생략
- 한 행을 넘어가는 글자를 자동 생략하는 기능 (...으로 표시)

#### 예제 7-7 : 글자 생략
- ellipsis 클래스로 구현
- 코드 7-9 ellipsis.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Ellipsis</title>
        <style>
            h1, p {
                width: 300px;
            }

            .ellipsis { 
                white-space: nowrap;
                overflow: hidden;
                text-overflow: ellipsis;
            }
        </style>
    </head>
    <body>
        <h1 class="ellipsis">Lorem ipsum dolor sit amet, consectetur</h1>
        <p class="ellipsis">Lorem ipsum dolor sit amet, consectetur</p>
    </body>
</html>
```

#### 요약
1. 요소를 수평으로 정렬할 때, 자손에게는 float 속성을 지정하고 부모의 ( overflow ) 속성에 hidden을 적용합니다.
2. 요소를 너비의 중앙에 배치할 때, width 속성을 부여하고 ( margin ) 속성을 '0 auto'로 입력합니다.
3. ( One True ) 레이아웃은 행을 독립적으로 생각해서 공간을 나누는 레이아웃입니다. 국내 모든 포털 사이트의 메인 페이지는 이 레이아웃을 사용합니다.
4. 자손의 position 속성에 absolute를 적용하여 절대 위치를 사용하려면 부모에 ( height ) 속성을 입력하고, 부모의 position 속성에 ( relative )를 적용합니다.
5. div 요소를 화면 중앙에 배치하려면, position 속성을 ( absolute )로 지정하고 left 속성과 top 속성을 모두 ( 50% )로 지정합니다. 그런 다음, ( margin-left ) 속성과 margin-top 속성에 음수를 입력하여 요소 중심이 페이지 중앙에 위치하도록 끌어당깁니다.
6. 고정 바를 만들 때 position 속성에 ( fixed )를 적용하고 위치를 설정합니다.
7. 특정한 너비를 넘어가는 글자를 자동으로 생략하려면 ( ellipsis ) 클래스를 만듭니다.

##### ✍️ 작성자: 박지안
##### 🗓️ 작업일: 2026-12-14
