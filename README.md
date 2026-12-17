# Rabbitmq-Part1
### What is the difference between a producer, a queue and a consumer? 
The producer sends messages to RabbitMQ (endpoint), the queue stores them in RabbitMQ and the consumer takes them out and processes them (worker).
### When the worker was stopped, why did the Ready count increase? 
There was no worker available to process them so messages were stuck waiting in the queue.
### What changed in RabbitMQ Management while the worker was processing a message? 
The unacknowledged count increased by 1 in the processing and the ready count decreased by 1.
### What does HTTP 202 Accepted tell the client, and what does it not guarantee? 
It means the order was received and queued but that does not mean the order was processed yet.
### Why is await useful when a FastAPI endpoint communicates with RabbitMQ? 
While waiting for RabbitMQ, await lets FastAPI handle other requests.
### What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time? 
Let the worker receive 2 messages but it would not process them at the same time.
### With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show? 
Consumers was 2 messages and Unacked went up to 2 processed messages. 
### What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice? 
The stopped worker never sent an ACK, so RabbitMQ requeued the message and the other worker processed it. Because both would cause duplicate delivery issues.

### In your own words, what does an event loop do while an async function is awaiting a network operation?
It pauses that function and runs other tasks. When the response comes back, the function continues.

# Rabbitmq-Part 2

### Audit Subscriber
order.# matches order.created.online, but order.* doesn't.
lab8.audit is also bound to payment.#, and lab8.orders isn't.

### 1. Two consumers sharing one queue vs two queues on a fanout exchange
Consumers on one queue share the message and then with two queues, each gets its own copy.

### 2. What happened when Analytics was stopped?
It's Ready count increased, and Notification kept working.

### 3. order.* vs order.#
* matches exactly one word and # matches zero or more. order.created.online matches order.# but not order.*.

### 4. Why did event_listener.py work for different queues?
The queue name is passed, so the code will remain the same.

### 5. What is a poison message, and why does dead lettering need a configured route?
It is a message that keeps failing when its being processed. RabbitMQ doesn't create a dead-letter queue automatically, so the route has to be made.
