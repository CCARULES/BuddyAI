# Privacy Policy

**Bot name:** [Your Bot's Name]
**Effective date:** [Date]
**Contact:** [Your email or Discord username]

This policy describes what data [Bot Name] ("the Bot") collects, how it's used, and how it's stored. The Bot is operated by [Your Name] ("we"/"the operator").

## 1. Data We Collect

The Bot only reads messages in the specific channels it has been configured to watch. It does not read messages in channels it hasn't been added to or configured for.

When the Bot reads a message in a watched channel, it collects:
- The author's Discord username
- The message content
- The channel ID

## 2. How We Use It

- **Generating replies:** When asked to respond to a conversation, the Bot uses recent message content from the watched channel(s) to generate a contextually relevant reply.
- **Summarization:** The Bot may summarize recent activity in watched channels when asked to "catch up" on what was missed.

Message data is processed by a language model running locally on the operator's own hardware. It is not sent to any third-party AI service or company.

## 3. Data Retention

- Recent messages are held in short-term memory (a small rolling buffer) only while the Bot's process is running, to provide conversational context.
- This buffer is **not written to disk** and is cleared whenever the Bot restarts.
- The Bot does not maintain a permanent log or database of Discord message content.

Separately, the Bot may store a small set of durable data **about the operator only** (not about other server members) — such as facts the operator has explicitly asked it to remember, or apps it's been taught to open. This is stored locally on the operator's device and is unrelated to other users' messages.

## 4. Data Sharing

We do not sell, rent, or share collected data with third parties. All processing happens locally on hardware controlled by the operator. The only external service involved is Discord's own API, which is required for the Bot to function (see Discord's own Privacy Policy at https://discord.com/privacy).

## 5. Your Choices

- You can avoid the Bot reading your messages by not posting in channels it's configured to watch.
- Server admins can remove the Bot from a server at any time, which stops all data collection from that server.
- Because message data isn't persistently stored, there is no separate deletion request needed for past messages — they age out of the in-memory buffer automatically.

## 6. Children's Privacy

The Bot is not directed at children and does not knowingly collect data from users under the age of 13 (or the applicable minimum age in your jurisdiction).

## 7. Changes to This Policy

This policy may be updated as the Bot's functionality changes. Continued use of the Bot after changes constitutes acceptance of the revised policy.

## 8. Contact

Questions about this policy: [Your email or Discord username]

---
*This document is a general template, not legal advice. Consider having it reviewed if the Bot is used publicly or at scale.*
