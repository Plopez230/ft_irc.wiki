# Step-by-Step Explanation
## Declare a Vector to Track Connections to Close:

```cpp
std::vector<pollfd> to_close;
```

- **to_close** is a vector of **pollfd** structures. It will be used to store the file descriptors that need to be closed.


## Call poll Function:


```cpp
if (poll(&(this->pollfds)[0], this->pollfds.size(), -1) == -1)
{
    throw std::runtime_error("poll failed");
}
```

- **poll** is called on the **pollfds** vector.
- **&(this->pollfds)[0]** gets a pointer to the first element of the vector.
- **this->pollfds.size()** gives the number of file descriptors to monitor.
- **-1** as the timeout means **poll** will wait indefinitely for an event.
- If **poll** returns **-1**, an error occurred, and a runtime error is thrown with the message "poll failed".

https://man7.org/linux/man-pages/man2/poll.2.html


## Iterate Over pollfds Vector:


```cpp
for (std::vector<pollfd>::iterator i = this->pollfds.begin();
     i < this->pollfds.end(); i++)
{
```

- This loop iterates over each **pollfd** structure in the **pollfds** vector.


## Check if revents is Zero:

```cpp
if (i->revents == 0)
{
    continue;
}
```

- **revents** is the field in the **pollfd** structure that indicates which events occurred.
- If **revents** is zero, it means no events occurred for this file descriptor, and the loop continues to the next iteration.


## Check for Error Conditions:

```cpp
if (i->revents & (POLLHUP | POLLERR | POLLNVAL))
{
    to_close.push_back(*i);
}
```

- If **revents** has any of the flags **POLLHUP** (hang up), **POLLERR** (error), or **POLLNVAL** (invalid request), the file descriptor is added to the **to_close** vector.


## Check for New Connection on Listening Socket:

```cpp
else if (i->fd == this->manager_fd)
{
    new_connection(*i);
}
```

- If the file descriptor is the listening socket (**manager_fd**), a new connection is accepted by calling **new_connection(*i)**.


## Handle Read and Write Events:

```cpp
else
{
    if (i->revents & POLLIN)
    {
        this->receive_message(*i, to_close);
    }

    if (i->revents & POLLOUT)
    {
        this->send_messages(*i, to_close);
    }
}
```

For other file descriptors:
- If **revents** has the **POLLIN** flag, indicating that data is available to read, **receive_message(\*i, to_close)** is called.
- If **revents** has the **POLLOUT** flag, indicating that the file descriptor is ready for writing, **send_messages(\*i, to_close)** is called.


## Close Connections Marked for Closing:

```cpp
for (std::vector<pollfd>::iterator i = to_close.begin();
     i < to_close.end(); i++)
{
    this->end_connection(*i);
}
```

- This loop iterates over each **pollfd** structure in the **to_close** vector and calls **end_connection(\*i)** to close the connections.


# Summary:
This code monitors multiple file descriptors for various events using the **poll** system call. It handles new connections, reads incoming data, sends outgoing data, and manages error conditions. File descriptors with errors or that need to be closed are tracked in a separate vector and closed after handling the events.