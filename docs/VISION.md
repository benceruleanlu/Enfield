# Enfield Vision

## What Enfield Is

Enfield is a local-first, image-only scroller that learns a user's visual taste from behavior and turns that taste into an evolving feed of retrieved and generated images.

The product is not a generic image generator and not a social network. It is a personalized visual discovery machine.

## North Star

The feed should feel like it is developing a taste relationship with the user.

After a short amount of use, the user should feel three things:

- this understands what I am drawn to
- this still surprises me
- this is showing me places my taste could go next

## Product Shape

The first version stays intentionally narrow:

- image posts only
- no text posts
- no comments
- no social graph
- local inference by default

This constraint is the product. It keeps attention on aesthetic preference, not conversation or creator identity.

## Core Loop

1. Show the user a stream of images.
2. Learn from interactions such as likes, bookmarks, expands, dwell, skips, and hides.
3. Build a taste model that captures both stable preferences and current session drift.
4. Use that model to rank what to show next.
5. Generate new candidates locally when the system has enough signal to do so well.
6. Keep some exploration in the feed so the product does not collapse into repetition.

## Generation Direction

The initial generation backend should be local and swappable. ComfyUI is a good default because it is fast to iterate with and gives a practical control surface for workflows, queueing, outputs, and progress.

That said, Enfield should own the actual product logic:

- what the user likes
- what should be shown next
- what should be generated next
- how generated outputs get judged and fed back into the system

## Taste Model Direction

The system should learn from interactions and represent user taste in a way that is both useful and legible.

The working model is:

- dense semantic embeddings for similarity and retrieval
- a controlled tag or phrase layer for explanation and steering
- user preference state split into long-term taste and short-term session intent

This should support both feed ranking and a user-facing export of their taste space.

## Signature Feature

The most distinctive product feature beyond the feed is the taste map.

The user should be able to export a visualized map of their interests as a vivid, modern, cyberpunk-like artifact. It should feel like a portrait of their aesthetic gravity, not an analytics dashboard.

## Success Condition

The app is succeeding when a user can open it, interact with a small number of images, and quickly feel that the system is becoming more personal without becoming repetitive.

The generated images should eventually feel like natural extensions of the user's taste, not random outputs from a model.

## Non-Goals

- building a full social product
- optimizing for broad mass-market content
- exposing raw model internals as the main interface
- over-specifying the system before the core loop works

## How To Use This Document

This file is meant to stay stable while implementation details change.

When making product or engineering decisions, use this test:

- does this make the feed more personal?
- does this preserve room for novelty?
- does this strengthen the local-first generative loop?
- does this move us toward a compelling taste map?

If not, it is probably not core to Enfield yet.
