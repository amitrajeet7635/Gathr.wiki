# Gathr Mobile Architecture

## Overview

Gathr is a **mobile-first platform** designed to enable real-world networking and event participation for Web3 communities.

The application combines **mobile hardware capabilities** with **wallet-based identity** to enable seamless event interactions and attendee discovery.

Key technologies used:

- **Solana Mobile Wallet Adapter** for identity and authentication
- **NFC** for tap-based event check-ins
- **Bluetooth Low Energy (BLE)** for proximity-based attendee discovery

Together, these components transform a mobile device into a **portable identity and networking layer for real-world Web3 communities**.

---

# System Architecture

The diagram below illustrates the **high-level architecture of the Gathr mobile application**.

![Gathr System Architecture](https://github.com/user-attachments/assets/acf65859-6e68-4606-a5de-e4b369f3805e)

The application is composed of **modular subsystems**, each responsible for a specific capability.

## Core Modules

### Solana Wallet Integration

This module manages **user identity and wallet-based authentication**.

Responsibilities:

- Wallet connection
- Transaction signing
- Message signing
- Public key authentication
- Secure wallet session management

This enables the application to link **real-world interactions with on-chain identity**.

---

### NFC Check-in Module

The NFC module enables **tap-based participation in events**.

Responsibilities:

- Reading NFC tags placed at event locations
- Parsing encoded event identifiers
- Validating event participation
- Updating check-in status

This approach replaces traditional **QR-code based event check-ins** with a faster and more intuitive tap interaction.

---

### BLE Discovery Module

The BLE subsystem enables **real-time attendee discovery during events**.

Responsibilities:

- Broadcasting presence signals
- Scanning nearby devices
- Filtering discovered devices
- Resolving attendee identities

This allows users to **discover and connect with nearby participants** during an event.

---

### Event Module

The event module manages **event-related data and participation**.

Responsibilities:

- Listing upcoming events
- Fetching event information from backend services
- Registering users for events
- Handling event rewards and XP *(planned feature)*

---

### Community Module

The community module enables **interaction between event participants**.

Responsibilities:

- Networking between attendees
- Community collaboration
- Discussion channels

> Currently in early planning stage.

---

# NFC Check-in Architecture

The NFC subsystem enables **tap-to-check-in functionality at event locations**.

![NFC Architecture](https://github.com/user-attachments/assets/31e17a75-4638-480f-b0a7-f06d22950a06)

## _Check-in Flow_

1. The user taps their device on an NFC tag placed at the event.
2. The NFC tag contains a **unique encoded event identifier**.
3. The mobile application reads the tag through the NFC module.
4. The event identifier is sent to the backend service.
5. The backend verifies the user’s identity and participation.
6. The user is successfully checked in to the event.


## _Sustainability Benefits_

NFC tags used in the system offer significant environmental advantages:

- **Passive tags require no battery**
- **Unlimited read operations**
- **Up to 100,000 write cycles**
- **Reusable across multiple events**

This significantly reduces **plastic badge waste and paper tickets** compared to traditional event systems.

---

# BLE Discovery Architecture

The BLE subsystem enables **real-time attendee discovery within event spaces**.

![BLE Architecture](https://github.com/user-attachments/assets/6f949945-074f-48b9-9d79-df89d4186329)

The system is composed of several internal components.

## _BLE Advertiser_

Each device broadcasts an **event-scoped presence signal**.

Broadcast data may include:

- Event identifier
- Attendee identifier

This allows nearby devices to detect active participants within the same event.


## _BLE Scanner_

The scanner listens for nearby BLE advertisements.

Responsibilities:

- Detecting nearby devices
- Parsing BLE advertisement payloads
- Identifying active event participants


## _Device Filtering_

Discovered devices are filtered to ensure relevance.

Filtering conditions include:

- Event scope validation
- Device compatibility *(Seeker device detection planned)*

This prevents unrelated devices from appearing in discovery results.

---

## _Identity Resolver_

Once a device is discovered, the application resolves the identifier to a user profile.

Responsibilities:

- Resolving attendee identity
- Fetching user metadata
- Displaying attendee information

---

# Privacy and User Control

Privacy and user control are core design principles of the Gathr architecture.

Several mechanisms ensure that users maintain control over their visibility.

## _Opt-in Discovery_

BLE discovery is **disabled by default**.

Users must explicitly enable discovery during an event to participate in proximity networking.



## _Background Discovery_

Once enabled, BLE discovery can run in the background during the event.

This allows continuous proximity detection while remaining **fully user-controlled**.

Users can disable discovery at any time.



## _Event-Scoped Broadcasting_

BLE broadcasts are restricted to **event-specific identifiers**, ensuring devices are only discoverable within relevant event contexts.



## _Ephemeral Identifiers (Future Enhancement)_

To further improve privacy, the system may implement **rotating ephemeral identifiers** instead of static identifiers.

Benefits:

- Prevents long-term device tracking
- Improves participant privacy
- Limits exposure outside event environments

---

# Architectural Advantages

The Gathr architecture provides several key benefits.

1. Seamless Event Interaction - NFC check-ins enable fast and intuitive event participation without requiring QR codes or manual verification.

2. Real-Time Networking - BLE discovery allows attendees to discover and connect with nearby participants during events.

3. Mobile-First Identity Layer - Wallet-based identity connects real-world interactions with verifiable digital identities.

4. Modular System Design - Independent modules for BLE, NFC, wallet integration, and event services allow the system to scale and evolve.

5. Privacy-Aware Networking - Opt-in discovery and event-scoped identifiers ensure that proximity networking remains **secure and privacy-conscious**.