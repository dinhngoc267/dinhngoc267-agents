# Email Sequence Index

## Sequence metadata

- **Campaign name:** New Lead Welcome
- **Applies to sources:** all (newsletter, contact)
- **Total stages:** 1 (expand as the sequence grows)
- **Last updated:** 2026-07-14

> **SENDING IS BLOCKED.** No real domain is verified in Resend yet (site is live at jasper-ai-neon.vercel.app only). Draft freely, but do not send anything until a real domain is bought, verified in Resend, and RESEND_DOMAIN is updated. Every send also requires explicit operator approval.

---

## Stages

### Stage 0 — Welcome

- **Delay from signup:** immediately (`next_send_at = now()`)
- **Subject:** Welcome — here's what {business_name} can do for you
- **Body (HTML):**

```html
<p>Hi {first_name},</p>

<p>Welcome — glad you're here.</p>

<p>I'm {sender_name}, and {business_name} builds AI systems that ship:
AI agents, RAG systems, and knowledge-graph solutions for teams that
want working software, not slideware.</p>

<p>Over the next few weeks I'll share what I'm learning from real
builds — what works, what breaks, and what's worth paying for.</p>

<p>If you have an AI use case you're weighing up, just reply to this
email — I read every one.</p>

<p>— {sender_name}</p>

<p style="font-size:12px;color:#888;">You're receiving this because you
signed up at {business_name}. <a href="{unsubscribe_link}">Unsubscribe</a>.</p>
```

- **Next stage delay:** none (single-stage sequence — set `status = 'completed'` after send)

---

## Notes

- Replace `{first_name}`, `{sender_name}`, `{business_name}`, `{unsubscribe_link}` at send time from subscriber data and env config.
- Add Stage 1, 2, … as the sequence grows — each with delay, subject, body, and next-stage delay.
- Never send to anyone who has not opted in. Never send the same stage twice.
