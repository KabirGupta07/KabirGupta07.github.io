---
title: 'Putting a LiveKit voice agent on the phone'
description: 'How SIP trunks, dispatch rules, and explicit agent dispatch turn a web voice agent into one that answers and makes real phone calls.'
pubDate: 'Nov 30 2026'
---

A voice agent that works in a browser is a demo. A voice agent that picks up a phone call is a product. LiveKit makes the jump smaller than you'd expect, because a phone call becomes just another participant in a room. The details that bite are in the plumbing around it.

## The mental model

LiveKit telephony bridges the phone network (PSTN) to LiveKit rooms over SIP. Three pieces matter:

- **SIP trunk.** The connection to your telephony provider, such as Twilio, Telnyx, or Plivo. Inbound trunks accept calls from the provider. Outbound trunks carry your calls out through it.
- **Dispatch rule.** For inbound calls, it decides which room a caller joins and which agent is sent in.
- **Your agent.** The same agent code you run for web users. On a call, the caller shows up as a SIP participant and your agent talks to them like any other participant.

Once a caller is in the room, nothing about your speech pipeline changes. STT, LLM, and TTS run exactly as they do for a browser user.

## Inbound: use explicit dispatch

For inbound calls, a dispatch rule creates a room per caller and names the agent to send. Name your agent explicitly instead of relying on automatic dispatch. Automatic dispatch sends an agent to every new room, which is rarely what you want once phone and web traffic share a project.

A rule that gives each caller their own room and dispatches a named agent looks like this:

```json
{
  "dispatch_rule": {
    "rule": { "dispatchRuleIndividual": { "roomPrefix": "call-" } },
    "roomConfig": { "agents": [{ "agentName": "phone-agent" }] }
  }
}
```

The name in the rule must match the name your worker registers with. If it doesn't, the phone rings and nobody answers, with no error to point at the cause. This is the first thing I check when an inbound call connects but stays silent.

## Outbound: dial from the agent

For outbound calls, the usual pattern is to dispatch the agent with the number in its job metadata. The agent then dials from inside the room through the SIP API:

```python
await ctx.api.sip.create_sip_participant(
    api.CreateSIPParticipantRequest(
        room_name=ctx.room.name,
        sip_trunk_id=OUTBOUND_TRUNK_ID,
        sip_call_to=phone_number,
        participant_identity=f"phone-{phone_number}",
        wait_until_answered=True,
    )
)
```

`wait_until_answered` matters. Without it you start talking into a ringing line. With it, your agent code resumes only when a human, or a voicemail greeting, picks up. SDK method shapes change between releases, so check the current LiveKit docs before copying this.

## Things that only show up on real calls

**Phone audio is narrowband.** Calls arrive at telephone quality, not the clean audio of a browser microphone. Test your STT provider on real call recordings, not on your own headset.

**Latency stacks up.** Network hops to your provider add to your model latency. Budget for the whole path and measure from the caller's perspective, because a pause that feels fine in a demo feels long on a phone.

**Voicemail and silence.** Outbound agents will reach answering machines. Decide up front what yours does: detect and hang up, or leave a message. Don't let it talk to a greeting.

**Hanging up properly.** A call ends when the SIP participant leaves the room. Make sure your agent ends calls deliberately, otherwise you pay for dead air and your call-duration numbers drift.

**Keypad input.** Callers press digits for menus and extensions. Plan how DTMF reaches your agent logic instead of discovering it after launch.

## Billing and observability

If you charge by the minute, don't time calls with your own wall clock. Use LiveKit's room and participant events, which carry canonical timestamps, and process them idempotently. Out-of-order or duplicated events are normal at scale, and your billing should survive them. The same events give you a clean audit trail for debugging a call that went wrong.

## Start small

Get one inbound number working with a named agent and a single dispatch rule. Place one outbound call to your own phone. Only then add concurrency, voicemail handling, and billing. Most of the pain in telephony comes from skipping the boring first call.
