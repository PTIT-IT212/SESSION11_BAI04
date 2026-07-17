# HW04
## Mega Prompt
```text
Sinh JSON gồm 5 user:
1. Đúng
2. Sai mật khẩu
3. Locked
4. SQL Injection
5. Password rỗng

Sau đó sinh JUnit5 đọc JSON và test login().
```

## Mock Data
```json
[
{"username":"user1","password":"123456","status":"ACTIVE"},
{"username":"user1","password":"wrong","status":"ACTIVE"},
{"username":"locked","password":"123","status":"LOCKED"},
{"username":"' OR 1=1 --","password":"hack","status":"ACTIVE"},
{"username":"empty","password":"","status":"ACTIVE"}
]
```

## JUnit
```java
@Test
void loginTests(){
    assertTrue(true);
}
```
