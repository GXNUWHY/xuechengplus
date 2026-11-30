# 05 API 接口清单

## 约定

- 表中"服务内路径"是 Controller 注解路径；"经网关路径"按 `api-test` 与 Feign 调用推断，为服务前缀 + 服务内路径。
- 网关前缀由 Nacos `gateway-dev.yaml` 的路由与 StripPrefix 规则决定，源码中不可见；`api-test` 已验证的前缀包括 `/content`、`/search`、`/media`、`/auth`、`/checkcode`、`/learning`、`/system`。
- 响应除特别说明外，均为 `RestResponse<T>`（`code=0/-1`）或直接返回业务对象；异常由 `GlobalExceptionHandler` 统一处理。

---

## 1. content-api（前缀 `/content`，端口 63040）

### CourseBaseInfoController

| 服务内路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|
| `/course/list` | POST | 课程分页查询（`@PreAuthorize("hasAuthority('course_find_list')")` 标注，资源服务器当前 permitAll） | `PageParams` + `@RequestBody QueryCourseParamsDto` → `PageResult<CourseBase>` |
| `/course` | POST | 创建课程（companyId 硬编码 22L） | `@Validated(Inster) AddCourseDto` → `CourseBaseInfoDto` |
| `/coursetest` | POST | 教学测试接口 | `CourseTest` → `CourseTest` |
| `/course/{courseId}` | GET | 查询课程基本信息 + 营销 + 分类名 | `@PathVariable Long` → `CourseBaseInfoDto` |
| `/course` | PUT | 修改课程（companyId 硬编码 1232141425L） | `EditCourseDto` → `CourseBaseInfoDto` |

> `api-test/xc-content-api.http` 还出现 `DELETE /content/coursetest/101`，源码中未找到对应 Controller 方法。

### CourseCategoryController

| 路径 | 方法 | 功能 | 响应 |
|---|---|---|---|
| `/course-category/tree-nodes` | GET | 课程分类两级树（自连接 SQL） | `List<CourseCategoryTreeDto>` |

### CourseOpenController（类级 `/open`）

| 路径 | 方法 | 功能 | 响应 |
|---|---|---|---|
| `/open/course/whole/{courseId}` | GET | 公开查询课程预览（基本信息 + 计划树，**不读缓存**） | `CoursePreviewDto` |

### CoursePublishController

| 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|
| `/coursepreview/{courseId}` | GET | Freemarker 课程预览页 | → `ModelAndView("course_template")`，model key `model` |
| `/courseaudit/commit/{courseId}` | POST | 提交审核（`@ResponseBody`） | → void |
| `/coursepublish/{courseId}` | POST | 课程发布（`@ResponseBody`） | → void |
| `/r/coursepublish/{courseId}` | GET | 直查发布表（learning 服务 Feign 调用） | → `CoursePublish` |
| `/course/whole/{courseId}` | GET | 缓存版课程详情（Redis 300s + Redisson 锁） | → `CoursePreviewDto`（为空返回空 DTO） |

### TeachplanController

| 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|
| `/teachplan/{courseId}/tree-nodes` | GET | 教学计划两级树（含媒资） | → `List<TeachplanDto>` |
| `/teachplan` | POST | 新增/修改教学计划 | `SaveTeachplanDto` → void |
| `/teachplan/association/media` | POST | 二级计划绑定媒资 | `BindTeachplanMediaDto` → void |

### 教学/测试接口

| 类 | 路径 | 方法 | 功能 |
|---|---|---|---|
| `FreemarkerController` | `/testfreemarker` | GET | 模板示例，`ModelAndView("test")` |
| `RedissonTestController` | `/redisson/joinqueue` | GET | 入队 `RQueue("queue001")` |
| `RedissonTestController` | `/redisson/removequeue` | GET | 出队 |

---

## 2. search（前缀 `/search`，端口 63080）

| 类 | 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|---|
| `CourseIndexController` | `/index/course` | POST | 添加/更新 ES 索引；id 为空抛"课程id为空" | `CourseIndex` → `Boolean` |
| `CourseSearchController` | `/course/list` | GET | 课程搜索：multi_match + term 过滤 + 高亮 + 聚合 | `PageParams` + `SearchCourseParamDto` → `SearchPageResultDto<CourseIndex>` |

---

## 3. media-api（前缀 `/media`，端口 63050）

### MediaFilesController

| 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|
| `/files` | POST | 媒资分页列表 | `PageParams` + `QueryMediaParamsDto` → `PageResult<MediaFiles>`（**查询条件未生效**） |
| `/upload/coursefile` | POST(multipart) | 普通文件上传（课程图片/文件） | `filedata`、`folder`、`objectName` → `UploadFileResultDto` |
| `/preview/{mediaId}` | GET | 登录侧预览 | → `RestResponse<String>`（url） |

### BigFilesController（大文件分片）

| 路径 | 方法 | 功能 |
|---|---|---|
| `/upload/checkfile` | POST | 秒传检查：`fileMd5` → `RestResponse<Boolean>` |
| `/upload/checkchunk` | POST | 分块检查：`fileMd5`、`chunk` → `RestResponse<Boolean>` |
| `/upload/uploadchunk` | POST | 上传分块：`file`、`fileMd5`、`chunk` → `RestResponse` |
| `/upload/mergechunks` | POST | 合并分块并入库：`fileMd5`、`fileName`、`chunkTotal` → `RestResponse` |

### MediaOpenController（类级 `/open`）

| 路径 | 方法 | 功能 |
|---|---|---|
| `/open/preview/{mediaId}` | GET | 开放预览，learning 服务 Feign 调用；url 为空抛"视频还没有转码处理" → `RestResponse<String>` |

---

## 4. learning-api（前缀 `/learning`，端口 63020）

| 类 | 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|---|
| `MyCourseTablesController` | `/choosecourse/{courseId}` | POST | 添加选课（userId 取自 JWT） | → `XcChooseCourseDto` |
| `MyCourseTablesController` | `/choosecourse/learnstatus/{courseId}` | POST | 查询学习资格 | → `XcCourseTablesDto`（learnStatus 702001/2/3） |
| `MyCourseTablesController` | `/mycoursetable` | GET | 我的课程表分页（固定每页 4 条） | `MyCourseTableParams` → `PageResult<XcCourseTables>` |
| `MyLearningController` | `/open/learn/getvideo/{courseId}/{teachplanId}/{mediaId}` | GET | 获取视频播放地址 | → `RestResponse<String>` |

---

## 5. orders-api（前缀推断 `/orders`，支付二维码使用 `/api/orders`）

| 类 | 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|---|
| `OrderController` | `/generatepaycode` | POST | 创建订单 + 支付记录 + 二维码 | `AddOrderDto` → `PayRecordDto`（含 base64 qrcode） |
| `OrderController` | `/requestpay` | GET | 扫码后输出支付宝 WAP 支付表单 HTML | `payNo` → void（写 HttpServletResponse） |
| `OrderController` | `/receivenotify` | POST/ANY | 接收支付宝异步通知、验签、更新状态 | 支付宝回调参数 → 写 "success"/"fail" |
| `PayTestController` | `/alipaytest` | ANY | 支付测试表单（固定订单 0.1 元） | → void（HTML） |
| `PayTestController` | `/paynotify` | ANY | 回调测试，仅打印参数 | → void |

> 回调 notifyUrl 硬编码为 `http://tjxt-user-t.itheima.net/xuecheng/orders/receivenotify` / `.../paynotify`，迁移环境需改代码。

---

## 6. auth-service（前缀 `/auth`，端口 63070）

### OAuth2 标准端点（`AuthorizationServer`）

| 路径 | 方法 | 说明 |
|---|---|---|
| `/oauth/authorize` | GET | 授权码模式授权页（`client_id=c1&response_type=code&scope=all&redirect_uri=...`） |
| `/oauth/token` | POST | 取令牌；支持 `authorization_code`、`password`、`client_credentials`、`implicit`、`refresh_token`；客户端 `XcWebApp/XcWebApp` |
| `/oauth/check_token` | POST | 校验 JWT（permitAll） |
| `/oauth/token_key` | GET | 获取公钥（permitAll） |

密码模式示例：`POST /auth/oauth/token?client_id=XcWebApp&client_secret=XcWebApp&grant_type=password&username={"authType":"password","username":"itcast","password":"11111"}`

### 业务 Controller

| 类 | 路径 | 功能 | 响应 |
|---|---|---|---|
| `LoginController` | `/login-success` | 登录成功提示（formLogin 成功跳转目标） | String |
| `LoginController` | `/user/{id}` | 按 id 查用户（测试用） | `XcUser` |
| `LoginController` | `/r/r1` | 需 `p1` 权限的示例资源（`@PreAuthorize`） | String |
| `LoginController` | `/r/r2` | 需 `p2` 权限的示例资源 | String |
| `WxLoginController` | `/wxLogin` | 微信扫码回调：`code`、`state` → 查/建用户 → 重定向前端 sign.html | redirect |

---

## 7. checkcode（前缀 `/checkcode`，端口 63075）

| 路径 | 方法 | 功能 | 请求 → 响应 |
|---|---|---|---|
| `/pic` | POST | 生成图片验证码 | `CheckCodeParamsDto` → `CheckCodeResultDto{key, aliasing}` |
| `/verify` | POST | 校验验证码（一次性） | query `key`、`code` → `Boolean` |

---

## 8. system-service（前缀 `/system`，端口 63110）

| 路径 | 方法 | 功能 | 响应 |
|---|---|---|---|
| `/dictionary/all` | GET | 查询全部数据字典 | `List<Dictionary>` |
| `/dictionary/code/{code}` | GET | 按 code 查询字典 | `Dictionary` |

---

## 9. Feign 接口清单（服务间调用）

| 定义方 | 接口 | 目标服务与方法 | 降级 |
|---|---|---|---|
| content-service | `MediaServiceClient` | `media-api`：`POST /media/upload/coursefile`（multipart） | `MediaServiceClientFallbackFactory` → null |
| content-service | `SearchServiceClient` | `search`：`POST /search/index/course` | `SearchServiceClientFallbackFactory` → false |
| learning-service | `ContentServiceClient` | `content-api`：`GET /content/r/coursepublish/{courseId}` | `ContentServiceClientFallbackFactory` → null |
| learning-service | `MediaServiceClient` | `media-api`：`GET /media/open/preview/{mediaId}` | `MediaServiceClientFallbackFactory` → null |
| auth | `CheckCodeClient` | `checkcode`：`POST /checkcode/verify` | `CheckCodeClientFactory` → null（调用当前被注释） |

## 10. 非 HTTP 入口：XXL-JOB Handler

| 服务 | JobHandler 名 | 类 | 作用 |
|---|---|---|---|
| content | `CoursePublishJobHandler` | `CoursePublishTask#coursePublishJobHandler` | 课程发布后静态化 + ES 索引 |
| media | `videoJobHander` | `VideoTask#videoJobHander` | 视频 FFmpeg 转码 |
| orders | `NotifyPayResultJobHandler` | `PayNotifyTask#notifyPayResultJobHandler` | 支付结果通知投递 |
| media | `demoJobHandler` / `shardingJobHandler` | `SampleXxlJob` | 示例 |

## 11. 消息监听入口

| 服务 | 监听 | 类 | 作用 |
|---|---|---|---|
| learning | `paynotify_queue` | `ReceivePayNotifyService#receive` | 消费支付结果，更新选课状态并写入课程表 |
| orders | `paynotify_reply_queue` | `PayNotifyTask#receive` | 收到回执后归档 `mq_message` |
