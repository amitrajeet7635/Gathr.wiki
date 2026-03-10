# Physical Interaction Layer

## Overview

The **Physical Interaction Layer** represents the real-world infrastructure that enables the Gathr platform to connect digital identity with physical event participation.

Unlike traditional event systems that rely on QR codes or manual verification, Gathr leverages **mobile hardware capabilities and passive event infrastructure** to enable seamless interactions between attendees, devices, and event spaces.

This layer acts as the bridge between:

- The **physical event environment**
- The **mobile application**
- The **backend services**

Through technologies such as **NFC and Bluetooth Low Energy (BLE)**, users can interact with the event environment using their mobile device.

---

# Components of the Physical Interaction Layer

The physical interaction layer is composed of the following infrastructure components.

## NFC Event Tags

NFC tags are placed at strategic locations during an event to enable **tap-based interactions**.

Common placement locations include:

- Event entry gates
- Session rooms
- Workshop areas
- Booths or activity zones

When a user taps their device on an NFC tag, the mobile application reads the encoded payload and processes the interaction.

### NFC Tag Payload

Each tag contains an encoded identifier such as:

- Event ID
- Session ID
- Activity identifier

This identifier is sent to the backend for verification and processing.

---

## Sustainability Considerations

The system uses **passive NFC tags**, which provide several environmental advantages:

- NFC tags require **no battery**
- Tags support **unlimited read operations**
- Tags can be rewritten **up to 100,000 times**
- Event organizers can reuse tags across multiple events

This approach significantly reduces **plastic badge waste and disposable ticket systems** used in traditional event check-ins.

---

## BLE Presence Broadcasting

Bluetooth Low Energy is used to enable **real-time attendee discovery within event spaces**.

When a user enables discovery, their device broadcasts a presence signal that allows nearby participants to detect them.

Broadcast signals may include:

- Event identifier
- Attendee identifier

This enables nearby devices to detect other participants within the same event.

---

## BLE Proximity Detection

Devices running the Gathr application continuously scan for nearby BLE broadcasts.

This allows the system to detect nearby attendees and display them within the mobile application.

Proximity detection enables:

- Nearby attendee discovery
- Networking opportunities
- Community interaction

---

# Interaction Between Physical and Digital Systems

The physical interaction layer works in coordination with the mobile application and backend services.

Typical interaction flow:

1. The user interacts with physical infrastructure (NFC tag or BLE broadcast).
2. The mobile application reads the interaction data.
3. The data is sent to backend services for validation.
4. The backend verifies identity and event participation.
5. The application updates the user's event status or networking view.

---

# Privacy and User Control

User privacy is an important consideration when interacting with physical event infrastructure.

Several mechanisms ensure that users remain in control of their visibility.

### Opt-in BLE Discovery

BLE discovery is **disabled by default**.

Users must explicitly enable discovery during an event to allow nearby attendee detection.

---

### Event-Scoped Interactions

BLE broadcasts and NFC check-ins are scoped to specific events.

This ensures that interactions remain relevant and prevents unintended device discovery outside event contexts.

---

### Future Privacy Enhancements

Future improvements may include **ephemeral broadcast identifiers** that rotate periodically.

Benefits include:

- Preventing long-term device tracking
- Improving user privacy
- Limiting exposure outside event environments

---

# Advantages of Physical Interaction Infrastructure

Integrating physical infrastructure with mobile applications provides several advantages.

### Seamless Event Participation

Tap-based NFC interactions allow attendees to check into events quickly and intuitively.

### Real-Time Networking

BLE proximity detection enables attendees to discover nearby participants and communities.

### Reduced Operational Friction

Event organizers can manage attendance and interactions without relying on manual systems.

### Sustainable Infrastructure

Reusable NFC tags reduce event waste and enable more environmentally friendly event management.

---

# Summary

The **Physical Interaction Layer** enables Gathr to bridge the gap between digital identity and real-world participation.

By combining mobile device capabilities with lightweight event infrastructure, the system creates a seamless environment where attendees can interact with events, communities, and each other through simple physical actions such as tapping an NFC tag or discovering nearby devices.