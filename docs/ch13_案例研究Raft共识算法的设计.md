# 第13章: 案例研究：Raft 共识算法的设计 (Case Study: Design of the Raft Consensus Algorithm)
> 原课程: CS190 — Software Design Studio, Stanford University, Winter 2024
> 主讲: John Ousterhout
> 本章基于 Project 1 Review 讲义 (raftReview1-2024.txt) 与 Raft 讲义 (raft.txt)，并结合 John Ousterhout 的《A Philosophy of Software Design》(APOSD) 进行扩写。本章把全书的设计原则落到一个真实的代码库上：一份 Raft 共识算法的学生实现。它既是课程最后一次代码评审 (Project 1 Review)，也是把前面所有章节的抽象概念一次性应用的机会。

## 一、本章概要 (Overview)

### 1.1 为什么用 Raft 做收尾案例

全书到上一章为止，都是在讲"如何设计更可维护的软件"：降低复杂性 (complexity)、减少依赖 (dependency) 与晦涩性 (obscurity)、把复杂性下沉、把专用性上移、让代码显而易见、把错误定义掉。这些原则要真正让人觉得可信，最好能落在一个具体的、够复杂、够容易被写坏的系统上。Raft 共识算法恰好是这样一个系统：它要处理的场景是分布式系统中的多台机器在部分机器可能宕机的情况下，仍然对一个命令序列达成一致。这类系统在历史上被公认为"正确性难保证，可读性更难保证"，因此它天然是验证设计原则的试金石。

更本源的动因在上几章反复出现：**复杂性来自依赖与晦涩性**。Raft 算法本身并不依赖什么高深数学，它之所以难，是因为它的状态机、日志复制规则、领导者选举规则互相纠缠。如果实现者把这种纠缠原样写进代码，结果就是一本"读不懂的车祸现场"；如果实现者懂得按消息类型、按状态迁移把逻辑分层，结果就是一份"几乎能当参考规范读"的代码。本章用两份同一个项目 (Project 1: 实现 Raft) 的学生代码做对照：一份是按状态切分的糟糕实现，一份是按消息类型分发的良好实现。这正是把前面章节的"深与浅""信息隐藏""显而易见""重复与坏味道"一次性放上实验台。

### 1.2 Raft 共识算法简介

Raft 要解决的问题是**分布式共识 (distributed consensus)**。一组服务器（称为一个集群，cluster）共同维护一份日志 (log)，日志的每一条是一个状态机命令；目标是即使集群中有一部分服务器宕机，幸存的服务器仍能对"日志里哪些命令已提交、以什么顺序提交"达成一致，从而每台机器按同一顺序执行同一批命令，得到相同的结果。这个模型叫**复制状态机 (replicated state machine)**。

三个核心概念（首次出现按术语表给出中英对照）：

- **任期 (term)**：一个单调递增的逻辑时钟，从 1 开始。每台服务器记录自己当前所见的最大任期。选举、日志项、投票都携带任期号，用于判断消息是否过期。
- **领导者选举 (leader election)**：任意时刻至多有一个领导者 (leader)。领导者负责接收客户端的命令、复制到日志、并在多数派 (majority) 确认后提交。领导者宕机后，其他服务器通过新的选举选出下一任领导者。
- **日志复制 (log replication)**：领导者把新命令追加到自己的日志，然后通过 AppendEntries RPC 复制给所有跟随者 (follower)。当某条日志项在多数派服务器上存在时即可提交。

### 1.3 日志结构：索引/任期/命令

讲义给出的第一张图展示了日志的结构。每一条日志项 (log entry) 由三部分构成：**日志索引 (log index)** 是它在日志中的位置（从 1 递增，不因领导更换而回退）；**任期 (term)** 是这条日志项被领导者首次创建时的任期；**命令 (command)** 是状态机要执行的操作。下图来自 raft.txt (Slide 1)，其中 Server 1 是领导者，Server 2–5 是跟随者，底部标注"committed entries"表示右侧的日志项已提交。

```text
                   1    2    3      4     5     6    7    8    log index
                   1    1    1      2     3     3    3    3    term
  leader  Server1  x=3  y=1  y=9    x=2   z=0   y=7  x=5  z=3  command
                   1    1    1      2     3
          Server2  x=3  y=1  y=9    x=2   z=0

                   1    1    1      2     3     3    3    3
          Server3  x=3  y=1  y=9    x=2   z=0   y=7  x=5  z=3
followers
                   1    1
          Server4  x=3  y=1

                   1    1    1      2     3     3    3
          Server5  x=3  y=1  y=9    x=2   z=0   y=7  x=5

                   committed entries
```

读这张图的关键是：不同服务器的日志长度可以不同，甚至同一条索引上的任期号也可以不同。每个日志项都忠实地携带"它是在哪个任期产生的"，而不是"它现在由哪个服务器持有"。这一设计是后面一切一致性规则的基础——日志项的身份由其 `(index, term)` 决定，而 `term` 不可篡改。

### 1.4 日志不一致：为什么需要一堆规则

如果所有服务器都老老实实从同一个领导者接收日志，日志就会完全一致。但服务器会宕机恢复，领导者会换人对已有日志做覆盖（Raft 规定新领导者必须使旧领导者的未提交项被覆盖），于是不同服务器的日志会出现不一致。讲义第二张图 (raft.txt, Slide 2) 给出一个典型场景，其中数字是每条日志项的任期：

```text
       1  2  3  4  5  6  7  8  9  10 11 12    term

S1     1  1  1  4  4  5  5  6  6  6           leader for term 8
S2     1  1  1  4  4  5  5  6  6
S3     1  1  1  4
S4     1  1  1  4  4  5  5  6  6  6  6        followers
S5     1  1  1  4  4  5  5  6  6  6  7  7
S6     1  1  1  4  4  4  4
S7     1  1  1  2  2  2  3  3  3  3  3
```

S7 的日志在索引 1–3 处与其他服务器不一样：别人是任期 1，S7 在索引 2 起就是任期 2、3。这是因为 S7 在早期是一个孤立的分区领导者，产生了一批从未提交的日志项。Raft 靠"新的领导者以自己的日志为权威，用 AppendEntries 把跟随者不一致的项覆盖掉"来收敛。这份不一致图说明：日志不是简单的一维数组，处理它必须处理"相邻索引上任期号断裂"的情况。

### 1.5 什么时候提交是安全的

第三张图 (raft.txt, Slide 3) 是"什么时候可以安全提交"的例子。它要回答的核心问题是：一个在任期 $$t$$ 产生的领导者，能否仅凭它自己任期的日志项曾在多数派上存在，就确认某条旧日志项已提交？答案是：一个领导者只能直接提交**它自己任期**的日志项；对于上一个任期遗留的日志项，要等自己任期的一条新日志项提交后，才能借助"提交某条日志项即意味着之前的都提交"的规则间接提交。下图用 `(index 的任期1, 任期2, ...)` 的多次选举时间线展示为何需要这条规则：

```text
leader
       1   2    1   2    1    2    3         1   2    1   2    3

  S1   1   2    1   2    1    2    4      1   3    1   2    4
  S2   1   2    1   2    1    2             1   3    1   2    4
  S3   1        1          1    2             1   3    1   2    4
  S4   1        1          1                   1   3    1
  S5   1        1   3      1    3              1   3    1   3

       Term 2   Term 3    Term 4              Term 5   Term 4'
```

在图中的 Term 2 领导者任期 $$t$$ 时，S1 曾被多数派持有到索引 2；但 Term 3、Term 4 出现了不同的领导者并产生不同的日志项，导致 Term 2 的那条索引 2 从未真正提交。这个例子解释了 Raft 里那条易错规则：**当前任期的领导者不能直接算出"旧任期的一条日志项是否已提交"，只有等到当前任期自己的日志项被提交，旧日志项才不会因为新的领导者覆盖而丢失。** 多数派判定标准是严格超过半数：对 $$n$$ 台服务器，多数派阈值是

$$\left\lfloor \frac{n}{2} \right\rfloor + 1$$

这个式子在后文的两种实现里都以不同面目出现（`majority_threshold = (server_count / 2) + 1` 与 `2 * votes > num_servers`），读者可以对照体会"同样的不变量，写成可读公式和写成魔法判断"的差别。

### 1.6 设计问题：Raft 的"可读性"定位

传统的一致性算法 Paxos 因正确复杂、难以理解著称；Raft 的论文标题就明确点出它的设计目标是"共识算法的可理解的 (understandable) 设计"——它是**为清晰而设计**出来的，而不只是"能跑就行"。这一点直接呼应全书的主旨：代码的首要读者是人，次要才是机器。Paxos 的晦涩不是正确性所必需，而是抽象选择不当的结果；Raft 之所以"到处看起来都像参考规范"，是因为它在接口（多少种消息、多少种状态、每个状态做什么）上做了**为了可读性的取舍**。这为本章的对照提供了一条清晰的评判基准：好设计的第一步不是让机器更快，而是让人更容易读对。

## 二、设计原则与推理 (Design Principles & Reasoning)

本节分析 Project 1 Review 中被称为"良好实现"的代码。它把 Raft 这份复杂性按两个正交维度切开：**收到的消息类型**与**服务器当前所处的状态**。两个维度各由一套短小、专注的函数处理。

### 2.1 良好实现的完整代码

下面是从 raftReview1-2024.txt (Slide 2) 提取并整理成可读形式的代码。原始讲义把三列代码挤在一张 CSV 式的横排里，这里还原为正常的纵排。

```cpp
void RaftServer::HandlePeerMessage(Peer* peer, char* raw_message, int raw_message_len) {
    lock_guard<mutex> lock(server_mutex);
    PeerMessage message;
    message.ParseFromString(string(raw_message, raw_message_len));

    LOG(DEBUG) << "RECEIVE: " << Util::ProtoDebugString(message);

    if (message.term() > storage.current_term()) {
        TransitionCurrentTerm(message.term());
        TransitionServerState(Follower);
    }

    switch (message.type()) {
        case PeerMessage::APPENDENTRIES_REQUEST:
            if (message.term() < storage.current_term()) {
                SendAppendEntriesResponse(peer, false);
                return;
            }
            SendAppendEntriesResponse(peer, true);
            election_timer->Reset();
            return;

        case PeerMessage::APPENDENTRIES_RESPONSE:
            if (message.term() < storage.current_term()) {
                // Drop responses with an outdated term; they indicate this
                // response is for a request from a previous term.
                return;
            }
            return;

        case PeerMessage::REQUESTVOTE_REQUEST:
            if (message.term() < storage.current_term()) {
                SendRequestVoteResponse(peer, false);
                return;
            }
            if (storage.voted_for() != "" &&
                storage.voted_for() != message.server_id()) {
                SendRequestVoteResponse(peer, false);
                return;
            }
            storage.set_voted_for(message.server_id());
            SendRequestVoteResponse(peer, true);
            election_timer->Reset();
            return;

        case PeerMessage::REQUESTVOTE_RESPONSE:
            if (message.term() < storage.current_term()) {
                // Drop responses with an outdated term; they indicate this
                // response is for a request from a previous term.
                return;
            }
            if (message.vote_granted()) {
                ReceiveVote(message.server_id());
            }
            return;

        default:
            cerr << oslock << "Unexpected message type: " <<
                 Util::ProtoDebugString(message) << endl << osunlock;
            throw RaftServerException();
    }
}
```

这个函数只做一件大事：**接收一条来自对端 (peer) 的原始字节流，解析成结构化的 `PeerMessage`，然后按 `message.type()` 分发到对应处理逻辑**。它把三个独立的小函数提取出来各自负责一件事：

```cpp
void RaftServer::TransitionServerState(ServerState new_state) {
    LOG(INFO) << "STATE: " << getServerStateString(server_state) <<
        " -> " << getServerStateString(new_state);

    server_state = new_state;

    switch (new_state) {
        case Follower:
            return;

        case Candidate:
            TransitionCurrentTerm(storage.current_term() + 1);

            // Candidate server votes for itself
            storage.set_voted_for(server_id);
            ReceiveVote(server_id);

            for (Peer* peer: peers) {
                SendRequestVoteRequest(peer);
            }
            election_timer->Reset();
            return;

        case Leader:
            return;

        default:
            cerr << oslock << "Bad state transition to " << new_state << endl <<
                osunlock;
            throw RaftServerException();
    }
}
```

```cpp
void RaftServer::ReceiveVote(string server_id) {
    votes[server_id] = true;

    if (server_state == Leader) return;

    int vote_count = 0;
    for (auto const& [_, vote_granted]: votes) {
        if (vote_granted) vote_count += 1;
    }

    int server_count = peers.size() + 1;
    int majority_threshold = (server_count / 2) + 1;
    if (vote_count >= majority_threshold) {
        TransitionServerState(Leader);
    }
}
```

### 2.2 判断良好性的推理链条

**第一：按消息类型分发，而不是按当前状态分发。** 消息类型是协议的"稳定维度"——协议规定了几种消息，就永远有几种，不会因为某台机器处于某个状态而变化。按这个维度分发，写出来的代码结构就是"一种消息一个 handler"。反过来，按状态分发等于把"某状态下收到某消息"这一组合拆开，同一消息逻辑会被复写在多个状态分支里（这在第 3.3 节会看到）。

**第二：每个 handler 是深模块。** 对照深模块的定义——接口简单、实现复杂。`HandlePeerMessage` 的接口只是一条"接收一个 peer、一段字节、长度"的方法；而它的实现（每个 case 分支）承载了 Raft 在该消息类型下的全部协议逻辑。读者从签名就知道"进了一条消息"，从分支就知道"这条消息该做什么"。入口极简，内涵丰富，正是深模块的样子。要注意：深并不是"复杂"，而是"把一件完整的事收进一个地方"。

**第三：状态迁移被集中、显式地表达。** `TransitionServerState` 是整份代码里唯一改 `server_state` 的地方（另有一处 `ReceiveVote` 里通过它切到 Leader，以及 `HandlePeerMessage` 里回退到 Follower）。它先把迁移日志打出来（`LOG(INFO) << "STATE: ..."`），再赋值，再按新状态做一次性的状态初始化（进入 Candidate 时自增任期、给自己投票、向全集群发请求)。读者要找"状态何时变化、变化时做什么"，只需读这一个函数。

**第四：状态机一目了然。** 因为"收到什么消息"和"切到哪个状态"被分开，Raft 的状态机在代码里是显式的：每一条消息的类型决定一个分支，每个状态迁移集中在一个函数里。读者不需要在一大段 `switch` 里来回回溯，就能推演"此刻在 Candidate 状态、收到一条 AppendEntries，会发生什么"。

**第五：日志与调试输出是真日志，与控制流分离。** `LOG(DEBUG)` 和 `LOG(INFO)` 只负责记录；代码的判断逻辑不依赖这些输出。`log` 占位显示的是标准日志工具，而不是把 `cout` 打印当作"要不要继续往下走"的信号（对比后文糟糕实现）。

**第六：命名重要。** `HandlePeerMessage`（处理对端消息）、`TransitionServerState`（迁移服务器状态）、`ReceiveVote`（接收一张选票）、`SendAppendEntriesResponse`（发送追加日志项的应答）。这些名字精确描述"在做什么"，读者不用翻函数体就能猜出职责。对照 `getServerStateString`、`set_voted_for` 这类命名，也是术语化、一致的。

把以上六点用书中的原则语言归纳：良好实现使用了**按消息类型的深模块** + **集中的状态迁移** + **真正的日志** + **精确命名**。它把 Raft 的复杂性**下沉**到每个 handler 内部，而把"分发"这个简单接口**上移**到函数签名；它做到了**信息隐藏**——`PeerMessage` 的 protobuf 把线格式 (wire format) 藏在 `ParseFromString` 背后，调用方看到的是结构化对象。

## 三、坏味道与反例 (Design Smells & Anti-Examples)

本节分析被认为"糟糕实现"的代码。它把 Raft 切分成了"每个状态一个巨大的 `switch` 分支"，是全书坏味道的一次集中展示。

### 3.1 糟糕实现的完整代码

从 raftReview1-2024.txt (Slide 1) 提取。原始讲义同样把三个状态分支横排挤在一起；这里是整理后的纵排，内容忠实于原文（`cout` 调试输出、`goto server_loop`、深嵌套、重复的邮箱处理都在）。这是一份很长、很难读的代码，先完整呈现，再逐点剖析它为什么坏。

```cpp
void Server::run() {
    deque<RaftMessage> mail_pile;
    server_loop: while(true) {
        switch (state) {
        case LEADER: {
            cout << "Leader!" << endl;
            RaftMessage request_append_entries = new_raft_message();
            request_append_entries.set_type_of_message(
                RaftMessage::REQUEST_APPEND_ENTRIES);
            broadcast_raft_message(request_append_entries);

            auto time_of_next_heartbeat = get_leader_heartbeat_timeout_time();
            while (milliseconds_until_time(time_of_next_heartbeat) > 0) {
                // deal with mail pile
                while (!mail_pile.empty()) {
                    RaftMessage first_msg = mail_pile.front();
                    if (first_msg.curr_term() > storage.get_curr_term()) {
                        update_server_term(first_msg.curr_term());
                        state = FOLLOWER;
                        goto server_loop;
                    } else if (first_msg.curr_term() < storage.get_curr_term()) {
                        switch (first_msg.type_of_message()) {
                        case RaftMessage::REQUEST_VOTE: {
                             RaftMessage response = new_raft_message();
                             response.set_type_of_message(
                                     RaftMessage::RESPONSE_VOTE);
                             response.set_vote_granted(false);
                             send_raft_message(response, first_msg.server_id());
                             break;
                        }
                        case RaftMessage::REQUEST_APPEND_ENTRIES: {
                             RaftMessage response = new_raft_message();
                             response.set_type_of_message(
                                 RaftMessage::RESPONSE_APPEND_ENTRIES);
                             response.set_entries_appended(false);
                             send_raft_message(response, first_msg.server_id());
                             break;
                        }
                        default: {
                             break;
                        }
                        }
                        mail_pile.pop_front();
                    } else {
                        mail_pile.pop_front();
                    }
                }
                // add to mail pile
                int heartbeat_timeout = milliseconds_until_time(
                        time_of_next_heartbeat);
                if (heartbeat_timeout > 0) {
                    vector<int> readable_ids;
                    if (mailbox.wait_for_mail((size_t) heartbeat_timeout,
                             readable_ids)) {
                        add_mail_to_pile(mailbox, readable_ids, mail_pile);
                    }
                }
            }
            break;
        }
        case CANDIDATE: {
            cout << "Candidate!" << endl;
            update_server_term(storage.get_curr_term() + 1);
            cout << "Current Term: " << storage.get_curr_term() << endl;

            // track votes and vote for self
            unordered_set<int> votes_granted_from_ids;
            storage.set_voted_for(self_id);
            votes_granted_from_ids.insert(self_id);

            auto time_of_election_end = get_election_timeout_time();

            // send request_vote to all other servers
            RaftMessage request_vote = new_raft_message();
            request_vote.set_type_of_message(RaftMessage::REQUEST_VOTE);
            broadcast_raft_message(request_vote);

            while (milliseconds_until_time(time_of_election_end) > 0) {
                // deal with mail pile
                while (!mail_pile.empty()) {
                    RaftMessage first_msg = mail_pile.front();
                    if (first_msg.curr_term() > storage.get_curr_term()) {
                        update_server_term(first_msg.curr_term());
                        state = FOLLOWER;
                        goto server_loop;
                    } else if (first_msg.curr_term() < storage.get_curr_term()) {
                        switch (first_msg.type_of_message()) {
                        case RaftMessage::REQUEST_VOTE: {
                            RaftMessage response = new_raft_message();
                            response.set_type_of_message(RaftMessage::RESPONSE_VOTE);
                            response.set_vote_granted(false);
                            send_raft_message(response, first_msg.server_id());
                            break;
                        }
                        case RaftMessage::REQUEST_APPEND_ENTRIES: {
                            RaftMessage response = new_raft_message();
                            response.set_type_of_message(
                                RaftMessage::RESPONSE_APPEND_ENTRIES);
                            response.set_entries_appended(false);
                            send_raft_message(response, first_msg.server_id());
                            break;
                        }
                        default: {
                            break;
                        }
                        }
                        mail_pile.pop_front();
                    } else {
                        if (first_msg.type_of_message()
                                == RaftMessage::RESPONSE_VOTE) {
                            cout << "Reading mail from " << first_msg.server_id() << " vote granted: "
                                << first_msg.vote_granted() << endl;
                        }
                        if ((first_msg.type_of_message()
                                == RaftMessage::RESPONSE_VOTE)
                                && first_msg.vote_granted()) {
                            votes_granted_from_ids.insert(first_msg.server_id());
                            if ((2 * votes_granted_from_ids.size()) > num_servers) {
                                mail_pile.pop_front();
                                state = LEADER;
                                goto server_loop;
                            }
                        }
                        // append entries RPC received from new leader
                    } else if (first_msg.type_of_message()
                        == RaftMessage::REQUEST_APPEND_ENTRIES) {
                        state = FOLLOWER;
                        goto server_loop;
                    }
                    mail_pile.pop_front();
                }
                // add to mail pile
                int election_timeout = milliseconds_until_time(time_of_election_end);
                if (election_timeout > 0) {
                    vector<int> readable_ids;
                    if (mailbox.wait_for_mail((size_t) election_timeout, readable_ids)) {
                        add_mail_to_pile(mailbox, readable_ids, mail_pile);
                    }
                }
            }
            // check if we should become leader despite not receiving votes
            // occurs if there is only one server in the cluster
            if ((2 * votes_granted_from_ids.size()) > num_servers) {
                state = LEADER;
            }
            break;
        }
        case FOLLOWER: {
            cout << "Follower!" << endl;
            auto next_heartbeat_deadline = get_election_timeout_time();
            cout << "Election timeout milliseconds: " <<
                milliseconds_until_time(next_heartbeat_deadline) << endl;
            while (milliseconds_until_time(next_heartbeat_deadline) > 0) {
                while (!mail_pile.empty()) {
                    RaftMessage first_msg = mail_pile.front();
                    if (first_msg.curr_term() > storage.get_curr_term()) {
                        update_server_term(first_msg.curr_term());
                        state = FOLLOWER;
                        goto server_loop;
                    } else if (first_msg.curr_term() < storage.get_curr_term()) {
                        switch (first_msg.type_of_message()) {
                        case RaftMessage::REQUEST_VOTE: {
                            RaftMessage response = new_raft_message();
                            response.set_type_of_message(RaftMessage::RESPONSE_VOTE);
                            response.set_vote_granted(true);
                            // determine how to vote
                            if (storage.get_voted_for() == -1
                                || storage.get_voted_for() == first_msg.server_id()) {
                                storage.set_voted_for(first_msg.server_id());
                                response.set_vote_granted(true);
                            } else {
                                response.set_vote_granted(false);
                            }
                            send_raft_message(response, first_msg.server_id());
                            cout << "Voted for " << storage.get_voted_for() << " in current term "
                                << storage.get_curr_term() << endl;
                            cout << "Sent mail to " << first_msg.server_id() << " vote granted: "
                                << response.vote_granted() << endl;
                            if (response.vote_granted()) {
                                mail_pile.pop_front();
                                state = FOLLOWER;
                                goto server_loop;
                            }
                            break;
                        }
                        case RaftMessage::REQUEST_APPEND_ENTRIES: {
                            RaftMessage response = new_raft_message();
                            response.set_type_of_message(
                                RaftMessage::RESPONSE_APPEND_ENTRIES);
                            response.set_entries_appended(false);
                            send_raft_message(response, first_msg.server_id());
                            mail_pile.pop_front();
                            state = FOLLOWER;
                            goto server_loop;
                        }
                        // all other cases
                        case RaftMessage::RESPONSE_VOTE:
                        case RaftMessage::RESPONSE_APPEND_ENTRIES:
                        default:
                            break;
                        }
                        mail_pile.pop_front();
                    }
                    // add to mail pile
                    int heartbeat_timeout = milliseconds_until_time(next_heartbeat_deadline);
                    if (heartbeat_timeout > 0) {
                        vector<int> readable_ids;
                        if (mailbox.wait_for_mail(heartbeat_timeout, readable_ids)) {
                            add_mail_to_pile(mailbox, readable_ids, mail_pile);
                        }
                    }
                }
                state = CANDIDATE;
            }
            break;
        }
        }
    }
}
```

### 3.2 坏在哪：先看症状

一眼可见的"危险信号"：

1. **专门的 `switch(state)` 切成三个巨大的 `case`**，每个 case 内部又是一个 `while` 循环，循环里再嵌套 `while (!mail_pile.empty())`，里面再嵌套 `switch(first_msg.type_of_message())`。深度至少四层。
2. **`goto server_loop`** 散布在代码各处（FOLLOWER、CANDIDATE 分支里都有），跳来跳去。
3. **邮箱处理逻辑被完整复写**：`add_mail_to_pile`、`mail_pile.pop_front()`、那段"`curr_term() > storage.get_curr_term()` 则更新任期并切 FOLLOWER、`curr_term() < ...` 则按消息类型回一个"拒绝"应答"的判断，在 LEADER、CANDIDATE、FOLLOWER 三个 case 里出现了几乎一模一样的三遍。
4. **`cout` 调试输出被当作控制流使用**：在 CANDIDATE 分支里，`cout << "Reading mail from ... vote granted: ..."` 打印完之后，才接着做 `if (first_msg.type_of_message() == RESPONSE_VOTE && first_msg.vote_granted())` 的判断；在 FOLLOWER 分支里，`cout << "Voted for ..."`、`cout << "Sent mail to ..."` 之后才判断 `if (response.vote_granted())` 是否要跳走。打印与决策耦合在一起。

### 3.3 为什么坏：逐条给出因果链

**状态分解 (state decomposition) / 时间分解 (temporal decomposition)。** 这份代码的切分维度是"当前处于哪个状态"，而不是"收到什么消息"。Raft 的协议行为天然以"消息类型"为主体：同一类消息在不同状态下的处理往往相似或只需判断一个状态。按状态切分时，这条"主体"被切碎了——处理 `REQUEST_VOTE` 的逻辑在 LEADER、CANDIDATE、FOLLOWER 三个地方各有一份，细节还不完全相同（FOLLOWER 的版本多了"判断是否投票给该 server"的逻辑，CANDIDATE 的版本多了"统计选票"的逻辑）。读者要理解"一条 REQUEST_VOTE 消息会触发什么"，必须在三个 case 里来回翻找，把碎片凑起来。

这正是书中"时间分解"坏味道的本质：**按时间顺序（此刻在哪个状态、下一步做什么）组织代码，而不是按功能主体（这条消息该怎么处理）组织代码**。它把一次完整的逻辑切开，再散布到多处。

**代码重复 (code duplication)。** 三个 case 里的邮箱收信逻辑几乎逐字相同：每次循环先 `mail_pile.front()`，先判断任期，再按消息类型回"拒绝"，最后 `mail_pile.pop_front()`。这段逻辑是三个状态共用的，却被复制了三遍。复制带来的直接后果是：任何一处改动（比如补一个消息类型、改一个任期判断的边界），都要在三个地方同步修改；漏掉任何一处，三个状态的行为就会悄悄分叉，出 bug 时很难定位。

**代码不显而易见 (code is not obvious)。** 这份代码要求读者在脑中模拟整个状态机才能读懂。读者要想明白"此刻是 CANDIDATE，收到一条过期任期的 REQUEST_VOTE，会怎样"，得把嵌套的 `while`、`if`、`switch`、`goto` 一路推演过去。与之对照，良好实现把这条逻辑缩成一行 `case REQUESTVOTE_REQUEST` 加两行 `if`，一眼就能给出答案。

**浅模块 + 信息泄露。** 这整段 `run()` 是一个"什么都管"的巨型函数，功能上既是消息分发器又是状态机又是定时器逻辑，接口复杂到等于没有接口。同时，每个状态 case 都**泄露**了 mail-pile 的具体实现细节（`deque`、`pop_front`、`front`、`wait_for_mail`、`add_mail_to_pile`），把这些低层细节暴露给了应该只关心协议逻辑的代码。信息隐藏在这份实现中完全缺失。

**`cout` 当控制流（不诚实的日志）。** 调试输出（`cout`）本来只应记录状态，但它被写在了会改变程序行为的控制路径上——`cout` 之后才决定是否跳走。这造成的后果是：如果将来有人觉得这些打印太吵，删掉或重定向它们，代码的控制流会随之改变。日志与决策耦合，属于"日志污染控制流"，会让调试本身变得不可靠。

**可扩展性差 (extensibility)。** 若协议新增一种消息，良好实现只需在 `HandlePeerMessage` 加一个 `case`；这份糟糕实现需要在三个状态分支里各加一段处理，并确保三处一致。若新增一个状态（比如 Raft 变体里的 pre-candidate），需要再复制一整段邮箱循环。改动面随状态数量线性放大。

### 3.4 用书中的坏味道清单逐项对照

把本节与 wrapup.txt 的红旗清单 (Red Flags) 对齐：

| 危险信号 | 在本实现中的表现 |
|---------|----------------|
| 时间分解 (temporal decomposition) | 按"当前状态"而非"消息类型"组织，消息逻辑被拆分 |
| 代码重复 (code duplication) | 邮箱处理逻辑在 LEADER/CANDIDATE/FOLLOWER 复写三遍 |
| 代码不显而易见 (code is not obvious) | 需模拟整个状态机才能读懂，深嵌套且多处 `goto` |
| 信息泄露 (information leakage) | 每个状态 case 都暴露 mail-pile 的低层细节 |
| 浅模块/上帝对象 | 一个 `run()` 函数承担分发、状态机、定时器全部职责 |
| 不一致 (inconsistency) | 三个状态里对"同一消息"的处理细节不一致 |
| 不必要的专用化 | 为每个状态专门复制一份消息处理代码 |

这些红标签不是孤立的，它们互相放大：状态分解导致重复，重复又让代码更长更晦涩，晦涩又让人更不敢改，从而进一步加深重复。这正是"增量式复杂性"在代码里的样子。

## 四、实践与代码 (Practice & Code)

### 4.1 两份实现对照：映射到全书设计原则

把两份实现放进一张表，逐条对照书中的原则。表头使用中性名词，条目给出对照结果。

| 设计原则 | 良好实现 (Dispatch on Message Type) | 糟糕实现 (Separate Code Per State) | 对照结果 |
|---------|-----------------------------------|-----------------------------------|---------|
| 深模块 vs 浅模块 | 每个消息 handler 是深模块：入口简单，承载该消息的完整协议逻辑 | `run()` 是一个浅到极点的巨型函数，接口等于没有，什么都管 | 良好实现深、糟糕实现浅 |
| 信息隐藏 | `PeerMessage` 隐藏线格式；状态迁移藏在 `TransitionServerState` | 每个状态 case 直接操作 mail-pile 的 `deque`/`front`/`pop_front` | 良好实现隐藏、糟糕实现泄露 |
| 代码显而易见 | 按消息类型分支，"一条消息一个答案" | 需模拟整个状态机，深嵌套 + `goto` | 良好实现显而易见、糟糕实现不显而易见 |
| 代码重复 | `TransitionServerState` 集中状态初始化，无重复 | 邮箱处理逻辑复写三遍 | 良好实现无重复、糟糕实现重复 |
| 可扩展性 | 加一种消息加一个 `case` | 加一种消息改三个状态分支，且要保证一致 | 良好实现可扩展、糟糕实现难扩展 |
| 错误处理 | 对未知消息类型 (`Unexpected message type`) 抛异常 | 对未知消息 `default` 分支直接 `break`，静默丢弃 | 良好实现显式报错、糟糕实现静默吞掉 |
| 命名 | `HandlePeerMessage`/`TransitionServerState`/`ReceiveVote` 精确描述职责 | 泛泛的 `run`/`state`/`first_msg`，需读函数体才知道意图 | 良好实现命名有意义、糟糕实现命名模糊 |

最后一行值得展开。Raft 作为一套复杂的协议，正确性的一个重要部分是无法预期的输入（未知消息类型、过期任期、异常状态迁移）。良好实现用 `throw RaftServerException()` 把"不该发生的情况"显式炸出来，让错误尽早暴露、可被上层处理；糟糕实现用 `default: break;` 静默忽略未知消息，等于把 "这件事不该发生" 悄悄掩盖，错误会以难以定位的方式在别处浮现。这直接对应书中的"异常处理"与"把错误定义掉"：前者把错误显式化，后者让错误蔓延。

### 4.2 异常处理设计 (Exception Handling)

讲义 Slide 3–6 关于异常处理的讲解，与上述错误处理思想互相印证，也是本案例的一部分。

**异常入门 (Exception Primer, Slide 3)。** 一个异常 (exception) 本质上是一个**携带消息字符串的类**。抛出时用 `throw` 携带消息；捕获时按类型过滤。

```cpp
throw std::runtime_error("The sky is falling!");
```

```cpp
try {
    // ... 可能抛异常的代码 ...
} catch (const std::runtime_error& e) {
    fprintf(stderr, "Unexpected problem: %s\n", e.what());
    exit();
}
```

`catch` 会匹配抛出类型的**任何子类** (any subclass)。这段代码捕获所有 `std::runtime_error` 派生的异常，并打印 `what()` 返回的消息。

**异常子类 (Exception Subclasses, Slide 4)。** 项目里常把异常按来源或能力组织成层次。下面是一个 `Network` 类，内部定义两级异常：基类 `Exception` 与派生类 `BindError`。

```cpp
class Network {
    public:
    class Exception : public std::runtime_error {};
    class BindError : public Exception {};
    // ...
};
```

这样做的价值是**捕获粒度**。调用者若想处理"来自 Network 的任何错误"，用：

```cpp
catch (const Network::Exception& e) ...
```

若只想处理"绑定端口出错"，用更具体的那一级：

```cpp
catch (const Network::BindError& e) ...
```

异常的继承层次给调用者提供了"按需选择宽窄"的能力：宽捕获把所有 network 错误归拢处理；窄捕获只针对一种具体错误。若不加这个层次，调用者要么只能捕获最宽的类型（无法区分具体错误），要么要为每一种具体错误写一个不共享公共处理逻辑的 `catch`。

**异常父类 (Exception Superclasses, Slide 5/6)。** 一个常见需求是：异常的消息应当**带上下文的格式化信息**，而不是一条干瘪的字符串。若每个异常子类都自己格式化消息，格式化代码就要重复；更好的是把格式化职责上移到一个公共父类。讲义用了一个 `PrintfException` 基类，它用一个 `printf` 风格的可变参数构造器在基类里统一把消息排版好。

```cpp
class Network {
    public:
    class Exception : public PrintfException {};
    class BindError : public PrintfException {};
    // ...
};
```

之后抛异常就可以直接填参数：

```cpp
throw BindError("Couldn't bind to port %d: %s", port, strerror(errno));
```

`PrintfException` 的实现：

```cpp
class PrintfException : public std::exception {
    public:
    PrintfException(const char *format, ...) : _msg()
        {
            char buf[1000];
            va_list ap;
            va_start(ap, format);
            vsnprintf(buf, sizeof(buf), format, ap);
            _msg.assign(buf);
        }

     virtual const char* what() const noexcept override {
         return _msg.c_str();
     }
 private:
     std::string _msg;
};
```

设计推理：异常消息属于**通用能力**——不管哪个子类，都要"把一条格式串和若干参数拼成一个可读字符串"。把这段只在基类写一次，所有子类通过继承获得，就消除了每个子类各自 `vsnprintf` 的重复。同时，抛出点携带了当下最完整的上下文（端口号、`errno` 对应的系统错误说明），接收方拿到的是"到底是什么坏了、坏在哪"，不必反推。

**联系第七章"把错误定义掉"。** Raft 这种系统里，很多错误其实不该发生——比如"任意外未知消息类型""把服务器切到一个非法状态"。良好实现对这类错误直接 `throw`，等于把"不可能发生"的部分从错误处理里剔除，剩下的、真正可能发生的错误（如网络绑定失败）才配得上精心设计的异常层次。异常层次 + 信息充分的父类，让"确实会发生的错误"在被捕获时携带足够上下文，从而把处理这些错误的后续成本降到最低。这正是"定义错误使其不存在"与"为确实存在的错误给出清晰表达"的一体两面。

## 五、核心 Takeaway (Takeaways)

- **接口应在一个稳定维度上分发。** 协议的"消息类型"是稳定维度，而"服务器当前状态"是易变维度。良好实现按消息类型分发，每一种消息对应一个深模块 handler；糟糕实现按状态分发，把同一消息逻辑拆散到多个状态分支。**选择哪个维度做分发，决定了代码是"纵向清晰"还是"横向碎片化"。** 这是本案例最核心的一条设计教训。

- **状态迁移要集中在显式的位置。** `TransitionServerState` 只出现几处，且每次迁移都先打日志；读者能在单点看到"状态何时变化、变化后做什么"。反之，把状态迁移当作 `state = X; goto;` 散落各处，状态机就隐没在控制流里，既难读也难改。

- **日志必须与控制流分离。** 真正的日志 (LOG/Trace) 只记录信息，不改变行为；把 `cout` 打印放在会决定"要不要继续、要不要跳走"的路径上，会让调试输出反向污染行为——删掉打印就改变了程序。诚实日志 + 显式分支，是"可推理代码"的底线。

- **错误应该要么定义掉，要么显式抛出。** 对"不该发生"的输入（未知消息、非法状态迁移）显式 `throw`，让错误尽早暴露、可被上层处理；对"确实会发生"的错误（绑定失败等），用异常层次给出适口的捕获粒度，用公共父类承载格式化，让异常消息携带足够上下文。

- **复杂协议的正确性，三分靠算法，七分靠可读。** Raft 的难点不在数学，而在多状态多消息互相纠缠。良好的抽象选择（按消息分发、集中状态迁移）把复杂性**下沉**到 handler 内部；糟糕的抽象选择（按状态复写）把复杂性**摊平**到每个分支并反复复制。可读性不是锦上添花，而是这类协议能否被改对、能被验证的决定性因素。

## 六、练习与思考 (Exercises)

1. 对照本章两份实现，指出糟糕实现里"邮箱处理逻辑被复写三遍"之处；给出先提取一个共用函数（如 `handle_mail_pile`）再逐步消除重复的重构步骤。重构时注意保持"按消息类型分发"的方向，不要退化成另一个状态机。

2. 设想协议新增一类消息 `PRE_VOTE_REQUEST`。分别写出：按消息类型分发时需要的改动；按状态分发时需要的改动。说明哪套改动面更小、更不容易引入三处不一致。

3. `ReceiveVote` 里用了 `majority_threshold = (server_count / 2) + 1`，糟糕实现里用了 `(2 * votes_granted_from_ids.size()) > num_servers`。验证二者等价（对奇偶服务器数分别讨论），并说明为何可读的阈值写法更利于审查正确性。

4. 阅读 Raft 论文中"只提交当前任期日志项"的规则（对应本章 1.5 节与图）。解释：为何一个任期 $$t$$ 的领导者无法可靠地根据"旧任期日志项曾获多数派"而直接提交它，而必须等待当前任期的一条新日志项提交。用 1.5 节的图（Term 2/3/4 时间线）作为反例论证。

5. 仿照 `Network` 的异常层次，为一个 Raft 服务器设计异常层次：哪些错误应作为"服务器级"的基类异常（可宽捕获），哪些应作为更具体的子类（可窄捕获），哪些错误应"定义掉"或直接 `throw` 而不是静默返回？给出 `catch` 的例子并说明你选择的捕获粒度理由。

6. 把糟糕实现的 `Server::run()` 改写成按消息类型分发的版本。改写要求：引入 `HandlePeerMessage`、`TransitionServerState` 两类函数；用真正的日志工具替换 `cout`；对未知消息类型 `throw`。改写后比较两版的行数、最大嵌套深度与"处理一条消息所需定位的代码位置数"。

---
<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch12_代码应显而易见.md">← 第12章 代码应显而易见</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch14_课程实践与总结.md">第14章 课程实践与总结 →</a></div>
</div>
