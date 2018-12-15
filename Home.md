Api 设计参照规范：

[OpenAPI](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.2.md)

## 全局定义
- [Media Types](media_types)

## 关于时间
所以的时间为 ISO 8601 格式:

```ruby
# YYYY-MM-DDTHH:MM:SSZ
"2018-10-23T15:05:57.543+08:00"
```

## 分页
分页参数

* page: 第几页；
* per: 每页返回的资源数；