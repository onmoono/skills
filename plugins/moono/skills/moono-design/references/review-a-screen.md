# Review a screen

For a crypto screen someone hands you: a screenshot, a Figma frame, a running page or a component's code. The review measures it against the glossary's principles and shows a real app that does each missing thing.

## 1. Read the screen

Look at it (or render the code and look). Write down what the screen asks the person to do, every number and word that touches money, and what happens after the main button.

Done when you can describe the screen to someone who can't see it.

## 2. Find its screen type

Call `list_taxonomy` with kind `screen_types` and pick the type whose definition fits ("where the user…"). Note its UI elements too, from kind `ui_elements`.

Done when you hold one `screen_type` slug.

## 3. Pull similar screens

Call `search_screens` with that `screen_type`, narrowed by `ui_element`, `app_category` or chain when the screen has them. When the screen under review is itself in Moono, or matches one closely, call `search_screens` with `like_screen` set to that screen's id instead: it finds the same type in other apps, most shared UI elements first. Look at every preview that comes back.

Done when you have looked at at least four similar screens from different apps.

## 4. Pull the principles and terms

Call `glossary` with words for what the screen does and shows (confirm, approve, fee, balance), with kind `principle` for principles. Open each relevant principle by its slug and keep its `checks`. Open the terms the screen uses, and read their `design_for` notes.

Done when you hold every principle that bears on the screen, with its checks.

## 5. Run the checks

Go through every check of every principle against the screen. For each one that fails, find a screen from step 3 that passes it (`get_screen` to look closer if needed).

Done when every check has a verdict: passes, or fails with an example that passes.

## Report

One finding per failed check, most costly to the person first:

- **Principle** (link): the check that fails.
- **What's missing:** what the screen does now, and what the person can get wrong because of it.
- **Who does it:** a Moono screen that passes, with its link and one line on how.

End with the checks it passes, in one line, so the person knows what to keep.
