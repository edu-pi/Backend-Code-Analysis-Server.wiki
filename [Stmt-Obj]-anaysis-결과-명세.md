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
### IfStmtObj

if문 세트를 시각화하기 위한 필요한 정보를 모두 포함한 객체입니다. if문 세트란 if-elif-else 구조를 의미하며, elif와 else문은 없을 수도 있습니다. 또한 elif 문은 여러 개가 나올 수 있습니다.
```python
@dataclass(frozen=True)
class IfStmtObj:
    conditions: tuple[ConditionObj, ...]  # 조건문들의 정보
    body: BodyObj  # 조건문이 true인 If문에서 실행되는 body 로직 정보
    type: str = "if"
```

### ConditionObj
if문 세트 속 분기하나를 시각화 하기 위한 정보를 포함한 객체입니다. 
```mermaid
classDiagram
      ConditionObj <|-- IfConditionObj
      ConditionObj <|-- ElifConditionObj
      ConditionObj <|-- ElseConditionObj
      ConditionObj : +int id
      ConditionObj : +ExprObj | None expr_obj
      ConditionObj: +bool result
```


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


## While Parser
### WhileStmtObj

**WhileStep**
```python
@dataclass
class WhileStep:
    condition_expr: tuple[str, ...]
    body_steps: list
```

**WhileStep**
```python
@dataclass(frozen=True)
class WhileStmtObj:
    id: int
    while_steps: list[WhileStep]
    orelse_steps: list
    orelse_id: int | None
    type: StmtType = field(default_factory=lambda: StmtType.WHILE, init=False)
```

