```python
print("hello world 2")
```

    hello world 2
    

import sys




```python
import sys
print(sys.version)
```

    3.13.5 | packaged by Anaconda, Inc. | (main, Jun 12 2025, 16:37:03) [MSC v.1929 64 bit (AMD64)]
    


```python
import os
print(os.getcwd())
```

    c:\workspace
    


```python
import this
```

    The Zen of Python, by Tim Peters
    
    Beautiful is better than ugly.
    Explicit is better than implicit.
    Simple is better than complex.
    Complex is better than complicated.
    Flat is better than nested.
    Sparse is better than dense.
    Readability counts.
    Special cases aren't special enough to break the rules.
    Although practicality beats purity.
    Errors should never pass silently.
    Unless explicitly silenced.
    In the face of ambiguity, refuse the temptation to guess.
    There should be one-- and preferably only one --obvious way to do it.
    Although that way may not be obvious at first unless you're Dutch.
    Now is better than never.
    Although never is often better than *right* now.
    If the implementation is hard to explain, it's a bad idea.
    If the implementation is easy to explain, it may be a good idea.
    Namespaces are one honking great idea -- let's do more of those!
    


```python
x=10
print(x)
```

    10
    


```python
x=1
y=1
print(x+y)
```

    2
    


```python
x = 10 + 12.3   #수식
a = b = c = 5   #여러 변수 한번에 초기화
x, y, z = "k", 1.5, "히히"
x, y = y, x     #변수 swap
print(x, y)
```

    1.5 k
    


```python
del x
```


```python
print(a, b, c)
```

    5 5 5
    


```python
a += 3
b -= 3
print(a, b)
```

    11 2
    


```python
x=input("숫자를 입력하세요: ")
print(x)
```

    5
    


```python
## 산술연산자
# (+, -, *, /)
#  // : 몫만 취하기
#  %  : 나머지만 취하기
#  ** : 거듭제곱
```


```python
tempC= input('섭씨온도를 입력하세요')
tempF= (int(tempC) * 9) / 5 +32
print(tempF)
```

    86.0
    


```python
# 문자열 만들기
# 따옴표 안에 같은 모양 따옴표 삽입 시 \역슬래시 활용
# \t: 탭 포함하여 출력
s = "abc  def"
print(s)
s = "Isn't it cold?"
print(s)
print('I\'m joy \tkk')
```

    abc  def
    Isn't it cold?
    I'm joy 	kk
    


```python
## 진수 변환
print(bin(8))
print(oct(12))
print(hex(36))

# 숫자와 문자열 자료형 변환
a = str(123)    # a = "123"
b = int(-123)   # b = -123
c = float("00123.45")   # c = 123.45
d = int("AFF0", 16) # 10진수가 아닌 경우 매개변수 포함
```

    0b1000
    0o14
    0x24
    


```python
print(d)
```

    45040
    


```python
print(int("ABC0F", 16))
```

    703503
    

## 변수 이름 짓기
* PascalCase # C, python에서 자주 씀. 특히 클래스
* camelCase  # python에서는 지양
* snake case # 변수, 함수명
* kebab-case # python에서 사용 불가

**PEP: Python Enhancement Proposal**, 파이썬 개선 제안서
가독성 높은 코드 지향(들여쓰기 공백 4칸, 한 줄에 최대 79이내, 공백사용규칙, 빈줄, 네이밍 규칙, 임포트 순서 등)


```python

```
