## enumerate(iterable, start=0)

## 설명
list, Tuple, str를 받아서 `[(index, value)]`의 list형태로 반환하는 함수

## 예제
```python
>>> people = ["joseph", "jordanne", "luke", "trevor"]
>>> enumerate(people)
<enumerate object at 0x7f6ce8d25d20>
>>> list(enumerate(people))
[(0, 'joseph'), (1, 'jordanne'), (2, 'luke'), (3, 'trevor')]
```