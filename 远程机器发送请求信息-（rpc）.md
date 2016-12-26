在前面的第二部分内容中，我们学习如何用 **work queues** 分发消息任务给多个工作者。

但是如果我们需要运行一个功能在远程计算机，并且要得到结果，有如何操作？好了，这将会是一个不同的方式，利用这种模式大家将会知道如何用远程机器发送请求信息，并得到回复，或者我们可以称它为rpc.

在这章课程中，我们将会用rabbitMQ建立一个rpc系统：客户端和远程的rpc服务。 然而我们并不知道会分发多少任务用于消费，所以我们来创建一个仿造rpc的服务来返回一些斐波那契数列(:一种整数数列)。

***1.客户端接口***

为了解释rpc服务是如何被运用的，我们来创建一个简单的客户端类，它将会调用一个call方法，call：发送一个rpc的请求并且阻塞直到应答被接收：

```
FibonacciRpcClient fibonacciRpc = new FibonacciRpcClient(）;
String result = fibonacciRpc.call("4");
System.out.println(" fib(4) is " + result);
```

***2.回调队列***

一般情况下，在rabbitMQ的基础上用rpc是容易的。客户端发送请求信息，服务端回应一个响应信息。为了确保能收到响应信息，我们需要发送
'callback:回调' 队列的请求。 我们可以用默认的队列(:在客户端是唯一的)。让我们试试吧。

```
callbackQueueName = channel.queueDeclare().getQueue();
BasicProperties props = new BasicProperties.Builder().replyTo(callbackQueueName).build();
channel.basicPublish("","rpc_queue",props, message.getBytes());
// ...then code to read a response message from the callback_queue...
```
我们需要引入新的一个包：
```
import com.rabbitmq.client.AMQP.BasicProperties;
```

***相关联标识***

上述方法中，我们建议为每个rpc请求创建一个回调队列，这种方式是非常效率低的，不过幸运的是这里有更好的方式-创建一个回调为每个客户端。

但是这样带来一个新的问题， 我们接收到的响应不知道是属于哪个队列请求的响应。这时需要 **correlationId** 属性。我们可以为每个请求设定唯一的值。通过这个属性，我们可以判断回调队列里收到的信息是属于哪个请求的响应。如果我们看到一个不知道的 **correlationId**, 我们可以很安全的丢弃这条信息-因为它不属于我们的请求。

你或许会问，为什么我们要忽略回调队列里不知道的信息，而不是失败的错误呢？ 
