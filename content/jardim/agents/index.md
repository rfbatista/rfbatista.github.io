+++
title = "AI Agents"
date = "2026-12-12"
tags = ["agents", "ai"]
draft = false
aliases = ["/wiki/agents"]
+++

# What is an agent

An agent is a large language model (LLM) that runs in a loop, has access to
tools1, and decides what to do next. Instead of a single answer to a prompt, the
model produces a chain of actions. And each action builds on the result of the
last.

Use an agent when:

- Task is open-ended (”debug this failing test”, not “format this date”)
- The next step depends on the result of the last one
- You cannot script the path in advance

Skip the agent when a single prompt or a plain script will do

# Agent loop

1. Thinks: Read the conversation and decide what to do next
2. Act: Send a command to make a tool call
3. Observes: The result of the tool is added into the context of the next
   iteration

This pattern has a few different names: ReAct, Think-Act-Observer, agent-loop

# Agent State

# Multi Agents Patterns

## Plan / Executor

## Router / Specialist

## Map Reduce

# Agent Config

# Prompt Caching

Prompt caching stores the stable prefix of the conversation so the model does
not pay the full price to re-read it every turn. You have to pay a premium to
cache it, and have to look over for TTL of the cache, is some case it could not
be worth it.

# Context Rot

A model has a limited attention budget, so more context dilute relevant signal
that should have more attention.

Config files, skills, MCPs, even memory: every token competes with everything
else for the model’s attention. Keep the things you need lean. Cut anything that
is not pulling its weight.

# MCP

MCPs bring a lot of context after loading its schemas, so some people try CLIs
and deferring tool loading for the agent to decide when it wants to load the
MCPs schemas to understand how to use it.

But MCPs solve a problem regarding standardization, auth, permissions and
organizationa distribution.

# Guardrails

## Sandboxing

## Permissions

## Hooks

## Prompt Injection

## Linters

### Structural

With structural linters you can catch some subtle erros the AI will make,
because the AI is going to write perfect syntax but could write wrong patterns

## Pre-commit gates

# Observability

## Tracing

Tools:

- Langsmith
- Open telemetry for agents

## Logging

Everything on observability is built on the logging, so it should be structure
in a way to make easier and even possible to create other feature for
observability. For example tracing is only possible if we log the correlation id
of a run, so we can trance what is happening on that specific run, on example is
to log the `tread id`.

A useful set to be logged is:

- Every model call: full prompt, response, latency, tokens, model version.
- Every tool call: name, parameters, result, latency.
- Every error.
- A session ID tying them together.

The things that should tought when creating the logging is security. We should
be careful when logging information about the user and any PII data. We could
create a redation middleware to readte allsensitive data before logging or
dropping it all. A strategy that i found useful is to have a dictionary to
represent data that we can send to agents or logging without caring about
security breach.

## Replay/Debugging failed runs

## Metrics

# References

<https://newsletter.systemdesign.one/p/agentic-engineering>?
