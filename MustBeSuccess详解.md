MustBeSuccess 参数是保证数据在传到Redis,Mongodb,RabbitMQ 等客户端封装包引擎里返回true为止的参数.
> 至于数据是否一定到达远程服务器，要由引擎决定。下面是各引擎的执行情况

* Redis: 确保到达Redis服务器
* Memcache： 确保到达Memcache服务器
* RabbitMQ: 确保到达RabbitMQ服务器，但不确保到达了队列。所以使用的时候一定要确保routingkey和队列名绑定成功
* ActiveMQ：不确保到达了ActiveMQ服务器
* Kafka： 确保到到达了kafka服务器
* Mongodb: 不确保到达了Mongodb服务器
* Http: 确认是 Http code 是 200
* Hprose：确保到了RPC服务

