
## 1. 변수 할당
(1). a = 3

```
{
	"id":1,
	"depth":1,
	"expr":"3",
	"highlights":[0],
	"type":"variable"
},
{
        "variables": [
            {
		"id":1
                "expr": "3",
                "highlights": [0],
                "name": "a",
                "type": "variable"
            }
        ],
        "type": "assignViz"
  }
```

(2). b = a + 1
```
{
	"id":1,
	"depth":1,
	"expr":"a + 1",
	"highlights":[0, 1, 2, 3, 4],
	"type":"variable"
},
{
	"id":1,
	"depth":1,
	"expr":"2 + 1",
	"highlights":[0],
	"type":"variable"
},
{
	"id":1,
	"depth":1,
	"expr":"3",
	"highlights":[0],
	"type":"variable"
},
{
        "variables": [
            {
		"id":1
                "expr": "3",
                "highlights": [0],
                "name": "b",
                "type": "variable"
            }
        ],
        "type": "assignViz"
  }
```

(2). a = [1, 2, 3, 4, 5]
```
{
	"id":1,
	"depth":1,
	"expr":"[1,2,3,4,5]",
	"highlights":[0, 1, 2, 3, 4],
	"type":"list"
},
{		
        "variables": [
            {
		            "id": 1,
                "expr":"[1,2,3,4,5]",
                "highlights": [
	                0, 1, 2, 3, 4 
                ],
                "name": "a",
                "type": "list"
            }   
        ],
        "type": "assignViz"
 },
```