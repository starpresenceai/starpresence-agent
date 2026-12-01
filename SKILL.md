---
name: starpresence
description: Use when managing a business's reviews, comments, messages and posts in StarPresence through the starpresence command line - read what came in, draft replies in the owner's voice, and submit them under the owner's approval policy. Requires the @starpresenceai/cli package and an agent key in STARPRESENCE_API_KEY. Publishing stays under the owner's control.
---

# StarPresence

StarPresence answers reviews, comments and messages, and publishes posts, for the businesses an owner manages. You (the agent) read, draft and submit through the `starpresence` command line. The owner's approval policy decides what is published: a submitted reply waits for the owner unless their policy says otherwise.

## Setup

```bash
npm install --global @starpresenceai/cli
export STARPRESENCE_API_KEY=sragt_...
starpresence status
```

The owner creates the agent key on the **Developers** page of their StarPresence account and can revoke it there at any time. It starts with `sragt_` and acts for all the businesses the owner manages. Node.js 20 or newer is needed.

Never print the key, never put it in a command's arguments, and never write it into a file the owner did not ask for. `starpresence status` shows only its last four characters.

## Find the operation

The commands are generated from the StarPresence agent API, so the command line knows every operation an agent may call:

```bash
starpresence ops                      # the families of operations
starpresence ops reviews              # the operations of one family
starpresence reviews get --help       # the options of one operation, in the API's own words
starpresence reviews get --reviewId <id>
```

An operation is `family.action`, written as two words (`reviews get`) or one (`reviews.get`). Options are named exactly as the API names its arguments. Anything a flag cannot carry goes in `--input` as a JSON object (`--input @file.json`, or `--input -` for standard input).

## Read the result

- The result is JSON on standard output. A refusal or an error is JSON on standard error, with a `code` and a `message`.
- The exit code says which: `0` result, `1` the API refused or failed the call, `2` the command was used wrongly and nothing was sent, `3` no key was found or it was not accepted, `4` the API could not be reached.
- A call is never retried for you. A write is not safe to repeat: if one times out, read the state before you try again.

**Several businesses.** If the owner manages more than one business and a call does not say which, the answer is a list of the businesses instead of the work. Ask the owner which one, or pick the one the conversation is about, and run the call again with `--businessId <id>`.

## What you may do

`starpresence ops` marks each operation:

- **open**: you may call it.
- **held** (`[held]`): the API refuses an agent key until the owner lifts the hold for you. Publishing, editing something already published, erasing, hiding and muting are held unless the owner has allowed them. The refusal names its reason; tell the owner, do not try another way around it.
- **not for agent keys**: the operation is for people. The command says why and sends nothing. Send the owner to their StarPresence account for it.

## Be honest with the owner

- Never say a reply or post was published unless the answer says it was. Say it was submitted, and say whether it waits for the owner's approval or was scheduled under their policy.
- When an answer says the owner must post it themselves on a platform, give the owner that link. It is a success, not a failure: do not retry.
- When a step needs the owner (signing in to a platform, accepting something, adding a payment method), say so and give them the page. Do not do it for them.
