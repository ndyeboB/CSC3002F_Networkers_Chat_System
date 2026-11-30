# Networkers Chat System

A Python-based desktop messaging application developed as part of the
**CSC3002F** project. Networkers provides private and group
communication, file sharing, online-user visibility, and typing
indicators through a client-server networking architecture.

> **Project type:** Collaborative university software development
> project\
> **Status:** Academic project

## Overview

Networkers is a desktop chat application built around a Python client
and server. The server coordinates connected users and group membership,
while clients provide the graphical chat interface and support direct
peer-to-peer communication.

The project demonstrates practical networking concepts, including TCP
and UDP sockets, concurrent client handling, background threads, and
message exchange between multiple clients.

## Features

The repository implements the following functionality:

-   **Username-based entry** -- users connect to the chat system with a
    username.
-   **Online-user listing** -- view users currently connected to the
    server.
-   **Private messaging** -- establish direct peer-to-peer chat sessions
    between users.
-   **Group creation** -- create a group and specify its members.
-   **Join and leave groups** -- manage group membership.
-   **Group messaging** -- send text messages to members of a group.
-   **File sharing** -- send files in private chats and to group
    members.
-   **Typing indicators** -- notify other users when someone is typing.
-   **Concurrent connections** -- use background threads to handle
    network activity without blocking the graphical interface.
-   **Connection and exit handling** -- handle user disconnections and
    update server-side online-user and group state.



## Technology Stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Python 3                            Application programming language

  Tkinter / ttk                       Desktop graphical user interface

  TCP sockets                         Client-server communication and
                                      direct peer connections

  UDP sockets                         Typing-indicator notifications

  `threading`                         Concurrent network listeners and
                                      background tasks

  `socket`                            Network communication

  `queue`                             Passing incoming messages safely to
                                      the interface

  Python standard library             File selection, file handling and
                                      other application utilities
  -----------------------------------------------------------------------

The implementation uses Python's standard library; no third-party
package installation is indicated by the two main source files.

## Architecture

The project has two main components:

### Server --- `CHAT_SERVER.py`

The server listens for client connections and coordinates shared chat
state. Its responsibilities include:

-   Tracking connected users and their connection details.
-   Maintaining group membership.
-   Processing requests to list users and create, join or leave groups.
-   Forwarding group messages and group file payloads.
-   Relaying typing-indicator events over UDP.
-   Cleaning up user and group state when a client disconnects.

### Client --- `client.py`

The client provides the graphical interface and communication
functionality. Its responsibilities include:

-   Collecting a username and connecting to the server.
-   Displaying the main chat interface and online users.
-   Sending and receiving messages.
-   Establishing direct peer-to-peer chat connections.
-   Supporting group messaging and file sharing.
-   Displaying typing indicators.
-   Running network listeners in background threads.

## Getting Started

### Prerequisites

-   Python 3
-   A computer that can run Tkinter
-   Network access between the server and client machines

Tkinter is included with many standard Python installations. On some
Linux distributions, it may need to be installed separately through the
operating system's package manager.

### Setup

1.  Clone the repository:

    ``` bash
    git clone https://github.com/ndyeboB/CSC3002F_Networkers_Chat_System.git
    cd CSC3002F_Networkers_Chat_System
    ```

2.  Open `CHAT_SERVER.py` and `client.py`.

3.  Configure the host and port settings so that the client points to
    the machine running the server. The client source currently uses
    `127.0.0.1`, which is suitable when the server and client run on the
    same machine. For clients on other machines, use the server
    machine's reachable IP address.

4.  Start the server:

    ``` bash
    python CHAT_SERVER.py
    ```

5.  In a separate terminal, start a client:

    ``` bash
    python client.py
    ```

6.  Start additional client instances to test communication between
    users.

### Networking notes

-   The source defines TCP port `1234` and UDP port `1235`.
-   The server binds to `0.0.0.0` to listen on available network
    interfaces.
-   For connections across different machines, ensure the configured
    host is reachable and that the relevant ports are permitted by the
    firewall.
-   Direct peer-to-peer connections may also require network/firewall
    configuration.

> **Important:** This project is an academic demonstration, not a
> production-ready secure messaging service. Do not use it to transmit
> confidential information. Requires improvement in authentication,
> encryption, input validation, file-transfer handling and network
> security before any real-world deployment.

## My Contributions

This was a collaborative project. Add a concise, accurate summary of the
work you personally completed.


## Contributors

This project was developed collaboratively as part of the CSC3002F
Computer Science course.

Contributions were made by the project team through collaborative
system design, development, testing and implementation.

## Repository

[View Networkers Chat System on
GitHub](https://github.com/ndyeboB/CSC3002F_Networkers_Chat_System)
