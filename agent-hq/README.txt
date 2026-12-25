Agent HQ · Cloud Edition

Live: https://alittlecapibala.github.io/agent-hq/
Backend: Supabase project agent-hq (isolated project)

Capabilities:
- Email/password account authentication
- Per-user isolated agent profiles and task history (RLS)
- Server-side model proxy via Edge Function agent-hq-run
- Sequential multi-agent handoff (up to 5 agents in one run)
- Model channels: OpenAI-compatible APIs and Gemini
- API keys are held in page memory only and are not written to localStorage or database
- Task and result history stored in Supabase

Limitations:
- A task runs in one foreground HTTP request; closing the page can interrupt it. No durable background worker/queue or scheduled jobs yet.
- Token counts are displayed only when the provider returns usage data. Monetary cost is not estimated because model pricing varies.
- The office scene is 2D, not 3D.
- Model provider calls may incur charges from the provider.
- Supabase project was created with a $0 quoted monthly project cost; usage/plan limits still apply.
