## valid callback URL. Received

### 报错信息大致如下

```console
[next-auth][error][INVALID_CALLBACK_URL_ERROR]https://next-auth.js.org/errors#invalid_callback_url_elInvalid callback URL. Received: http://localhost:12345http://localhost:9090/calendarvalid callback URL. Received: http://localhost:12345http://localhost:9090/calendar InvalidcallbackUrl: In?
at assertConfig(/app/server/node_modules/next-auth/core/lib/assert.js:62:12)at AuthHandler(/app/server/node_modules/next-auth,core/index.js:70:52)
/process/task_queues:95:5)at process.processTicksAndRejections(node:interna.nitro/nitro.mjs:5871:24)at async 0bject.handler(file:///app/server/chunksat async 0bject.handler(file:///app/server/chunksnitro/nitro.mjs:3124:19)at async Server.toNodeHandle(file:///app/server/chunks/nitro/nitro.mis:3395:7){code:'INVALID_CALLBACK URL ERROR
```

### 解决方案

尝试清除网站缓存，操作方法：打开 Cashbook网站 后，按`F12`，找到如下页面，点击`Clean site data`后，刷新网站，大多数该问题都能解决：

![Y _ZUE2P_$23JR 1@SZVEC9](https://github.com/user-attachments/assets/7b4e1307-0ece-4dd7-8e99-9be7ea4d3144)

