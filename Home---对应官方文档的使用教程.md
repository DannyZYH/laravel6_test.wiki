该教程环境基于laradock环境

# 基础功能
## 路由
## 中间件
## CSRF保护
## 控制器
## 请求
## 响应
## 视图
## Blade模版
## 生成URL
## 会话
## 表单验证
## 错误处理
## 日志
# 综合话题
## artisan命令行
## 广播系统
## 缓存系统
## 集合
## 事件系统
## 文件存储
## 辅助函数
## 邮件发送
## 消息通知
## 扩展包开发
## 队列
### 基本使用--redis驱动
文档地址：https://learnku.com/docs/laravel/8.5/queues/10395

queue.php 配置文件，默认sync，即同步，需要改为redis

.env 的  **QUEUE_CONNECTION** 需要改为reids

使用流程：

生成任务类

`php artisan make:job ProcessPodcast`

会在job文件夹下生成ProcessPodcast.php，在handle内处理逻辑

写完后在laravel目录下运行队列处理器：

`php artisan queue:work`

### 队列运行--demon（基于supervisor）
到supervisor的配置文件里写`php artisan queue:work` 命令，然后重启supervisor就可以运行，队列挂了会自动重启

### 队列使用--基于rabbitmq


### 队列监控（挖坑，未填）

## 任务调度

# 安全相关

# 数据库

# ORM

# 测试相关

# 官方扩展包