# Reliable UDP File Transfer using Python Asyncio

This project implements a **Reliable File Transfer Protocol** over **UDP** using Python's `asyncio`. It simulates TCP-like reliability features on top of the connectionless UDP protocol, ensuring data integrity, order, and completeness.

## 🚀 Key Features

* **Asynchronous I/O:** Built with `asyncio.DatagramProtocol` for non-blocking high performance.
* **Reliability Layer:** Implements a custom acknowledgment (ACK) system to ensure packet delivery.
* **Selective Repeat ARQ:** Efficiently handles packet loss by retransmitting *only* the missing chunks (using NACKs), rather than the entire window.
* **Flow Control:** Uses a Sliding Window mechanism (default size: 50) to optimize network throughput.
* **Three-Way Handshake:** Establishes a connection (`START` -> `ACK_START`) before transferring data.
* **Binary Support:** Uses Base64 encoding to safely transfer all file types (images, text, executables).

## 📂 Project Structure

```text
├── client.py          # Sender: Handles windowing, timers, and retransmissions
├── server.py          # Receiver: Handles buffering, reordering, and saving files
├── files/             # Source directory (Place files here to send)
└── README.md          # Documentation
⚙️ Configuration & Setup
Important: Before running, please update the file paths in the code to match your local machine.

Server Path (server.py):
Update OUTPUT_DIR to your desired download location:

Python
OUTPUT_DIR = Path(r'./files/received')
Client Path (client.py):
Update base_path to the folder containing the files you want to send:

Python
base_path = Path(r'./files')
🏃‍♂️ How to Run
1. Start the Server
The server listens on 127.0.0.1:9999 and waits for incoming connections.

Bash
python server.py
2. Start the Client
Run the client in a separate terminal.

Bash
python client.py
3. Send a File
Follow the on-screen prompt in the client terminal:

Plaintext
(Type 'exit' to quit)
Enter file name to send: image.png
The client will initiate a handshake.

The file will be transferred in chunks (default 512 bytes).

You will see logs indicating sent packets and received ACKs.

🧠 Protocol Details (Under the Hood)
Handshake: The client sends a START command with the filename. The server allocates a buffer and replies with ACK_START.

Data Transmission:

The client sends data in chunks using a Sliding Window.

Each chunk is sequence-numbered.

The client does not wait for an ACK for every single packet immediately (pipelining).

Error Handling:

Timeouts: If an ACK isn't received for a specific chunk, the client's timer expires, and it resends only that chunk.

NACKs: If the server detects a gap (e.g., received 1, 2, 4... missing 3), it requests the missing packet explicitly at the end.

Termination: The client sends END. The server verifies integrity. If successful, it saves the file and sends ACK_END.