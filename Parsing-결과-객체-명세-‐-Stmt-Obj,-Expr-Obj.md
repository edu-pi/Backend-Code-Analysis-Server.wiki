## Expr Obj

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

모든 expr의 조상 obj

```jsx
@dataclass(frozen=True)
class ExprObj:
    type: str
    value: Any
    expressions: tuple[Any, ...]
```

### PrintObj

ast.call의 func 가 “print”인 경우 사용하는 obj

```jsx
@dataclass(frozen=True)
class PrintObj(ExprObj):
    value: str
    expressions: tuple[str, ...]
    type: str = field(default="print", init=False)
```

### RangeObj

ast.call의 func가 “range”인 경우 사용하는 특별한 obj

```jsx
@dataclass(frozen=True)
class RangeObj(ExprObj):
    expressions: tuple[RangeExpression, ...]
    value: tuple
    type: str = field(default="range", init=False)

```

### BinopObj

ast.Binop인 경우 사용하는 obj

```jsx
@dataclass(frozen=True)
class BinopObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="binop", init=False)
```

### PrintObj

ast.call인 경우 사용하는 obj - 아직 사용하지 않음

```jsx
@dataclass(frozen=True)
class PrintObj(ExprObj):
    value: str
    expressions: tuple[str, ...]
    type: str = field(default="print", init=False)
```

### CompareObj

```jsx
@dataclass(frozen=True)
class CompareObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="compare", init=False)
```

### ConstantObj
ast.Constant인 경우 사용하는 Obj

```jsx
@dataclass(frozen=True)
class ConstantObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="constant", init=False)
```

### NameObj

ast.Name인 경우 사용하는 Obj
```jsx
@dataclass(frozen=True)
class NameObj(ExprObj):
    value: Any
    expressions: tuple[str, ...]
    type: str = field(default="name", init=False)
```

### ListObj

ast.List인 경우 사용하는 Obj
```jsx
@dataclass(frozen=True)
class ListObj(ExprObj):
    value: tuple
    expressions: tuple[str, ...]
    type: str = field(default="list", init=False)
```