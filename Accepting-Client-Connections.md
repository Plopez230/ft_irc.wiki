# Step-by-Step Explanation
## Declare sockaddr_in Structure:

```cpp
sockaddr_in client_sockaddr;
```

- **sockaddr_in** is a structure used to specify an endpoint address for the socket, specifically for IPv4 addresses.


## Declare and Initialize socklen_t Variable:

```cpp
socklen_t addr_size = sizeof(sockaddr_in);
```

- **socklen_t** is a type used for the size of socket-related parameters. Here, **addr_size** is initialized to the size of the **sockaddr_in** structure.


## Accept a New Connection:

```cpp
int client_socket = accept(pfd.fd, (sockaddr *)&client_sockaddr, &addr_size);

if (client_socket < 0)
{
    throw std::runtime_error("Unable to accept connection");
}
```

- The **accept** function is called to accept a new incoming connection on the socket **pfd.fd**.
- **pfd.fd** is the file descriptor of the listening socket.
- The address of the connecting entity will be stored in **client_sockaddr**, and **addr_size** will be updated to the actual size of the address.
- **accept** returns a new socket file descriptor (**client_socket**) for the accepted connection. If **accept** fails, it returns **-1**. A runtime error is thrown with the message "Unable to accept connection".


## Set Non-Blocking Mode:

```cpp
if (fcntl(client_socket, F_SETFL, O_NONBLOCK) < 0)
{
    throw std::runtime_error("Unable to set nonblocking socket");
}
```

- **fcntl** is used to manipulate the file descriptor **client_socket**.
- **F_SETFL** is the command to set file status flags, and **O_NONBLOCK** is the flag to make the socket non-blocking.
- If **fcntl** returns **-1**, it indicates an error occurred while setting the non-blocking mode. A runtime error is thrown with the message "Unable to set nonblocking socket".


## Create pollfd Structure:

```cpp
pollfd new_pollfd = {client_socket, POLLIN | POLLOUT, 0};
```

- A **pollfd** structure is created for the newly accepted client socket.
- **client_socket** is the file descriptor.
- **POLLIN | POLLOUT** indicates interest in both reading (**POLLIN**) and writing (**POLLOUT**) events.
- The **revents** field is set to **0** initially.


## Add pollfd to the pollfds Vector:

```cpp
this->pollfds.push_back(new_pollfd);
```

- The new **pollfd** structure is added to the **pollfds** vector. This allows the program to monitor the new client socket for events using the **poll** system call.

# Summary:
This code accepts a new incoming connection on a listening socket, sets the accepted socket to non-blocking mode, and adds it to a list of file descriptors to be monitored for read and write events using the **poll** system call.