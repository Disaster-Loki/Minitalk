*This project has been created as part of the 42 curriculum by sde-carv.*

# Minitalk

## Description

**Minitalk** is an inter-process communication (IPC) project in the 42 curriculum. Its objective is to build a small client-server data exchange program in C using exclusively UNIX signals (`SIGUSR1` and `SIGUSR2`). The server starts and displays its PID, and the client transmits a string message bit by bit to that PID.

### Key Features

- **Bit-by-Bit Signal Protocol**: Encodes each character (8 bits) into `SIGUSR1` and `SIGUSR2` signals using `sigaction` with `SA_SIGINFO`.
- **Standalone Client & Server**:
  - `server` prints its PID on startup and reconstructs incoming characters in real time.
  - `client` validates the server PID and sends the provided message string.
- **Bonus Implementation (`server_bonus` / `client_bonus`)**:
  - Bidirectional acknowledgment signals sent back from the server to the client for each bit/character received.
  - Supports multi-byte Unicode characters cleanly.

## Signal Protocol & Demonstration

![Minitalk Signal Demo](./docs/minitalk_demo.png)

```mermaid
sequenceDiagram
    participant Client as client / client_bonus
    participant Server as server / server_bonus

    Note over Server: Startup -> Prints Server PID
    loop For each character (8 bits, MSB to LSB)
        alt Bit == 1
            Client->>Server: kill(pid, SIGUSR1)
        else Bit == 0
            Client->>Server: kill(pid, SIGUSR2)
        end
        Note over Server: Shift & accumulate bit into byte buffer
        opt Bonus Mode
            Server-->>Client: ACK Signal (SIGUSR1)
        end
    end
    Note over Server: Print reconstructed byte when 8 bits arrive
```

## Instructions

### Prerequisites

- A POSIX-compliant OS (Linux or macOS)
- `cc` (GCC or Clang)
- `make` (`GNU Make`)

### Compilation

1. Clone the repository and enter the directory:
   ```bash
   git clone https://github.com/Disaster-Loki/Minitalk.git
   cd Minitalk
   ```

2. Build mandatory binaries (`server` and `client`):
   ```bash
   make
   ```

3. Build bonus binaries (`server_bonus` and `client_bonus`):
   ```bash
   make bonus
   ```

4. Clean build artifacts:
   ```bash
   make clean
   make fclean
   make re
   ```

### Execution

1. Start the server in one terminal and note the printed PID:
   ```bash
   ./server
   ```
   *(Or `./server_bonus` for the bonus version.)*

2. In a second terminal, send a message using the client with the server's PID:
   ```bash
   ./client <SERVER_PID> "Hello from Minitalk!"
   ```
   *(Or `./client_bonus <SERVER_PID> "Olá 42 🚀"` for Unicode + acknowledgment.)*

## Project Structure

- `server.c`, `client.c`, `ft_check.c`, `ft_utils.c`, `minitalk.h` — Mandatory client/server implementation.
- `server_bonus.c`, `client_bonus.c`, `ft_check_bonus.c`, `ft_utils_bonus.c`, `minitalk_bonus.h` — Bonus implementation with signal acknowledgments.
- `docs/` — Split-terminal demonstration image.
- `Makefile` — Builds `server`, `client`, `server_bonus`, and `client_bonus`.

## Resources

- [Linux `sigaction(2)` Manual Page](https://man7.org/linux/man-pages/man2/sigaction.2.html)
- [Linux `signal(7)` Overview](https://man7.org/linux/man-pages/man7/signal.7.html)
- [Bitwise Operators in C — Wikipedia](https://en.wikipedia.org/wiki/Bitwise_operations_in_C)

### AI Usage

AI tools were used occasionally to troubleshoot signal synchronization and `sigaction` handler behavior, as well as to draft this `README.md` and visual diagram. All C source code was developed and tested by the author.
