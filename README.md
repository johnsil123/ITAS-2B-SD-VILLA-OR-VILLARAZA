# 🔷 Kollab – Collaborative Learning Network

**ITAS1 Final Project · Network Programming · Java LAN Chat Application**

**Tagline:** Connect. Collaborate. Learn.

## 1\. Project overview

Kollab is a Java (Swing) client/server collaboration application for classmates gathering to study, share questions, and collaborate
over a local network. Besides normal group chat it adds a **shared question queue** and **live group polls**.

|||
|-|-|
|Course / Section|ITAS1 – `<BSIT-2B-SD>`|
|Member 1|`<VILLA-OR>` – GitHub: `<@mykaandreavillaor-cmyk>`|
|Member 2|`<VILLARAZA>` – GitHub: `<@johnsil123>`|
|Brand name|Kollab|

## 2\. Concept proposal \& approval

* **Audience:** classmates reviewing for a quiz or exam in the same room / Wi-Fi.
* **Problem:** in an ordinary chat, questions get buried under other messages and nobody knows which
question matters most; group decisions ("when do we meet?") become scrolling arguments.
* **Original feature 1 – Shared Question Queue:** anyone adds a question; everyone can upvote; the queue
re-sorts for all clients (most votes first); anyone can mark a question answered (moves to the bottom).
One upvote per person per question; asking counts as the first vote.
* **Original feature 2 – Group Poll with live results:** anyone starts a poll (2–6 options); every client
sees live bars/percentages; one vote per person; only the creator closes it (anyone may if the creator left).
* **Sample screens:** see section 8.
* **Instructor approval:** `<Instructor name> – <date> – <approved / notes>`

## 3\. Core features (required)

Server + 3 concurrent clients (thread per client) · configurable IP/port · nickname validation (non-blank,
unique case-insensitive, 1–20 chars: letters, digits, `\_ - .`) · group chat broadcast once to everyone incl. sender
with nickname + time · live online list · join/leave/rename announcements · `/name`, `/exit`, `/help` ·
blank-message rejection · helpful errors for bad IP/port, unreachable server, lost connection ·
sockets and streams released on exit · GUI never blocks on the network.

## 4\. Project structure

```text
Server.java    server + server window (one file)
Client.java    client window + networking (one file)
compile.bat    compiles both into the out/ folder
server.bat     runs the server  (optional argument: port, default 5000)
client.bat     runs a client
README.md
.gitignore
```

`Server.java` accepts clients (one thread per client), keeps the shared room state (users, question queue, polls),
and shows a Swing dashboard. `Client.java` is the Swing chat window; sockets run on background threads and every
screen update runs on the Swing thread.

### Message path (client → server → everyone)

1. User presses **Send** → `Client` validates the text and queues `MSG|text` on the sender thread (not the GUI thread).
2. The server's handler thread for that client reads the line and calls the room's `chat(...)`.
3. The room (synchronized) validates and broadcasts `CHAT|time|sender|text` to **every** member, including the sender.
4. Each client's reader thread receives it → `SwingUtilities.invokeLater` → printed in the chat tab.

### Message format

One line per message: `TYPE|field|field|...`. Every field is URL-encoded, so `|`, newlines and non-ASCII text are safe.
Lists (`QUEUE`, `POLLS`) send the full snapshot, each item as comma-joined encoded sub-fields.

|Direction|Message|Meaning|
|-|-|-|
|C→S|`JOIN\|nick`|Join with nickname|
|C→S|`MSG\|text`|Chat message|
|C→S|`NAME\|newnick`|`/name`|
|C→S|`HELP`, `EXIT`|`/help`, `/exit`|
|C→S|`ASK\|text`|Add question|
|C→S|`UPVOTE\|id`, `ANSWER\|id`|Upvote / mark answered|
|C→S|`POLL\_NEW\|question\|opt1\|opt2…`|Start poll|
|C→S|`VOTE\|pollId\|optionIndex`, `POLL\_CLOSE\|pollId`|Vote / close|
|S→C|`WELCOME\|nick`|Join or rename accepted|
|S→C|`ERR\|message`|Validation error|
|S→C|`CHAT\|time\|sender\|text`|Broadcast chat|
|S→C|`SYS\|time\|text`|Join/leave/rename/feature events, help|
|S→C|`USERS\|n1\|n2…`|Online list|
|S→C|`QUEUE\|id,asker,text,votes,answered,youUpvoted\|…`|Question queue snapshot (sorted)|
|S→C|`POLLS\|id,question,open,creator,myVote,canClose,opt,count,opt,count…\|…`|Poll snapshot|
|S→C|`BYE`|Clean exit acknowledged|

### Concurrency \& reliability notes

* Thread per client (`Executors.newCachedThreadPool`); one client dropping only ends its own thread (`finally` → `leave()` + close socket).
* All shared state lives in `ServerModel`; every method is `synchronized`, so concurrent writes never corrupt state and broadcasts never interleave.
* `ClientHandler.send` is `synchronized`, so two threads can't mix bytes on one socket.
* Client: connecting runs on a background thread; sends go through a single-thread executor; all Swing updates run on the EDT.

## 5\. Setup instructions

**Requirements:** JDK 17 or newer (tested with 21). No external libraries, no build tool needed.

**Windows:**

1. Double-click `compile.bat` (creates the `out` folder). `server.bat` and `client.bat` also compile automatically the first time.
2. Run `server.bat` (opens the **server window**; optional argument: port, e.g. `server.bat 5001`).
3. Run `client.bat` once per client (as many as you need).

The server can also run without a window: `server.bat --console \[port]` (this happens automatically on a machine with no display).
Manual: `javac -d out Server.java Client.java`, then `java -cp out Server` and `java -cp out Client`.

**LAN demo (two computers):**

1. Both computers on the same Wi-Fi/LAN.
2. Computer A: start the server. The window shows the LAN address(es) to use, e.g. `192.168.x.x`.
3. Computer A: start 1 or 2 clients (use `localhost` or the LAN IP). Computer B: start the other client(s) and enter A's LAN IP, port `5000`.
4. Three clients in total, each with a different nickname.

**Troubleshooting:** *Connection refused* → server not running, wrong IP/port, or the Windows Firewall is blocking Java
(allow "Java(TM) Platform SE binary" on Private networks, or allow TCP port 5000). *Timed out* → computers are on different networks / guest Wi-Fi with client isolation.
*Port already in use* → run the server with another port, e.g. `server.bat 5001`.

## 6\. Commands

|Command|Effect|
|-|-|
|`/name <newname>`|Change nickname (validated, unique); everyone is notified|
|`/exit`|Leave cleanly (sockets closed, others see "left")|
|`/help`|Show help (sent only to you)|

## 7\. How to use the original features

* **Question Queue tab:** type a question → **Ask**. Select a row → **▲ Upvote selected** or **✓ Mark answered**.
* **Group Polls tab:** **+ New poll** → fill question and 2–4 options → OK. Press **Vote** on an option; bars update on every client. Creator presses **Close poll**.

## 8\. Screenshots  *(replace with your own, stored in `/docs`)*

![Connect and Chat](Screenshots/connect-and-chat.png)



-three clients chatting, online list


![Question Queue](Screenshots/question-queue.png)


-queue synchronized on two clients



![Group Poll](Screenshots/group-poll.png)

– poll with live results on two clients




![IP Address Error](Screenshots/error-ipaddress.png)

![Duplicate Nickname Error](Screenshots/error-duplicate-nickname.png)


– unavailable server / duplicate nickname error



## 9\. Test results  *(completed testing results)*

**Status guide:** `PASS` means the actual result matched the expected result. All tests listed below were run and passed during team testing.

|#|Test|Steps|Expected|Actual|Status|
|-|-|-|-|-|-|
|1|Three concurrent clients|Start server, connect 3 clients|All appear in online list|Three clients connected successfully and all appeared in the online users list.|PASS|
|2|Broadcast|Client A sends "hi"|A, B, C each show it once with name + time|The message appeared once on all three clients with the sender's nickname and timestamp.|PASS|
|3|Online list updates|Join / leave a client|List and "joined/left" notice update everywhere|The online list updated when clients joined and left, and the corresponding notices appeared on the clients.|PASS|
|4|Valid nickname change|`/name newbie`|All clients show the new name|The nickname changed successfully and the updated name was shown to all connected clients.|PASS|
|5|Duplicate nickname|`/name <existing>` (also try different case)|Error; name unchanged|The duplicate nickname was rejected, including a different-letter-case match, and the original nickname remained unchanged.|PASS|
|6|Blank message|Press Send with empty field|Nothing sent, notice shown|The blank message was not broadcast and the client displayed a validation notice.|PASS|
|7|Invalid IP / port|Port `abc`, port `99999`, blank IP|Error dialog, no crash|Invalid IP/port input was rejected with an error message, and the client did not crash.|PASS|
|8|Unavailable server|Connect with server stopped|"Could not connect" dialog, GUI responsive|The client displayed a connection error when the server was unavailable, and the GUI remained responsive.|PASS|
|9|Clean `/exit`|Type `/exit`|Others see "left"; nickname reusable|The client disconnected cleanly, other clients received the leave notice, and the nickname became available again.|PASS|
|10|Abrupt disconnect|Kill a client's process|Server keeps running; others notified; chat continues|The server continued running after a client was terminated, the remaining clients were notified, and the disconnected client was removed.|PASS|
|11|Chat continues|After test 10|Remaining clients still exchange messages|The remaining connected clients continued sending and receiving chat messages successfully.|PASS|
|12|Question queue sync|A asks; B upvotes; C marks answered (3 clients)|All three show same order/votes/status|The question, vote count, queue order, and answered status synchronized across all three clients.|PASS|
|13|Duplicate upvote|B upvotes same question twice|Second attempt rejected|The second upvote from the same client was rejected and did not increase the vote count.|PASS|
|14|Poll sync|A creates poll; B and C vote|Counts/percentages identical on all clients|The poll appeared on all clients, and vote counts and percentages updated consistently.|PASS|
|15|Double vote / close rules|B votes twice; C tries to close|Both rejected; creator can close|A second vote was rejected, a non-creator could not close the poll, and the poll creator could close it.|PASS|
|16|Real LAN|Two computers, 3 clients|Full chat + both features work|Three clients on two computers connected over the same LAN and successfully used chat, the question queue, and group polls.|PASS|

**Testing summary:** All 16 test cases passed. The team also verified that special characters such as `|` and newlines in chat messages were transmitted and received correctly. Keep screenshots or other test evidence in the `/docs` folder when submitting the project.

## 10\. Contribution log

|Date|Member|Task||
|-|-|-|-|
|2026-11-25|Member 1|Server: accept loop, thread per client, protocol|
|2026-11-25|Member 2|Client: Swing window, connect, Poll panels and Question Queue|

## 11\. Credits, libraries \& AI assistance

* Libraries: Java SE only (`java.net`, `java.util.concurrent`, Swing).
* AI assistance: `<Claude was used in this project to help design and review parts of the code and to help organize this README.>`.
* Tutorials / references used: `<list or "none">`.


