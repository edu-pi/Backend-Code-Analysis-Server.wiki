
## 1. 변수 할당
(1). a = 3

```
[
    {
        "variables": [
            {
                "depth": 1,
                "expr": "3",
                "name": "a"
            }
        ],
        "type": "assignViz"
    }
]
```

(2). b = a + 1
```
{
        "variables": [
            {
                "depth": 1,
                "expr": "a + 1",
                "name": "b"
            }
        ],
        "type": "assignViz"
    },
    {
        "variables": [
            {
                "depth": 1,
                "expr": "3 + 1",
                "name": "b"
            }
        ],
        "type": "assignViz"
    },
    {
        "variables": [
            {
                "depth": 1,
                "expr": "4",
                "name": "b"
            }
        ],
        "type": "assignViz"
    }
```