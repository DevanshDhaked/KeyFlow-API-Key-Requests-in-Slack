# Keyflow

A clickable prototype of a simple way to request, approve and turn off API keys at a mid-sized company.

**[Open the prototype](https://devanshdhaked.github.io/Keyflow/)** (no sign-in needed)

## The problem

An API key lets one piece of software use another. In many companies anyone can make one in two minutes, and then nobody keeps track of it. Months later, no one knows who owns the key, what it is for, or what breaks if it is turned off.

A slow approval form doesn't fix that, because people go around it. Keyflow aims to be nearly as quick as making a key yourself, while making sure someone is always responsible for it.

## What you can try

Each tab at the top is one story. A yellow tutorial shows you what to click.

| Tab | What happens |
|---|---|
| [1. Routine](https://devanshdhaked.github.io/Keyflow/#R1) | An analyst needs ticket counts. It's low risk, so it's approved instantly |
| [2. Broad access](https://devanshdhaked.github.io/Keyflow/#R2) | An engineer asks for full admin rights and is approved for less |
| [3. Duplicate](https://devanshdhaked.github.io/Keyflow/#R3) | A key already does the job, so no new one is made |
| [4. Urgent](https://devanshdhaked.github.io/Keyflow/#R4) | Production is down, so an emergency key comes first and the review follows |
| [5. Turning off](https://devanshdhaked.github.io/Keyflow/#R5) | Renewing keys, handing them over, and shutting off a leaked one |

Use the **Requester / Decider** switch at the top to see both sides of a request.

## How it works

1. **Ask.** Pick a tool and what the key should do, in plain words. Similar keys show up before a new one is made.
2. **Decide.** The risk level decides who approves:

   | Risk | Who decides | Time limit |
   |---|---|---|
   | Low | Automatic | Instant |
   | Medium | The tool's admin | 1 working day |
   | High | The tool's admin and security together | 1 working day |

3. **Own.** Every new key has an owner, a backup owner, a purpose and an end date.
4. **Turn off.** Owners get one list a month to renew or turn off their keys. A leaked key goes off first, even if some facts are missing.

## What's real and what isn't

- It's a design prototype. No real keys are created and nothing is saved: refreshing the page starts it again.
- All names, companies and data are made up.
- How keys are created, stored and delivered is not covered.

## Run it on your computer

Download `index.html` and open it in a browser. The whole prototype is that one file, with nothing to install.
