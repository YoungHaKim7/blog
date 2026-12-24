---
title: polling_VS_Interrupt
published: 2026-12-24
description: 'Polling VS Interrupt'
image: ''
tags: [CS, Architecture]
category: 'zCS_ComputerScience'
draft: false 
lang: ''
---


# 폴링(polling)
- [https://100.daum.net/encyclopedia/view/55XXXXX18612](https://100.daum.net/encyclopedia/view/55XXXXX18612)

# 인터럽트(interrupt)
- 인터럽트(interrupt), 끼어듦, 또는 가로막기란, 마이크로프로세서(CPU)가 프로그램을 실행하고 있을 때, 입출력하드웨어 등의 장치에 예외상황이 발생하여 일시정지(suspend or break)가 필요할 경우에 마이크로프로세서에게 알려 처리할 수 있도록 하는 것을 말한다
  - [https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%84%B0%EB%9F%BD%ED%8A%B8](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%84%B0%EB%9F%BD%ED%8A%B8)

<hr />

# 폴링(polling)
- Polling is a synchronous I/O and event-handling method in which the CPU repeatedly checks a device or condition to see whether it is ready or has changed. Instead of waiting to be notified, the processor actively asks each target in turn whether it wants to send data or needs service.

## How it works
- In polling, the CPU reads a status register or input pin in a loop until a condition becomes true. For example, a program may keep reading a keyboard status register until a “data ready” bit appears, then read the data register. In multi-drop or multipoint links, a controller can poll several terminals sequentially, asking each one whether it has data to send.

## Main traits
- **Simple and predictable**. The logic is easy to write and easy to trace because the check happens in the program’s own flow.
- **CPU-intensive**. The processor spends cycles checking even when nothing has changed, so it cannot do other work during the wait.
- **Latency depends on the poll rate**. If the check interval is long, events may be handled late or missed; if it is short, CPU waste increases.
- **No device-initiated notification**. The device cannot interrupt the CPU on its own in pure polling; it can only be noticed when the CPU looks.

## Where polling is used
- Polling is common for simple embedded loops, periodic sensor reads, and cases where I/O completes very quickly and the cost of switching to an interrupt handler would be larger than the polling cost. It also appears in communication control where a master station sequentially asks slave stations whether they have data.

# Polling vs. interrupt
- Polling and interrupts are often contrasted.

|Aspect|Polling|Interrupt|
|-|-|-|
|Who initiates| CPU keeps checking | Device signals the CPU|
|CPU usage while waiting| Wasted in busy checking|  Available for other work|
|Response timing|  Depends on poll interval|  Usually faster, event-driven|
| Implementation|  Simple|  More complex, needs handler/ISR|
| Best fit|  Short, simple, or very fast I/O; easy debugging|  Irregular or urgent events; multiple devices|

- In polling, the CPU reads device registers to learn the state; in interrupts, the device asks the CPU to handle an event.

# Practical notes
- Polling is not always worse. For very fast, frequent, or low-latency I/O, constant status checking can sometimes be acceptable or even efficient because it avoids context-switch overhead. In real systems, the two are often combined: an interrupt may wake the system, and polling may then be used to drain several events efficiently.
- In short, polling is a **CPU-driven “keep asking”** approach. It is easy to implement and deterministic, but it can waste processor time and delay response when events are infrequent or urgent.
