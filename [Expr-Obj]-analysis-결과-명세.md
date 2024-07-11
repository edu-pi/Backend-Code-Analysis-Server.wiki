# Expr Obj
Expr Obj는 Stmt Obj에서 사용하기 위해 ast.expr 노드를 분석한 객체입니다.

```mermaid
classDiagram
      ExprObj <|-- BinopObj
      ExprObj <|-- CompareObj
      ExprObj <|-- CallObj
      ExprObj <|-- ConstantObj
      ExprObj <|-- NameObj
      ExprObj <|-- ListObj
      ExprObj <|-- RangeObj
      ExprObj <|-- PrintObj
      ExprObj <|-- SliceObj
      ExprObj <|-- SubscriptObj
      ExprObj : +str type
      ExprObj : +Any value
      ExprObj: +tupel[Any, ...] expressions


```
### ExprObj

```python
@dataclass(frozen=True)
class ExprObj:
    value: Any
    expressions: tuple[Any, ...]
    type: str
```

- `value` : 최종 결과 값을 나타냄
- `expression` : 중간 연산 과정을 포함하는 모든 연산 과정을 나타냄
- `type` : ast 노드의 타입을 나타냄 ([python - Abstract Syntax Trees](https://docs.python.org/ko/3/library/ast.html) 모듈 참고)

***

### BinopObj
분석할 노드가 ast.Binop일 때 분석 결과를 저장하는 객체입니다.`expressions`에는 중간 연산 과정을 포함한 총 연산 과정이 `tuple` 형식으로 저장되고,
`value`에는 연산 결과가 저장됩니다.
```python
@dataclass(frozen=True)
class BinopObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="binop", init=False)
```


#### example
```python
ast.parse("b = a + 10")
```

```python
expressions = ("a+10", "20+10", "30")
value = 30
```
***
### CompareObj
ast.CompareObj인 경우 사용하는 Obj

```python
@dataclass(frozen=True)
class CompareObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="compare", init=False)
```

***

### ConstantObj
ast.Constant인 경우 사용하는 Obj

```python
@dataclass(frozen=True)
class ConstantObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="constant", init=False)
```

***

### NameObj
ast.Name인 경우 사용하는 Obj

```python
@dataclass(frozen=True)
class NameObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="name", init=False)
```

***

### ListObj
ast.List인 경우 사용하는 Obj

```python
@dataclass(frozen=True)
class ListObj(ExprObj):
    value: tuple
    expressions: tuple[str, ...]
    type: str = field(default="list", init=False)
```

***

## CallObj

ast.Call 인 경우 사용하는 Obj로 함수 호출문을 표현하는 노드이다.
기존의 ExprObj와 달리 함수는 함수에 따라 시각화 애니메이션이 달라 필요한 데이터가 다르기 때문에 각 함수마다 Obj를 지정하기로 함.

***

### PrintObj

ast.call의 func 가 “print”인 경우 사용하는 obj

```python
@dataclass(frozen=True)
class PrintObj(ExprObj):
    value: str
    expressions: tuple[str, ...]
    type: str = field(default="print", init=False)
```

***

### RangeObj

ast.call의 func가 “range”인 경우 사용하는 특별한 obj

```python
@dataclass(frozen=True)
class RangeObj(ExprObj):
    expressions: tuple[RangeExpression, ...]
    value: tuple
    type: str = field(default="range", init=False)

```

***

## SubscriptObj

ast.Subscript(value, slice, ctx)인 경우 사용하는 Obj

```python
@dataclass(frozen=True)
class SubscriptObj(ExprObj):
    value: Any
    expressions = tuple[str, ...]
    type: str = field(default="subscript", init=False)

```

***

### SliceObj
ast.Subscript(value, slice, ctx)의 slice에 
ast.Slice(lower, upper, step)가 오는 경우 사용하는 Obj

```python
@dataclass(frozen=True)
class SliceObj(ExprObj):
    value: slice
    expressions = tuple[SliceExpression, ...]
    type: str = field(default="slice", init=False)

```
