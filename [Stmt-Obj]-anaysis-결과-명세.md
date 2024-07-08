Stmt parsr가 리턴하는 객체 명세

## Assign Parser
**AssignStmtObj**
```jsx
@dataclass
class AssignStmtObj:
    id: int
    targets: list[str]
    value: Any
    expressions: list[str]
    var_type: str
    type: str = "assign"
```
## Expr Parser
**ExprStmtObj**
```jsx
@dataclass(frozen=True)
class ExprStmtObj:
    id: int
    expr_obj: ExprObj
    type: str = "expr"
```

## For Parser
**ForStmtObj**
```jsx
@dataclass
class ForStmtObj:
    id: int
    target_name: str
    iter_obj: RangeObj
    body_objs: list[BodyObj] = None
    type: str = "for"
```

**BodyObj**
```jsx
@dataclass
class BodyObj:
    cur_value: Any
    body_steps: list[Any]

```


## If Parser
**IfStmtObj**
```jsx
@dataclass(frozen=True)
class IfStmtObj:
    conditions: tuple[ConditionObj, ...]  # 조건문들의 정보
    body: BodyObj  # 조건문이 true인 If문에서 실행되는 body 로직 정보
    type: str = "if"
```

```mermaid
classDiagram
      ConditionObj <|-- IfConditionObj
      ConditionObj <|-- ElifConditionObj
      ConditionObj <|-- ElseConditionObj
      ConditionObj : +int id
      ConditionObj : +ExprObj | None expr_obj
      ConditionObj: +bool result
```

**ConditionObj**
```jsx
@dataclass(frozen=True)
class ConditionObj:
    id: int
    expressions: tuple(str,...) | None
    result: bool
```

**IfConditionObj**

```jsx
class IfConditionObj(ConditionObj):
    pass
```

**ElifConditionObj**
```jsx
class ElifConditionObj(ConditionObj):
    pass
```

**ElseConditionObj**
```jsx
class ElseConditionObj(ConditionObj):
    pass
```




