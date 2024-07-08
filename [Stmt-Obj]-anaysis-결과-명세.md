Stmt parsr가 리턴하는 객체 명세

## Assign Parser
**AssignStmtObj**
```python
@dataclass(frozen=True)
class AssignStmtObj:
    targets: tuple[str, ...]
    expr_stmt_obj: ExprStmtObj
    type: str = "assign"
```
## Expr Parser
**ExprStmtObj**
```python
@dataclass(frozen=True)
class ExprStmtObj:
    id: int
    value: Any
    expressions: tuple[str]
    expr_type: str
    type: str = "expr"
```

## For Parser
**ForStmtObj**
```python
@dataclass
class ForStmtObj:
    id: int
    target_name: str
    iter_obj: RangeObj
    body_objs: list[BodyObj] = None
    type: str = "for"
```

**BodyObj**
```python
@dataclass
class BodyObj:
    cur_value: Any
    body_steps: list[Any]

```


## If Parser
**IfStmtObj**
```python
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
```python
@dataclass(frozen=True)
class ConditionObj:
    id: int
    expressions: tuple(str,...) | None
    result: bool
```

**IfConditionObj**

```python
class IfConditionObj(ConditionObj):
    pass
```

**ElifConditionObj**
```python
class ElifConditionObj(ConditionObj):
    pass
```

**ElseConditionObj**
```python
class ElseConditionObj(ConditionObj):
    pass
```




