Unable to contact my own server at [http://host-ubuntu:37730/].
This usually means that the network is not configured properly.

A common cause is that the machine cannot ping itself.  Please check
for errors by running:

    ping host-ubuntu

For more tips, please see

    http://www.ros.org/wiki/ROS/NetworkSetup

The traceback for the exception was written to the log file



修改/etc/hosts ,必须要有

127.0.0.1	localhost
127.0.1.1	user

这两行。
