# Final Web



## Result

Final Web 使用`Result`对象统一包装`@RestController`方法返回的数据，因此，业务开发仅需要返回数据实体，而不需要再包装业务数据。

```java
@RestController
public class HelloController{
    @GetMapping("/hello")
    public String hello(){
        return "hello final!";
    }
}
```

```json
{
  "status": 0,
  "description": "success",
  "code": "0",
  "message": "success",
  "data": "hello final!",
  "trace": "7aba435f-69d2-4c44-a944-315107623a92",
  "timestamp": 1605063263491,
  "duration": 0.063,
  "address": "127.0.0.1:80",
  "locale": "en",
  "timeZone": "Asia/Shanghai",
  "success": true
}

```

当`@RestController`返回`Page`对象时：

```json
{
  "status": 0,
  "description": "success",
  "code": "0",
  "message": "success",
  "data": [
    {}
  ],
  "pagination": {
    "page": 1,
    "size": 1,
    "pages": 1,
    "total": 1,
    "firstPage": true,
    "lastPage": 1
  },
  "trace": "7aba435f-69d2-4c44-a944-315107623a92",
  "timestamp": 1605063263491,
  "duration": 0.063,
  "address": "127.0.0.1:80",
  "locale": "en",
  "timeZone": "Asia/Shanghai",
  "success": true
}

```

> **Page**为Mybatis分页插件`PageHelper`包中的对象。