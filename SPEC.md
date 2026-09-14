# Synodos Play — Product and Technical Specification

**Document status:** Implementation baseline  
**Organization:** Holon Technologies  
**Product:** Synodos Play  
**Version:** 1.2  
**Primary architecture:** Native-first, local-first, selectively decentralized  
**Primary desktop platform:** Windows  
**Primary hub platform:** Linux  
**Mobile platforms:** Android and iOS  
**Deployment:** Docker Compose  

---

## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Product Principles](#2-product-principles)
- [3. Goals](#3-goals)
- [4. Non-Goals for the Initial Stable Release](#4-non-goals-for-the-initial-stable-release)
- [5. Core Architecture Decisions](#5-core-architecture-decisions)
- [6. System Components](#6-system-components)
- [7. Roles and Deployment Administration](#7-roles-and-deployment-administration)
- [8. Deployment Modes](#8-deployment-modes)
- [9. Identity and Authorization](#9-identity-and-authorization)
- [10. Group Management](#10-group-management)
- [11. Invitations](#11-invitations)
- [12. Event Planning](#12-event-planning)
- [13. Live Event Coordination](#13-live-event-coordination)
- [14. Event Chat](#14-event-chat)
- [15. Ranked-Choice Game Voting](#15-ranked-choice-game-voting)
- [16. Fair Team Generation](#16-fair-team-generation)
- [17. Game Catalog](#17-game-catalog)
- [18. Steam Integration](#18-steam-integration)
- [19. IGDB and Twitch Integration](#19-igdb-and-twitch-integration)
- [20. Packages and Distribution Rights](#20-packages-and-distribution-rights)
- [21. P2P Package Distribution](#21-p2p-package-distribution)
- [22. Game-Server Management](#22-game-server-management)
- [23. Synodos Play Mobile Requirements](#23-synodos-play-mobile-requirements)
- [24. Synodos Play Web Requirements](#24-synodos-play-web-requirements)
- [25. Signed Operation Model](#25-signed-operation-model)
- [26. Iroh Protocols](#26-iroh-protocols)
- [27. Local Persistence](#27-local-persistence)
- [28. Kameo Runtime](#28-kameo-runtime)
- [29. User Interface](#29-user-interface)
- [30. Notifications](#30-notifications)
- [31. Security Requirements](#31-security-requirements)
- [32. Privacy Requirements](#32-privacy-requirements)
- [33. Audit Trail](#33-audit-trail)
- [34. Docker Compose Deployment](#34-docker-compose-deployment)
- [35. Backup and Restore](#35-backup-and-restore)
- [36. Observability](#36-observability)
- [37. Repository Structure](#37-repository-structure)
- [38. Testing Strategy](#38-testing-strategy)
- [39. Performance Targets](#39-performance-targets)
- [40. Implementation Plan](#40-implementation-plan)
- [41. Initial Release Acceptance Criteria](#41-initial-release-acceptance-criteria)
- [42. Required Architecture Decision Records](#42-required-architecture-decision-records)
- [43. Definition of Done](#43-definition-of-done)
- [44. Recommended First Implementation Slice](#44-recommended-first-implementation-slice)
- [45. Deferred Remote LAN Overlay](#45-deferred-remote-lan-overlay)

---

## 1. Purpose

Synodos Play is a self-hosted application for planning and running in-person, online, and hybrid gaming events.

### 1.1 Product identity and name

**Synodos Play** is a Holon Technologies application. The name comes from the Ancient Greek *synodos* (σύνοδος), meaning an assembly, gathering, or meeting together. It reflects autonomous people and devices coming together to coordinate events, share resources, make collective decisions, form fair teams, and play.

The canonical public names and technical identifiers are:

```text
Organization:    Holon Technologies
Product:         Synodos Play
Desktop app:     Synodos Play Desktop
Mobile app:      Synodos Play Mobile
Hub service:     Synodos Play Hub
Browser client:  Synodos Play Web
Repository:      synodos-play
Primary binary:  synodos
Protocol prefix: synodos.*
```

User-facing interfaces should prefer clear terms such as **group**, **event**, **remote LAN**, and **game server**. Developer-facing protocols and service identifiers use the `synodos` namespace consistently.

It replaces the disconnected combination of calendar polls, group chats, spreadsheets, shared folders, game-library lists, file servers, and game-server control panels that groups commonly use to organize LAN parties.

The application supports the complete event lifecycle:

1. Create and manage a group of players.
2. Propose and vote on possible event dates.
3. Confirm attendance.
4. Maintain an event-specific group chat.
5. Track arrival, setup, and readiness during the event.
6. Maintain a shared game catalog.
7. Synchronize Steam libraries and game playtime.
8. Import game metadata from IGDB through Twitch application credentials.
9. Select the next game through ranked-choice voting or manual selection.
10. Generate fair teams for the selected game.
11. Distribute approved game packages, installers, patches, maps, mods, and configuration bundles.
12. Start and stop dedicated game servers through Calagopus.
13. Preserve event history, votes, team assignments, match results, chat, and audit data.

Synodos Play must work for a small group running a dedicated Synodos Play Hub on an old PC, while also supporting a multi-group community deployment.

---

## 2. Product Principles

The product must follow these principles:

- Core LAN operation must not require public internet access.
- Synodos Play Desktop is encouraged but not required for basic participation.
- Native clients should remain useful during temporary Synodos Play Hub outages.
- The Synodos Play Hub remains authoritative where one canonical decision is required.
- Direct local peer transfers should be preferred over relay or internet transfers.
- Users control downloading, seeding, installation, and executable launching.
- DRM-free does not automatically mean redistributable.
- Steam, Twitch, IGDB, push-notification services, and Calagopus enhance the product but must not be required for core planning, chat, or voting.
- Group administration should remain lightweight.
- The interface should be modern, sleek, gamer-focused, and accessible.
- Client timestamps must not be trusted for security-sensitive ordering.
- Durable state must be committed before it is presented as final.
- Peer-to-peer replication must never bypass application authorization.
- The system should use explicit, versioned protocols and deterministic domain rules.

---

## 3. Goals

### 3.1 Primary goals

- Provide one integrated application for LAN planning and execution.
- Support local-first operation on desktop and mobile clients.
- Support peer-to-peer package distribution over LAN and internet.
- Keep membership, voting, team publication, and game-server control predictable and auditable.
- Allow one Synodos Play Hub to host one or multiple groups.
- Make self-hosting practical through Docker Compose.
- Share as much Rust domain and synchronization code as practical across Hub, desktop, and mobile applications.

### 3.2 Secondary goals

- Support offline reads and safe offline writes.
- Support optional browser participation.
- Use Steam ownership and playtime to improve game readiness and fair-team generation.
- Use IGDB metadata to reduce manual catalog work.
- Preserve a path toward additional desktop platforms and server providers.

---

## 4. Non-Goals for the Initial Stable Release

The initial stable release does not include:

- Public social-network discovery.
- Matchmaking with strangers.
- Federation between unrelated Synodos Play Hubs.
- Automatic multi-Hub consensus or leader election.
- Automatic Hub failover.
- Voice or video chat.
- General-purpose file sharing.
- Unrestricted chat attachments.
- Tournament brackets.
- Payments or game purchasing.
- License circumvention.
- Arbitrary remote shell execution.
- Automatic execution of untrusted installers.
- Kubernetes deployment.
- Podman Compose support.
- Native Linux desktop client.
- Steam Deck-specific client.
- Automated migration of running game servers between hosts.
- A virtual remote-LAN overlay that tunnels arbitrary game traffic between remote participants. This is a planned post-initial-release capability.

---

## 5. Core Architecture Decisions

### 5.1 Native-first clients

The primary Windows application is Synodos Play Desktop, not a browser paired with a separate agent.

Synodos Play Desktop contains:

- Dioxus desktop UI.
- Local SQLite projections.
- Iroh endpoint and synchronization.
- Package cache.
- P2P package transfer and seeding.
- Installed-game detection.
- Installation assistance.
- Optional game launching.
- Tray and background operation.

The mobile application is a first-class coordination client with local data, Iroh synchronization while active, and platform push notifications while suspended.

### 5.2 Local-first data

Every native client maintains a local copy of authorized group data.

Native clients can:

- Read synchronized events, chat, games, votes, and team assignments offline.
- Create safe offline operations.
- Synchronize later with the Hub or another authorized peer.
- Rebuild local projections from signed operation history.

### 5.3 Selective decentralization

The system distinguishes three consistency categories.

#### Mergeable collaborative state

Examples:

- Chat messages.
- Chat edits and tombstones.
- Date availability.
- Attendance.
- Member game preferences.
- Event notes.
- Preparation checklists.
- Team proposals.
- Package-provider announcements.

These may be created offline and synchronized later.

#### Coordinator-finalized state

Examples:

- Membership and organizer changes.
- Event lifecycle transitions.
- Final event date.
- Vote opening, ballot acceptance, vote closure, and final result.
- Official team publication and revision.
- Package approval and revocation.
- Server automation authorization.

Peers may create proposals or requests, but the Synodos Play Hub publishes the canonical decision.

#### Single-owner operational state

Examples:

- Calagopus credentials.
- Server instance operations.
- Server port allocation.
- Hub backups.
- External API credentials.
- Push-notification credentials.
- Deployment configuration.

This state is owned by the Synodos Play Hub.

### 5.4 One authoritative Hub per group

Each group has one authoritative Synodos Play Hub at a time.

A Synodos Play Hub installation may host:

- One active group in single-group mode.
- Multiple isolated groups in multi-group mode.

### 5.5 Iroh-native networking

Native cross-device communication uses Iroh.

The application uses:

- Custom Iroh protocols for synchronization and coordinator commands.
- Iroh Blobs for content-addressed package transfer.
- Iroh Gossip for ephemeral announcements and presence.
- Iroh endpoint identities for device-level network identity.

SQLite files are never synchronized directly.

### 5.6 Signed operation log

Shared application state is represented as immutable signed operations.

SQLite is used locally for:

- Operation persistence.
- Materialized projections.
- Indexes and pagination.
- Search.
- Local settings.
- Transfer state.
- Device-only information.

### 5.7 Dioxus native interfaces

Dioxus is the initial desktop and mobile UI framework.

The domain, operation, synchronization, authorization, and projection layers must not depend on Dioxus.

### 5.8 Kameo process-local actors

Kameo is used for supervised local workflows inside each executable.

Kameo actor references are not transmitted between devices and Kameo distributed actors are not used as the application protocol.

### 5.9 External integrations live on the Hub

Steam Web API, Twitch credentials, IGDB requests, APNs, FCM, and Calagopus access are handled by the Synodos Play Hub.

API secrets and service tokens are never replicated to clients.

### 5.10 Deferred remote-LAN overlay

Remote LAN functionality is a planned post-initial-release capability. It will be implemented as an internal, event-scoped virtual network built on the existing Synodos Play Iroh endpoint, device identity, membership, and authorization model.

The project may study and selectively adapt MIT-licensed implementation ideas from [`rustonbsd/iroh-lan`](https://github.com/rustonbsd/iroh-lan), but it will not make that project a mandatory runtime dependency, promise wire compatibility, or adopt its shared-password identity model.

The deferred subsystem must:

- Reuse Iroh for encrypted peer connectivity and NAT traversal.
- Reuse established TUN and Wintun crates rather than reimplementing virtual-interface drivers.
- Use signed, expiring event-scoped join grants.
- Support explicit Hub game-server routes without exposing the physical LAN, Docker control plane, other groups, or the public internet.
- Run privileged interface operations through a narrowly scoped helper rather than elevating the full desktop UI.
- Remain optional and disabled by default until its separate implementation phase.

---

## 6. System Components

### 6.1 Synodos Play Desktop for Windows

Synodos Play Desktop provides:

- Full group and event interface.
- Local-first synchronized state.
- Event planning and chat.
- Ranked-choice voting.
- Fair-team generation and proposals.
- Package download and seeding.
- Installed-game detection.
- Game installation readiness.
- Optional game launch.
- Steam linking initiation.
- Native notifications.
- Diagnostics.

### 6.2 Synodos Play Mobile

The Android and iOS application provides:

- Group selection.
- Event planning.
- Date availability.
- Attendance.
- Event chat and mentions.
- Live status updates.
- Ranked voting.
- Fair-team participation and organizer controls.
- Game catalog browsing.
- Steam ownership and desktop readiness views.
- Server state and organizer confirmation.
- QR-code and deep-link flows.
- Local cached data.
- Safe offline operation queues.
- APNs or FCM notifications.

The mobile application does not initially:

- Download game packages.
- Seed game packages.
- Detect installed PC games.
- Install or launch games.

### 6.3 Synodos Play Hub for Linux

The Synodos Play Hub is:

- The authoritative coordinator for hosted groups.
- An always-online Iroh peer.
- A complete authorized replica.
- The initial package seed.
- The Steam and IGDB gateway.
- The APNs and FCM notification gateway.
- The Calagopus controller.
- The backup source.
- The host for Synodos Play Web.

### 6.4 Synodos Play Web

Synodos Play Web is the optional browser gateway and supports installation-free access to:

- Authentication.
- Group and event views.
- Proposed-date voting.
- Attendance.
- Event chat.
- Live status.
- Ranked voting.
- Team assignment viewing and confirmation.
- Basic organizer controls.
- Game catalog.
- HTTP package downloads.
- Server state.

It does not provide:

- Full local-first replication.
- P2P package seeding.
- Game detection.
- Game launching.

The recommended browser implementation is Axum with server-rendered HTML, progressively enhanced interactions, and server-sent updates.

### 6.5 Calagopus

Calagopus is the initial game-server provider.

It is deployed separately but controlled only through the Synodos Play Hub’s provider adapter.

---

## 7. Roles and Deployment Administration

### 7.1 Member

Members can:

- View group and event information.
- Participate in date voting and attendance.
- Send event-chat messages.
- Update live status.
- Create game votes when policy permits.
- Submit ranked ballots.
- Create private or shared team proposals.
- Confirm or request changes to official teams.
- Browse games.
- Download approved packages.
- Seed packages when enabled.
- Register and revoke their own devices.
- Link and unlink their own Steam account.

### 7.2 Organizer

Organizers have all member capabilities and can additionally:

- Modify group settings.
- Invite and remove members.
- Promote members and demote organizers.
- Create and manage events.
- Finalize event dates.
- Start and complete live events.
- Moderate chat.
- Publish official teams.
- Manage the game catalog.
- Approve package versions.
- Configure server mappings.
- Start, stop, and restart servers.
- Configure voting, team-balancing, and automation policies.
- Review audit events.
- Export group data.

All organizers in a group have equal application permissions.

The final organizer cannot be removed or demoted.

### 7.3 Hub Operator

The Hub Operator manages:

- Docker Compose.
- Storage.
- TLS.
- Backups and restore.
- Upgrades.
- Steam API credentials.
- Twitch and IGDB credentials.
- APNs and FCM credentials.
- Calagopus connectivity.
- Relay configuration.

Hub Operator is not a normal group role and does not automatically grant group membership.

---

## 8. Deployment Modes

### 8.1 Single-group mode

Single-group mode hosts exactly one active group.

Requirements:

- First-run setup creates the group and first organizer.
- Group list and group selector are hidden.
- Users are routed directly to the group dashboard.
- Invitations automatically target the configured group.
- Instance branding may use group branding.
- The schema remains compatible with multi-group mode.

A single-group installation can be upgraded to multi-group mode without data loss.

### 8.2 Multi-group mode

Multi-group mode supports multiple isolated groups.

Requirements:

- Users may belong to multiple groups.
- Roles are independent per group.
- A group selector is displayed.
- Events, chat, packages, games, servers, and policies are isolated by group.
- Each hosted group uses the Hub as its authoritative coordinator.

### 8.3 Multi-group to single-group conversion

Conversion requires:

- Selection of the retained group.
- Export, migration, or deletion of other groups.
- Explicit Hub Operator confirmation.
- A successful backup.

---

## 9. Identity and Authorization

### 9.1 Application user identity

A Synodos Play user has an application-level signing identity separate from Steam and separate from device keys.

A user record contains:

- User ID.
- Display name.
- Optional username.
- Optional email.
- Optional avatar.
- User signing public key.
- Linked external identities.
- Locale and time zone.
- Account state.

### 9.2 Device identity

Every native installation has a separate device key and Iroh Endpoint ID.

A device record contains:

- Device ID.
- User ID.
- Iroh Endpoint ID.
- Device name.
- Platform.
- Application version.
- Capabilities.
- Created time.
- Last seen.
- Revocation state.

Device private keys must use platform-appropriate secure storage.

### 9.3 Membership certificate

```rust
pub struct MembershipCertificate {
    pub group_id: GroupId,
    pub member_id: MemberId,
    pub user_id: UserId,
    pub role: GroupRole,
    pub membership_epoch: u64,
    pub issued_at: Timestamp,
    pub expires_at: Option<Timestamp>,
    pub coordinator_signature: Signature,
}
```

### 9.4 Device authorization

```rust
pub struct DeviceAuthorization {
    pub user_id: UserId,
    pub device_id: DeviceId,
    pub endpoint_id: EndpointId,
    pub capabilities: DeviceCapabilities,
    pub issued_at: Timestamp,
    pub revoked_at: Option<Timestamp>,
    pub user_signature: Signature,
    pub coordinator_signature: Signature,
}
```

### 9.5 Revocation

The Hub publishes signed revocation operations for:

- Membership removal.
- Role changes.
- Device revocation.
- Invitation revocation.
- Package approval revocation.

Peers reject operations authored outside the relevant authorization window.

### 9.6 Pairing

Native-device pairing uses a short-lived, single-use code, QR code, or deep link.

The pairing flow must:

- Bind the device to the intended user.
- Bind the request to the intended Hub.
- Expire.
- Prevent replay.
- Require explicit local confirmation.

---

## 10. Group Management

A group contains:

- Group ID.
- Name.
- Slug.
- Description.
- Logo.
- Accent color.
- Default time zone.
- Creation timestamp.
- State.
- Group policies.

Group states:

- Active.
- Archived.
- Pending deletion.

Organizers can:

- Edit group details.
- Create and revoke invitations.
- Remove members.
- Promote and demote members.
- Configure voting rules.
- Configure team-balancing rules.
- Configure chat behavior.
- Configure package-sharing rules.
- Configure server automation.
- Configure Steam-library visibility defaults.
- Export group data.

---

## 11. Invitations

An invitation contains:

- Invitation ID.
- Group ID.
- Intended role.
- Creator.
- Expiration.
- Maximum uses.
- Current uses.
- Optional intended user.
- Revocation state.

Supported forms:

- URL.
- Short code.
- QR code.

Requirements:

- Invitations expire.
- Invitations are revocable.
- Invitation use is rate-limited.
- The default role is member.
- Organizer invitations require explicit selection.
- Invitation payloads do not contain long-term credentials.

---

## 12. Event Planning

### 12.1 Event types

- In-person.
- Online.
- Hybrid.

### 12.2 Event fields

An event contains:

- Event ID.
- Group ID.
- Name.
- Description.
- Event type.
- Physical location.
- Online connection details.
- Default time zone.
- Proposed dates.
- Final start and end time.
- Registration deadline.
- Expected participant count.
- Maximum participants.
- Member-visible notes.
- Organizer notes.
- Lifecycle state.
- Version.
- Creation and update timestamps.

### 12.3 Event lifecycle

```text
Draft
  -> Planning
  -> Scheduled
  -> Live
  -> Completed

Draft | Planning | Scheduled
  -> Cancelled
```

Only organizers can transition the event lifecycle.

### 12.4 Proposed dates

A date proposal contains:

- Proposal ID.
- Start time.
- End time.
- Time zone.
- Label.
- Note.
- Creator.
- State.

Members respond:

- Available.
- Maybe.
- Unavailable.
- No response.

Members may change responses while voting is open.

### 12.5 Date recommendation

Default score:

```text
Available   = 2
Maybe       = 1
Unavailable = 0
No response = 0
```

The UI displays:

- Total score.
- Available count.
- Maybe count.
- Unavailable count.
- Missing responses.
- Organizer conflicts.

An organizer selects the final date.

Original proposals and responses remain available in history.

### 12.6 Attendance

After scheduling, members respond:

- Attending.
- Maybe attending.
- Not attending.
- No response.

Optional fields:

- Expected arrival.
- Expected departure.
- Participation mode.
- Guest count.
- Note.

Attendance is distinct from date availability.

---

## 13. Live Event Coordination

### 13.1 Live session

Starting an event activates:

- Participant presence.
- Participant status.
- Event chat.
- Game voting.
- Team selection.
- Download readiness.
- Server control.
- Announcements.
- Live activity history.

### 13.2 Participant status

Statuses include:

- Ready.
- On the way.
- Arrived.
- Setting up.
- Installing or updating.
- Eating or on break.
- Temporarily unavailable.
- Leaving.
- Cancelled.

A status update contains:

- Member ID.
- Status.
- Optional note.
- Optional expected arrival.
- Optional expected-ready time.
- Source device.
- Logical revision.
- Coordinator acknowledgement where applicable.

### 13.3 Distinct state concepts

The system distinguishes:

- Device connected.
- User online.
- User attending.
- User physically present.
- User ready to game.
- User eligible for a vote.
- User included in a team session.

### 13.4 Stale status

The default stale period is two hours.

A stale status remains visible but is marked as unconfirmed.

---

## 14. Event Chat

### 14.1 Chat model

Every event has one isolated chat.

The chat is:

- Persistent.
- Replicated.
- Available offline after synchronization.
- Independent of package transfer.
- Available to authorized event participants.

### 14.2 Message types

- Member message.
- Organizer announcement.
- System event.
- Vote notification.
- Team notification.
- Server notification.
- Package notification.

### 14.3 Message operations

```rust
pub struct ChatMessageCreated {
    pub message_id: MessageId,
    pub event_id: EventId,
    pub author_member_id: MemberId,
    pub body: String,
    pub reply_to: Option<MessageId>,
    pub logical_clock: u64,
}
```

Edits and deletions are separate immutable operations:

- `ChatMessageEdited`.
- `ChatMessageDeleted`.
- `ChatMessageModerated`.

### 14.4 Ordering

Display ordering uses:

1. Causal dependency where available.
2. Logical clock.
3. Author device ID.
4. Operation ID.

Wall-clock timestamps are displayed but are not the only ordering authority.

### 14.5 Message states

- Pending.
- Synchronized.
- Accepted.
- Rejected.
- Moderated.

### 14.6 Editing

The default edit window is 15 minutes.

Editing creates a new revision operation.

### 14.7 Deletion

Deletion creates a tombstone.

Normal views display:

```text
Message removed
```

Organizer moderation is audited.

### 14.8 Announcements

Organizer announcements:

- Use a distinct presentation.
- May be pinned.
- Generate notifications.
- Remain in chat history.

### 14.9 Mentions

Mentions use stable member IDs internally.

The UI may render `@display-name`.

### 14.10 Unread state

Each member stores a read cursor per event.

The UI displays:

- Unread count.
- Direct mention indicator.
- First unread message.
- Event-level unread state.

### 14.11 Formatting

Supported:

- Plain text.
- Line breaks.
- Inline code.
- Code blocks.
- Safe links.
- Mentions.

Not initially supported:

- Raw HTML.
- General attachments.
- Link previews.
- Voice messages.
- Threads.

---

## 15. Ranked-Choice Game Voting

### 15.1 Voting method

Game selection uses instant-runoff ranked-choice voting.

Members rank one or more candidate games.

### 15.2 Vote opening

The Hub publishes a signed `VoteOpened` operation.

```rust
pub struct VoteOpened {
    pub vote_id: VoteId,
    pub event_id: EventId,
    pub candidates: Vec<GameId>,
    pub eligible_members: Vec<MemberId>,
    pub opens_at: Timestamp,
    pub closes_at: Timestamp,
    pub quorum: QuorumRule,
    pub interim_visibility: InterimVisibility,
    pub tie_break_seed_commitment: Hash,
    pub coordinator_signature: Signature,
}
```

### 15.3 Vote creation policy

Configurable:

- Any ready member.
- Organizers only.
- Ready members with organizer approval.

Default:

- Any ready member can create a vote.
- Only one active game-selection vote exists per event.

### 15.4 Eligibility

Default eligibility requires:

- Active group membership.
- Event participation.
- Ready status when the vote opens.

The eligibility snapshot remains fixed during the vote.

### 15.5 Ballot

```rust
pub struct BallotSubmitted {
    pub vote_id: VoteId,
    pub member_id: MemberId,
    pub revision: u64,
    pub ranking: Vec<GameId>,
    pub authored_at: Timestamp,
    pub operation_id: OperationId,
    pub device_signature: Signature,
}
```

A ballot may travel directly to the Hub, through another peer, or through later synchronization.

A ballot is not official until acknowledged by the Hub.

### 15.6 Ballot validation

Reject ballots that:

- Come from an ineligible member.
- Arrive after closure.
- Contain duplicate candidates.
- Contain unknown candidates.
- Have an invalid signature.
- Use an obsolete membership epoch.
- Have a lower revision than an accepted ballot.
- Reuse a conflicting operation ID.

### 15.7 Counting

1. Count each ballot for its highest-ranked remaining candidate.
2. A candidate wins with more than half of active, non-exhausted ballots.
3. If no candidate wins, eliminate the lowest candidate.
4. Transfer affected ballots.
5. Repeat until a winner exists.
6. Mark ballots exhausted when no ranked candidate remains.

### 15.8 Quorum

Configurable:

- Minimum ballot count.
- Percentage of eligible voters.
- Both.
- Disabled.

Default:

- 50% of eligible voters, rounded up.

A result without quorum is non-binding unless an organizer confirms it.

### 15.9 Tie resolution

1. Compare previous-round totals.
2. Compare earlier rounds in reverse order.
3. Compare original first-preference totals.
4. Use a deterministic draw from the precommitted seed.
5. Record the tie resolution.

A group may require organizer resolution instead of the final draw.

### 15.10 Finalization

```rust
pub struct VoteFinalized {
    pub vote_id: VoteId,
    pub accepted_ballots: Vec<OperationId>,
    pub rounds: Vec<CountingRound>,
    pub winner: Option<GameId>,
    pub quorum_reached: bool,
    pub closure_reason: VoteClosureReason,
    pub tie_breaks: Vec<TieBreakRecord>,
    pub seed_reveal: Option<[u8; 32]>,
    pub coordinator_signature: Signature,
}
```

Peers independently verify:

- Ballot signatures.
- Eligibility.
- Ballot revisions.
- Tally calculation.
- Tie-break commitment.
- Coordinator signature.

### 15.11 Interim results

Configurable:

- Participation count only.
- First-preference totals.
- Full provisional result.
- Hidden.

Default:

- Participation count only.

### 15.12 Manual game selection

Organizers may manually select a game without a vote.

Manual selection is recorded as a signed coordinator operation with:

- Selected game.
- Organizer.
- Reason or note.
- Timestamp.
- Event state version.

### 15.13 Post-selection workflow

After a binding vote or manual selection:

- Mark the game as selected.
- Publish a chat system message.
- Show missing installations.
- Show packages.
- Start team selection.
- Recommend a mapped server.
- Request organizer startup confirmation.
- Automatically start when policy permits.

Server failure never changes the recorded game selection.

---

## 16. Fair Team Generation

### 16.1 Purpose

After a game is selected through voting or manual selection, the application can generate fair teams.

The feature supports:

- Two or more teams.
- Equal or unequal team sizes.
- Asymmetric games.
- Required and preferred roles.
- Friend or party constraints.
- Separation constraints.
- Unknown or incomplete skill information.
- Late joiners and departures.
- Manual team creation.

### 16.2 Team session

A team session contains:

- Team session ID.
- Event ID.
- Selected game ID.
- Participant snapshot.
- Number of teams.
- Team-size rules.
- Role rules.
- Balancing profile.
- Constraints.
- Generated proposals.
- Official assignment.
- Revisions.
- Participant confirmations.
- Optional server instance.

### 16.3 Team candidates

Candidates are event participants who can be assigned.

Candidate states:

- Included.
- Excluded.
- Undecided.
- Substitute.
- Spectator.
- Game master.

By default, Ready members are included, but participants should be able to confirm whether they are joining the selected game.

### 16.4 Team configuration

Supported settings:

- Team count.
- Minimum and maximum team size.
- Equal-size requirement.
- Maximum size difference.
- Fixed asymmetric sizes.
- Team names.
- Required roles.
- Optional roles.
- Substitute bench.
- Unassigned pool.

Default maximum team-size difference is one unless the game preset requires equal or asymmetric teams.

### 16.5 Game presets

Game catalog entries can define reusable presets.

Examples:

```text
Two-team competitive match
- 2 teams
- Equal size
- Maximum difference: 0

Asymmetric game
- Team A: 1 player
- Team B: remaining players

Three-faction strategy game
- 3 teams
- Maximum difference: 1
```

### 16.6 Fairness inputs

The balancing engine may use:

- Game-specific skill estimate.
- Steam lifetime playtime.
- Steam recent playtime.
- Self-reported experience.
- Organizer assessment.
- Previous match results.
- General transferable skill.
- Previous teammate and opponent history.
- Preferred roles.
- Required roles.
- Play-together preferences.
- Play-apart preferences.
- Device and installation readiness.
- Local or remote participation.
- Rating confidence.

Not every input is required.

### 16.7 Skill and experience separation

The model distinguishes game experience from demonstrated skill.

```rust
pub struct GameExperienceProfile {
    pub steam_lifetime_minutes: Option<u64>,
    pub steam_recent_minutes: Option<u64>,
    pub normalized_playtime: Option<f32>,
    pub self_assessment: Option<ExperienceCategory>,
    pub organizer_assessment: Option<ExperienceCategory>,
    pub external_experience_note: Option<String>,
    pub last_steam_sync_at: Option<Timestamp>,
}

pub struct GameSkillProfile {
    pub estimated_skill: Option<f32>,
    pub confidence: f32,
    pub recorded_matches: u32,
    pub source: SkillEstimateSource,
    pub last_updated_at: Timestamp,
}
```

Steam playtime belongs to the experience profile.

Recorded match performance belongs to the skill profile.

### 16.8 Steam playtime as an experience signal

Steam playtime is a primary initial game-specific experience signal, but it is not a direct skill score.

The Hub should synchronize:

- Steam AppID.
- Lifetime playtime in minutes.
- Recent playtime in minutes where available.
- Last synchronization.
- Library visibility state.
- Game mapping confidence.

Missing data must be distinguished from confirmed zero playtime.

Possible states:

- Confirmed zero playtime.
- No Steam ownership.
- Library private or unavailable.
- Game not mapped.
- Playtime unavailable.
- Non-Steam experience reported.

### 16.9 Steam game and edition mapping

One Synodos Play game may map to multiple Steam AppIDs.

Each mapping specifies whether playtime:

- Counts fully.
- Counts partially.
- Does not count.
- Is shown separately.
- Represents dedicated-server tooling.

Organizer-confirmed mappings override automatic matching.

### 16.10 Playtime normalization

Raw playtime must not be used linearly.

The initial model uses diminishing returns:

```text
normalized_playtime =
    log(1 + lifetime_hours)
    /
    log(1 + configured_hour_cap)
```

The result is clamped to `0.0..=1.0`.

The initial hour cap should default to approximately 1,000 hours.

The formula and cap are versioned in the balancing profile.

### 16.11 Experience bands

Suggested display bands:

```text
No recorded experience    0 hours
New                       less than 5 hours
Familiar                   5–25 hours
Experienced               25–100 hours
Very experienced          100–500 hours
Veteran                   more than 500 hours
Unknown                   unavailable or private
```

The engine uses normalized values rather than display categories.

### 16.12 Recent playtime

Recent playtime provides a bounded familiarity bonus.

It must:

- Be capped.
- Never dominate lifetime experience.
- Decay when stale.
- Be disabled when unavailable.
- Never turn an unknown player into a confirmed beginner.

### 16.13 Effective balancing estimate

The initial source priority is:

1. Sufficient recorded match history.
2. Organizer-reviewed game-specific assessment.
3. Steam playtime experience.
4. Member self-assessment.
5. General transferable skill.
6. Neutral unknown estimate.

Available signals are combined using confidence-weighted normalization.

Steam playtime has high influence when no match history exists, but its influence decreases as reliable match results accumulate.

### 16.14 Unknown experience

Unknown experience must not be treated as low skill.

The default neutral estimate is the group median for the game, falling back to the group-wide median.

Unknown and low-confidence players should be distributed across teams where practical.

### 16.15 Non-Steam experience

Members may report experience from:

- DRM-free copies.
- GOG.
- Epic Games Store.
- Standalone releases.
- Consoles.
- Earlier editions.
- Open-source versions.
- Previous LAN events.

Self-reported values are labeled by source.

### 16.16 Balancing objective

The engine minimizes a versioned weighted cost including:

- Total estimated skill imbalance.
- Average estimated skill imbalance.
- Experience imbalance.
- Team-size imbalance.
- Role imbalance.
- Repeated teammate penalty.
- Soft-constraint penalty.
- Confidence and unknown-player imbalance.

Conceptually:

```text
fairness cost =
    skill imbalance
  + experience imbalance
  + size imbalance
  + role imbalance
  + repeated-pairing penalty
  + soft-preference penalty
  + uncertainty imbalance
```

Hard constraints make an assignment invalid.

### 16.17 Hard constraints

Supported hard constraints:

- Player fixed to a team.
- Player fixed to a role.
- Players must remain together.
- Players must remain apart.
- Required role per team.
- Fixed team sizes.
- Substitute only.
- Player cannot play the game.

Conflicting hard constraints must produce a clear explanation.

### 16.18 Soft preferences

Supported soft preferences:

- Prefer playing with another member.
- Prefer playing against another member.
- Prefer a role.
- Prefer variety from previous events.
- Prefer splitting highly experienced players.
- Prefer pairing new players with experienced teammates.
- Prefer local participants together when latency matters.

### 16.19 Generation algorithm

The engine must be deterministic for identical inputs.

For small groups, it should search a broad set of valid assignments.

For larger groups, it may use:

- Greedy initialization.
- Deterministic seeded restarts.
- Local swaps.
- Pair exchanges.
- Multi-player exchanges.

The generated result must be reproducible from:

- Participant snapshot.
- Skill and experience snapshot.
- Constraints.
- Balancing profile.
- Algorithm version.
- Random seed.

Where practical, return multiple candidates:

- Best overall balance.
- Best historical variety.
- Best role coverage.

### 16.20 Fairness explanation

Each proposal shows:

- Team sizes.
- Estimated skill total and average.
- Estimated experience total.
- Recent familiarity distribution.
- Rating-confidence distribution.
- Unknown-player distribution.
- Required-role coverage.
- Satisfied hard constraints.
- Unsatisfied soft preferences.
- Repeated teammate count.

The UI must not display only an unexplained fairness percentage.

Example:

```text
Skill estimate: closely balanced
Game experience: Team A slightly higher
Recent familiarity: evenly distributed
Unknown experience: one player per team
Required roles: complete
Team sizes: 5 versus 5
```

### 16.21 Manual team selection

Organizers can create and edit teams manually.

Supported interactions:

- Drag and drop.
- Move buttons.
- Keyboard controls.
- Team-size validation.
- Live fairness preview.
- Role warnings.
- Constraint warnings.
- Lock player or role.
- Reset to a generated proposal.

Manual changes must not be overwritten without confirmation.

### 16.22 Captains

Optional captain-selection modes:

- Manual.
- Highest-rated members.
- Random.
- Volunteers.
- Rotating history.

Captain status does not grant organizer permissions.

### 16.23 Participant approval

Participants may respond:

- Ready.
- Request change.
- Not playing.
- No response.

Policies may require:

- Organizer publication only.
- Majority approval.
- Approval from every assigned participant.
- No participant approval.

Default:

- Organizer publication without unanimous approval.

### 16.24 Official publication

Only a Hub-signed team assignment is official.

The published assignment includes:

- Team session ID.
- Event and game IDs.
- Participant snapshot.
- Team definitions.
- Assignments and roles.
- Constraints.
- Skill and experience input snapshot.
- Steam snapshot age.
- Normalized playtime values.
- Balancing profile version.
- Algorithm version.
- Seed.
- Fairness metrics.
- Creator.
- Publisher.
- Publication time.
- Revision.

### 16.25 Revisions and late changes

Official teams can be revised when:

- A participant leaves.
- A late participant joins.
- A player cannot launch the game.
- Server limits differ.
- Participants request changes.

Supported actions:

- Substitute replacement.
- Add and rebalance.
- Remove and rebalance.
- Rebalance unlocked players.
- Regenerate all teams.
- Manual move.
- Restore previous revision.

Every official update creates a new revision.

### 16.26 Team-server integration

Where the provider supports it, published teams may configure:

- Team names.
- Team passwords.
- Reserved player slots.
- Factions.
- Roles.
- Team-specific connection information.

Server startup may occur:

- After game selection.
- After team publication.
- After participant confirmation.

Default:

- Start after game selection unless team composition is required by the server template.

### 16.27 Match results and rating updates

Organizers may record:

- Winning team.
- Losing team.
- Draw.
- Cancelled match.
- Participants.
- Optional score.
- Optional notes.

Skill updates are configurable.

The initial release may produce conservative organizer-reviewed suggestions rather than automatically applying all rating changes.

### 16.28 Privacy

Exact playtime and precise ratings are sensitive.

Visibility options:

- Private.
- Organizers only.
- Broad category visible to group.
- Exact value visible to group.

Default:

- Exact values visible to the member and organizers.
- Broad experience category visible to event participants.
- Team-level aggregates visible to participants.

The application must not publicly rank all members by default.

### 16.29 Team operations

Operation types include:

- `TeamSessionCreated`.
- `TeamCandidateIncluded`.
- `TeamCandidateExcluded`.
- `TeamConstraintAdded`.
- `TeamConstraintRemoved`.
- `TeamProposalGenerated`.
- `TeamProposalShared`.
- `TeamAssignmentPublished`.
- `TeamAssignmentRevised`.
- `TeamParticipantConfirmed`.
- `TeamChangeRequested`.
- `TeamSessionCompleted`.
- `TeamSessionCancelled`.
- `MatchResultRecorded`.
- `SkillEstimateUpdated`.

---

## 17. Game Catalog

### 17.1 Game record

A game contains:

- Game ID.
- Group ID.
- Canonical name.
- Short and long description.
- Cover image.
- Artwork.
- Platforms.
- Architectures.
- Genres.
- Themes.
- Release information.
- Minimum players.
- Maximum players.
- Recommended players.
- Typical session duration.
- LAN multiplayer support.
- Online multiplayer support.
- Local multiplayer support.
- Dedicated-server support.
- Team presets.
- Role presets.
- Group tags.
- Installation notes.
- Launch notes.
- Server notes.
- Catalog state.

### 17.2 Metadata layers

Game metadata has three layers:

1. External-source snapshot.
2. Application-normalized metadata.
3. Group-specific overrides.

Group overrides always take precedence.

### 17.3 Member game state

A member-game state contains:

- Ownership state.
- Installation state.
- Detected version.
- Manual version.
- Willingness to play.
- Preference.
- Package readiness.
- Experience profile.
- Skill profile.
- Last verification.
- Source.

Ownership states:

- Owned on Steam.
- Owned elsewhere.
- Free to play.
- Group provided.
- Unknown.
- Not owned.

Installation states:

- Installed and ready.
- Installed but wrong version.
- Missing required content.
- Downloading.
- Not installed.
- Unknown.

### 17.4 Recommendations

Recommendations may use:

- Number of ready players.
- Ownership.
- Installation readiness.
- Package availability.
- Server availability.
- Member preferences.
- Steam playtime.
- Recent playtime.
- Previous event history.
- Typical session duration.

Recommendations do not replace voting unless explicitly configured.

---

## 18. Steam Integration

### 18.1 Purpose

Steam integration provides:

- Steam account linking.
- Optional Steam-based sign-in.
- Library synchronization.
- Steam ownership indicators.
- Lifetime and recent playtime.
- Steam AppID mapping.
- Steam profile suggestions.
- Steam launch and store links.

### 18.2 Authentication

Steam OpenID is initiated through the system browser.

The Hub validates the OpenID response and obtains SteamID64.

Steam passwords are never entered into Synodos Play.

### 18.3 Identity relationship

Steam is a linked external identity.

It does not replace:

- User signing keys.
- Device keys.
- Membership certificates.
- Offline application identity.

### 18.4 Library synchronization

The Hub retrieves and normalizes:

- Steam AppID.
- Game name.
- Lifetime playtime.
- Recent playtime where available.
- Icon reference.
- Last synchronization.
- Visibility result.

Played free games must be included in the Steam API request.

### 18.5 Steam library privacy

Visibility settings:

- Private.
- Aggregate readiness only.
- Ownership for group-catalog games.
- Complete library for organizers.
- Complete library for group.

Default:

- Share ownership and broad experience only for games already in the group catalog.
- Share aggregate recommendations without exposing the complete library.

### 18.6 Failure handling

The UI must explain:

- Account not linked.
- Steam API unavailable.
- Private profile or game details.
- Rate limit or temporary error.
- Partial result.
- Last successful synchronization.

### 18.7 Synchronization schedule

Refresh Steam data:

- When the account is linked.
- On manual request.
- During event preparation.
- Before team generation when data is stale.
- Periodically according to Hub policy.

Suggested age labels:

```text
Fresh       less than 24 hours
Usable      less than 30 days
Stale       more than 30 days
Unavailable no successful snapshot
```

Team generation must not block indefinitely waiting for Steam.

### 18.8 Raw data handling

Raw Steam library snapshots remain private Hub data.

Peers receive normalized, privacy-filtered operations such as:

- `ExternalIdentityLinked`.
- `MemberGameOwnershipUpdated`.
- `MemberGameExperienceUpdated`.
- `MemberGameExperienceVisibilityChanged`.
- `SteamLibrarySyncCompleted`.
- `SteamLibrarySyncFailed`.
- `GameSteamMappingConfirmed`.

### 18.9 Secrets

Steam API credentials remain on the Hub and are never synchronized through Iroh.

---

## 19. IGDB and Twitch Integration

### 19.1 Purpose

IGDB supplies:

- Search.
- Names.
- Covers.
- Artwork.
- Platforms.
- Release dates.
- Genres.
- Themes.
- Companies.
- Game modes.
- Multiplayer information.
- External identifiers.
- Websites and videos.

### 19.2 Authentication

The Hub stores:

- Twitch Client ID.
- Twitch Client Secret.
- Application access token.
- Token expiration.

Clients never receive the secret or token.

### 19.3 Steam-to-IGDB mapping

Matching order:

1. Existing confirmed Steam AppID mapping.
2. IGDB external identifier mapping.
3. Exact normalized title and release year.
4. Organizer-confirmed search result.
5. Manual game entry.

Fuzzy matches are never silently committed.

### 19.4 Metadata import

1. Organizer searches IGDB or imports a Steam AppID.
2. Hub fetches metadata.
3. Hub normalizes fields.
4. Organizer previews the match.
5. Organizer confirms.
6. Media is cached.
7. A signed metadata operation is published.
8. Clients synchronize metadata and blobs.

### 19.5 Caching and limits

The Hub must:

- Rate-limit requests.
- Queue imports.
- Deduplicate requests.
- Cache results.
- Use retry backoff.
- Track token expiration.
- Avoid direct client API calls.

### 19.6 Attribution and overrides

The UI displays:

- Metadata source.
- Last refresh.
- Group overrides.
- Failed refresh state.

Group operational metadata remains independent from IGDB.

---

## 20. Packages and Distribution Rights

### 20.1 Package types

- Portable game.
- Installer.
- Patch.
- Mod.
- Map pack.
- Configuration bundle.
- Community content.
- Prerequisite.
- Dedicated-server files.

### 20.2 Distribution classification

Every package has one classification:

- Metadata only.
- Commercial and not distributable.
- DRM-free with unconfirmed redistribution rights.
- Organizer-approved private group distribution.
- Freely redistributable freeware.
- Open-source distribution.
- Mod, map, patch, or community content.
- User-provided private backup.

DRM-free status does not automatically permit sharing.

### 20.3 Approval

Approval contains:

- Package.
- Version.
- Classification.
- Organizer.
- Timestamp.
- Source or justification.
- License reference.
- Restrictions.
- Revocation state.

Only approved exact package versions can be advertised through the managed distribution workflow.

### 20.4 Package manifest

```rust
pub struct PackageManifest {
    pub package_id: PackageId,
    pub game_id: GameId,
    pub package_type: PackageType,
    pub version: String,
    pub target_os: TargetOs,
    pub target_arch: TargetArchitecture,
    pub root_blob_hash: BlobHash,
    pub files: Vec<PackageFile>,
    pub total_size: u64,
    pub installation_mode: InstallationMode,
    pub launch_definition: Option<LaunchDefinition>,
    pub distribution_classification: DistributionClassification,
    pub manifest_version: u16,
}
```

Published manifests are immutable.

### 20.5 Safe paths

Reject:

- Absolute paths.
- Parent traversal.
- Escaping symbolic links.
- Device paths.
- Unsafe reserved filenames.
- Paths outside the selected destination.

### 20.6 Installation modes

- Portable directory export.
- Archive extraction.
- User-run installer.
- Copy to existing game directory.
- Copy to selected directory.
- Manual instructions only.

Arbitrary installation scripts are not supported initially.

### 20.7 Execution

Launching executable content requires:

- Approved package.
- Manifest-defined executable.
- Allowed arguments.
- Correct user device.
- Valid request signature.
- Local confirmation by default.

Arbitrary shell commands are prohibited.

---

## 21. P2P Package Distribution

### 21.1 Content layer

Approved package content uses Iroh Blobs.

### 21.2 Initial provider

The Synodos Play Hub is the initial seed.

### 21.3 Peer providers

A desktop client can advertise a package when:

- The package is complete.
- Content is verified.
- Seeding is enabled.
- Approval remains valid.
- The user has not paused seeding.

### 21.4 Provider selection

Preference order:

1. Direct LAN peer.
2. Direct LAN Hub.
3. Direct remote peer.
4. Direct remote Hub.
5. Relay-assisted provider if allowed.
6. HTTP Hub fallback.

Selection considers:

- Locality.
- Latency.
- Transfer load.
- Available bandwidth.
- Relay policy.
- Content completeness.
- Trust state.

### 21.5 Transfer features

- Progress.
- Pause.
- Resume.
- Cancel.
- Verification.
- Provider retry.
- Provider switching.
- Upload limit.
- Download limit.
- Concurrent-transfer limit.
- Disk-space validation.
- Cache limits.

### 21.6 Seeding policy

Options:

- Disabled.
- LAN only.
- During active events.
- Always for approved packages.
- Per-package override.

Default:

- LAN-only seeding during active events.

### 21.7 Relay policy

Configurable:

- Disable relay transfers.
- Maximum relayed package size.
- Maximum relayed bytes per event.
- User warning.
- Organizer approval for exceptional transfers.

### 21.8 Browser fallback

The Hub provides authenticated HTTP downloads with:

- Group authorization.
- Approval verification.
- Streaming.
- Range support where practical.
- Safe filenames.
- Checksums.
- Audit history.
- No filesystem-path exposure.

---

## 22. Game-Server Management

### 22.1 Provider interface

```rust
#[async_trait]
pub trait GameServerProvider {
    async fn health(&self) -> Result<ProviderHealth>;
    async fn capabilities(&self) -> Result<ProviderCapabilities>;
    async fn list_templates(&self) -> Result<Vec<ServerTemplate>>;
    async fn list_instances(&self) -> Result<Vec<ServerInstance>>;
    async fn create_instance(
        &self,
        request: CreateServerRequest,
    ) -> Result<OperationId>;
    async fn start(&self, instance: ServerInstanceId) -> Result<OperationId>;
    async fn stop(&self, instance: ServerInstanceId) -> Result<OperationId>;
    async fn restart(&self, instance: ServerInstanceId) -> Result<OperationId>;
    async fn status(&self, instance: ServerInstanceId) -> Result<ServerStatus>;
    async fn connection_info(
        &self,
        instance: ServerInstanceId,
    ) -> Result<ConnectionInfo>;
}
```

### 22.2 Server states

```text
Unknown
  -> Stopped
  -> Starting
  -> Ready
  -> Restarting
  -> Ready
  -> Stopping
  -> Stopped

Starting | Restarting | Stopping
  -> Failed
```

### 22.3 Serialization and idempotency

Operations are serialized per server instance.

Create, start, stop, and restart are idempotent.

### 22.4 Mapping

A game can map to:

- Existing instance.
- Server template.
- Multiple selectable templates.
- No server.

### 22.5 Vote or manual-selection startup

Default flow:

1. Game selection becomes authoritative.
2. A server mapping is found.
3. The system recommends startup.
4. Organizer confirms.
5. Hub commands Calagopus.
6. Progress appears in chat and the live UI.
7. Connection information appears when ready.

Automatic startup is opt-in.

### 22.6 Team integration

Where supported, published teams may configure:

- Team names.
- Team passwords.
- Reserved player slots.
- Factions.
- Roles.
- Team-specific connection data.

### 22.7 Automatic shutdown

Policies:

- Manual only.
- Suggest when selected game changes.
- Stop after inactivity.
- Stop when the event completes.
- Keep running.

Automatic shutdown must not terminate a populated server unless explicitly configured.

### 22.8 Calagopus degradation

If Calagopus is unavailable:

- Planning works.
- Chat works.
- Voting works.
- Team generation works.
- Synchronization works.
- Package distribution works.
- Server functionality shows a degraded state.

---

## 23. Synodos Play Mobile Requirements

### 23.1 Platforms

Initial targets:

- Android.
- iOS.
- Phone layouts.
- Tablet-responsive layouts.

### 23.2 Foreground networking

While active, the mobile app:

- Runs its Iroh endpoint.
- Synchronizes operations.
- Receives realtime events.
- Submits pending commands.
- Updates presence.

### 23.3 Background behavior

The mobile app must not depend on a permanent Iroh connection while suspended.

In background:

- Persist synchronization cursors.
- Suspend nonessential connections.
- Complete only platform-permitted short work.
- Receive push notifications.
- Synchronize after resume.

### 23.4 Push notifications

- APNs for iOS.
- FCM for Android.
- Minimal payload.
- No sensitive chat text by default.
- Deep link to relevant event, chat, vote, team session, or server.
- Authoritative state is synchronized after the app opens.

### 23.5 LAN-only mode

When public internet is unavailable:

- Foreground synchronization works over LAN.
- Chat, status, voting, and teams work while the app is active.
- Background push may not work.
- Missed activity appears after reopening.

### 23.6 Quick status

A member should update status in two taps or fewer.

### 23.7 Team workflow

Mobile users can:

- Confirm participation.
- View proposed and official teams.
- View fairness summary.
- Request a change.
- Confirm readiness.
- View role and server connection information.

Mobile organizers can:

- Publish teams.
- Handle late joiners.
- Move players using accessible controls.
- Revise assignments.

### 23.8 Desktop companion

The mobile app can:

- View desktop client state.
- View downloads.
- Request an approved download.
- Pause or resume a transfer.
- Request verification.
- Request game launch.

Game launch requires local desktop confirmation by default.

### 23.9 Secure storage

- Apple Keychain on iOS.
- Android Keystore on Android.

---

## 24. Synodos Play Web Requirements

Synodos Play Web supports:

- Account access.
- Steam linking.
- Invitations.
- Event planning.
- Date voting.
- Attendance.
- Chat.
- Status.
- Ranked voting.
- Team viewing and confirmation.
- Basic organizer team changes.
- Game catalog.
- HTTP downloads.
- Server controls.

Limitations:

- No full local replica.
- No P2P package seeding.
- No game detection.
- No native game launching.
- Limited offline behavior.

---

## 25. Signed Operation Model

### 25.1 Operation envelope

```rust
pub struct SignedOperation {
    pub operation_id: OperationId,
    pub group_id: GroupId,
    pub aggregate_id: AggregateId,
    pub operation_type: OperationType,
    pub schema_version: u16,
    pub author_user_id: UserId,
    pub author_member_id: Option<MemberId>,
    pub author_device_id: DeviceId,
    pub membership_epoch: Option<u64>,
    pub logical_clock: u64,
    pub dependencies: Vec<OperationId>,
    pub authored_at: Timestamp,
    pub payload_hash: Hash,
    pub payload: Vec<u8>,
    pub device_signature: Signature,
}
```

### 25.2 Validation pipeline

Incoming operations are:

1. Decoded.
2. Schema validated.
3. Payload hash verified.
4. Device signature verified.
5. Device authorization verified.
6. Membership and epoch verified.
7. Role policy verified.
8. Dependencies checked.
9. Deduplicated.
10. Applied to projections or quarantined.

### 25.3 Rejected operations

Rejected operations retain:

- Operation ID.
- Rejection reason.
- Validation stage.
- Source peer.
- Timestamp.
- User-visible remediation where applicable.

### 25.4 Projection rebuild

A node can rebuild local projections by:

1. Creating a new projection database.
2. Loading retained operations.
3. Synchronizing missing operations.
4. Validating operations.
5. Applying projection rules.
6. Replacing the active projection database.

---

## 26. Iroh Protocols

Initial ALPN identifiers:

```text
synodos.sync/1
synodos.coordinator/1
synodos.events/1
synodos.packages/1
synodos.presence/1
synodos.device-control/1
```

### 26.1 Sync protocol

Responsibilities:

- Exchange group synchronization heads.
- Compare operation ranges.
- Request missing operations.
- Transfer operations.
- Transfer snapshots.
- Confirm completion.
- Resume interrupted synchronization.

### 26.2 Coordinator protocol

Commands:

- Membership request.
- Role-change request.
- Event transition.
- Final-date request.
- Vote open.
- Ballot submission.
- Vote close.
- Official team publication.
- Team revision.
- Package approval.
- Server operation.

### 26.3 Events protocol

Authoritative events:

- Membership decision.
- Event lifecycle decision.
- Vote accepted.
- Vote finalized.
- Team assignment published.
- Team assignment revised.
- Package approved.
- Approval revoked.
- Server state.
- Coordinator warning.

### 26.4 Package protocol

Responsibilities:

- Manifest retrieval.
- Provider advertisement.
- Transfer ticket exchange.
- Iroh Blob retrieval.
- Verification result.
- Transfer diagnostics.

### 26.5 Presence protocol

Ephemeral:

- Device online.
- Event active.
- Typing.
- Readiness preview.
- Transfer progress.
- Team-session activity.
- Server progress.

Durable state must not rely exclusively on Gossip.

### 26.6 Device-control protocol

Safe commands between a user’s mobile and desktop devices:

- Download package.
- Pause transfer.
- Resume transfer.
- Verify package.
- Show game.
- Request launch.
- Show server connection.

### 26.7 Reserved remote-LAN protocol

The following ALPN identifier is reserved for the post-initial-release remote-LAN overlay:

```text
synodos.lan-overlay/1
```

It is not part of the initial protocol compatibility commitment and must not be advertised by production clients until the deferred feature is enabled. Its wire format, routing behavior, privilege boundary, and compatibility policy require a dedicated ADR and threat model before implementation.

---

## 27. Local Persistence

### 27.1 SQLite role

SQLite is a local operation, query, and projection database.

SQLite files are never synchronized.

### 27.2 Suggested shared tables

```text
operations
operation_dependencies
operation_validation
sync_heads
sync_peers
pending_operations
rejected_operations

users
devices
groups
memberships
invitations

events
event_date_proposals
event_date_responses
event_attendance
event_participants
event_statuses

chat_messages
chat_message_revisions
chat_mentions
chat_read_positions

games
game_external_ids
game_metadata
group_game_overrides
member_game_states
member_game_experience
member_game_experience_sources
member_game_experience_visibility
game_skill_profiles
game_skill_history

play_votes
play_vote_candidates
play_vote_eligibility
play_vote_ballots
play_vote_rounds
play_vote_results

team_sessions
team_definitions
team_candidates
team_constraints
team_proposals
team_assignments
team_assignment_revisions
team_participant_confirmations
team_change_requests
team_fairness_metrics
team_skill_input_snapshots
match_results
match_participants
team_pairing_history

packages
package_versions
package_files
package_approvals
package_providers
package_transfers

server_providers
server_templates
server_instances
server_operations

external_accounts
steam_library_snapshots
steam_library_games
game_steam_app_mappings
steam_sync_history
metadata_import_jobs

notifications
audit_events
local_settings
```

### 27.3 Hub-only data

- Steam API credentials.
- Twitch credentials.
- IGDB tokens.
- APNs credentials.
- FCM credentials.
- Calagopus credentials.
- Backup configuration.
- Deployment settings.

Hub-only secrets are never replicated.

### 27.4 SQLite configuration

SQLite must use:

- Foreign keys.
- WAL mode where appropriate.
- Transactional projection updates.
- Migration versioning.
- Integrity checks.

---

## 28. Kameo Runtime

### 28.1 Desktop actor tree

```text
DesktopSupervisor
├── AppLifecycleActor
├── IdentityActor
├── LocalStoreActor
├── SyncSupervisor
│   └── GroupSyncActor
├── PendingOperationActor
├── PeerDiscoveryActor
├── PackageTransferSupervisor
│   └── PackageTransferActor
├── PackageSeederActor
├── GameDetectionActor
├── InstallationActor
├── GameLaunchActor
├── SteamLinkActor
├── TeamProposalActor
└── NotificationActor
```

### 28.2 Mobile actor tree

```text
MobileSupervisor
├── AppLifecycleActor
├── IdentityActor
├── LocalStoreActor
├── GroupSyncActor
├── PendingOperationActor
├── RealtimeActor
├── PresenceActor
├── PushRegistrationActor
├── TeamSessionActor
└── DesktopCompanionActor
```

### 28.3 Hub actor tree

```text
HubSupervisor
├── GroupRegistryActor
│   └── GroupCoordinatorActor
│       ├── MembershipActor
│       ├── EventCoordinatorActor
│       ├── VoteCoordinatorActor
│       ├── TeamCoordinatorActor
│       ├── ChatModerationActor
│       ├── PackageApprovalActor
│       └── NotificationPolicyActor
├── SyncSupervisor
├── PackageSeedActor
├── TransferCoordinatorActor
├── SteamLibrarySyncActor
├── IgdbMetadataActor
├── ExternalApiRateLimiterActor
├── CalagopusSupervisorActor
├── NotificationGatewayActor
├── BackupActor
└── WebGatewayActor
```

### 28.4 Actor rules

- Externally influenced mailboxes are bounded.
- Durable history remains in storage.
- Actors own active workflows, not every row.
- Progress events are coalesced.
- Actor restarts reload authoritative state.
- UI layers do not expose actor references.
- Network DTOs are separate from actor messages.
- CPU-heavy team generation runs in bounded worker tasks rather than blocking coordinator mailboxes.

---

## 29. User Interface

### 29.1 Visual direction

- Dark layered surfaces.
- Configurable group accent color.
- High contrast.
- Clear typography.
- Gamer-focused identity without excessive visual noise.
- Strong status indicators.
- Prominent live-event controls.
- Compact game cards.
- Clear vote timers.
- Clear team summaries.
- Clear transfer and server progress.

### 29.2 Desktop navigation

```text
Home
Groups
Events
Games
Downloads
Servers
Chat
Profile
Settings
```

Single-group mode hides Groups.

### 29.3 Mobile navigation

```text
Home
Events
Chat
Games
Profile
```

### 29.4 Group dashboard

Displays:

- Current event.
- Next event.
- Open date votes.
- Unread messages.
- Active game vote.
- Active team session.
- Preparation warnings.
- Recently added games.
- Server status.
- Recent activity.

### 29.5 Planning screen

Prioritizes:

- Event summary.
- Proposed dates.
- Availability.
- Attendance.
- Chat.
- Suggested games.
- Preparation checklist.

### 29.6 Live event screen

Prioritizes:

1. Personal status.
2. Current game or vote.
3. Team assignment.
4. Participant readiness.
5. Event chat.
6. Server state.
7. Download readiness.
8. Announcements.

### 29.7 Ranked ballot UI

Supports:

- Drag and drop.
- Move up and down.
- Add and remove.
- Keyboard actions.
- Screen-reader actions.

Drag and drop is never the only method.

### 29.8 Team UI

Desktop:

- Full generation settings.
- Multiple proposals.
- Locks and constraints.
- Detailed fairness explanation.
- Manual drag and accessible move controls.

Mobile:

- Confirm participation.
- View proposal and official teams.
- Request change.
- Organizer publication and basic moves.

Browser:

- View and confirm teams.
- Basic organizer editing.

### 29.9 Accessibility

Requirements:

- Keyboard navigation.
- Visible focus.
- Screen-reader labels.
- Dynamic mobile text.
- Adequate contrast.
- Status not represented by color alone.
- Reduced motion.
- Accessible ballot and team reordering.
- Accessible chat composer.
- Appropriate touch targets.

---

## 30. Notifications

### 30.1 Notification types

- Invitation.
- Event created.
- Proposed date added.
- Final date selected.
- Event rescheduled.
- Event starting.
- Mention.
- Announcement.
- Vote opened.
- Vote ending.
- Vote result.
- Team assignment published.
- Team change requested.
- Package available.
- Download completed.
- Server ready.
- Server failure.
- Hub unavailable.
- Hub restored.

### 30.2 Delivery

- In-app notifications.
- Native desktop notifications.
- APNs for iOS.
- FCM for Android.
- Optional browser notifications later.

### 30.3 Privacy

Push payloads contain minimal routing information.

Chat bodies, exact playtime, and exact skill values are hidden by default.

---

## 31. Security Requirements

### 31.1 Authorization

Every operation is authorized against:

- User identity.
- Device authorization.
- Membership certificate.
- Membership epoch.
- Group role.
- Aggregate state.
- Relevant revocations.

### 31.2 Package security

- Immutable manifests.
- Content hashes.
- Safe extraction.
- Explicit approval.
- Explicit execution confirmation.
- No arbitrary commands.
- Restricted launch arguments.
- Approval revocation.
- Origin and audit information.

### 31.3 Web security

- Secure cookies.
- CSRF protection.
- Output escaping.
- Sanitized chat formatting.
- Rate limits.
- Secure headers.
- TLS for internet mode.
- Authorized downloads.

### 31.4 Secret handling

Secrets must not enter:

- Signed operations.
- Iroh synchronization.
- Client logs.
- Audit metadata.
- Crash reports.

### 31.5 Rate limits

Apply to:

- Sign-in.
- Invitations.
- Pairing.
- Chat.
- Mentions.
- Ballots.
- Team proposal submission.
- Package requests.
- External API calls.
- Server operations.

---

## 32. Privacy Requirements

### 32.1 Steam library

Users control Steam-library visibility.

### 32.2 Playtime and skill

Exact Steam playtime and precise skill estimates are private by default.

Default visibility:

- Member and organizers: exact values.
- Event participants: broad categories.
- Everyone in team session: aggregate team metrics.

### 32.3 Installation detection

Installed-game detection is opt-in.

The client must not upload:

- Complete filesystem listings.
- Unrelated software.
- Personal files.
- Browser history.
- General process lists.

### 32.4 Logs

Normal logs must not contain:

- Chat bodies.
- Passwords.
- Session tokens.
- API secrets.
- Complete Steam libraries.
- Exact private playtime.
- Package contents.

---

## 33. Audit Trail

Audit events include:

- Membership and role changes.
- Device authorization and revocation.
- Invitation creation and revocation.
- Event lifecycle changes.
- Final-date selection.
- Vote opening, closure, finalization, and tie resolution.
- Team publication, revision, and manual override.
- Chat moderation.
- Package import, approval, and revocation.
- Steam and IGDB integration changes.
- Provider configuration.
- Server operations.
- Backup and restore.
- Deployment-mode changes.

Audit records contain safe metadata and operation references.

---

## 34. Docker Compose Deployment

### 34.1 Services

Initial production deployment:

```text
synodos-hub
calagopus-panel
calagopus-worker
reverse-proxy
```

Additional Calagopus dependencies may be included according to the pinned release.

### 34.2 Persistent storage

- Hub SQLite database.
- Signed operation history.
- Package blobs.
- Cached metadata assets.
- Hub configuration.
- Backups.
- Calagopus configuration.
- Calagopus game-server data.
- Reverse-proxy certificates.

### 34.3 Networks

```text
External or LAN network
        |
reverse-proxy
        |
synodos-hub ---- internal management network ---- Calagopus
```

Calagopus management endpoints remain internal by default.

Game-server ports are exposed separately.

### 34.4 Compose files

```text
deploy/compose/
├── compose.yaml
├── compose.dev.yaml
├── compose.test.yaml
├── .env.example
├── Caddyfile
├── scripts/
│   ├── install.sh
│   ├── upgrade.sh
│   ├── backup.sh
│   ├── restore.sh
│   └── doctor.sh
└── README.md
```

### 34.5 Installer inputs

- Deployment mode.
- Hostname.
- LAN-only or internet mode.
- Initial user.
- Initial group.
- Data directory.
- Package directory.
- Backup directory.
- Calagopus directory.
- TLS settings.
- Iroh relay policy.
- Game-server port range.
- Optional Steam API key.
- Optional Twitch Client ID and secret.
- Optional APNs configuration.
- Optional FCM configuration.

### 34.6 Degraded operation

The Hub starts and serves core functionality when:

- Calagopus is unavailable.
- Steam is unavailable.
- IGDB is unavailable.
- Push services are unavailable.
- No relay is available.

---

## 35. Backup and Restore

### 35.1 Backup contents

- Hub database.
- Signed operation history.
- Group assets.
- Package manifests.
- Optional package content.
- External metadata cache.
- Hub configuration.
- Calagopus state.
- Version metadata.

### 35.2 Backup requirements

- Consistent database snapshot.
- Integrity verification.
- Schema version.
- Application version.
- Optional encryption.
- No plaintext secret leakage in logs.

### 35.3 Restore requirements

Restore must:

- Validate archive integrity.
- Validate schema compatibility.
- Validate deployment mode.
- Require explicit confirmation.
- Preserve existing data until validation succeeds.
- Rebuild projections when required.

---

## 36. Observability

### 36.1 Structured logs

Fields:

- Timestamp.
- Service.
- Severity.
- Request ID.
- Operation ID.
- Group ID where safe.
- Event ID where safe.
- Actor or subsystem.
- Error category.

### 36.2 Metrics

- Connected peers.
- Connected mobile clients.
- Connected desktop clients.
- Synchronization latency.
- Operation-validation failures.
- Pending operations.
- Actor mailbox depth.
- Actor restarts.
- Chat rate.
- Vote duration.
- Vote verification failures.
- Team generation duration.
- Team-generation failures.
- Package providers.
- Transfer throughput.
- Verification failures.
- Steam synchronization status.
- IGDB queue depth.
- Calagopus health.
- Server operations.
- Push delivery.
- SQLite latency.

### 36.3 Health endpoints

- Liveness.
- Core readiness.
- Storage readiness.
- Iroh status.
- Calagopus status.
- External integration status.
- Push gateway status.

---

## 37. Repository Structure

The repository and deployable applications use the Synodos namespace. Internal libraries retain concise descriptive names where that improves developer clarity and avoids forcing branded terminology into generic domain components.

```text
synodos-play/
├── apps/
│   ├── synodos-desktop/
│   ├── synodos-mobile/
│   ├── synodos-hub/
│   ├── synodos-web/
│   └── synodos-installer/
│
├── crates/
│   ├── domain/
│   ├── operations/
│   ├── identity/
│   ├── authorization/
│   ├── membership/
│   ├── ranked-choice/
│   ├── team-model/
│   ├── team-balancing/
│   ├── skill-rating/
│   ├── match-history/
│   ├── projections/
│   ├── local-store/
│   ├── sync-engine/
│   ├── protocol/
│   ├── transport-iroh/
│   ├── actors/
│   ├── package-model/
│   ├── package-store/
│   ├── package-transfer/
│   ├── game-catalog/
│   ├── game-detection/
│   ├── game-launch/
│   ├── external-accounts/
│   ├── steam-bridge/
│   ├── game-metadata/
│   ├── igdb-bridge/
│   ├── server-provider/
│   ├── calagopus-bridge/
│   ├── notifications/
│   ├── observability/
│   ├── configuration/
│   ├── ui-components/
│   └── test-support/
│
├── deploy/
│   └── compose/
│
├── docs/
│   ├── architecture/
│   ├── protocols/
│   ├── adr/
│   ├── operations/
│   └── deployment/
│
└── Cargo.toml
```

### 37.1 Naming conventions

Repository naming follows the Holon Technologies convention:

- The canonical product name is **Synodos Play**.
- Deployable applications and binaries use the `synodos-` prefix.
- Public Iroh protocol identifiers use the `synodos.` namespace.
- Integration crates use the `[service]-bridge` pattern, including `steam-bridge`, `igdb-bridge`, and `calagopus-bridge`.
- Generic domain crates retain direct descriptive names such as `ranked-choice`, `team-balancing`, and `package-store`.
- User-facing interfaces prefer descriptive terms over internal Greek or protocol terminology.
- The repository README must include the Synodos etymology and identify Synodos Play as a Holon Technologies application.
- New branded subsystem names require a short etymology note in their README or architecture documentation.

### 37.2 Dependency direction

```text
domain
  ↑
operations / identity / authorization
  ↑
application services / projections
  ↑
actors / storage / transport / integrations
  ↑
desktop / mobile / hub / web
```

The domain layer must not depend on:

- Dioxus.
- Kameo.
- Iroh.
- SQLite.
- SQLx.
- Calagopus.
- Docker.
- Steam.
- Twitch.
- IGDB.
- Platform APIs.

---

## 38. Testing Strategy

### 38.1 Unit tests

- Group rules.
- Membership epochs.
- Event transitions.
- Date scoring.
- Attendance.
- Chat revision resolution.
- Ballot validation.
- Ranked-choice counting.
- Tie resolution.
- Team constraints.
- Team fairness scoring.
- Steam playtime normalization.
- Experience and skill weighting.
- Package classification.
- Path validation.
- Server automation.

### 38.2 Property-based tests

Ranked-choice properties:

- A ballot is counted at most once per round.
- A ballot is never assigned to two candidates in one round.
- Counting terminates.
- Results are deterministic.
- Tie commitment and reveal are verifiable.
- Exhaustion is correct.

Team-balancing properties:

- Identical inputs produce identical assignments.
- Hard constraints are never violated.
- Every included participant is assigned at most once.
- Team-size bounds are respected.
- No participant appears on two teams.
- Generated assignments terminate.
- Unknown-player handling is deterministic.
- Published snapshots reproduce the same score.

### 38.3 Operation tests

- Signature validation.
- Device revocation.
- Membership revocation.
- Duplicate operation handling.
- Dependency ordering.
- Projection rebuild.
- Schema migration.
- Rejected-operation quarantine.

### 38.4 Synchronization tests

- Missing-range discovery.
- Interrupted sync.
- Peer reconnect.
- Duplicate operations.
- Conflicting operations.
- Offline chat.
- Offline attendance.
- Late ballot.
- Removed-member operation.
- Offline team proposal.
- Outdated team proposal.
- Hub recovery.

### 38.5 Package tests

- Corruption.
- Resume.
- Provider switching.
- Disk-full behavior.
- Path traversal.
- Revoked approval.
- Relay restrictions.
- Browser fallback.

### 38.6 Calagopus contract tests

- Health.
- Template discovery.
- Create.
- Start.
- Stop.
- Restart.
- State translation.
- Timeout.
- Idempotency.
- Failure recovery.
- Optional team configuration capabilities.

### 38.7 UI tests

- Desktop and mobile navigation.
- Date voting.
- Chat.
- Status.
- Ranked ballot.
- Vote result.
- Team proposal and publication.
- Steam linking.
- Package download.
- Server confirmation.
- Offline state.
- Reconnect.
- Accessibility.

### 38.8 Docker Compose tests

- Fresh installation.
- Single-group setup.
- Multi-group setup.
- Calagopus degraded mode.
- Backup.
- Restore.
- Upgrade.
- Temporary volumes.
- Service health.

---

## 39. Performance Targets

Initial validation targets:

- 50 groups per suitably provisioned Hub.
- 250 members per group.
- 128 concurrent participants in one event.
- 250 concurrent native or browser sessions.
- 100,000 chat messages in one event archive.
- Packages up to 500 GB.
- 20 simultaneous transfers on suitable hardware.
- 20 managed game-server instances.
- Team generation for 64 participants within two seconds for common two-team cases on typical Hub hardware.

Local-network interaction targets:

- Chat visible p95 within 500 ms.
- Status visible p95 within 500 ms.
- Ballot acknowledgement p95 within 500 ms.
- Vote finalization broadcast within one second.
- Official team publication visible within one second after Hub acceptance.
- Server command acknowledgement within one second, excluding provider execution.

These are validation targets, not unconditional guarantees for every device.

---

## 40. Implementation Plan

### Phase 0: Foundation and technical spikes

Implement and validate:

- Cargo workspace.
- Domain IDs and value objects.
- Signed-operation envelope.
- User and device keys.
- SQLite operation store.
- Projection rebuild.
- Iroh connectivity.
- Custom sync protocol.
- Kameo supervision.
- Dioxus desktop shell.
- Dioxus mobile shell.
- Docker Compose skeleton.
- Calagopus capability discovery.
- Steam OpenID callback.
- Steam library test import.
- IGDB authentication and metadata test import.
- Team-balancing prototype with deterministic inputs.

Exit criteria:

- Two native clients synchronize a signed test operation.
- A Hub validates and finalizes a coordinator command.
- Desktop and mobile render shared projection data.
- Compose starts the Hub and pinned Calagopus environment.
- Steam and IGDB test integrations succeed.
- A deterministic team-balancing test produces reproducible results.

### Phase 1: Groups and membership

Implement:

- Users.
- Devices.
- Membership certificates.
- Member and organizer roles.
- Invitations.
- Single-group mode.
- Multi-group mode.
- Device pairing.
- Revocation.
- Group dashboard.

Exit criteria:

- A user can create or join a group.
- A second device can be authorized.
- Membership changes synchronize.
- Removed devices and members cannot submit accepted new operations.

### Phase 2: Events, chat, and planning

Implement:

- Events.
- Proposed dates.
- Availability.
- Attendance.
- Event chat.
- Mentions.
- Announcements.
- Unread state.
- Offline pending operations.
- Browser planning gateway.

Exit criteria:

- A group can plan an event from desktop, mobile, and browser.
- Chat synchronizes across desktop and mobile.
- Offline messages synchronize after reconnection.

### Phase 3: Live events and ranked voting

Implement:

- Event start and completion.
- Presence.
- Participant status.
- Vote opening.
- Eligibility.
- Ranked ballots.
- Hub acknowledgement.
- Counting.
- Tie resolution.
- Verification.
- Vote result.
- Manual game selection.
- Live event dashboard.

Exit criteria:

- Members complete an auditable ranked-choice vote.
- Late and unauthorized ballots are rejected.
- Every peer verifies the final result.

### Phase 4: Fair teams

Implement:

- Team sessions.
- Participant inclusion.
- Team presets.
- Hard and soft constraints.
- Steam playtime normalization.
- Experience and skill profiles.
- Deterministic balancing.
- Multiple proposals.
- Fairness explanations.
- Manual editing.
- Official Hub publication.
- Mobile confirmation.
- Match-result recording.

Exit criteria:

- Teams can be generated after voting or manual game selection.
- Identical input snapshots produce identical output.
- Hard constraints are enforced.
- Official teams are signed and reproducible.
- Steam playtime is used as a diminishing-return experience signal.

### Phase 5: Game catalog, Steam, and IGDB

Implement:

- Game catalog.
- External IDs.
- Steam linking.
- Library sync.
- Playtime sync.
- Privacy controls.
- IGDB search and import.
- Metadata cache.
- Ownership and installation model.
- Game recommendations.

Exit criteria:

- Steam-owned catalog games are shown correctly.
- Private-library failures are understandable.
- IGDB metadata imports and synchronizes.
- Group overrides survive refresh.
- Team generation can consume normalized Steam playtime.

### Phase 6: Packages and Windows integration

Implement:

- Package manifests.
- Package approval.
- Iroh Blob storage.
- Hub seeding.
- Peer seeding.
- Transfer UI.
- Installed-game detection.
- Portable export.
- HTTP fallback.
- Safe launch requests.

Exit criteria:

- Two Windows clients transfer and verify a package.
- Browser fallback works.
- Revoked packages cannot start new managed transfers.
- Arbitrary executable requests are rejected.

### Phase 7: Calagopus and server automation

Implement:

- Provider interface.
- Calagopus adapter.
- Templates.
- Instances.
- Lifecycle.
- Game mappings.
- Vote-assisted startup.
- Team-aware server configuration where supported.
- Mobile confirmation.
- Server chat events.

Exit criteria:

- An organizer starts and stops a mapped test server.
- A game selection can trigger organizer-confirmed startup.
- Team data can be supplied when the provider supports it.
- Calagopus failure leaves core functionality operational.

### Phase 8: Notifications and production hardening

Implement:

- APNs.
- FCM.
- Deep links.
- QR flows.
- Background lifecycle.
- Backup and restore.
- Metrics.
- Upgrade tooling.
- Accessibility.
- Signing and release pipelines.

Exit criteria:

- Mobile notifications route to synchronized authoritative data.
- Backup and restore pass automated tests.
- Desktop and mobile production builds are signed.
- Release security and accessibility reviews pass.

### Phase 9: Deferred remote-LAN overlay — post-initial release

This phase begins only after the initial stable release is operationally mature. It must not block Phases 0 through 8 or the initial release acceptance criteria.

Implement and validate:

- Event-scoped overlay-network definitions.
- Signed and expiring device join grants.
- Windows privileged helper using Wintun or an equivalent maintained virtual-interface layer.
- Linux Hub TUN integration.
- IPv4 L3 packet forwarding over a custom Iroh protocol.
- Direct participant mesh, Hub-routed, and hybrid routing modes.
- Explicit routes to selected Calagopus game servers.
- Source-address anti-spoofing.
- Split tunneling with no default route.
- Packet, bandwidth, broadcast, and multicast limits.
- Controlled UDP broadcast and selected multicast replication for game discovery.
- Event lifecycle integration and deterministic cleanup.
- Remote-LAN diagnostics, metrics, audit events, and emergency shutdown.
- Compatibility testing with representative LAN games.

Exit criteria:

- Remote participants can join an authorized event-scoped virtual LAN.
- Representative TCP, UDP, and ICMP game traffic works over direct Iroh connections.
- A remote client can reach an explicitly exposed Calagopus game server through its virtual address.
- The overlay cannot route to the host’s physical LAN, unrelated containers, other groups, or the public internet.
- Revoked or expired devices can no longer send accepted overlay traffic.
- Closing the event removes routes and virtual interfaces without closing the Synodos Play Desktop.
- Broadcast and multicast behavior is rate-limited and validated against the supported game compatibility list.
- The feature remains optional and can be disabled per deployment, group, event, and device.

---

## 41. Initial Release Acceptance Criteria

### 41.1 Identity and membership

- [ ] Users have application-level identities.
- [ ] Steam can be linked without replacing application identity.
- [ ] Devices have separate keys.
- [ ] Devices can be revoked.
- [ ] Groups use only member and organizer roles.
- [ ] The final organizer cannot be removed.
- [ ] Membership changes are Hub-signed.
- [ ] Removed members cannot author accepted new operations.

### 41.2 Deployment modes

- [ ] Single-group mode hides group selection.
- [ ] Multi-group mode isolates groups.
- [ ] Single-group mode can upgrade to multi-group mode.
- [ ] One Hub can host multiple groups.
- [ ] Each group has one authoritative Hub.

### 41.3 Event planning

- [ ] Organizers can create in-person, online, and hybrid events.
- [ ] Members can respond to proposed dates.
- [ ] Organizers can select a final date.
- [ ] Members can confirm attendance.
- [ ] Planning data synchronizes across native clients.
- [ ] Safe planning changes can be created offline.

### 41.4 Chat

- [ ] Every event has chat.
- [ ] Messages synchronize peer-to-peer.
- [ ] Messages remain readable offline.
- [ ] Pending messages are visible.
- [ ] Edits and deletions are immutable operations.
- [ ] Mentions and unread state work.
- [ ] Organizers can moderate messages.

### 41.5 Live status

- [ ] Members can update status.
- [ ] Status is visible in realtime.
- [ ] Presence is separate from readiness.
- [ ] Mobile status requires no more than two taps.
- [ ] Stale status is identified.

### 41.6 Ranked voting

- [ ] Eligible members can rank games.
- [ ] Ballots are signed.
- [ ] The Hub acknowledges accepted ballots.
- [ ] Late ballots are rejected.
- [ ] Instant-runoff counting is deterministic.
- [ ] Quorum is supported.
- [ ] Ties are auditable.
- [ ] Peers verify the result.
- [ ] Server failures do not change vote results.

### 41.7 Fair teams

- [ ] Team selection starts after voting or manual game selection.
- [ ] Two or more teams are supported.
- [ ] Equal and unequal team sizes are supported.
- [ ] Game presets are supported.
- [ ] Steam lifetime and recent playtime can be used.
- [ ] Raw playtime is not used linearly.
- [ ] Unknown experience is neutral rather than low.
- [ ] Match-derived skill can outweigh playtime when confidence is sufficient.
- [ ] Hard constraints are enforced.
- [ ] Soft preferences are scored.
- [ ] Multiple proposals can be produced.
- [ ] Fairness explanations are visible.
- [ ] Manual editing is supported.
- [ ] Only Hub-published teams are official.
- [ ] Official teams are signed and versioned.
- [ ] Late joiners and departures can be handled.
- [ ] Precise playtime and skill values are private by default.
- [ ] Match results can be recorded.

### 41.8 Game catalog and external metadata

- [ ] Organizers can maintain games.
- [ ] IGDB metadata can be imported.
- [ ] Steam AppIDs map to catalog games.
- [ ] Multiple AppIDs can map to one game.
- [ ] Group overrides external data.
- [ ] Steam ownership is shown according to privacy settings.
- [ ] Desktop installation state is distinct from ownership.

### 41.9 Packages

- [ ] Every package has an explicit classification.
- [ ] DRM-free packages are not automatically distributable.
- [ ] Organizers approve exact package versions.
- [ ] Manifests are immutable.
- [ ] Content is verified.
- [ ] Unsafe paths are rejected.
- [ ] Desktop clients can download and seed.
- [ ] Mobile clients do not seed large packages.
- [ ] Browser HTTP fallback works.
- [ ] Arbitrary execution is prohibited.

### 41.10 Game servers

- [ ] Calagopus uses a provider adapter.
- [ ] Provider versions are pinned.
- [ ] Organizers can start, stop, and restart.
- [ ] Operations are idempotent.
- [ ] Games map to templates or instances.
- [ ] A selected game can recommend startup.
- [ ] Confirmation is required by default.
- [ ] Team information can be supplied when supported.
- [ ] Core features work without Calagopus.

### 41.11 Desktop

- [ ] Synodos Play Desktop has local projections.
- [ ] It operates in the tray.
- [ ] It transfers packages.
- [ ] It detects configured games.
- [ ] It supports team generation and manual editing.
- [ ] It can request safe game launch.
- [ ] It remains useful during Hub outages.

### 41.12 Mobile

- [ ] Android and iOS clients share the Rust core.
- [ ] Mobile clients have separate identities.
- [ ] They synchronize through Iroh while active.
- [ ] They cache group data.
- [ ] They support chat, status, voting, and teams.
- [ ] APNs and FCM notifications are supported.
- [ ] They do not assume permanent background connectivity.

### 41.13 Security

- [ ] Every operation is signature-validated.
- [ ] Membership and device authorization are checked.
- [ ] Secrets are not replicated.
- [ ] Package extraction is safe.
- [ ] Launch commands are restricted.
- [ ] Steam and Twitch credentials stay on the Hub.
- [ ] Sensitive data is excluded from logs.
- [ ] Internet mode requires TLS.

### 41.14 Deployment

- [ ] Docker Compose starts the full Hub environment.
- [ ] Data uses persistent storage.
- [ ] Calagopus management is internal by default.
- [ ] LAN-only mode works.
- [ ] Internet mode supports TLS.
- [ ] Health checks are available.
- [ ] Backup and restore are documented and tested.
- [ ] Upgrades create recoverable backups.

---

## 42. Required Architecture Decision Records

Create ADRs 1 through 17 before Phase 1 implementation. ADR 18 is deferred and required only before Phase 9 begins:

1. Signed-operation serialization format.
2. User and device cryptography.
3. Membership epoch and revocation semantics.
4. Custom Iroh synchronization protocol.
5. SQLite library and migration mechanism.
6. Dioxus desktop and mobile version baseline.
7. Calagopus pinned version and integration contract.
8. Steam-library privacy defaults.
9. Steam playtime normalization and stale-data policy.
10. IGDB metadata caching and attribution.
11. Team-balancing objective, weights, and deterministic search strategy.
12. Skill-rating update and organizer-review policy.
13. Package manifest and safe extraction format.
14. Push-notification credential management.
15. Hub backup format.
16. Browser gateway scope.
17. Protocol-version compatibility policy.
18. Remote-LAN overlay protocol, routing modes, privilege boundary, and threat model — required before Phase 9 only.

---

## 43. Definition of Done

A feature is complete only when:

- Domain behavior is implemented.
- Authorization is enforced.
- Signed operations are defined where applicable.
- Projection updates are implemented.
- Synchronization behavior is tested.
- Offline behavior is defined.
- Error and rejection states are visible.
- Desktop behavior is implemented where relevant.
- Mobile behavior is implemented where relevant.
- Browser fallback is implemented where required.
- Audit behavior is implemented.
- Metrics and logs are added.
- Unit and integration tests pass.
- Security implications are reviewed.
- Privacy implications are reviewed.
- Documentation is updated.

---

## 44. Recommended First Implementation Slice

The first implementation slice should prove the complete architectural path with one small feature:

1. Start one Linux Synodos Play Hub.
2. Start two native clients.
3. Pair both devices.
4. Create one group.
5. Create one event as a signed operation.
6. Synchronize the event through Iroh.
7. Materialize it into SQLite projections on both clients.
8. Submit one coordinator-finalized operation through the Hub.
9. Restart all nodes and prove state recovery.
10. Rebuild one client’s projections from operation history.

After that vertical slice, implement groups and membership before expanding into chat, voting, teams, packages, and servers.

---

## 45. Deferred Remote LAN Overlay

### 45.1 Status and scheduling

Remote LAN is a planned **post-initial-release** feature. It is intentionally excluded from the initial stable-release acceptance criteria and must not delay implementation of membership, events, chat, voting, fair teams, packages, mobile clients, or game-server management.

The feature may enter implementation only after:

- The initial stable release is deployed successfully.
- The core Iroh protocols and device-authorization model are stable.
- Windows client signing and update delivery are operational.
- Calagopus server routing is understood and contract-tested.
- A dedicated threat model and ADR have been approved.
- A feasibility spike has demonstrated acceptable game compatibility and latency.

### 45.2 Architectural decision

Remote LAN will be implemented as an internal Synodos Play subsystem rather than as a mandatory dependency on `rustonbsd/iroh-lan`.

`iroh-lan` may be used as:

- A feasibility reference.
- A source of implementation ideas.
- A compatibility baseline.
- A source of small, audited, MIT-licensed code portions when attribution requirements are preserved.

Synodos Play will not:

- Promise wire compatibility with `iroh-lan`.
- Depend on its public API as a product boundary.
- Create a second unrelated Iroh identity for the overlay.
- Use a shared network password as the primary authorization mechanism.
- Couple the feature lifecycle to a separate third-party UI.

### 45.3 Product purpose

The overlay allows remote participants to use games and tools that expect all players or servers to exist on one IPv4 LAN.

It is intended for:

- Remote or hybrid LAN events.
- Player-hosted games that accept direct LAN connections.
- Games that use UDP broadcast or selected multicast for discovery.
- Access to explicitly exposed Calagopus game servers through stable virtual addresses.
- Scenarios where normal public server hosting is unavailable or inconvenient.

It is not intended to become:

- A general consumer VPN.
- A route to the user’s physical home network.
- An internet gateway.
- A general-purpose site-to-site network.
- A mechanism for bypassing network policy or software licensing.

### 45.4 Event-scoped model

Each overlay belongs to one event or one selected-game session.

```text
Group
└── Event
    └── Remote LAN session
        ├── Authorized Windows clients
        ├── Optional Linux Hub gateway
        └── Explicitly exposed game-server routes
```

The lifecycle is:

```text
Disabled
  -> Preparing
  -> Active
  -> Degraded
  -> Closing
  -> Closed
```

The Hub publishes a signed network definition containing:

- Overlay network ID.
- Group ID.
- Event ID.
- Private IPv4 subnet.
- Routing mode.
- Expiration.
- Eligible device policy.
- Explicit server routes.
- Packet and bandwidth policy.
- Protocol version.

Each participating desktop device receives a signed, expiring join grant containing:

- Overlay network ID.
- Device ID.
- Iroh Endpoint ID.
- Assigned virtual IPv4 address.
- Allowed routes.
- Allowed peer communication mode.
- Expiration.
- Coordinator signature.

### 45.5 Routing modes

Supported modes should eventually include:

#### Participant mesh

Authorized desktop clients exchange overlay traffic directly through Iroh.

Best suited for:

- Small remote groups.
- Player-hosted games.
- Lower latency when direct connectivity succeeds.

#### Hub-routed

Overlay packets are routed through the Synodos Play Hub.

Best suited for:

- Simpler topology.
- Central diagnostics.
- Access to Hub-hosted game servers.
- Direct-peer connectivity failures.

#### Hybrid

Direct peer routes are preferred, with the Hub acting as:

- Game-server gateway.
- Discovery coordinator.
- Policy authority.
- Fallback packet router.

Hybrid should be the preferred mature mode, but the first implementation spike may begin with Hub-routed traffic to reduce topology complexity.

### 45.6 Network scope

The first implementation should be deliberately narrow:

- IPv4 only.
- Layer 3 routed interface.
- TCP, UDP, and ICMP.
- One private subnet per active overlay session.
- Split tunneling only.
- No default route.
- Conservative MTU suitable for encapsulation over Iroh.
- Explicit route installation and removal.
- No forwarding to the physical LAN.
- No forwarding to the public internet.
- No access to Docker or Calagopus management networks.
- No cross-group routes.

IPv6, Ethernet Layer 2 emulation, and general site-to-site routing are later considerations and are not implied by this specification.

### 45.7 Game discovery

Some games require more than unicast IP connectivity. The overlay must explicitly test and, where necessary, support:

- Directed IPv4 broadcast.
- Limited broadcast.
- Selected multicast groups.
- Game-specific UDP discovery replication.

Broadcast and multicast traffic must be:

- Restricted to authorized event peers.
- Rate-limited.
- Protected against forwarding loops.
- Disabled when not required.
- Configurable through game compatibility profiles.

A maintained compatibility catalog should record, per game:

- Direct-connect support.
- Broadcast discovery requirements.
- Multicast requirements.
- Known ports.
- Required overlay policy.
- Tested client and server versions.
- Known limitations.

### 45.8 Privilege boundary

Creating and configuring a virtual network interface requires elevated operating-system privileges.

The full Synodos Play Desktop UI must not run permanently as Administrator.

Use a narrowly scoped privileged helper:

```text
Synodos Play Desktop UI
      |
      | authenticated local IPC
      v
LAN Overlay Helper
      |
      v
Wintun / TUN interface and route configuration
```

The helper may expose only operations required to:

- Create and remove the managed interface.
- Assign and remove the approved virtual address.
- Add and remove approved routes.
- Exchange overlay packets.
- Report interface health.

It must not expose generic process execution, unrestricted route changes, arbitrary file access, or arbitrary firewall modification.

### 45.9 Hub game-server gateway

The Linux Hub may expose explicitly selected Calagopus game servers to the overlay.

Example:

```text
10.78.14.1     Synodos Play Hub overlay gateway
10.78.14.10    Selected Calagopus game server
10.78.14.101   Remote player A
10.78.14.102   Remote player B
```

The gateway must use allowlisted routes and ports. It must not expose:

- Calagopus management endpoints.
- Docker APIs.
- The Hub’s physical LAN.
- Other group networks.
- Unrelated containers.
- The public internet.

Game-server routing should be generated from the same game and server mapping already used by the event workflow.

### 45.10 Security requirements

The overlay transports arbitrary network packets and therefore requires a stricter threat model than ordinary Synodos Play application messages.

Required controls include:

- Event-scoped authorization.
- Signed and expiring join grants.
- Immediate membership and device revocation handling.
- Source virtual-IP binding and anti-spoofing.
- Allowed-destination enforcement.
- Packet-size limits.
- Packet-rate limits.
- Bandwidth limits.
- Broadcast and multicast limits.
- Optional client isolation.
- Explicit game-server allowlists.
- No physical-LAN forwarding.
- No internet forwarding.
- Emergency organizer shutdown.
- Audited network creation, join, leave, route, and shutdown actions.
- Clear indication when traffic uses an Iroh relay.

Group and event policy should support:

- Full participant mesh.
- Participants may reach only Hub game servers.
- Participants may reach only allowlisted peers.
- Client isolation with server access.

### 45.11 Deferred workspace modules

The likely internal workspace structure is:

```text
crates/
├── lan-overlay-core/
├── lan-overlay-protocol/
├── lan-overlay-iroh/
├── lan-overlay-platform/
├── lan-overlay-windows/
└── lan-overlay-linux/
```

Responsibilities:

- `lan-overlay-core`: domain types, address assignments, policies, validation, and lifecycle.
- `lan-overlay-protocol`: versioned packet and control messages.
- `lan-overlay-iroh`: ALPN registration, peer connections, routing, and metrics.
- `lan-overlay-platform`: platform-independent virtual-interface trait.
- `lan-overlay-windows`: privileged helper and Wintun integration.
- `lan-overlay-linux`: Hub TUN interface and game-server route gateway.

These modules must remain optional workspace members or feature-gated until Phase 9 begins.

### 45.12 Deferred operations and persistence

Likely signed operations include:

```text
RemoteLanRequested
RemoteLanOpened
RemoteLanJoinGranted
RemoteLanJoinRevoked
RemoteLanServerRouteAdded
RemoteLanServerRouteRemoved
RemoteLanPolicyChanged
RemoteLanClosed
```

Likely local projection and operational tables include:

```text
remote_lan_sessions
remote_lan_members
remote_lan_join_grants
remote_lan_routes
remote_lan_server_routes
remote_lan_connection_state
remote_lan_audit_events
```

Raw packet payloads must not be persisted in the normal operation log or audit trail.

### 45.13 Feasibility spike

Before committing to production implementation, test:

- Windows-to-Windows unicast.
- Windows-to-Linux Hub routing.
- Direct and relayed Iroh paths.
- TCP, UDP, and ICMP.
- UDP broadcast discovery.
- Selected multicast discovery.
- Two, eight, and sixteen peers.
- MTU and fragmentation behavior.
- Firewall and antivirus interaction.
- Privileged-helper installation and update.
- Calagopus-hosted server access.
- Cleanup after crashes, sleep, network changes, and event closure.
- Representative games including OpenRA, OpenTTD, Xonotic, and other catalog priorities.

The spike must record latency, throughput, CPU use, packet loss, relay use, game compatibility, and operational failure modes.

### 45.14 Deferred acceptance criteria

These criteria apply only to Phase 9 and are not initial-release requirements:

- [ ] Remote LAN can be enabled per deployment, group, and event.
- [ ] It is disabled by default.
- [ ] The feature uses the existing Synodos Play Desktop Iroh identity.
- [ ] Devices require signed and expiring join grants.
- [ ] Revoked or expired devices cannot send accepted overlay packets.
- [ ] Windows uses a narrowly scoped privileged helper.
- [ ] The full desktop UI does not require permanent administrator privileges.
- [ ] Linux Hub routing supports explicitly selected game servers.
- [ ] The overlay uses IPv4 L3 split tunneling.
- [ ] No default route is installed.
- [ ] Physical-LAN access is blocked.
- [ ] Public-internet forwarding is blocked.
- [ ] Cross-group routing is blocked.
- [ ] Calagopus and Docker management endpoints are blocked.
- [ ] Source-IP spoofing is rejected.
- [ ] Packet and bandwidth limits are enforced.
- [ ] Broadcast and multicast are rate-limited and loop-safe.
- [ ] Event closure removes managed routes and interfaces.
- [ ] Client crashes do not leave unsafe persistent routes.
- [ ] Direct, Hub-routed, and degraded connection states are visible.
- [ ] Relay use is visible and configurable.
- [ ] Representative game compatibility is documented.
- [ ] Remote-LAN start, join, leave, route, and stop actions are audited.
- [ ] Remote-LAN packet contents are not written to normal logs.
- [ ] The feature can be removed or disabled without affecting normal Synodos Play synchronization.

