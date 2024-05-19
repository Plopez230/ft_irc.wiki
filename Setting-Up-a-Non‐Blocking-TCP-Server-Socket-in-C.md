# Step-by-Step Explanation
## Setting up hints Structure for getaddrinfo:

```cpp
this->hints.ai_family = AF_INET;
this->hints.ai_socktype = SOCK_STREAM;
this->hints.ai_flags = AI_PASSIVE;
```

- **ai_family = AF_INET**: Specifies that the address family is IPv4.
- **ai_socktype = SOCK_STREAM**: Specifies a TCP socket.
- **ai_flags = AI_PASSIVE**: Indicates that the returned socket address structure is intended for use in a call to bind(). This is typically used for server sockets.


## Calling getaddrinfo:

```cpp
if (getaddrinfo(NULL, port, &this->hints, &this->res) < 0)
{
    throw std::runtime_error("getaddrinfo failed");
}
```

- **getaddrinfo** is called to get a list of address structures. NULL indicates that the address should be INADDR_ANY, meaning any local address.
- **port** is the service port number as a string.
- **this->hints** is a pointer to the addrinfo structure with hints for the desired type of socket.
- **this->res** is a pointer to a linked list of results.
- If getaddrinfo fails, it throws a runtime error.

https://man7.org/linux/man-pages/man3/getaddrinfo.3.html

## Creating a Socket:

```cpp
this->manager_fd = socket(this->res->ai_family, this->res->ai_socktype,
    this->res->ai_protocol);
if (this->manager_fd < 0)
{
    throw std::runtime_error("socket failed");
}
```

- A socket is created using the information from **this->res**.
- If the socket creation fails, it throws a runtime error.

https://man7.org/linux/man-pages/man2/socket.2.html

## Setting Socket Options:

```cpp
int optvalue = 1;
if (setsockopt(this->manager_fd, SOL_SOCKET, SO_REUSEADDR, &optvalue,
    sizeof(optvalue)) < 0)
{
    throw std::runtime_error("reuse address failed");
}
```

- **setsockopt** is called to set the **SO_REUSEADDR** option on the socket, which allows the socket to be bound to an address that is already in use.
- If setting this option fails, it throws a runtime error.

https://man7.org/linux/man-pages/man2/setsockopt.2.html

## Setting the Socket to Non-Blocking Mode:

```cpp
if (fcntl(this->manager_fd, F_SETFL, O_NONBLOCK) < 0)
{
    throw std::runtime_error("set nonblocking socket failed");
}
```

- **fcntl** is used to set the socket to non-blocking mode. This means that I/O operations on the socket will return immediately.
- If setting the socket to non-blocking mode fails, it throws a runtime error.

https://man7.org/linux/man-pages/man2/fcntl.2.html

## Binding the Socket:

```cpp
if (bind(this->manager_fd, this->res->ai_addr, this->res->ai_addrlen) < 0)
{
    throw std::runtime_error("bind socket failed");
}
```

- **bind** is called to bind the socket to the address and port specified in **this->res**.
- If binding fails, it throws a runtime error.

https://man7.org/linux/man-pages/man2/bind.2.html

## Listening for Connections:

```cpp
if (listen(this->manager_fd, MAX_CONNECTIONS) < 0)
{
    throw std::runtime_error("Unable to listen");
}
```

- **listen** is called to mark the socket as a passive socket that will be used to accept incoming connection requests.
- **MAX_CONNECTIONS** specifies the maximum number of connections that can be queued.
- If setting the socket to listen fails, it throws a runtime error.

https://man7.org/linux/man-pages/man2/listen.2.html

## Freeing the Address Info:

```cpp
freeaddrinfo(this->res);
```

- **freeaddrinfo** is called to free the memory allocated for the **addrinfo** structures.

https://man7.org/linux/man-pages/man3/getaddrinfo.3.html

# Summary

This code sets up a server socket using the following steps:

- Initializes hints for the desired socket properties.
- Resolves the local address and port using getaddrinfo.
- Creates a TCP socket.
- Sets socket options to reuse the address.
- Sets the socket to non-blocking mode.
- Binds the socket to the resolved address and port.
- Puts the socket into listening mode to accept incoming connections.
- Frees the address info memory.

If any step fails, it throws a runtime error with an appropriate message.
