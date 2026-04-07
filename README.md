# Intent

> Build a truly personal assistant inside the browser.

Intent is Open Browser's product surface for an AI assistant. It is not just a chat box added to a browser. The goal is to turn the browser from a tool for opening web pages into an assistant that understands your intent and helps you get things done.

It focuses on what the user is actually trying to accomplish, and aims to make asking, understanding pages, continuing context, and getting results feel more natural, quieter, and more trustworthy.

## Why Intent Exists

We do not want to build just another AI that answers questions.

Intent starts from a simple belief: in a browser, people usually do not want to visit a URL for its own sake. They want to complete something.

For example:

- Quickly understand the current page
- Ask follow-up questions based on what they are already viewing
- Turn information into a conclusion, summary, or next action
- Keep context across interactions instead of starting over every time

That is why Intent is centered on intent itself instead of exposing users to complex UI and technical details. It is designed around natural input, page understanding, continuous conversation, visible progress, and a lightweight interface.

## Core Capabilities

Intent is built around these core experiences:

- In-browser conversation: ask questions and start tasks directly inside the browser without breaking your browsing flow.
- Page understanding: answer, summarize, and assist based on the page you are currently viewing rather than chatting without context.
- Continuous sessions: keep conversation context so it is easy to continue, revisit, and build on previous interactions.
- Visible progress: show concise process updates while the assistant is working, helping users understand what is happening.
- Practical assistance around the current page: extract information, support reading, and help connect page-level tasks.
- Skills and personalization entry points: allow capabilities and personal usage patterns to grow over time.

Intent is not about piling on features. It is about making the experience of a personal assistant in the browser feel natural and continuous.

## How To Use

Using Intent is simple:

1. Open the Intent interface in the browser.
2. Type what you want to accomplish, not just keywords.
3. If you are browsing a page, Intent can use that page as context for your request.
4. Review the response, then continue with follow-up questions, refinements, or next-step tasks.
5. Use conversation history, progress display, and personalization entry points to build a continuous personal workflow over time.

Example prompts:

- "Summarize the key points of this page."
- "Based on this page, give me a clearer action plan."
- "Turn this page into a version I can send to a teammate."
- "Continue from the previous discussion and expand on the risks and recommendations."

## How To Run Intent

There are two simple ways to run Intent on Windows.

### Option 1: Run from a local build

1. Open a terminal in `E:\work\AI\chromium\src`.
2. Build Chrome from your output directory, for example:

```bat
autoninja -C out\debug chrome
```

3. Launch the built browser:

```bat
out\debug\chrome.exe
```

4. In the browser, open:

```text
chrome://ai-assistant
```

This opens the main Intent WebUI.

### Option 2: Export and run a minimal Intent bundle

If you want a smaller runnable package for local release testing, use the export script:

1. Open a terminal in `E:\work\AI\chromium\src`.
2. Export the runtime bundle:

```bat
tools\intent\export_minimal_runtime.bat --build-dir out\debug --output-dir release\intent
```

3. Launch the exported bundle:

```bat
release\intent\launch_intent.bat
```

4. After the browser starts, open:

```text
chrome://ai-assistant
```

The exported bundle is written to `release\intent` by default.

## Interface Preview

### Screenshot 1: Intent Main Interface

![Intent main interface](../../../../微信图片_20260327230705_104_66.png)

### Screenshot 2: Intent Interface Detail

![Intent interface detail](../../../../微信图片_20260327230705_104_66.png)

## Who It Is For

Intent is a good fit for people who:

- Want a browser that understands the task at hand, not just opens pages
- Often browse, ask questions, and organize information at the same time
- Want continuity in conversations without having to repeat context
- Care about a quieter, more trustworthy personal assistant experience

## Summary

Intent aims to evolve the browser from an entry point to information into an entry point to a personal assistant. It emphasizes intent-first interaction, continuous context, quiet UI, and user trust, so people can think, understand, and act more naturally inside the browsing environment they already know.
