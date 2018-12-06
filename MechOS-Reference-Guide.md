# MechOS API Reference Guide
## Class mechos
> **class mechos.Node(self, node_name, device_connection='tcp://127.0.0.101', node_connection_port="5558")**

Example Usage:

```python
talker_node = mechos.Node("talker")

pub = talker_node.create_publisher("chatter")
while(1):
    pub.publish("Hello World")
    time.sleep(0.01)
```
> \_\_init\_\_(self, node_name, device_connection='tcp://127.0.0.101', node_connection_port="5558")

```
Initialize a node and connect to the master mechoscore.

        Parameters:
            node_name: The name of the node
            device_connection: The tcp IP of the mechoscore to connect to.
                                Default is tcp://127.0.0.101
            node_connection_port: The socket port running in mechoscore to
                                    connect pair node with as a client. Default
                                    5558
        Returns:
            N/A
```
> create_publisher(self, topic, pub_port="5559")

```
Create a publisher from pub_context, and connect it to the mechoscore pub/sub handler to communicate using the topic name.

        Paramters:
            topic:A well-defined topic name to publish messages to
            pub_port: The port to connect the socket the publisher to
                        mechoscore. Default 5559
        Returns:
            N/A
```
> create_subscriber(self, topic, callback, timeout=.01, sub_port="5560")
```
Create a subscriber and connect it to mechoscore pub/sub handler to
        receiver data from a publisher using the same topic name.

        Parameters:
            topic: A well-defined topic name for subscriber to connect to
                    publisher of the same name.
            callback: A function to place the data received by the
                        subscriber. The first paramter of the callback
                        function is where the data will be passed.
            timeout: The time in seconds the poller will hold before
                    exiting if no messages are received. Keeps the direct
                    listening of messages from freezing up. Default .01 second
            sub_port: The port to connect the subscriber socket to mechoscore.
                        Default 5560
        Returns:
            N/A
```
> spinOnce(self, specific_subscriber = None, timeout=0.001)
```
Attempt to retrieve a message from each subscriber and pass message to
        respective callback. Currently this is a single thread.

        Parameters:
            specific_subscriber: If none, then spinOnce will listen for all
                                subsriber messages. Else, pass a subsriber object
                                to only look for message to that subscriber.
            timeout: Time to wait for polling messages before continuing. T
        Returns:
            N/A
```
## Class _Publisher
This publisher class is a nested class within mechos.Node(). _Publisher objects should only be created using the node object `create_publisher()` function. Each Publisher must be given a topic name and connect to the same device IP and publisher socket port that is running on mechoscore.

> **mechos.Node._Publisher(topic, pub_context, device_connection='tcp://127.0.0.101', pub_port='5559')**

You should not create _Publisher objects directly. Please create publishers through mechos.Node.create_publisher().

> \_\_init\_\_(self, topic, pub_context, device_connection='tcp://127.0.0.101', pub_port="5559")

```
            Initialize a publisher by connecting to the pub/sub handler running
            in the mechoscore.By default, publishers connect to
            tcp://127.0.0.101:5559. Note initialization of an object of this class
            should only be done by the node class through the create_publisher()
            function.

            Parameters:
                topic: A well-defined topic name to publish messages to
                pub_context: The zmq context to keep control of all the
                            publishers in the node.
                device_connection: The TCP IP address to connect to. Default is
                                    tcp://127.0.0.101
                pub_port: The tcp socket to connect the publisher socket to.
```

> publish(self, message)
```
            Publish message to topic. Message + topic are sent to mechoscore
            to be routed to subscribers.

            Parameters:
                message: A stream of utf-8 bytes (must be type bytes)

            Returns:
                True: Successful publish of message data
                False: If the type of message is not of type bytes, a type TypeError
                        is raised and a value of false is returned.
```

## Class _Subscriber
The _Subscriber class is a nested class within mechos.Node(). _Subscriber objects should only be created using the nodes object's `create_subscriber` function. Each _Subscriber object must be provided a topic name matching to some other _Publishers topic in your network. It also must have a callback function, where the first parameters passed will be the data the subscriber receives.Lastly it must have the same device IP and subscriber socket port as the one running in mechoscore.

> **mechos.Node._Subscriber(topic, callback, context, timeout=1, device_connection='tcp://127.0.0.101', sub_port="5560")**

Only create subscriber objects using the mechos.Node.create_subscriber function in the Node class.

> \_\_init\_\_(self, topic, callback, context, timeout=1, device_connection='tcp://127.0.0.101', sub_port="5560"

```
Initialize the parameters for a subscriber

Parameters:
    topic:  A well-defined topic name for subscriber to listen to
    callback: A function to place the data received by the subscriber. The first paramter of 
              the callback function is where the data will be passed.
    context: The zmq context for creating sockets
    timeout: The time in seconds the poller will hold before exiting if no messages are 
             received. Keeps the direct listening of messages from freezing up.
    device_connection: The tcp IP of the mechoscore to connect to. Default is 
                        tcp://127.0.0.101
    sub_port: The port to connect the subscriber topic to.
```

> _spinOnce(self)
```
Receive a single message into subscriber and pass message to the subscribers given callback.
Parameters:
    N/A
Returns:
   N/A
```