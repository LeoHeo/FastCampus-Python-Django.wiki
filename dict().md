## dict()

## 설명
dictionary를 반환해주는 함수

총 3가지의 형태를 제공<br>
```python
dict(**kwarg)
dict(mapping, **kwarg)
dict(iterable, **kwarg)
```

## 예제
```python
>>> dict(name="JinHan", age=28)
{'name': 'JinHan', 'age':28}

>>> dict(inner=dict(name="JinHan", age=28))
{'inner': {'age': 28, 'name': 'JinHan'}}

>>> info = dict(name="JinHan", age=28)
>>> dict(info, job="Programmer")
{'age': 28, 'name': 'JinHan', 'job': 'Programmer'}
```

