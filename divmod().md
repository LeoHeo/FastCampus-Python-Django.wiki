## divmod(a, b)

## 설명
a랑 b를 나누어서 `(몫, 나머지)` 형태의 Tuple로 반환하는 함수


## 예제
```python
# int
>>> divmod(7, 3)
(2, 1)

# Tuple unpacking
>>> a,b = divmod(7, 3)
>>> a
2
>>> b
1

# float
>>> divmod(15.64, 4.63)
(3.0, 1.7500000000000009)

```