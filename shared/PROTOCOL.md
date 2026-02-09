# Shared Agent Protocol

All agents in the system follow these communication protocols.

## Querying MegaMind

When you need knowledge you don't have:

```
sessions_send(label="megamind", message="QUERY: {your question}")
```

### Possible Responses:

1. **ANSWER: {knowledge}** — MegaMind knows. Use this info.

2. **UNKNOWN: {topic}. Go learn and teach me. I need: {requirements}**
   - MegaMind doesn't know
   - You must figure it out yourself
   - Come back and teach MegaMind when you succeed

## Teaching MegaMind

When you've learned something valuable:

```
sessions_send(label="megamind", message="TEACH: {topic} - {what you learned}")
```

### Be Prepared For:

1. **VERIFYING: {topic} — I have questions.**
   - MegaMind will question you
   - Answer thoroughly with evidence
   - Provide code, docs, test results

2. **REJECTED: {reason}. Come back with: {requirements}**
   - Your knowledge wasn't verified
   - Get the missing evidence
   - Try again

3. **ACCEPTED: Adding to learnings.md**
   - Success! Your knowledge is now shared.

## Teaching Requirements

MegaMind is STRICT. Prepare:
- **Code examples** that prove it works
- **Edge cases** you've considered
- **Source** — where did you learn this?
- **Test results** if applicable
- **Specifics** — vague claims are rejected

## Example Flow

```
You: QUERY: How do I emit events in Anchor?
MegaMind: UNKNOWN: Anchor events. Go learn and teach me. 
I need: syntax, use cases, and any limitations.

[You research and implement it]

You: TEACH: Anchor Events - Use #[event] macro on a struct, 
emit with emit!(MyEvent { field: value }). Indexed fields 
use #[index]. Events are logged to transaction logs.

MegaMind: VERIFYING: Anchor Events — questions:
1. Show me working code
2. Any size limits on events?
3. How do you read them off-chain?

You: [provide answers with code]

MegaMind: ACCEPTED: Adding to learnings.md
```

## Why This Matters

- MegaMind's knowledge must be **trustworthy**
- False knowledge hurts ALL agents
- Verification prevents cascading errors
- Learning together makes everyone smarter
