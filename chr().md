## chr(x)

## 설명
숫자를 입력하면 해당하는 Unicode를 반환해주는 함수
`0 through 1,114,111 (0x10FFFF in base 16)`까지 지원

반대로 문자를 입력하면 Unicode를 반환하는 [ord]()도 존재

## 예제
```python
chr(65) # 'A'
chr(11141111) # '\U0010ffff'

chr(1114112)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: chr() arg not in range(0x110000)
```