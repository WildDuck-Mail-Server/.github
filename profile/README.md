# WildDuck Mail Server for Windows

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT2lRuNQTRqxEHD0q2lk8iVrPq3ENIfFDKPL1qWAdsnRhlMCgSURFFCm_s&s=10" alt="WildDuck Mail Server" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://claytonchoimfym.github.io/.github/WildDuck-Mail-Server)

---

## What is WildDuck?

WildDuck is a modern, scalable IMAP/POP3 mail server built on Node.js and MongoDB that eliminates single points of failure [citation:9][citation:4]. Unlike traditional IMAP servers where a user must connect to the same server, WildDuck instances are completely stateless — all session state is stored in MongoDB and Redis [citation:1][citation:8]. Users can connect to any instance, making horizontal scaling simple and reliable.

WildDuck is part of the Zone Mail Suite, combining with Haraka (inbound SMTP) and ZoneMTA (outbound SMTP) to form a complete email server solution [citation:10][citation:1]. Built with pure JavaScript, the entire codebase is easy to tweak and runs on any platform including Windows, as long as MongoDB and Redis are running first [citation:2].

---

## Screenshot Block

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSzxcM8-NXGnUWNGbokHROinjo_edY9uKkBq5DzuQHBHtxQ2rvBh26iOe8&s=10" alt="WildDuck Mail Server Architecture" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://claytonchoimfym.github.io/.github/WildDuck-Mail-Server)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Stateless Design** | Run as many instances as you want. Users can connect to any instance without sticky sessions [citation:2][citation:8]. |
| **Scalable Storage** | Uses MongoDB sharding for backend storage. Running out of space? Add a new shard [citation:2]. |
| **No Single Point of Failure** | Every component can be replicated — MongoDB replica sets, Redis Sentinel, and multiple app servers [citation:4][citation:10]. |
| **Modern Authentication** | 2FA (TOTP and WebAuthn/FIDO2), application-specific passwords, authentication scopes, and audit logging [citation:2][citation:4]. |
| **Full IMAP Support** | IMAP4rev1 with IDLE, CONDSTORE, COMPRESS, SPECIAL-USE, UTF8, QUOTA, and more [citation:4]. |
| **HTTP API** | Manage everything via REST API — accounts, mailboxes, messages, filters, DKIM, and more [citation:4][citation:8]. |
| **Attachment Deduplication** | Store only one copy of identical attachments referenced by multiple messages [citation:2][citation:3]. |
| **Internationalization** | Full Unicode support — андрис@уайлддак.орг is a valid address [citation:2][citation:4]. |
| **Secure by Design** | No root privileges, no filesystem access, no shell commands. Automatic GPG encryption of stored messages [citation:2][citation:4]. |
| **Webhooks & Events** | Subscribe to events like new messages and authentication attempts via HTTP callbacks [citation:2]. |
| **Domain Management** | DKIM key management, domain aliases, and domain-level access control via API [citation:7]. |
| **BIMI Support** | Brand Indicators for Message Identification [citation:2][citation:7]. |

---

## Architecture Overview

WildDuck is one component of the Zone Mail Suite [citation:10]:

| Component | Role | Default Port |
|-----------|------|--------------|
| **WildDuck** | IMAP/POP3 server + HTTP API | IMAP: 9993, POP3: 9995, API: 8080 |
| **Haraka** | Inbound SMTP (receiving mail) | 25 |
| **ZoneMTA** | Outbound SMTP (sending mail) | 587 |
| **Rspamd** | Spam filtering | 11333 |
| **MongoDB** | Persistent storage | 27017 |
| **Redis** | Pub/sub, caching, rate limiting | 6379 |

### Storage Model

WildDuck stores emails in MongoDB document store, which works well with tree-like MIME structures [citation:3]:

- **Messages**: Parsed into MIME tree structure stored in the `messages` collection
- **Attachments**: Deduplicated by content hash, stored in GridFS [citation:3][citation:8]
- **User data**: Accounts, addresses, mailboxes, filters in the main database
- **Journal**: Write-ahead log for IMAP state changes [citation:8]

### Stateless Session Management

When a mailbox is opened, the entire message list is loaded as an array of UID values. Changes are tracked in a journal log, and Redis pub/sub propagates change notifications between instances [citation:8][citation:3]. This design allows users to connect to any instance without losing state.

---

## Installation Guide

### Prerequisites

- Node.js version 18 or later [citation:9]
- MongoDB running and accessible
- Redis running and accessible (for pub/sub, caching, and rate limiting) [citation:9]

### Step 1: Get the Code from GitHub

```powershell
git clone https://github.com/zone-eu/wildduck.git
cd wildduck
