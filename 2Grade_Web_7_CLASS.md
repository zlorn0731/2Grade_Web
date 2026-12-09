# 👨‍💻웹 표준 기술

## CSS3 속성(2)
- 글자 속성
- 위치 속성
- 유동 속성
- 그림자와 그레디언트 속성

### 글자 속성

#### 글자 크기와 글꼴
- font-size 속성과 font-family 속성
  - font-size 속성 : 크기 단위나 키워드 입력
    - 글자 크기를 지정
  - font-family 속성 : 사용자 컴퓨터에 설치된 글꼴 입력
    - 글꼴을 지정
- generic-family : 다국적 사용자 대상용 글꼴
  - generic-family 글꼴
    - Serif 글꼴(명조체)
    - Sans-serif 글꼴(고딕체)
    - Mono space 글꼴(고정폭 글꼴)
- 크롬의 글꼴 설정
  - [설정]-[디자인]-[글꼴 맞춤 설정] 메뉴
 
#### 예제 6-7 : 글자 크기와 글꼴 지정
1. 글자 크기 조정하기
- 코드 6-24 font_size.html
  - HTML 페이지세어 p태그의 기본 크기 : 16px
  - 따라서, 32px로 지정한 글자와 2em을 적용한 글자의 크기가 같음
  - h1 태그의 기본 크기 : 32px
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .a { font-size: 32px; }
            .b { font-size: 2em; }
            .c { font-size: large; }
            .d { font-size: small; }
        </style>
    </head>
    <body>
        <h1>Lorem ipsum</h1>
        <p class="a">Lorem ipsum</p>
        <p class="b">Lorem ipsum</p>
        <p class="c">Lorem ipsum</p>
        <p class="d">Lorem ipsum</p>
    </body>
</html>
```
2. 글꼴 1개 지정하기
- 코드 6-25 font_family.html
  - 일반적으로 한 단어로 된 글꼴 이름은 따옴표를 사용하지 않지만
  - 두 단어 이상으로 된 글꼴 이름은 따옴표 사용을 추
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_arial { font-family: Arial; }
            .font_roman { font-family: 'Times New Roman'; }
        </style>
    </head>
    <body>
        <h1 class="font_arial">Lorem ipsum</h1>
        <p class="font_roman">Lorem ipsum</p>
    </body>
</html>
```
3. 글꼴 여러 개 지정하기
- 코드 6-26 font_familyEach.html
  - 설정한 글꼴이 웹 페이지를 사용할 사용자 컴퓨터에는 없을 수도 있음
  - 이때를 대비해 [코드 6-26]과 같이 font-family 속성을 여러 개 입력
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_arial { font-family: '없는 글꼴', Arial; }
            .font_roman { font-family: 'Times New Roman', Arial; }
        </style>
    </head>
    <body>
        <h1 class="font_arial">Lorem ipsum</h1>
        <p class="font_roman">Lorem ipsum</p>
    </body>
</html>
```
4. 웹 브라우저 고유 글꼴 적용하기
- 코드 6-27 font_familyGenericFont.html
  - [코드 6-27]과 같이 사용자 컴퓨터에 절대 있을 것 같지 않은 글꼴을 입력해 봄
  - 코드를 실행하면 웹 브라우저는 우선 '없는 글꼴'이 있는지 확인
  - 글꼴이 사용자 컴퓨터에 설치되어 있지 않으므로 사용자 웹 브라우저에 설정된 고유 글꼴을 출력
    - sans-seif, serif : 따옴표 사용 불가
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_arial { font-family: '없는 글꼴', sans-serif; }
            .font_roman { font-family: '없는 글꼴', serif; }
        </style>
    </head>
    <body>
        <h1 class="font_arial">Lorem ipsum</h1>
        <p class="font_roman">Lorem ipsum</p>
    </body>
</html>
```

#### 글자의 스타일과 굵기
- font-style과 font-weight 속성을 사용하여 조정
  - font-style 속성 : 글자 스타일
  - font-weight 속성 : 글자 굵기

#### 예제 6-8 : 글자의 스타일과 굵기 조정
- 글자와 굵기와 기울기 조정하기
  - font-weight 속성 400을 입력하면 일반 글자의 굵기로 출력, 700을 입력하면 굵게 출력
  - 굵기를 지원하지 않는 글꼴은 font-weight 속성을 사용해 굵기 조정 불가능
- 코드 6-28 font_styleWeight.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_big { font-size: 2em; } /* font 크기 */
            .font_italic { font-style: italic; } /* font 기울기 */
            .font_bold { font-weight: bold; } /* font 굵기 */
        </style>
    </head>
    <body>
        <p class="font_big font_italic font_bold">Lorem ipsum dolor amet</p>
    </body>
</html>
```

#### 글자 정렬
- text-align 속성을 사용하여 글자 정렬을 지정
```text
left : 왼쪽 정렬
right : 오른쪽 정렬
center : 가운데 정렬
justify : 양쪽 정렬(왼쪽과 오른쪽 열에 맞추어 화면을 늘어뜨림)

* span태그는 text-align 속성 적용 불가 *
```

#### 예제 6-9 : 글자 정렬 지정
- 코드 6-29 font_textAlign.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_big { font-size: 2em; }
            .font_italic { font-style: italic; }
            .font_bold { font-weight: bold; }
            .font_center { text-align: center; }
            .font_right { text-align: right; }
        </style>
    </head>
    <body>
        <p class="font_big font_italic font_bold font_center">Lorem ipsum dolor amet</p>
        <p class="font_bold font_right">2023.07.30</p>
        <p>Lorem ipsum dolor sit amet, consectetur adpiscing elit.</p>
    </body>
</html>
```

### NOTE : text-align 속성을 적용할 때 주의 사항
- [코드 6-30]을 실행하면 span 태그에 text-align 속성이 적용되지 않음, 왜 그럴까?
- 코드 6-30 note_textAlign.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_center { text-align: center; }
        </style>
    </head>
    <body>
        <span class="font_center">Lorem ipsum dolor amet</span>
        <p class="font_center">Lorem ipsum dolor amet</p>
    </body>
</html>
```
  - 이유 : span 태그는 인라인 형태이므로 다음과 같이 너비가 없음
  - 따라서, 중앙이라는 개념 자체가 없으므로 text-align 속성을 적용할 수 없음

#### 예제 6-10 : 글자를 수직 중앙 정렬
- 글자 높이 지정하는 line-height 속성을 사용하여 글자를 수직 중앙 정렬
1. 간단한 버튼 만들기
- 코드 6-31 font_lineHeightBefore.html
  - 글자가 수평으로는 중앙 정렬되지만 수직으로는 중앙 정렬되지 않음
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_big { font-size: 2em; }
            .font_italic { font-style: italic; }
            .font_bold { font-weight: bold; }
            .font_center { text-align: center; }

            .button {
                width: 150px;
                height: 70px;
                background-color: #FF6A00;
                border: 10px solid #FFFFFF;
                border-radius: 30px;
                box-shadow: 5px 5px 5px #A9A9A9;
            }

            .button > a {
                display: block;
            }
        </style>
    </head>
    <body>
        <div class="button">
            <a href="#" class="font_big font_italic font_bold font_center">Click</a>
        </div>
    </body>
</html>
```
- 
| CSS 선택자 | 코드에서 선택되는 요소 | 적용되는 스타일 |
|---|---|---|
| .font_big | <a> | 글자 크기를 부모 글자 크기의 2배 |
| .font_italic | <a> | 글자 기울기 |
| .font_bold | <a> | 글자 굵게 |
| .font_center | <a> | 글자를 가로 가운데 정렬 |
| .button | <div> | 너비, 높이, 주황색 배경, 테두리, 그림자 |
- .button > a에서 >는 아래 자식
```html
<div class="button">    <!-- .button이 선택하는 요소 -->
    <a href="#">Click</a>    <!-- .button > a가 선택하는 요소 --> 
</div>
```
2. 글자를 수직 중앙 정렬하기
- 코드 6-32 font_lineHeightAfter.html
  - 글자를 감싸는 박스의 높이와 크기가 같은 70px로 line-height 속성을 지정하면 실행 결과처럼 글자가 수직으로 중앙 정렬
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            .font_big { font-size: 2em; }
            .font_italic { font-style: italic; }
            .font_bold { font-weight: bold; }
            .font_center { text-align: center; }

            .button {
                width: 150px;
                height: 70px;
                background-color: #FF6A00;
                border: 10px solid #FFFFFF;
                border-radius: 30px;
                box-shadow: 5px 5px 5px #A9A9A9;
            }

            .button > a {
                display: block;
                line-height: 70px;
            }
        </style>
    </head>
    <body>
        <div class="button">
            <a href="#" class="font_big font_italic font_bold font_center">Click</a>
        </div>
    </body>
</html>
```

#### 링크 글자의 밑줄
- text-decoration
  - <a> 태그에 href 속성 지정하면 적용되는 밑줄 제거
    - a 태그에 href 속성을 지정하면 글자에 밑줄이 생기면서 파란색으로 변경
    - 하지만, 일반 웹 페이지에는 링크에 밑줄이 없음
    - text-decoration 속성을 적용해서 밑줄을 제거했기 때문임

#### 예제 6-11 : 링크의 밑줄 제거
- a태그에 적용되는 밑줄을 text-decoration 속성을 사용해 제거
- 코드 6-33 font_textDecoration.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Font Property</title>
        <style>
            a { text-decoration: none; }
        </style>
    </head>
    <body>
        <h1>
            <a href="#">Lorem ipsum dolor amet</a>
        </h1>
    </body>
</html>
```

### 위치 속성

#### 요소의 고정 위치와 상대 위치 지정
- Position 속성 - 요소의 위치 지정 형식을 설정
  - 절대 위치 좌표 : absolute, fixed
  - 상대 위치 좌표 : relative, static
- position 속성과 키워드
- 
| 키워드 | 설명 |
|---|---|
| absolute | 절대 위치 좌표 설정 |
| fixed | 화면을 기준으로 절대 위치 좌표 설정 |
| relative | 초기 위치에서 상하좌우로 위치 이동 |
| static | 위쪽에서 아래쪽으로 순서대로 배치 |

- position 속성만 사용하면 웹 브라우저마다 출력 형태가 다를 수 있으므로 이를 통일 하려면 아래와 같은 스타일 속성을 함께 사용
- 요소 순서를 변경하고 싶을 때는 z-index 속성을 사용
```text
[position 속성과 함께 사용하는 스타일 속성]

            top 속성
               ↑ 
               ↓
left 속성 ←--→ 🟥 ←--→ right 속성
               ↑ 
               ↓
          bottom 속성
```

#### 예제 6-12 : position 속성
1. absolute 키워드 적용하기
- 코드 6-34 position_absolute.html
  - div 태그의 position 속성에 absolute 키워들 적용해서 [코드 6-34]를 작성
    - 미세한 버전 차이에 따라 파란색 상자만 보이거나 상자 3개가 모두 보임
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Position Property</title>
        <style>
            .box {
                width: 100px; height: 100px;
                position: absolute;
            }
            .box:nth-child(1) { background-color: red; }
            .box:nth-child(2) { background-color: green; }
            .box:nth-child(3) { background-color: blue; } 
        </style>
    </head>
    <body>
        <div class="box"></div>
        <div class="box"></div>
        <div class="box"></div>
    </body>
</html>
```
2. left 속성과 top 속성 적용하기
- 코드 6-35 position_absoluteLeftTop.html
  - absolute 상태에서 left, top 속성 사용
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Position Property</title>
        <style>
            .box {
                width: 100px; height: 100px;
                position: absolute;
            }
            .box:nth-child(1) { 
                background-color: red;
                left: 10px; top: 10px; 
            }
            .box:nth-child(2) { 
                background-color: green; 
                left: 50px; top: 50px;
            }
            .box:nth-child(3) {
                background-color: blue; 
                left: 90px; top: 90px;
            } 
        </style>
    </head>
    <body>
        <div class="box"></div>
        <div class="box"></div>
        <div class="box"></div>
    </body>
</html>
```
3. z-index 속성 적용하기
- 숫자를 입력하면 숫자가 클수록 앞에 위치
- 코드 6-36 position_zIndex.html
  - [코드 6-35]의 실행 결과에서 도형 순서를 변경하고 싶을 때는 z-index 속성 사용
  - z-index 속성에 숫자를 입력하면 숫자가 클수록 앞에 위치
  - 보통 '너는 반드시 앞에 있어야 한다!'는 의도로 태그의 z-index 속성에 9999처럼 터무니없이 큰 값을 입력하기도 하는데,
  - 너무 크게 입력하면 웹 브라우저가 인식하지 못할 수 있으니 주의 바람
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Position Property</title>
        <style>
            .box {
                width: 100px; height: 100px;
                position: absolute;
            }
            .box:nth-child(1) { 
                background-color: red;
                left: 10px; top: 10px;
                z-index: 100;
            }
            .box:nth-child(2) {
                background-color: green; 
                left: 50px; top: 50px;
                z-index: 10;
            }
            .box:nth-child(3) { 
                background-color: blue; 
                left: 90px; top: 90px;
                z-index: 1;
            } 
        </style>
    </head>
    <body>
        <div class="box"></div>
        <div class="box"></div>
        <div class="box"></div>
    </body>
</html>
```

#### 위치 속성 공식
- 위치 속성 공식을 적용하지 않은 코드(1)
- 코드 6-37 position_fomulaBasic.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Position Property</title>
        <style>
            .box {
                width: 100px; height: 100px;
                position: absolute;
            }
            .box:nth-child(1) {
                background-color: red;
                left: 10px; top: 10px;
                z-index: 100;
            }
            .box:nth-child(2) {
                background-color: green;
                left: 50px; top: 50px;
                z-index: 10;
            }
            .box:nth-child(3) {
                background-color: blue;
                left: 90px; top: 90px;
                z-index: 1;
            }
        </style>
    </head>
    <body>
        <h1>Lorem ipsum dolor amet</h1>
        <div>
            <div class="box"></div>
            <div class="box"></div>
            <div class="box"></div>
        </div>
        <h1>Lorem ipsum dolor amet</h1>
    </body>
</html>
```
- 이 실행 결과에는 두 가지 문제가 있음
  - 1. h1 태그 2개가 붙어 있음(div 태그가 영역을 차지하지 않음)
  - 2. 색상이 적용된 상자가 자신의 부모를 기준으로 위치를 잡지 않음

1번 문제를 해결할 때는 다음 공식을 사용
```text
"자손의 position 속성에 absolute 키워드를 적용하려면 부모에 height 속성을 입력합니다."
```
  - 이렇게 하면 부모 태그가 영역을 차지하게 만들 수 있음
  - 예를 들어 style 태그에 [코드 6-38]과 같이 width 속성과 height 속성을 추가해 부모 태그 영역을 차지하게 만듦
```html
[코드 6-38]

body > div {
    width: 400px; height: 100px;
    border: 3px solid black;
}
```
2번 문제를 해결할 때는 다음 공식을 사용
```text
"자손의 position 속성에 absolute 키워드를 적용하려면
 부모의 position 속성에 relative 키워드를 적용합니다"
```
  - 이렇게 하면 자손 태그가 부모 위치를 기준으로 절대 위치 좌표를 설정
  - 이 공식에 따라서 div 태그, 즉 부모 태그의 position 속성을 지정
```html
[코드 6-39]

body > div {
    width: 400px; height: 100px;
    border: 3px solid black;
    position: relative;
}
```

#### 내용이 요소 크기를 벗어날 때 처리
- overflow 속성
  - 내용이 요소 크기를 벗어나 모두 보여 주기 힘들 때 어떻게 보여 줄지 지정
  - float 속성과 함께 자주 사용
- overflow속성 키워드
  - 
  | 키워드 | 설명 |
  |---|---|
  | hidden | 영역을 벗어나는 부분 감춤 |
  | scroll | 영역을 벗어나는 부분을 스크롤로 만듦 |

### 예제 6-13 : overflow 속성
1. hidden 키워드 적용하기
- 부모 영역을 벗어난 부분을 잘라 모두 감춤
- 코드 6-40 position_formulaOverflowHidden.html
```html
body > div {
    width: 400px; height: 100px;
    border: 3px solid black;
    position: relative;
    overflow: hidden;
}
```
2. scroll 키워드 적용하기
- 부모 영역을 벗어난 부분은 스크롤을 내리면 볼 수 있음
- 코드 6-41 position_formulaOverflowScroll.html
```html
body > div {
    width: 400px; height: 100px;
    border: 3px solid black;
    position: relative;
    overflow: scroll;
}
```
3. overflow-x와 overflow-y 속성 적용하기
- 특정한 방향으로만 스크롤 생성할 때
- 코드 6-42 position_formulaOverflowEach.html
```html
body > div {
    width: 400px; height: 100px;
    border: 3px solid black;
    position: relative;
    overflow-y: scroll;
}
```

### 유동 속성

#### float 속성
- 웹 페이지의 레이아웃을 잡을 때 많이 사용
- 웹 브라우저 크기에 상관없이 공지 등을 일정한 위치에 고정할 때 적합
- float 속성과 주요 키워드
  - 
  | 키워드 | 설명 |
  |---|---|
  | left | 태그를 왼쪽에 붙임 |
  | right | 태그를 오른쪽에 붙임 |

#### 예제 6-14 : float 기본 속성
1. HTML 페이지 만들기
- 코드 6-43 float_basic.html
  - [코드 6-43]을 실행하면 이미지와 글이 분리된 결과 화면이 출력
  - img는 인라인 형식의 태그이고 p는 블록 형식의 태그이므로 이미지와 글자가 분리되어 나타나는 것
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Float Property</title>
        <style>

        </style>
    </head>
    <body>
        <img src="hanbit.jpg">
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
        <p>Proin ut quam feugiat, tincidunt dolor nec, iaculis dui.</p>
    </body>
</html>
```
2. float 속성 적용하기
- 이미지와 글이 어우러진 형태로 출력
- 코드 6-44 float_image.html
```html
<style>
  img {
        float: left;
      }
</style>
```

#### 예제 6-15 : 수평 정렬
1. float 속성을 적용할 대상 만들기
- 코드 6-45 float_boxBasic.html
  - float 속성을 사용하면 태그를 수평으로 정렬 가능
  - div 태그에 각 태그를 구분할 수 있는 숫자를 입력
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Float Style Property</title>
        <style>

        </style>
    </head>
    <body>
        <div class="box">1</div>
        <div class="box">2</div>
    </body>
</html>
```
2. left 키워드 적용하기
- 코드 6-46 float_boxleft.html
  - float 속성에 left 키워드를 적용
  - 첫 번째에 위치한 div 태그가 왼쪽에 붙음
  - 이어서 두 번째에 위치한 div 태그가 그 옆에 붙음
  - 순서대로 왼쪽에 붙으므로 수평 정
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Float Style Property</title>
        <style>
            .box {
                width: 100px; height: 100px;
                background-color: red;
                margin: 10px; padding: 10px;
                /* 태그를 왼쪽으로 붙입니다. */
                float: left;
            }
</style>
    </head>
    <body>
        <div class="box">1</div>
        <div class="box">2</div>
    </body>
</html>
```
```text
__________________________________
| 1🟥  2🟥                      |
|                                |
|________________________________|
```
3. float 속성이 right 키워드일 때 확인하기
- 코드 6-47 float_boxRight.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Float Style Property</title>
        <style>
            .box {
                width: 100px; height: 100px;
                background-color: red;
                margin: 10px; padding: 10px;
                /* 태그를 오른쪽으로 붙입니다. */
                float: right;
            }
</style>
    </head>
    <body>
        <div class="box">1</div>
        <div class="box">2</div>
    </body>
</html>
```
```text
__________________________________
|                      2🟥  1🟥 |
|                                |
|________________________________|
```

### 그림자와 그레이디언트 속성

#### 그림자 속성
- text-shadow 속성
  - 글자에 그림자 부여
  ```text
  text-shadow: 5px 5px 5px black
  ```
    - 첫 번째 5px   : 오른쪽
    - 두 번째 5px   : 아래
    - 세 번째 5px   : 흐림도
    - 네 번째 black : 색상
- box-shadow 속성
  - 박스에 그림자 부여
  ```text
  box-shadow: 5px 5px 5px black
  ```
    - 첫 번째 5px   : 오른쪽
    - 두 번째 5px   : 아래
    - 세 번째 5px   : 흐림도
    - 네 번째 black : 색상
- 흐림도, 색상 중간에 inset 키워드 추가하면 그림자가 태그 안쪽으로 생성

#### 예제 6-16 : 글자와 박스에 그림자 생성
1. 글자에 그림자 주기
- 코드 6-48 shadow_textShadow.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Property Basic</title>
        <style>
            h1 {
                text-shadow: 5px 5px 5px black;
            }
        </style>
    </head>
    <body>
        <h1>Lorem ipsum dolor amet</h1>
    </body>
</html>
```
- 
| 위치 | 의미 | 값을 바꾸면 |
|---|---|---|
| 첫 번째 5px | 가로 이동 | 10px이면 더 오른쪽, -5px이면 왼쪽 |
| 두 번째 5px | 세로 이동 | 10px이면 더 아래쪽, -5px이면 위쪽 |
| 세 번째 5px | 흐림 정도 | 10px이면 더 흐릿하게, 0이면 경계가 선명하게 |
2. 박스에 그림자 만들기
- 코드 6-49 shadow_boxShadow.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Property Basic</title>
        <style>
            div {
                border: 3px solid black;
                box-shadow: 10px 10px 30px black;
                text-shadow: 5px 5px 5px black;
            }
        </style>
    </head>
    <body>
        <div class="box">
            <h1>Lorem ipsum dolor amet</h1>
        </div>
    </body>
</html>
```
3. 중첩 그림자 만들기
- 코드 6-50 shadow_duplication.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Property Basic</title>
        <style>
            .box {
                border: 3px solid black;
                box-shadow: 10px 10px 10px black, 10px 10px 20px orange, 10px 10px 30px red;
                text-shadow: 10px 10px 10px black, 10px 10px 20px orange, 10px 10px 30px red;
            }
        </style>
    </head>
    <body>
        <div class="box">
            <h1>Lorem ipsum dolor amet</h1>
        </div>
    </body>
</html>
```

#### 예제 6-17 : CSS3 Generator를 사용해 그림자 생성
- CSS3 Generator 웹 사이트 (https://css3generator.com/)에 접속
- Text Shadow Generator 또는 Box Shadow 항목 선택한 후 원하는 스타일 지정

#### 그레이디언트 속성
- 두 가지 이상의 색상을 혼합하는 채색 기능
  - 다음 검색창의 경우, 왼쪽 끝은 파란색, 오른쪽 끝은 노란색으로 점차 변화

#### 예제 6-18 : 그레이디언트 속성
1. 그레이디언트 생성기 사용하기
   - http://http://www.colorzilla.com/gradient-editor/에 접속
   - Ultimate CSS Gradient Generator 페이지 왼쪽에서 원하는 형태의 그레이디언트 생성
   - 오른쪽에 생성된 CSS 코드 복사
2. 복사한 CSS 코드를 사용해 HTML 페이지 만들기
- 코드 6-51 gradient_basic.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>CSS3 Style Property Basic</title>
        <style>
            div {
                font-family: 'Times New Roman';
                height: 60px;
                line-height: 60px;
                text-align: center;

                /* 복사해서 붙여 넣으세요. */
                /* Old browsers */
                background: #f85032; 
                /* FF3.6+ */ 
                background: -moz-linear-gradient(top, #f85032 0%, #f16f5c 50%, 
                #f6290c 51%, #f02f17 71%, #e73827 100%); 
                /* Chrome10-25,Safari5.1-6 */ 
                background: -webkit-linear-gradient(top, #f85032 0%, #f16f5c 50%, 
                #f6290c 51%, #f02f17 71%, #e73827 100%); 
                /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */ 
                background: linear-gradient(to bottom, #f85032 0%, #f16f5c 50%, 
                #f6290c 51%, #f02f17 71%, #e73827 100%); 
                /* IE6-9 */ 
                filter: progid:DXImageTransform.Microsoft.gradient
                (startC olorstr='#f85032', endColorstr='#e73827', GradientType=0);
            }
        </style>
    </head>
    <body>
        <div>
            <h1>CSS3 그레이디언트</h1>
        </div>
    </body>
</html>
```

#### 선형 그레이디언트 분석
- linear-gradient() 함수
  - 선형 그레이디언트가 진행될 각도와 색상 블록을 차례로 입력하여 생성
    - * 색상과 위치 지정 : 색상 블록 왼쪽에 색상 단위를, 오른쪽에 퍼센트 단위를 입력
    ```html
    linear-gradient(45deg, #F85032 0%, #E73827 100%)
    ```
      - 45deg : 각도
      - #F85032 : 색상, 0% : 위치
      - #E73827 : 색상, 100% : 위치
    - * 색상 블록의 퍼센트 단위가 의미하는 위치
      - 100%로 갈수록 색이 진해짐
- radial-gradient() 함수
  - 원형 그레이디언트 생성
 
#### 요약
1. ( 박스 속성 )에는 margin, border, padding, width, height 속성이 포함됩니다.
2. 테두리 굵기는 ( border-width )로 입력하고, 테두리 형태는 ( border-style )로 입력하며, 테두리 색상은 ( border-color )로 입력합니다.
3. ( border-radius )를 사용하면 박스의 테두리를 둥글게 만들 수 있습니다.
4. ( display )에 none 키워드를 적용하면 태그가 화면에서 보이지 않습니다.
5. background-( image )속성은 배경 이미지를 넣을 때 사용합니다.
6. background-( size )속성은 배경 이미지 크기를 지정합니다.
7. background-( repeat )속성은 배경 이미지의 반복 형태를 지정합니다.
8. background-( attachment )속성에 fixed를 지정하면 배경 이미지가 화면에 고정됩니다.
9. font-( size )속성은 글자 크기를 지정하고, font-( family )속성은 글꼴을 지정합니다.
10. ( serif ) 글꼴(명조체 계열)은 획 끝에 장식이 있고, ( sans-serif ) 글꼴(고딕체 계열)은 획 끝에 장식이 없습니다.
11. font-( style )속성은 글자 스타일(기울기 등)을 지정하고, font-( weight )속성은 글자 굵기를 지정합니다.
12. ( text-align )속성은 글자의 가로 정렬을 지정하고, ( line-height )속성은 줄 높이를 지정합니다.
13. ( position )속성은 요소의 위치 지정 형식을 설정할 때 사용합니다.
14. ( overflow )속성은 내용이 요소 크기를 벗어났을 때 어떻게 보여 줄지를 지정합니다.
15. ( box-shadow )속성은 박스에 그림자를 부여하고, ( text-shadow )속성은 글자에 그림자를 부여합니다.

##### ✍️ 작성자: 박지안
##### 🗓️ 작업일: 2026-12-09
