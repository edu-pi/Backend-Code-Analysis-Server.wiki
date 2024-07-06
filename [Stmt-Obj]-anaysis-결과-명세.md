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
**ConditionObj**
```
@dataclass(frozen=True)
class ConditionObj:
    id: int
    expr_obj: ExprObj | None
    result: bool
```

**IfConditionObj**
```
class IfConditionObj(ConditionObj):
    pass
```

**ElifConditionObj**
```
class ElifConditionObj(ConditionObj):
    pass
```

**ElseConditionObj**
```
class ElseConditionObj(ConditionObj):
    pass
```

**IfStmtObj**
```
@dataclass(frozen=True)
class IfStmtObj:
    conditions: tuple[ConditionObj, ...]  # 조건문들의 정보
    body: BodyObj  # 조건문이 true인 If문에서 실행되는 body 로직 정보
    type: str = "if"
```


