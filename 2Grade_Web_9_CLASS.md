# 👨‍💻웹 표준 기술

## 자바 스크립트 기본문법(2)
- 조건문과 반복문
- 함수
- 객체

### 조건문과 반복문

#### 조건문 : if
- if 조건문
  - 조건이 true이면 문장을 실행하고 false이면 문장 무시
    - 실행 문장이 한 행이면 중괄호 생략 가능
    - 실행 문장이 여러 행이라면 중괄호 필요
  - if 조건문 기본 형태와 순서도
  ```text
  if (조건) {
      문장
  }
  ```
  ```text
     ↓
   <조건>-----------true--↓
     |                 [문장]
   false                 |
     |                   |
     |-------------------|
     ↓
  ```

#### 예제 9-3 : if 조건문으로 참과 거짓 판별
- if조건문의 표현식이 거짓인 경우, 내부 문장을 실행하지 않는지 확인
- 코드 9-4 condition_alert.html
```html
<script>
    // 조건문
    if (273 < 52) {
        // 표현식 "273 < 52"가 참일 때 실행
        alert('273 < 52 => true');
    }
    // 표현식 "273 < 52"가 거짓일 때 프로그램 종료 실행
    alert('프로그램 종료');
</script>
```

#### 예제 9-4 : if 조건문으로 오전과 오후 판별
1. 현재 시간 구하기 - date 객체 만들어 다양한 요소를 추출하여 시간 구함
- 코드 9-5 condition_getDate.html
```html
<script>
    // Date 객체를 선언
    let date = new Date();

    // 요소를 추출
    let year = date.getFullYear();  // 년도를 출력하는 함수
    let month = date.getMonth() + 1;  // 월을 출력하는 함수(0 : 1월) 
    let day = date.getDay();  // 요일을 출력하는 함수(1 : 월요일)
    let hours = date.getHours();  // 시간을 출력하는 함수  
    let minutes = date.getMinutes();  // 분을 출력하는 함수  
    let seconds = date.getSeconds();  // 초를 출력하는 함수
</script>
```
```text
[let month = date.getMonth() + 1]

프로그래밍에서는 일반적으로 1월을 0으로 표시하고 12월을 11로 표시함
우리에게 익숙한 월 표현으로 변경하기 위해 1씩 더함
```
2. 오전과 오후 구분하기 - 현재시간을 구하여 조건문으로 판단
- 코드 9-6 condition_date.html
```html
<script>
    // 변수를 선언
    let date = new Date();
    let hours = date.getHours();  // 현재 시간 구하기

    // 조건문
    if (hours < 12) {
        // 표현식 "hours < 12"가 참일 때 실행  // 오전인지 판단하는 조건문 만들기
        alert('오전입니다.');
    }

    if (12 <= hours) {
        // 표현식 "12 <= hours"가 참일 때 실행  // 오후인지 판단하는 조건문 만들기
        alert('오후입니다.');
    }
</script>
```

#### 조건문 : if else 조건문
- if else 조건문
  - 두 가지로 분명하게 나뉘는 상황에서 편리하게 사용 가능
    - 실행 문장이 한 행이면 중괄호 생략 가능
    - 실행 문장이 여러 행이라면 중괄호 필요
  - if else 조건문 기본 형태와 순서도
  ```text
  if (조건) {
      문장 1
  } else {
      문장 2
  }
  ```
  ```text
                   ↓
     ↓-----------<조건>-----------↓
  [문장1]                      [문장2]
     |----------------------------|
                   ↓
  ```

#### 예제 9-5 : if else 조건문으로 오전과 오후 판별
- (예제 9-4)를 if else 조건문으로 변경
- 코드 9-7 condition_else.html
```html
<script>
    // 변수를 선언
    let date = new Date();
    let hours = date.getHours();

    // 조건문
    if (hours < 12) {
        // 표현식 "hours < 12"가 참일 때 실행
        alert('오전입니다.');
    } else {
        // 표현식 "hours < 12"가 거짓일 때 실행
        alert('오후입니다.');
    }
</script>
```
  - 조건을 1번만 비교해서 두 경우를 처리하므로 효율적

#### 조건문 : 중첩 조건문
- 중첩 조건문의 형태
```text
if (조건) {
  if (조건) {
      문장
  } else {
      문장
  }
} else {
  if (조건) {
      문장
  } else {
      문장
  }
}
```

#### 예제 9-6 : 중첩 조건문으로 하루 일정 표현
- 5시 이전, 5~7시 이전, 7~9시 이전, 9~12시 이전, 12~14시 이전, 14시 이후로 구분하여 메시지를 출력하기
- 코드 9-8 condition_duplication.html
```html
<script>
    // Date 객체를 선언 : 현재 시간 측정
    let date = new Date();
    let hours = date.getHours();

    // 조건문
    if (hours < 5) {
        alert('잠을 자렴...');
    } else {
        if (hours < 7) {
            alert('준비');
        } else {
            if (hours < 9) {
                alert('출근');
            } else {
                if (hours < 12) {
                    alert('빈둥빈둥');
                } else {
                    if (hours < 14) {
                        alert('식사');
                    } else {
                        // 여러 가지 업무를 수행
                    }
                }
            }
        }
    }
</script>
```

#### 조건문 : if else if 조건문
- 중첩 조건문의 중괄호를 생략했을 때 만드는 조건문
  - if else if 조건문
- if else if 조건문 형태
```text
if (조건) {
    문장
} else if (조건) {
    문장
} else if (조건) {
    문장
} else {
    문장
}
```

#### 예제 9-7 : if else if 조건문으로 하루 일정 표현
- [코드 9-8]의 중첩 조건문을 if else if 조건문으로 변경
- 코드 9-9 condition_ifelseif.html
```html
<script>
    // Date 객체를 선언 : 현재 시간 측정
    let date = new Date();
    let hours = date.getHours();

    // 조건문
    if (hours < 5) {
        alert('잠을 자렴...');
    } else if (hours < 7) {
        alert('준비');
    } else if (hours < 9) {
        alert('출근');
    } else if (hours < 12) {
        alert('빈둥빈둥');
    } else if (hours < 14) {
        alert('식사');
    } else {
        // 여러 가지 업무를 수행
    }
</script>
```
  - 중복되지 않은 조건 3가지 이상 사용 시 if else if 조건문 사용

#### 반복문
- 배열(array)
  - 변수 여러 개를 한꺼번에 다룰 수 있는 자료형
    - 자바스크립트의 자료형은 숫자, 문자열, 불, 함수, 객체, 정의되지 않은 자료형으로 총 6개
    - 배열은 객체의 일종으로 대괄호[]를 사용해 생성
  - 배열 내부에 입력된 자료 하나하나를 '요소'라고 함
  ```text
  // 배열을 선언
  let array = [273, 32, 103, 57, 52];
  ```
  - 배열 내부에 다양한 자료형을 입력 가능
  - 배열 전체를 출력하면 요소가 순서대로 표시
  ```
  [코드 9-11 array_basic.html

  <script>
    // 변수를 선언
    let array = [273, '문자열', true, function () { }, {}, [32, 103]];
    alert(array);
  </script>
  ```

#### 예제 9-8 : 배열 생성과 배열 요소 접근
- 배열의 각 요소에 접근 : 배열명 뒤에 대괄호를 사용해 순번(index)을 입력
- 코드 9-12 array_index.html
```html
<script>
    // 변수를 선언
    let array = ['가', '나', '다', '라'];

    // 배열 요소를 변경
    array[0] = '윤';
    //요소를 출력
    alert(array[0]);
    alert(array[1]);
    alert(array[2]);
    alert(array[3]);    
</script>
```

#### NOTE : 배열 요소의 개수
- 배열 변수의 length 속성을 사용하면 배열 요소의 개수를 간단하게 알 수 있음
- [코드 9-13]을 실행하면 배열 요소의 개수인 5를 출력
- zhem 9-13 not_arrayLength.html
```html
<script>
    // 변수를 선언
    let array = [10, 20, 30, 40, 50];

    // 출력
    alert(array.length);
</script>
```

##### 반복문 : while
- while 반복문
  - 가장 기본적인 반복문
  - if 조건문과 형식이 비슷하지만, if 조건문과 달리 불(bool) 표현식이 참이면 중괄호 안 문장을 계속 실행
  - 조건이 바뀌지 않으면 무한 반복함 → 반드시 거짓조건을 만드는 문장 포함해야 함
- while 반복문 기본 형태와 순서도
```text
while (조건) {
    문장
}
```
```text
  ↓
false------<조건>←----
  |          ↓true   |
  |        [문장]----|
  |
  |-----------↓
```
  - 예시) while(true) { alert('무한 반복'); }  →  true조건이 지속되므로 '무한 반복' 문자열이 계속 출력

#### 예제 9-9 : while 반복문
- 원활한 테스트를 위해 탈출조건(배열의 요소 개수만큼만 반복) 포함하여 반복하기
- 코드 9-14 loop_while.html
```html
<script>
    // 변수 선언
    let i = 0;
    let array = ['가', '나', '다'];

    // 반복 수행. i가 배열 원소 개수인 3보다 작을 때 반복
    while (i < array.length) {
        // 출력
        alert(i + '번째 출력: ' + array[i]);

        // 탈출을 위해 변수를 더함
        i++;
    }
</script>
```
  - i++ : 탈출 조건

#### 반복문 : for
- for 반복문
  - for 반복문은 원하는 횟수만큼 반복하고 싶을 때 사용
  ```text
  [다음 코드를 특정 횟수만큼 반복]

  for (let i = 0; i < 반복횟수; i++) {

  }
  ```
    - (1) 초기식을 비교
    - (2) 조건식을 비교, 조건이 거짓이면 반복문을 종료
    - (3) 문장을 출력(조건식이 참)
    - (4) 종결식을 실행
    - (5) 앞의 (2) 단계로 이동
- for 반복문 기본 형태와 순서도
```text
for (초기식; 조건식; 종결식) {
      문장
}
```
```text
             ↓
          [초기식]
             ↓
false-----<조건식>←-----[종결식]
  |          ↓true         ↑
  |        [문장]__________|
  |___________
              ↓
```

#### 예제 9-10 : for 반복문
- while 반복문과 동일한 기능을 수행하는 예제(요소 개수만큼 출력 반복)
- 코드 9-15 loop_for.html
```html
<script>
    // 변수 선언
    let array = ['가', '나', '다'];

    // 반복 수행
    for (let i = 0; i < 3; i++) {  // 요소 개수(3) 만큼 반복 종결식에서 i를 1씩 증가시킴
        // 출력
        alert(i + '번째 출력: ' + array[i]);
    }
</script>
```

#### 예제 9-11 : for 반복문을 사용한 0부터 100까지 합 계산
- 총합이 저장될 변수 output 선언하고 값을 누적
- 코드 9-17 loop_forSum.html
```html
<script>
    // 변수 선언
    let output = 0;

    // 반복 수행
    for (let i = 0; i <= 100; i++) {  // 0부터 100까지 더해야 하므로 <= 연산자 사용, output에 누적
        output += i;
    }

    // 출력
    alert(output);
</script>
```

### 함수

#### 선언과 호출, 실행 우선순위
- 선언과 호출
  - 함수란, 코드 집합을 나타내는 자료형
- 함수 생성 방법
  - 익명 함수 생성 : 함수 이름을 입력하지 않고 만들기
  - 선언적 함수 생성 : 함수 이름을 입력해서 만들기
```text
[익명 함수]
function() { }

[선언적 함수]
function 함수() {

}
```

#### 예제 9-12 : 함수 선언
1. 익명 함수 선언하기
- 코드 9-18 function_noname.html
```html
<script>
    // 함수 선언
    let 함수 = function () {  // 두 문장을 포함하는 함수를 생성하고 출력하는 익명 함수 선언
        alert('함수_01');
        alert('함수_02');
    };

    // 출력
    alert(typeof(함수) + ' : ' + 함수);
</script>
```
2. 선언적 함수 선언하기
- 코드 9-19 function_name.html
```html
<script>
    // 함수 선언
    function 함수() {  // 선언적 함수 선언
        alert('함수_01');
        alert('함수_02');
    };

    // 출력
    alert(typeof(함수) + ' : ' + 함수);
</script>
```

#### 선언과 호출, 실행 우선순위
- 실행 우선순위
  - 가장 마지막에 입력된 값이 저장
- 코드 9-20 function_priorityBetweenNoname.html
```html
<script>
    // 함수 선언
    var 함수 = function () { alert('함수_A'); };
    var 함수 = function () { alert('함수_B'); };

    // 함수 호출 : 마지막에 읽은 함수 실행
    함수();
</script>
```
- **주의** 선언적 함수와 익명 함수를 함께 사용할 때
  - 자바스크립트는 모든 코드를 읽기 전에 선언적 함수를 먼저 읽음
- 코드 9-21 function_priority.html
```html
<script>
    // 함수 선언
    var 함수 = function () { alert('함수_A'); };
    function 함수() { alert('함수_B'); };

    // 함수 호출 : 선언적 함수를 먼저 읽기 때문에 나중에 읽은 익명 함수 실행
    함수();
</script>
```

#### 매개변수와 반환 값
- 매개변수
  - 함수의 괄호 안에 넣어 함수 쪽에 추가적인 정보를 전달하는 것
  - 예시) alert('매개변수'); → 매개변수를 함수에 전달하면서 함수 호출
- 리턴 값
  - 함수를 실행한 결과를 반환하는 값
  - 예시) let minutes = date.getMinutes(); / let seconds = date.getSeconds();
- 매개변수와 반환 값을 가지는 함수 형식
```text
function 함수 이름 (매개변수, 매개변수, 매개변수) {
    // 함수 코드
    // 함수 코드
    // 함수 코드
    return 반환 값;
}
```
```text
    x = 3 → 매개변수
 ___\    /________________ Function f
|                        |
|            x²          |
|                        |
|__________________    __|
                  /    \
                  f(3) = 9 → 반환 값
```

#### 예제 9-13 : 매개변수와 반환 값이 있는 함수
- 매개변수로 x를 넣으면 제곱을 반환하는 함수
- 코드 9-22 function_return.html
```html
<script>
    // 함수 선언
    function f(x) {
        return x * x;←------
    }                      |
                           | // 매개변수 3을 x로 전달하고, 함수 실행한 후, 그 결과를 반환 값으로 반환 받아 출력
    // 함수 호출            |
    alert(f(3));  _________|
</script>
```

#### 예제 9-14 : 콜백 함수
- 콜백함수란, 매개변수로 전달되는 함수
- 코드 9-23 function_collback.html
```html
<script>
    // 함수 선언
    function callTenTimes(callback) {
        // 10회 반복
        for (let i = 0; i < 10; i++) {      // 매개변수로 전달된 함수를 열 번 호출하는 callTenTimes() 함수 선언
            // 매개변수로 전달된 함수로 호출
            callback();
        }
    }

    // 변수 선언
    let fun = function() {  // 매개변수 callback으로 fun을 전달
        alert('함수 호출');
    };

    // 함수 호출
    callTenTimes(fun);  // 함수 호출
</script>
```
- 매개변수로 전달되는 함수를 익명함수로 선언하지 않고 직접 입력하여 전달
- 코드 9-24 reference_nonameCallback.html
```html
<script>
    // 함수 선언
    function callTenTimes(callback) {
        for (var i = 0; i < 10; i++) {  // 매개변수로 전달된 함수를 열 번 호출하는 callTenTimes() 함수 선언
            callback();
        }
    }

    // 함수 호출
    callTenTimes(function () {  // 익명함수를 따로 선언하지 않고, 매개변수에 직접 입력하여 호출
        alert('함수 호출');
    });
</script>
```

### 객체

#### 객체 개요
- 객체는 자료형 여러 개를 한 번에 저장
- 배열은 요소에 접근할 때 인덱스를 사용하지만, 객체는 키를 사용
- 객체 생성의 예시
- 
| 키 | 속성 |
|---|---|
| 제품명 | 7D 건조 망고 |
| 유형 | 당절임 |
| 성분 | 망고, 설탕, 메타중아황산나트륨, 치자황색소 |
| 원산지 | 필리핀 |
- 코드 9-25 object_create.html
```html
<script>
    // 객체 선언
    let product = {
        제품명 : '7D 건조 망고',
        유형 : '당절임',
        성분 : '망고, 설탕, 메타중아황산나트륨, 치자황색소',
        원산지 : 필리핀 
    };
</script>
```
- 객체 뒤의 대괄호를 사용해 키를 입력하면 객체 속성에 접근
  - 코드 9-25에서 생성한 객체 속성에 접근하는 예시1
  ```text
  product['제품명'] → '7D 건조 망고'
  product['유형']   → '당절임'
  product['성분']   → '망고, 설탕, 메타중아황산나트륨, 치자황색소'
  product['원산지'] → '필리핀'
  ```
- 객체 뒤의 점(.)을 찍어 객체 속성에 접근
  - 코드 9-25에서 생성한 객체 속성에 접근하는 예시2
  ```text
  product.제품명 → '7D 건조 망고'
  product.유형   → '당절임'
  product.성분   → '망고, 설탕, 메타중아황산나트륨, 치자황색소'
  product.원산지 → '필리핀'
  ```
- for in 반복문
  - 객체 요소를 순환하여 하나씩 살펴볼 수 있음
  ```html
  for (let 키 in 객체) {
        문장
  }
  ```
  - 코드 9-27 object_withForin.html
  ```html
  <script>
        // 객체 선언
        let product = {
              제품명 : '7D 건조 망고',
              유형 : '당절임',
              성분 : '망고, 설탕, 메타중아황산나트륨, 치자황색소',
              원산지 : '필리핀'
        };

        // 출력
        for (let i in product) {
              alert(i + ':' + product[i]);
        }
  </script>
  ```

#### 속성과 메서드
- 요소(element)
  - 배열에 있는 값 하나하나
- 속성(property)
  - 객체에 있는 값 하나하나
- 다양한 자료형의 객체 속성 예시
```html
// 객체 선언
let object = {
    number : 273,
    string : 'rintiantta',
    boolean : true,
    array : [52, 273, 103, 32],
    method : function () {
    }            // 자료형이 함수인 속성 : 메서드(method)
};
```
- 메서드
  - 객체 속성 중 자료형이 함수인 속성
```html
// 객체 선언
let person = {
    name : '윤인성',
    eat : function (food) {
          alert(food + '을/를 먹습니다.');
    }
};

// 메서드 호출
person.eat('밥');
```
  - name속성 : 자료형이 문자열
  - eat속성 : 자료형이 함수(메서드)
- this 키워드
  - 객체에 있는 속성을 메서드에서 사용하고 싶을 때 자신이 가진 속성임을 분명하게 표시
- 코드 9-28 object_this.html
```html
<script>
    // 객체 선언
    let person = {
         name : '윤인성',
         eat : function (food) {
            alert(this.name + '이' + food + '을/를 먹습니다.');
         }
    };

    // 메서드 호출
    person.eat('밥');
</script>
```

##### ✍️ 작성자: 박지안
##### 🗓️ 작업일: 2026-12-14
