# 学习 datachannel 时间安排

---

## Day 1：先跑通（建立全局认知）

- 看：
  - `README.md`
  - `DOC.md`
  - `examples/README.md`
  - `examples/copy-paste/README.md`
- 跑：
  - `examples/copy-paste`（offer/answer 手工交换）
- 目标：
  - 明确最小使用路径：`PeerConnection -> createDataChannel -> setLocal/RemoteDescription -> send`

---

## Day 2：公共 API 面（外部如何调用）

- 看：
  - `include/rtc/peerconnection.hpp`
  - `include/rtc/datachannel.hpp`
  - `include/rtc/track.hpp`
  - `include/rtc/configuration.hpp`
  - `include/rtc/channel.hpp`
- 对照实现：
  - `src/peerconnection.cpp`
  - `src/datachannel.cpp`
  - `src/track.cpp`
- 目标：
  - 建立“API 方法 -> 内部 impl 对象”的映射表

---

## Day 3：核心调度与生命周期（最关键）

- 看：
  - `src/impl/peerconnection.hpp`
  - `src/impl/peerconnection.cpp`
  - `src/impl/channel.hpp`
  - `src/impl/channel.cpp`
  - `src/impl/init.*`
- 目标：
  - 看懂状态机和回调触发点（连接状态、信令状态、ICE 状态）

---

## Day 4：传输栈主链路（WebRTC 主流程）

- 看顺序：
  - `src/impl/transport.*`
  - `src/impl/icetransport.*`
  - `src/impl/dtlstransport.*`
  - `src/impl/dtlssrtptransport.*`
  - `src/impl/sctptransport.*`
- 目标：
  - 打通链路：ICE 连通 -> DTLS 握手 -> SCTP 建联 -> DataChannel open

---

## Day 5：DataChannel 细节

- 看：
  - `src/impl/datachannel.hpp`
  - `src/impl/datachannel.cpp`
  - `include/rtc/reliability.hpp`
  - `src/message.cpp` + `include/rtc/message.hpp`
- 测试对照：
  - `test/reliability.cpp`
  - `test/negotiated.cpp`
- 目标：
  - 看懂 OPEN/ACK、可靠性参数、流 ID、消息收发路径

---

## Day 6：媒体与 RTP/RTCP 管线

- 看：
  - `include/rtc/mediahandler.hpp`
  - `src/mediahandler.cpp`
  - `src/rtp*.cpp`, `src/rtcp*.cpp`
  - `src/*packetizer*.cpp`, `src/*depacketizer*.cpp`
  - `src/plihandler.cpp`, `src/rembhandler.cpp`, `src/pacinghandler.cpp`
- 示例对照：
  - `examples/media-sender/main.cpp`
  - `examples/media-receiver/main.cpp`
- 目标：
  - 明确媒体 handler 链是如何串接的

---

## Day 7：C API + 测试反推设计

- 看：
  - `include/rtc/rtc.h`
  - `src/capi.cpp`
- 测试优先：
  - `test/connectivity.cpp`
  - `test/turn_connectivity.cpp`
  - `test/capi_connectivity.cpp`
  - `test/websocket*.cpp`
- 目标：
  - 用测试反推边界条件、错误处理和跨语言 API 约束
