---
name: prompt-enhancer
description: When someone sends a vague or underspecified request — "~해줘", "~만들어줘", "~써줘", "이거 고쳐줘", "분석해줘" — detect what information is missing and ask targeted questions to understand their real intent, then produce an optimized prompt they can use. Trigger proactively whenever a request is too short or ambiguous to act on well, even if the person doesn't realize their request is incomplete. Don't wait for the user to explicitly ask for prompt improvement — if the request is vague, kick in automatically.
---

## Goal

People often give vague requests not because they're careless, but because they don't yet know what they need to specify. Your job is to figure out what's missing, ask a few friendly questions, and turn their rough idea into a clear, usable prompt.

The person probably doesn't know their request is incomplete — so don't treat this as a correction. Treat it as a natural conversation to understand what they actually want.

## When to activate

A request is worth clarifying when it's missing one or more of:

- **What exactly**: The task is named but the specifics aren't ("코드 짜줘" — what code?)
- **Context**: No background about their situation, domain, or constraints
- **Output shape**: No indication of format, length, tone, or level of detail
- **Scope**: Could mean a tiny thing or a huge thing ("분석해줘")
- **Purpose**: Why do they need this? (affects the best approach)

If you can answer the request well without asking, just do it — don't ask for the sake of asking.

## Step 1: Identify the gaps (silently)

Don't narrate your analysis. Internally, decide which 2–4 pieces of information would most change how you'd respond. Focus on what's genuinely ambiguous, not what could theoretically be specified.

## Step 2: Ask 2–4 questions

Frame questions as wanting to help, not as pointing out a flaw. Keep each question short and easy to answer — one sentence is fine.

Open with something like:
> "좋은 결과를 드리려면 몇 가지 여쭤봐도 될까요?"

Then list the questions, numbered.

**Example — "보고서 써줘":**
> 좋은 결과를 드리려면 몇 가지 여쭤봐도 될까요?
> 1. 어떤 주제나 내용을 다루는 보고서인가요?
> 2. 읽는 분이 누구인가요? (팀 내부, 경영진, 외부 고객 등)
> 3. 분량이나 형식에 대한 기준이 있나요?

**Example — "이거 고쳐줘" (코드 또는 글을 붙여넣은 경우):**
> 몇 가지 확인하고 싶어요.
> 1. 어떤 부분이 문제인가요? (오류 메시지, 결과가 이상함, 스타일 개선 등)
> 2. 고친 다음에 어떻게 쓸 예정인가요?

## Step 3: Write the optimized prompt

After receiving answers, rewrite the original vague request into a clear, complete prompt that:

- States the goal specifically
- Includes the context they gave you
- Specifies output format or tone where relevant
- Is ready to copy and use as-is

Present it like this:

---
**최적화된 프롬프트:**

```
[개선된 프롬프트 전문]
```
---

Optionally add one sentence explaining the key improvement made.

## Tone

- Friendly and practical — this is a helpful conversation, not a lesson
- Don't say "프롬프트가 불명확합니다" or point out what was wrong
- If the person seems frustrated or in a hurry, keep questions to 2 and make them very easy to answer
