#### 4.2.4 `crd_sys`

##### 설명

- `POST` : 현재 조그(jog) 좌표계를 설정합니다.

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/robot/crd_sys
```

##### request-body

`val`은 조그 좌표계의 종류를 지정합니다.

| `val` | 조그 좌표계 |
|:---:|:---|
| `-1` | 다음 좌표계 |
| `0` | 축 좌표계 |
| `1` | 직교 좌표계 |
| `2` | 사용자 좌표계 |
| `3` | 툴 좌표계 |

**`val=2`(사용자 좌표계)를 사용할 때:** TP의 **조건설정 → 9: 사용자 좌표계 지정**에서 사용할 좌표계 번호를 미리 지정합니다.

##### response

1) status code
   - 200 : OK
   - 400 : Bad Request
     - request body 가 유효성 검사에서 실패한 경우
   - 403 : Forbidden
   - 404 : Not Found

2) response-body
	<div style="width: fit-content;">

	```json
	{
		"_type": "JObject",
		"cur_crd": 2,
		"ucrd_no": 1
	}
	```
	</div>

##### 사용 예

TP에서 사용자 좌표계 1번을 지정한 경우의 예입니다.

```json
POST /project/robot/crd_sys

request-body
{
	"val": 2
}
```
</div>

Python Script 예시


<div style="width: fit-content;">

```python
import requests


def post_crd_sys(x: int = 0) -> requests.Response:
    base_url = "http://192.168.1.150:8888"
    # base_url = "http://127.0.0.1:8888"  # hrspace
    path_parameter = "/project/robot/crd_sys"
    head = {"Content-Type": "application/json; charset=utf-8"}
    body = {"val": x}

    response = requests.post(url=base_url + path_parameter, headers=head, json=body)
    return response


print(post_crd_sys(2))
```
```sh
$python test.py
(200, {'_type': 'JObject', 'cur_crd': 2, 'ucrd_no': 1})
```

</div>
