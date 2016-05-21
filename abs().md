## abs(x)


## 설명
절대값을 구하는 함수
int, float을 Argument로 받는다.

## 예제
```python
# int
abs(-1) # 1
abs(1)  # 1
abs(-1) == abs(1) # True

# float
abs(1.0)  # 1.0
abs(1.00) # 1.0
abs(1.0) == abs(1.00) # True

# except => 1.4
# output => 1.3399999999999999
abs(-1.00 + 2.34)

# float + int
abs(-1.0 + 2) # 1.0 
```