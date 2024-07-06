# Expr Obj

```mermaid
classDiagram
      ExprObj <|-- PrintObj
      ExprObj <|-- BinopObj
      ExprObj <|-- CompareObj
ExprObj <|-- CallObj
ExprObj <|-- ConstantObj
ExprObj <|-- NameObj
ExprObj <|-- ListObj
ExprObj <|-- RangeObj
ExprObj <|-- PrintObj
      ExprObj : +str type
      ExprObj : +Any value
      ExprObj: +tupel[Any, ...] expressions
      class PrintObj{
          
      }
      class BinopObj{
          
      }
      class CompareObj{
          
      }
class CallObj{
          
      }
class ConstantObj{
          
      }
class NameObj{
          
      }
class ListObj{
          
      }
class RangeObj{
          
      }
class PrintObj{
          
      }

```
### ExprObj

```jsx
@dataclass(frozen=True)
class ExprObj:
    type: str
    value: Any
    expressions: tuple[Any, ...]
```
- `type` : ast 노드의 타입을 나타냄 ([python - Abstract Syntax Trees](https://docs.python.org/ko/3/library/ast.html) 모듈 참고)
- `value` : 최종 결과 값을 나타냄
- `expression` : 중간 연산 과정을 포함하는 모든 연산 과정을 나타냄


***

### BinopObj

ast.Binop인 경우 사용하는 obj

```jsx
@dataclass(frozen=True)
class BinopObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="binop", init=False)
```

***
### CompareObj
ast.CompareObj인 경우 사용하는 Obj

```jsx
@dataclass(frozen=True)
class CompareObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="compare", init=False)
```

***

### ConstantObj
ast.Constant인 경우 사용하는 Obj

```jsx
@dataclass(frozen=True)
class ConstantObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="constant", init=False)
```

***

### NameObj
ast.Name인 경우 사용하는 Obj

```jsx
@dataclass(frozen=True)
class NameObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="name", init=False)
```

***

### ListObj
ast.List인 경우 사용하는 Obj

```jsx
@dataclass(frozen=True)
class ListObj(ExprObj):
    value: tuple
    expressions: tuple[str, ...]
    type: str = field(default="list", init=False)
```

***

## CallObj

ast.Call 인 경우 사용하는 Obj. 함수 호출을 나타냄.
기존의 ExprObj와 달리 함수는 함수에 따라 시각화 애니메이션이 달라 필요한 데이터가 다르기 때문에 각 함수마다 Obj를 지정하기로 함.

```jsx
@dataclass(frozen=True)
class CallObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="call", init=False)
```

***

### PrintObj

ast.call의 func 가 “print”인 경우 사용하는 obj

```jsx
@dataclass(frozen=True)
class PrintObj(ExprObj):
    value: str
    expressions: tuple[str, ...]
    type: str = field(default="print", init=False)
```

***

### RangeObj

ast.call의 func가 “range”인 경우 사용하는 특별한 obj

```jsx
@dataclass(frozen=True)
class RangeObj(ExprObj):
    expressions: tuple[RangeExpression, ...]
    value: tuple
    type: str = field(default="range", init=False)

```

