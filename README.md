# ATL Field Notes

A working prototype for the ATL weekly workflow. Capture meeting notes as they happen, then turn a week into blogs, a digest, and ISC activity entries. Prototyped on cloud, intended to be rebuilt in Bob or watsonx.

## What it does

An Account Technical Leader turns a steady stream of meetings across many accounts and brands into weekly deliverables. The insight is valuable. The manual assembly is not. This app is the capture and handoff layer that makes the weekly rhythm fast.

- **Capture** meeting notes by typing, dictating, or pasting a transcript. A quick paste mode drops a transcript in with one tap.
- **Organize** every note by account and date, with searchable account memory and a scratch pad for loose thoughts.
- **Tech Activities** keeps ISC ready records by type, such as Architecture, Demo, Client Briefing, Client Technical Strategy, Workshop, and Partner Enablement.
- **Generate** bundles the week with a ready prompt for your assistant, then you paste the result back into Saved outputs.

## The weekly rhythm

1. **Monday through Thursday.** Capture each meeting as it happens. Raw is fine. Mark anything internal as private.
2. **Friday.** On the Generate tab, tap **Copy for blog** or **Copy for digest**, paste into your assistant, then keep the finished text under Saved outputs.

## Blog and digest

- **Blog.** Outward facing account updates. Leaves private notes out.
- **Digest.** A synthesis of the week into key takeaways, recommendations, and a consolidated action list. For account planning. Includes private notes, since those are exactly the insights that shape how you work the account.

## Privacy

All notes are stored locally in your browser using localStorage. Nothing is uploaded or sent to any server by the app, and there is no account or login. When you choose to paste a summary into your assistant, normal company AI use and data handling guidance applies. This hosted copy is a generic prototype with sample data only. Please do not enter real customer or account data.

## Run it

- **Live.** Open the GitHub Pages link for this repo.
- **Local.** Download the files and open index.html in a modern browser. It also works offline after the first load and can be added to a phone home screen.

## Status

This is a prototype and proof of concept. It validates the workflow and the house style logic, with the intention of rebuilding the automation in Bob or watsonx. The manual paste into the assistant is the seam that automation would remove.

## Built by

Jetta Jones, Account Technical Leadership\Field CTO.

