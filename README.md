# Möykky Talk

Your conversations. Your connections. Your infrastructure.

Möykky Talk is the communication and collaboration application of the Möykky ecosystem.

This repository is a fork of Nextcloud Talk, adapted to become the unified communication experience for Möykky.

Möykky Talk enables users to communicate through messaging, voice calls and video meetings using their own Möykky infrastructure.

## Project vision

Möykky is an Always-On Computer that combines personal computing with continuously running digital services.

Möykky Talk provides a private communication environment for individuals, families and organisations.

Conversations and collaboration take place through infrastructure controlled by the customer rather than relying entirely on third-party hosted communication platforms.

One computer. One communication environment. Your own infrastructure.

## Purpose

Möykky Talk is designed to provide a modern and reliable communication experience across the Möykky ecosystem.

The application aims to bring messaging, voice communication and video meetings together in one consistent interface.

## Core principles

- Self-hosted first – communication services run on customer-controlled infrastructure.
- Privacy – conversations and communication data remain under customer control.
- Real-time communication – messaging, voice and video in one application.
- One Möykky identity – consistent access across supported devices.
- Open standards – interoperability wherever practical.
- Upstream awareness – preserve useful Nextcloud improvements and security fixes.
- Integrated experience – work naturally with the wider Möykky ecosystem.

## Planned capabilities

- Private and group conversations.
- Real-time messaging.
- Voice calls.
- Video calls.
- Group meetings.
- Screen sharing.
- File and media sharing.
- Notifications.
- Conversation management.
- Mobile communication.
- Meeting links and invitations.
- Integration with Möykky Contacts and Calendar.

## Planned integration

Möykky Talk is intended to integrate with:

- Möykky Contacts – contact discovery and participant selection.
- Möykky Calendar – meeting scheduling and invitations.
- Möykky Mail – communication links and meeting invitations.
- Möykky Files – file sharing.
- Väinö OS – identity, notifications and system integration.
- Möykky Mobile – mobile messaging and calls.
- Möykky Desktop – desktop communication experience.

## Security and privacy

Communication security is a core requirement.

Development priorities include:

- Secure connections.
- Access control and authentication.
- Secure file sharing.
- Protection of stored communication data.
- Transparent privacy settings.
- Evaluation of end-to-end encryption capabilities and limitations.

Encryption claims must accurately reflect the actual protection provided by each communication mode.

## Infrastructure considerations

Real-time communication has specific infrastructure requirements.

The Möykky implementation must evaluate:

- TURN and STUN connectivity.
- NAT traversal.
- Video and audio performance.
- Network bandwidth.
- Group call scalability.
- Background notifications.
- Service availability and monitoring.

The goal is to make communication work reliably without requiring customers to become network administrators.

## Development priorities

1. Establish Möykky branding and application identity.
2. Review upstream architecture, licensing and dependencies.
3. Integrate with Väinö OS identity and service management.
4. Validate messaging and notification functionality.
5. Test voice and video communication.
6. Evaluate TURN/STUN infrastructure requirements.
7. Integrate with Möykky Contacts, Calendar and Files.
8. Develop a consistent desktop and mobile experience.

## Relationship with upstream

This project is based on Nextcloud Talk (Spreed).

Original repository:

https://github.com/nextcloud/spreed

Möykky aims to preserve useful upstream functionality, security improvements and compatibility while developing its own product identity.

Where possible, Möykky-specific functionality will remain separate from the upstream application core.

## Development status

Early development / fork established.

The project is currently being evaluated and adapted for the Möykky ecosystem.

Features and integrations described in this README represent development goals and are not necessarily implemented yet.

## Licensing

This project is derived from Nextcloud Talk.

The applicable upstream license, copyright notices, third-party dependencies and licensing obligations must be preserved and reviewed before redistribution.

See the repository's license files and the original Nextcloud Talk project for details.

## About Möykky

Möykky is an Always-On Computer designed to give individuals and organisations ownership of their digital infrastructure.

Väinö OS provides the operating system and service management.

Möykky Mail Server provides self-hosted email infrastructure.

Möykky Mail provides the email experience.

Möykky Calendar provides the calendar experience.

Möykky Contacts provides the unified address book.

Möykky Files provides personal and professional file storage.

Möykky Notes provides private, synchronised note-taking.

Möykky Talk provides private messaging, voice and video communication.

The goal is to make owning your own digital infrastructure simple.

---

Part of the Möykky ecosystem.