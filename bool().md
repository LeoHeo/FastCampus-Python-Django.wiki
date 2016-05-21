## bool(x)

## 설명
boolean값을 반환하는 함수
`0`, `''`, `None`, `[]`, `{}`는 False

## 예제
```python
items = ["", "a string", 0, 1, False, True, None, [], [0], {}, {"x": ""}]
for i in items:
    print(i, bool(i))

('', False)
('a string', True)
(0, False)
(1, True)
(False, False)
(True, True)
(None, False)
([], False)
([0], True)
({}, False)
({'x': ''}, True)

```