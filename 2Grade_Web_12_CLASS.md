# 👨‍💻웹 표준 기술

## jQuery 라이브러리
- jQuery 라이브러리 설정
- 문서 객체 선택
- 문서 객체 조작
- 이벤트
- 시각 효과

### jQuery 라이브러리 설정

#### jQuery 라이브러리 
- 모든 웹브라우저에서 동작하는 클라이언트용 자바스크립트 라이브러리
- 사용 목적
  - 쉬운 문서 객체 모델과 관련한 처리 구현
  - 쉽고 일관된 이벤트 연결 구현
  - 쉬운 시각적 효과 구현
  - 쉬운 Ajax 응용 프로그램 개발

#### jQuery 라이브러리 사용 방법
- 파일을 다운로드해 외부 자바스크립트 파일로 추가
  - http://jquery.com
- CDN(Content Delivery Network) 호스트를 이용한 다운로드
  - 1. http://code.jquery.com 접속 후 원하는 jQuery 파일 링크에서 마우스 우클릭한 후, 링크 주소를 복사해서 사용
  - 2. CDN을 사용한 코드 설정 (jQuery 웹 사이트에서 기본으로 제공하는 CDN 사용)
  ```html
  [코드 11-1 jquery_basic.html]

  <head>
      <title>jQuery Basic</title>
      <script src="https://code.jquery.com/jquery-3.7.1.js"></script>  // 원하는 회사의 링크를 복사하여 src에 설정
      <script>
          $(document).ready(function () {
          });  // window.onload 이벤트와 같은 기능을 수행함
      </script>
  </head>
  <body>

  </body>
  ```

### 문서 객체 선택

#### jQuery 라이브러리 메서드
- 기본 형태
```text
$(선택자), 메서드(매개변수, 매개변수)
```
  - $() 함수는 단순히 식별자를 나타냄
  - 식별자에 특수문자로 _와 $를 사용

#### 예제 11-1 : 문서 객체 선택
- 코드 11-2 jquery_select.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {    // 반복문 없이 h1 태그 여러 개를 한꺼번에 조작
                $('h1').css('color', 'red');
                $('h1').css('background', 'black');
            });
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

#### 속성 조작
- 문서 객체의 속성 조작 메서드, attr()
- 
| 메서드 | 설명 |
|---|---|
| attr() | 문서 객체의 속성 조작 |
- 속성 추출
  - 예시) img 태그의 src 속성 추출
  ```html
  let src = $('img').attr('src');
  ```

#### 예제 11-2 : 문서 객체 속성 추출
- 코드 11-3 jqControl_attrGet.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {  // script 태그 선택, src 속성 추출
                let src = $('script').attr('src');

                alert(src);
            });
        </script>
    </head>
    <body>
        
    </body>
</html>
```

#### 속성 조작
- 문서객체 속성 지정 방법
  - (1) 속성 값 입력
  ```html
  $('img').attr('src', 'https://placehold.co/300x200');
  ```
  - (2) 객체 입력
  ```html
  $('img').attr({
      src: 'https://placehold.co/300x200',
      width: 300,
      height: 200
  });
  ```
  - (3) 함수 이용
  ```html
  $('img').attr('src', function (index) {
      var size = (index + 1) * 100;
      return 'https://placehold.co/' + size + 'x100';
  });
  ```

#### 예제 11-3 : 문서 객체 속성 조작
1. 속성 값을 입력해 속성 지정하기
- 코드 11-4 jqControl_attrSetBasic.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jqeury.com/jqeury-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('img').attr('alt', 'jQuery 라이브러리를 사용한 속성 지정');  // img태그 선택하고, alt, src, width 속성 변경
                $('img').attr('src', 'http://via.placeholder.com/100x100');
                $('img').attr('width', '100');
            });
        </script>
    </head>
    <body>
        <img>
        <img>
        <img>
    </body>
</html>
```
2. 객체를 입력해 속성 지정하기
- 코드 11-5 jqControl_attrSetObject.html
```html
<script>
    $(document).ready(function () {
        $('img').attr({
            alt: 'jQuery 라이브러리를 사용한 속성 지정',  // img 태그 선택하고, alt, src, width 속성 변경
            src: 'https://placehold.co/100x100',
            width: 100
        });
    });
</script>
```
3. 함수를 이용해 속성 지정하기
- 코드 11-6 jqControl_attrSetFunction.html
```html
<script>
    $(document).ready(function () {
        $('img').attr({  // 콜백함수에 index 객체가 순서대로 지정되고, 반환값을 속성에 적용함, 콜백함수가 호출될수록 가로 길이가 길어짐
            alt: 'jQuery 라이브러리를 사용한 속성 지정',
            src: function (index) {
                let size = (index + 1) * 100;

                return 'https://placehold.co/' + size + 'x100';
            }
        });
    });
</script>
```

#### 스타일 조작
- 문서객체의 스타일 조작 메서드, CSS()
  - attr() 메서드와 동일
  - 단, 속성과 달리 하이픈(-)이 있는 스타일 속성은 다음 두 가지 방법으로 입력 가능
  ```text
  (1) $('body').css('backgroundColor');
  (2) $('body').css('background-color');
  ```

#### 예제 11-4 : 문서 객체 스타일 조작
1. 속성 값을 입력해 스타일 속성 지정하기
- 코드 11-8 jqControl_styleSetBasic.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {  // css() 메서드의 두 번째 매개변수에 속성값 입력해 태그의 스타일 속성 조작
                $('.box').css('float', 'left');
                $('.box').css('margin', 10);
                $('.box').css('width', 100);
                $('.box').css('height', 100);
                $('.box').css('backgroundColor', 'red');
            });
        </script>
    </head>
    <body>
        <div class="box"></div>
        <div class="box"></div>
        <div class="box"></div>
    </body>
</html>
```
2. 객체를 입력해 스타일 속성 지정하기
- 코드 11-9 jqControl_styleSetObject.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {  
                $('.box').css({  // css()메서드의 매개변수에 객체를 넣고 코드 형태로도 스타일 조작 가능
                    float: 'left',
                    margin: 10,
                    width: 100,
                    height: 100,
                    backgroundColor: 'red'
                });
            });
        </script>
    </head>
    <body>
        <div class="box"></div>
        <div class="box"></div>
        <div class="box"></div>
    </body>
</html>
```
3. 함수를 이용해 스타일 속성 지정하기
- 코드 11-10 jqControl_styleSetFunction.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                let output = '';
                for (let i = 0; i < 256; i++) {
                    output += '<div></div>';
                }
                document.body.innerHTML = output;

                $('div').css({
                    height: 2,
                    backgroundColor: function (i) {
                        return 'rgb(' + i + ',' + i + ',' + ')';
                    }
                });
            });
        </script>
    </head>
    <body>
        
    </body>
</html>
```

#### 글자 조작
- 문서객체 내부 글자 조작 메서드, html(), text()
  - 앞서 살펴본 innerHTML 속성, textContent 속성과 비교
  - 
  | 메서드 | 설명 |
  |---|---|
  | html() | 문서 객체 내부의 HTML 태그 조작 |
  | text() | 문서 객체 내부의 글자 조작 |

#### 예제 11-5 : 문서 객체 글자 조작
1. text() 메서드로 내부 글자 조작하기
- 코드 11-11 jqControl_textHtmlSet.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('h1:nth-child(1)').text('<a href="#">text()</a>');  // 첫 번째 h1 태그의 내부글자를 변경하여 일반글자로 출력
                $('h1:nth-child(2)').text('<a href="#">text()</a>');  // 두 번째 h1 태그의 내부글자를 변경하여 태그로 출력
            });
        </script>
    </head>
    <body>
        <h1>Header - 0</h1>
        <h1>Header - 1</h1>
    </body>
</html>
```
2. html() 메서드로 내부 글자 조작하기
- 코드 11-12 jqControl_testHtmlGet.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                let text = $('h1').text();  // text() 메서드 : 선택된 모든 문서객체의 글자 추출
                let html = $('h1').html();  // html() 메서드 : 첫 번째 문서객체의 글자만 추출

                alert("text: " + text);
                alert("html: " + html);
            });
        </script>
    </head>
    <body>
        <h1>Header - 0</h1>
        <h1>Header - 1</h1>
    </body>
</html>
```

#### 클래스 조작
- 클래스 조작 메서드, addClass(), removeClass(), toggleClass()
  - 여러 개의 클래스를 한꺼번에 조작할 때 사용
  - 
  | 메서드 | 설명 |
  |---|---|
  | addClass() | 클래스 추가 |
  | removeClass() | 클래스 제거 |
  | toggleClass() | 클래스 전환 |

#### 예제 11-6 : 클래스 조작
- 코드 11-13 jqControl_classSet.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <style>
            #box {
                width: 100px; height: 100px;
                background-color: red;
            }

            #box.hover {
                background-color: blue;
                border-radius: 50px;
            }
        </style>
        <script src="https://code.jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('#box').hover(function () {
                    $('#box').addClass('hover');
                }, function () {
                    $('#box').removeClass('hover');
                });
            });
        </script>
    </head>
    <body>
        <div id="box"></div>
    </body>
</html>
```

### 이벤트

#### 이벤트 연결
```html
$(document).ready(function () {
});
```
- 간단한 방식으로 이벤트를 연결할 때
```html
$(selector).method(function (event) { });
```

#### 예제 11-17 : click 이벤트 연결
- 코드 11-14 jqEvent_click.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('h1').click(function () {  // h1태그로 생성한 Click 누르면 경고창 출력
                    alert('클릭!');
                });
            });
        </script>
    </head>
    <body>
        <h1>Click</h1>
    </body>
</html>
```

#### 예제 11-8 : 복합 이벤트 연결 메서드
- 코드 11-15 jqEvent_hover.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('h1').hover(function () {
                    $(this).css({
                        background: 'red',
                        color: 'white'
                    });
                }, function () {
                    $(this).css({
                        background: '',
                        color: ''
                    });
                });
            });
        </script>
    </head>
    <body>
        <h1>Click</h1>
    </body>
</html>
```

#### 이벤트 사용
- 이벤트 연결과 제거 메서드
  - jQuery 라이브러리로 일반 이벤트 연결 및 제거 시, on()과 off() 메서드 사용
  - 
  | 메서드 | 설명 |
  |---|---|
  | on() | 이벤트 연결 |
  | off() | 이벤트 제거 |
  - on() 메서드는 두 가지 방법으로 이벤트를 연결
  ```html
  (1) $(selector).on(eventName, eventHandler);
  ```
  ```html
  (2)
  $(selector).on ({
      eventName_0: eventHandler_0,
      eventName_1: eventHandler_1,
      eventName_2: eventHandler_2
  });
  ```

#### 예제 11-19 : 일반 이벤트 연결
- 코드 11-16 jqEvent_on.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('#box').css ({
                    width: 100,
                    height: 100,
                    background: 'orange'
                }).on('click', function() {
                    $(this).css('background', 'red');
                }).on('mouseenter', function () {
                    $(this).css('background', 'blue');
                }).on('mouseleave', function () {
                    $(this).css('background', 'orange');
                });
            });
        </script>
    </head>
    <body>
        <div id="box"></div>
    </body>
</html>
```
- 코드 11-17 jqEvent_withObject.html
```html
<script>
    $(document).ready(function () {
        $('#box').css({
            width: 100,
            height: 100,
            background: 'orange'
        }).on({
            click: function() {
                $(this).css('background', 'red');
            },
            mouseenter: function() {
                $(this).css('background', 'blue');
            },
            mouseleave: function () {
                $(this).css('background', 'orange');
            }
        });
    });
</script>
```

#### 이벤트 사용
- 이벤트 리스너의 매개변수를 사용해 이벤트 객체를 전달
```html
$('h1').click(function (event) {

});
```

#### 예제 11-10 : 기본 이벤트 제거
- 코드 11-18 jqEvent_preventDefault.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('a').click(function (event) {
                    alert('click');

                    event.preventDefault();
                });
            });
        </script>
    </head>
    <body>
        <a href="http://hanbit.co.kr">Hanbit Publishing</a>
    </body>
</html>
```

### 시각 효과

#### 시각 효과 메서드
- jQuery 라이브러리의 시각 효과 메서드
- 
| 메서드 | 설명 |
|---|---|
| show(속도) | 문서 객체가 커지며 표시됨 |
| hide(속도) | 문서 객체가 작아지며 사라짐 |
| toggle(속도) | show() 메서드와 hide() 메서드를 번갈아 실행 |
| slideDown(속도) | 문서 객체가 슬라이드 효과와 함께 표시됨 |
| slideUp(속도) | 문서 객체가 슬라이드 효과와 함께 사라짐 |
| slideToggle(속도) | slideDown() 메서드와 slideUp() 메서드를 번갈아 실행 |
| fadeIn(속도) | 문서 객체가 선명해지며 표시됨 |
| fadeOut(속도) | 문서 객체가 흐려지며 사라짐 | 
| fadeToggle(속도) | fadeIn() 메서드와 fadeOut() 메서드를 번갈아 실행 |
- 속도에는 밀리초 숫자나 문자열을 입력
- 
| 속도 문자열 | 설명 |
|---|---|
| slow | 600밀리초 속도 |
| normal | 500밀리초 속도 |
| fast | 400밀리초 속도 |

#### 예제 11-11 : 태그가 사라졌다가 나타나는 효과
- 코드 11-20 jqAnimate_fade.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('a').click(function (event) {
                    $('.page').fadeToggle('slow');
                });
            });
        </script>
    </head>
    <body>
        <button>Toggle Show</button>
        <div class="page">
            <h1>Lorem ipsum dolor sit amet</h1>
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
        </div>
    </body>
</html>
```

#### 애니메이션 효과
- animate() 메서드 사용
  - 문서 객체에 애니메이션을 부여할 때 다음 세가지 형태로 메서드 사용
  ```html
  (1) $(selector).animate(속성 객체);
  (2) $(selector).animate(속성 객체, 시간);
  (3) $(selector).animate(속성 객체, 시간, 콜백 함수);
  ```

#### 예제 11-12 : 애니메이션 효과
- 코드 11-21 jqAnimate_animate.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                $('#box').css({
                    width: 100,
                    height: 100,
                    background: 'red'
                }).animate({
                    width: 300,
                    opacity: 0.5,
                }, 500);
            });
        </script>
    </head>
    <body>
        <div id="box"></div>
    </body>
</html>
```

#### 애니메이션 효과
- animate() 또는 delay(0 메서드를 사용해 애니메이션 예약
  - delay() 메서드를 animate() 메서드 사이에 입력 시, 특정시간만큼 정지
  - stop() 메서드를 매개변수로 숫자를 입력한 delay()메서드와 달리 불을 입력
- 
| 메서드 | 설명 |
|---|---|
| delay() | 애니메이션을 특정 시간만큼 정지 |
| stop() | 애니메이션을 완전히 정지 |
- delay() 메서드와 stop() 메서드
  - delay() 메서드를 animate() 메서드 사이에 입력 시, 특정시간만큼 정지
  ```html
  $('h1').animate({ }).delay(1000).animate({ });
  ```
  - stop() 메서드는 매개변수로 숫자를 입력한 delay() 메서드와 달리 불을 입력
  ```html
  $('h1').stop(clearQueue, goToEnd);
  ```
  - goToEnd 매개변수는 애니메이션을 중지할 때 어떤 상태로 종료할지 지정
  ```html
  $('#box').css({
            width: 100,
  }).animate({
            width: 200
  });
  ```

#### 예제 11-13 : 애니메이션 효과 정지
- 코드 11-24 jqAnimate_stop.html
```html
<!DOCTYPE html>
<html>
    <head>
        <title>jQuery Basic</title>
        <script src="https://jquery.com/jquery-3.6.4.js"></script>
        <script>
            $(document).ready(function () {
                let clearQueue = false;
                let goToEnd = false;

                $('#clearQueue').change(function () {
                    clearQueue = $(this).prop('checked')
                });

                $('#goToEnd').change(function () {
                    goToEnd = $(this).prop('checked')
                });

                $('#stopButton').change(function () {
                    $('#box').stop(clearQueue, goToEnd);
                });

                $('#box').css({
                    width: 100,
                    height: 100,
                    background: 'red'
                })

                setInterval (function () {
                    $('#box').animate ({
                        width: 200
                    }, 1000).delay(1000).animate({
                        width: 100,
                        height: 100
                    }, 1000);
                }, 3000);
            });
        </script>
    </head>
    <body>
        <label>clearQueue</label>
        <input id="clearQueue" type="checkbox">
        <br>
        <label>goToEnd</label>
        <input id="goToEnd" type="checkbox">
        <br>
        <button id="stopButton">Stop</button>
        <div id="box"></div>
    </body>
</html>
```

##### ✍️ 작성자: 박지안
##### 🗓️ 작업일: 2026-12-17
