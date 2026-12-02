# Design a crypto flow

For a flow you are about to design or build: a swap, a deposit, a claim, a bridge, a wallet sign-in. The research comes first, and the build follows from it. Each step ends on its own "done when".

## 1. Name the job

Write one sentence: who the person is and what they are trying to get done, in their words ("move USDC from Ethereum to Base", not "bridge UI"). Then call `list_taxonomy` with kind `flow_types` and pick the flow type whose definition matches the job.

Done when you hold one flow type slug, and the sentence that justifies it.

## 2. Compare how apps do it

Call `compare_flows` with that `flow_type`. Leave `apps` out to get the first apps that have one, or name 2 to 6 app slugs when the person cares about particular apps (`search_flows` with the flow type lists every app that has one). Read each app's steps side by side: where they ask the same thing, where one adds a step the others skip, where the money moves.

Done when you can say, for every app returned, how many steps it takes and where its flow differs from the others.

## 3. Open the strongest flows

Pick the two or three flows that handle the job best, or most differently. For each, call `get_flow`: its steps come in order with each step's screen type, state and, when known, the words on the control that was `clicked` to move on. Then `get_screen` the steps that matter most (the review step, the confirmation, the error) and look at each image.

Done when you have looked at the key screens of every flow you picked, and can describe them from the images.

## 4. Pull the terms and principles

Call `glossary` with words for what the flow touches (fee, slippage, approval, bridge, gas). Open the terms that matter with `glossary` and their `slug`: `design_for` pairs each note with its principle, and `in_the_apps` says where real apps get it right or wrong. Open each principle the flow leans on with its slug too, and keep its `checks`.

Done when every word a person meets in the flow is either plain or has a term you opened, and you hold the checks of every principle you'll design against.

## 5. Mark the moments that matter

Before any design, list the moments in the flow where:

- money moves or is locked;
- something can't be undone (a signature, a transfer, a bridge);
- the person waits on something outside the app (a chain, a wallet, another person);
- the person can lose money by misreading a number.

For each, say what the app shows at that moment and which app from step 3 shows it best.

Done when every irreversible step in your flow has a named moment with an example from Moono.

## 6. Build, then check

Design or build the flow. Then run every principle's `checks` against the result, one by one, and fix what fails.

## Report

Give the person:

- the job sentence and flow type;
- a short table of the apps compared (steps, what's notable), each with its Moono link;
- the moments that matter, each with the screen that does it well (link);
- what you built, and each principle's checks with pass or fixed.
