# CCNA Learning Series — Part 01

# What Is a Computer Network?

**Topic:** Networking fundamentals  
**Format:** Beginner-friendly lesson notes  
**Slides:** `CCNA_Part_01_What_is_a_Computer_Network.pptx`

---

## Learning objectives

By the end of this lesson, you should be able to:

- Explain what a computer network is.
- Identify four basic building blocks used in this lesson: devices, transmission media, protocols, and addressing.
- Describe what two computers need in order to communicate.
- Explain the difference between a computer network and the Internet.

## 1. Start with one computer

A computer is a device that stores files, runs programs, and processes data. A computer can work on its own, but it becomes more useful when it can exchange information with other devices or share resources.

Examples of information and resources include:

- Documents, images, and other files
- Applications and services
- Data that an application needs to send or receive

## 2. Why connect computers?

Consider a few everyday examples:

1. **File transfer:** Computer A sends a file to Computer B.
2. **Resource sharing:** Computer B uses a printer shared on the network.
3. **Remote application access:** Computer A accesses an application running on another computer or server.

These are examples of devices communicating over a computer network.

## 3. What is a computer network?

A **computer network** is a group of connected devices that can communicate and share data or resources.

A connection can be wired or wireless. However, a physical connection by itself does not explain the whole process. Devices also need rules for communication and a way to identify the intended destination.

```mermaid
flowchart LR
    A[Computer A] <-->|Network communication| B[Computer B]
    A --- P[Shared printer]
    B --- S[Server or application]
```

## 4. Four basic building blocks

For this introductory lesson, we will organize the main ideas into four building blocks. This is a teaching framework for the lesson, not a claim that every networking model uses exactly these four categories.

### 4.1 Network devices

Network devices are devices that participate in network communication. It is useful to distinguish between two broad groups:

- **End devices:** PCs, laptops, servers, printers, and phones. These devices create, send, receive, or use network data.
- **Intermediary devices:** switches, routers, and wireless access points. These devices help connect other devices or forward network traffic.

### 4.2 Transmission media

**Transmission media** are the paths used to carry data between devices. Common examples include:

- **Copper Ethernet cable:** carries signals over copper wires.
- **Fiber-optic cable:** carries information using light through optical fiber.
- **Wireless media:** uses radio waves to carry data through the air.

A network may use more than one type of transmission medium.

### 4.3 Network protocols

A **network protocol** is a set of rules that devices follow when communicating. Protocols define how information is represented and exchanged so that the communicating devices can interpret it correctly.

At a basic level, protocols help define:

- How data is formatted
- How data is transmitted
- How received data is interpreted

Think of protocols as shared communication rules. They are not cables or physical devices.

Examples of networking protocols and protocol families include **Ethernet, IP, TCP, and DNS**. We will explore their roles in later lessons.

### 4.4 Addressing

**Addressing** helps identify devices and communication destinations. A sender needs a way to indicate where its data should go.

For example, `192.168.1.20` is an example of an IPv4 address. The address is used here only to illustrate the idea of identifying a destination. IP addressing and other addressing details will be covered later.

## 5. How can two computers communicate?

Imagine that Computer A wants to send a file to Computer B. At a high level, the following requirements must be met:

1. **Network interfaces:** Both computers need network interfaces that allow them to participate in network communication.
2. **A connection:** There must be a wired or wireless path between the devices, either directly or through network equipment.
3. **A destination:** The sender must identify the intended destination.
4. **Common protocols:** The devices must follow compatible communication rules.

When an application requests a data transfer, networking processes carry the data toward the intended destination. The exact details depend on the protocols and network architecture involved; those details will be studied in later lessons.

```mermaid
flowchart LR
    A[Computer A] --> B[Network interface]
    B --> C[Wired or wireless path]
    C --> D[Destination identified]
    D --> E[Computer B]
```

## 6. Why do we use computer networks?

Computer networks make it possible to:

- **Share resources:** For example, multiple users can use a shared printer or storage service.
- **Transfer data:** Files and information can move between devices.
- **Communicate:** People and systems can exchange messages, email, and video calls.
- **Access services:** Users can access applications and systems hosted on other computers.

Everyday activities such as sending email, making video calls, accessing websites, and sharing files rely on computer networks.

## 7. Computer network vs. the Internet

A **computer network** connects devices so they can communicate. A network can be local, private, or isolated from the public Internet.

The **Internet** is a global system of interconnected networks — often described as a *network of networks*.

The two terms do not mean the same thing:

- A computer network does not have to be connected to the Internet.
- The Internet connects many networks across the world.

```mermaid
flowchart TB
    subgraph Local[Example: a local network]
      PC1[PC] --- SW[Switch]
      PC2[Printer] --- SW
      SRV[Server] --- SW
    end
    subgraph Internet[The Internet]
      N1[Network A] --- N2[Network B]
      N2 --- N3[Network C]
      N1 --- N3
    end
```

## Key terms

| Term | Meaning |
|---|---|
| Computer network | Connected devices that can communicate and share data or resources |
| End device | A device that creates, sends, receives, or uses network data |
| Intermediary device | A device that connects other devices or forwards network traffic |
| Transmission media | The wired or wireless path that carries data |
| Network protocol | A set of rules used for communication |
| Addressing | Identifiers that help locate a device or destination |
| Internet | A global system of interconnected networks |

## Quick review

1. What is a computer network?
2. What is the difference between an end device and an intermediary device?
3. Name three examples of transmission media.
4. Why do devices need network protocols?
5. What problem does addressing help solve?
6. Does every computer network need an Internet connection? Explain.

## Next lesson

In the next part, we will compare **LAN, WAN, VLAN, and the Internet**.

---

*Part of the CCNA Learning Series. These notes are an introductory learning resource and are not a substitute for Cisco's official CCNA exam objectives or documentation.*
