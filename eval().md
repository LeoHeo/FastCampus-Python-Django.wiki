## eval(expression, globals=None, locals=None)

## 설명
expression(문자열)로 받은값을 실행하는 함수

## 예제
```python
>>> eval('2+1')
3
>>> eval("'Hello' + 'World'")
'Hello World'

# 아래같은 코드는 Error
>>> eval('import json')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<string>", line 1
    import json
         ^
SyntaxError: invalid syntax

```