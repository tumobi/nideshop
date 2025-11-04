# NideShop API 接口文档 / API Documentation

## 基础信息 / Basic Information

**Base URL:** `http://your-domain.com/api`  
**数据格式 / Data Format:** JSON  
**字符编码 / Encoding:** UTF-8

## 通用响应格式 / Common Response Format

### 成功响应 / Success Response
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {}
}
```

### 错误响应 / Error Response
```json
{
  "errno": 错误码,
  "errmsg": "错误信息"
}
```

---

## 1. 认证接口 / Authentication APIs

### 1.1 微信登录 / WeChat Login
**接口地址 / Endpoint:** `POST /auth/loginByWeixin`

**请求参数 / Request Parameters:**
```json
{
  "code": "微信登录code",
  "userInfo": {
    "nickName": "用户昵称",
    "avatarUrl": "头像URL",
    "gender": 1,
    "openId": "微信openId"
  }
}
```

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "token": "用户token",
    "userInfo": {
      "id": 1,
      "username": "微信用户123456",
      "nickname": "张三",
      "gender": 1,
      "avatar": "https://...",
      "birthday": "1990-01-01"
    }
  }
}
```

### 1.2 退出登录 / Logout
**接口地址 / Endpoint:** `POST /auth/logout`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

---

## 2. 首页接口 / Home APIs

### 2.1 获取首页数据 / Get Home Data
**接口地址 / Endpoint:** `GET /index/index`

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "banner": [],
    "channel": [],
    "newGoodsList": [],
    "hotGoodsList": [],
    "topicList": [],
    "brandList": [],
    "floorGoodsList": []
  }
}
```

---

## 3. 商品接口 / Goods APIs

### 3.1 获取商品列表 / Get Goods List
**接口地址 / Endpoint:** `GET /goods/list`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| categoryId | Number | 否 | 分类ID |
| brandId | Number | 否 | 品牌ID |
| keyword | String | 否 | 搜索关键词 |
| isNew | Number | 否 | 是否新品 (1:是) |
| isHot | Number | 否 | 是否热销 (1:是) |
| page | Number | 否 | 页码，默认1 |
| size | Number | 否 | 每页数量，默认10 |
| sort | String | 否 | 排序字段 (id/retail_price/name) |
| order | String | 否 | 排序方式 (asc/desc) |

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "count": 100,
    "totalPages": 10,
    "pageSize": 10,
    "currentPage": 1,
    "data": [
      {
        "id": 1,
        "name": "商品名称",
        "list_pic_url": "https://...",
        "retail_price": 99.00
      }
    ],
    "filterCategory": []
  }
}
```

### 3.2 获取商品详情 / Get Goods Detail
**接口地址 / Endpoint:** `GET /goods/detail`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 商品ID |

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "info": {
      "id": 1,
      "name": "商品名称",
      "list_pic_url": "https://...",
      "retail_price": 99.00,
      "goods_desc": "商品描述",
      "is_on_sale": 1
    },
    "gallery": [],
    "attribute": [],
    "userHasCollect": 0,
    "issue": [],
    "comment": {
      "count": 10,
      "data": {}
    },
    "brand": {},
    "specificationList": [],
    "productList": []
  }
}
```

### 3.3 获取商品SKU信息 / Get Goods SKU
**接口地址 / Endpoint:** `GET /goods/sku`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 商品ID |

### 3.4 新品首发 / New Goods
**接口地址 / Endpoint:** `GET /goods/new`

### 3.5 人气推荐 / Hot Goods
**接口地址 / Endpoint:** `GET /goods/hot`

### 3.6 相关商品 / Related Goods
**接口地址 / Endpoint:** `GET /goods/related`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 商品ID |

### 3.7 商品总数 / Goods Count
**接口地址 / Endpoint:** `GET /goods/count`

---

## 4. 分类接口 / Category APIs

### 4.1 获取分类数据 / Get Category Data
**接口地址 / Endpoint:** `GET /catalog/index`

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "categoryList": [],
    "currentCategory": {}
  }
}
```

### 4.2 获取当前分类数据 / Get Current Category
**接口地址 / Endpoint:** `GET /catalog/current`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 分类ID |

---

## 5. 购物车接口 / Cart APIs

### 5.1 获取购物车信息 / Get Cart Info
**接口地址 / Endpoint:** `GET /cart/index`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "cartList": [
      {
        "id": 1,
        "goods_id": 1,
        "goods_name": "商品名称",
        "list_pic_url": "https://...",
        "number": 1,
        "retail_price": 99.00,
        "checked": 1
      }
    ],
    "cartTotal": {
      "goodsCount": 1,
      "goodsAmount": 99.00,
      "checkedGoodsCount": 1,
      "checkedGoodsAmount": 99.00
    }
  }
}
```

### 5.2 添加商品到购物车 / Add to Cart
**接口地址 / Endpoint:** `POST /cart/add`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**请求参数 / Request Parameters:**
```json
{
  "goodsId": 1,
  "productId": 1,
  "number": 1
}
```

### 5.3 更新购物车商品 / Update Cart
**接口地址 / Endpoint:** `POST /cart/update`

**请求参数 / Request Parameters:**
```json
{
  "productId": 1,
  "number": 2,
  "id": 1
}
```

### 5.4 删除购物车商品 / Delete from Cart
**接口地址 / Endpoint:** `POST /cart/delete`

**请求参数 / Request Parameters:**
```json
{
  "productIds": [1, 2, 3]
}
```

### 5.5 选中/取消选中商品 / Check/Uncheck Cart Item
**接口地址 / Endpoint:** `POST /cart/checked`

**请求参数 / Request Parameters:**
```json
{
  "productIds": [1, 2],
  "isChecked": 1
}
```

### 5.6 获取购物车商品数量 / Get Cart Goods Count
**接口地址 / Endpoint:** `GET /cart/goodscount`

### 5.7 下单前信息确认 / Checkout
**接口地址 / Endpoint:** `GET /cart/checkout`

---

## 6. 订单接口 / Order APIs

### 6.1 提交订单 / Submit Order
**接口地址 / Endpoint:** `POST /order/submit`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**请求参数 / Request Parameters:**
```json
{
  "addressId": 1,
  "couponId": 0,
  "message": "订单备注",
  "freightPrice": 0
}
```

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "orderInfo": {
      "id": 1,
      "order_sn": "20231104123456",
      "actual_price": 99.00
    }
  }
}
```

### 6.2 获取订单列表 / Get Order List
**接口地址 / Endpoint:** `GET /order/list`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| showType | Number | 否 | 订单类型 (0:全部, 1:待付款, 2:待发货, 3:待收货, 4:待评价) |
| page | Number | 否 | 页码 |
| size | Number | 否 | 每页数量 |

### 6.3 获取订单详情 / Get Order Detail
**接口地址 / Endpoint:** `GET /order/detail`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | Number | 是 | 订单ID |

### 6.4 取消订单 / Cancel Order
**接口地址 / Endpoint:** `POST /order/cancel`

**请求参数 / Request Parameters:**
```json
{
  "orderId": 1
}
```

### 6.5 删除订单 / Delete Order
**接口地址 / Endpoint:** `POST /order/delete`

**请求参数 / Request Parameters:**
```json
{
  "orderId": 1
}
```

### 6.6 确认收货 / Confirm Receipt
**接口地址 / Endpoint:** `POST /order/confirm`

**请求参数 / Request Parameters:**
```json
{
  "orderId": 1
}
```

---

## 7. 收货地址接口 / Address APIs

### 7.1 获取地址列表 / Get Address List
**接口地址 / Endpoint:** `GET /address/list`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

### 7.2 获取地址详情 / Get Address Detail
**接口地址 / Endpoint:** `GET /address/detail`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 地址ID |

### 7.3 保存地址 / Save Address
**接口地址 / Endpoint:** `POST /address/save`

**请求参数 / Request Parameters:**
```json
{
  "id": 0,
  "name": "收货人姓名",
  "mobile": "13800138000",
  "province_id": 1,
  "city_id": 2,
  "district_id": 3,
  "address": "详细地址",
  "is_default": 1
}
```

### 7.4 删除地址 / Delete Address
**接口地址 / Endpoint:** `POST /address/delete`

**请求参数 / Request Parameters:**
```json
{
  "id": 1
}
```

---

## 8. 收藏接口 / Collect APIs

### 8.1 获取收藏列表 / Get Collect List
**接口地址 / Endpoint:** `GET /collect/list`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| typeId | Number | 是 | 类型 (0:商品, 1:专题) |

### 8.2 添加或取消收藏 / Add or Delete Collect
**接口地址 / Endpoint:** `POST /collect/addordelete`

**请求参数 / Request Parameters:**
```json
{
  "typeId": 0,
  "valueId": 1
}
```

---

## 9. 评论接口 / Comment APIs

### 9.1 获取评论列表 / Get Comment List
**接口地址 / Endpoint:** `GET /comment/list`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| valueId | Number | 是 | 商品ID |
| typeId | Number | 是 | 类型 (0:商品) |
| page | Number | 否 | 页码 |
| size | Number | 否 | 每页数量 |

### 9.2 获取评论总数 / Get Comment Count
**接口地址 / Endpoint:** `GET /comment/count`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| valueId | Number | 是 | 商品ID |
| typeId | Number | 是 | 类型 (0:商品) |

### 9.3 发表评论 / Post Comment
**接口地址 / Endpoint:** `POST /comment/post`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**请求参数 / Request Parameters:**
```json
{
  "typeId": 0,
  "valueId": 1,
  "content": "评论内容",
  "star": 5,
  "hasPicture": 0
}
```

---

## 10. 足迹接口 / Footprint APIs

### 10.1 获取足迹列表 / Get Footprint List
**接口地址 / Endpoint:** `GET /footprint/list`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Number | 否 | 页码 |
| size | Number | 否 | 每页数量 |

### 10.2 删除足迹 / Delete Footprint
**接口地址 / Endpoint:** `POST /footprint/delete`

**请求参数 / Request Parameters:**
```json
{
  "footprintId": 1
}
```

---

## 11. 搜索接口 / Search APIs

### 11.1 搜索页面数据 / Search Index
**接口地址 / Endpoint:** `GET /search/index`

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "defaultKeyword": {
      "keyword": "默认搜索关键词",
      "is_hot": 1
    },
    "historyKeywordList": [],
    "hotKeywordList": []
  }
}
```

### 11.2 搜索帮助 / Search Helper
**接口地址 / Endpoint:** `GET /search/helper`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | String | 是 | 搜索关键词 |

### 11.3 清空搜索历史 / Clear History
**接口地址 / Endpoint:** `POST /search/clearhistory`

---

## 12. 专题接口 / Topic APIs

### 12.1 获取专题列表 / Get Topic List
**接口地址 / Endpoint:** `GET /topic/list`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Number | 否 | 页码 |
| size | Number | 否 | 每页数量 |

### 12.2 获取专题详情 / Get Topic Detail
**接口地址 / Endpoint:** `GET /topic/detail`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 专题ID |

---

## 13. 品牌接口 / Brand APIs

### 13.1 获取品牌列表 / Get Brand List
**接口地址 / Endpoint:** `GET /brand/list`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | Number | 否 | 页码 |
| size | Number | 否 | 每页数量 |

### 13.2 获取品牌详情 / Get Brand Detail
**接口地址 / Endpoint:** `GET /brand/detail`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Number | 是 | 品牌ID |

---

## 14. 支付接口 / Payment APIs

### 14.1 获取支付信息 / Get Payment Info
**接口地址 / Endpoint:** `POST /pay/prepay`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

**请求参数 / Request Parameters:**
```json
{
  "orderId": 1
}
```

**响应示例 / Response Example:**
```json
{
  "errno": 0,
  "errmsg": "成功",
  "data": {
    "appId": "wx...",
    "timeStamp": "1699000000",
    "nonceStr": "...",
    "package": "prepay_id=...",
    "signType": "MD5",
    "paySign": "..."
  }
}
```

### 14.2 支付回调通知 / Payment Notify
**接口地址 / Endpoint:** `POST /pay/notify`

---

## 15. 地区接口 / Region APIs

### 15.1 获取地区列表 / Get Region List
**接口地址 / Endpoint:** `GET /region/list`

**请求参数 / Query Parameters:**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| parentId | Number | 否 | 父级ID，默认0 |

---

## 16. 用户接口 / User APIs

### 16.1 获取用户信息 / Get User Info
**接口地址 / Endpoint:** `GET /user/index`

**请求头 / Headers:**
```
X-Nideshop-Token: {token}
```

---

## 错误码说明 / Error Codes

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 400 | 客户端参数错误 |
| 401 | 未授权 |
| 403 | 禁止访问 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |
| 501 | 数据库错误 |
| 502 | 网络错误 |
| 700 | token失效 |
| 701 | token不存在 |

---

## 注意事项 / Notes

1. 所有需要登录的接口都需要在请求头中携带 `X-Nideshop-Token`
2. 分页参数 `page` 从 1 开始
3. 所有价格单位为元（人民币）
4. 时间戳为Unix时间戳（秒）
5. 图片URL为完整的HTTP/HTTPS地址

---

## 联系方式 / Contact

如有问题，请通过以下方式联系：
- GitHub Issues: https://github.com/tumobi/nideshop/issues
- 项目地址: https://github.com/tumobi/nideshop

---

**文档版本 / Document Version:** 1.0.0  
**最后更新 / Last Updated:** 2024-11-04
