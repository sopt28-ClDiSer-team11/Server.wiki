## 📍URL : [http://3.35.48.11:5000/api/main/banner](http://3.35.48.11:5000/api/main/banner)

### Request
| 메소드 |  경로   |   설명    |
| :----: | :-----: | :-------: |
|  GET   | /main/banner | 배너 조회 |


### Response Body

```json
// Body
[
    "image": String
]
```

### Response

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "배너 조회 성공.",
    "data": [
		"image": "asdq123.jpg",
		"image": "asdqwdqw123.jpg" 	
	]
}
```

### 실패

- 서버 내부 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러."
}
```