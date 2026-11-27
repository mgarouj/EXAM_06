<div align="center">

# 🌐 Exam Rank 06 — mini_serv

**A non-blocking multi-client chat server in C, built with `select()`.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Topic](https://img.shields.io/badge/topic-networking%20%2F%20sockets-orange?style=for-the-badge)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)

</div>

---

## 📖 About

The final exam of the 42 common core. In a few hours you must write `mini_serv`: a TCP server that listens on `127.0.0.1` and lets connected clients chat with each other. No `#define`, no memory or fd leaks, and the server must **never block** on a lazy client.

## ✨ Features

- Listens on `127.0.0.1:<port>`, handling many clients with a single `select()` loop
- Gives each client an incremental ID (`0`, `1`, `2`, …)
- Broadcasts join and leave events:
  ```
  server: client 0 just arrived
  server: client 0 just left
  ```
- Forwards every message to all other clients, adding `client <id>: ` before **each line** (multi-line messages are split correctly)
- Fatal errors → `Fatal error` on stderr, exit status `1`
- No argument → `Wrong number of arguments`, exit status `1`

## 📂 Files

| File | Description |
|---|---|
| `mini_serv/mini_serv.c` | ✅ My solution |
| `mini_serv/main.c` | Starter code given in the exam |
| `mini_serv/exemple_serv.c` | Practice / reference version |
| `mini_serv/subject.en.txt` | The official subject |

## 🚀 Try it

```bash
cc -Wall -Wextra -Werror mini_serv/mini_serv.c -o mini_serv
./mini_serv 8080
```

In other terminals:

```bash
nc 127.0.0.1 8080
```

Type in one `nc` window and the message appears in all the others.

## 🧠 Key concepts

`socket` · `bind` · `listen` · `accept` · `select` + `fd_set` · `send` / `recv` · line buffering per client · clean disconnection handling

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
