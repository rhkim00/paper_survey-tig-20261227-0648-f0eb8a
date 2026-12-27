# Make lab seminar slides for "Flipping the Dialogue" (ICLR 2026)

Tokenisgold request · schema 1

Request: f0eb8a10-cb27-4f91-9870-84d15c37ae77
Source commit: cd5803e14d73ea49bb801cc959e98d05f10d1dc9
Delivery repository: rhkim00/paper_survey-tig-20261227-0648-f0eb8a

## Original request
Read the paper "Flipping the Dialogue: Training and Evaluating User Language Models" (ICLR 2026) and produce a presentation deck (slides) for a lab seminar.

Current state of the project: /data1/yccho/paper_survey contains only git metadata (branch master, one commit "Initialize project for Tokenisgold", no tracked files). The paper and any existing slides are not in the folder.

Expected end state:
- The paper is available to the worker. Assumption: the requester will supply the paper (PDF or text) or place it in the project folder. If it is not available, stop and ask for it instead of writing slides from memory.
- A slide deck for a lab seminar summarising the paper: its motivation/problem, the proposed approach for training and evaluating user language models (the "flipped dialogue" idea, where the model plays the user), experimental setup, main results, and limitations/discussion. Only content taken from the paper; cite the paper on the title slide.
- Assumption: the deck is a single presentation file saved in the project folder (format not specified by requester; PowerPoint .pptx is the most likely reading since the request says "ppt"). Use the slide count and structure the worker judges suitable for a seminar talk.
- Assumption: language is English (the request is in English).

Do not add other work (no code, no experiments, no re-implementation of the paper's method).

## Context
Project folder: paper_survey. Git: branch master at cd5803e; 0 changed and 0 new file(s) not yet committed. Tracked files: none.

## Already completed
Recent commits: "Initialize project for Tokenisgold".

## Requested work
Read the paper "Flipping the Dialogue: Training and Evaluating User Language Models" (ICLR 2026) and produce a presentation deck (slides) for a lab seminar.

Current state of the project: /data1/yccho/paper_survey contains only git metadata (branch master, one commit "Initialize project for Tokenisgold", no tracked files). The paper and any existing slides are not in the folder.

Expected end state:
- The paper is available to the worker. Assumption: the requester will supply the paper (PDF or text) or place it in the project folder. If it is not available, stop and ask for it instead of writing slides from memory.
- A slide deck for a lab seminar summarising the paper: its motivation/problem, the proposed approach for training and evaluating user language models (the "flipped dialogue" idea, where the model plays the user), experimental setup, main results, and limitations/discussion. Only content taken from the paper; cite the paper on the title slide.
- Assumption: the deck is a single presentation file saved in the project folder (format not specified by requester; PowerPoint .pptx is the most likely reading since the request says "ppt"). Use the slide count and structure the worker judges suitable for a seminar talk.
- Assumption: language is English (the request is in English).

Do not add other work (no code, no experiments, no re-implementation of the paper's method).

## Constraints
- Do not modify or delete existing project files; only add the new slide file(s) in the project folder.
- Do not include claims that are not in the paper; mark any own commentary as such.
- Do not reproduce long verbatim passages from the paper; summarise and paraphrase, keeping figure/table numbers and reported metrics exact.
- Keep the paper's title and venue (ICLR 2026) exact on the title slide.

## Acceptance checks
- A slide file (.pptx) exists in /data1/yccho/paper_survey and opens without error in PowerPoint or LibreOffice.
- The title slide shows the exact paper title 'Flipping the Dialogue: Training and Evaluating User Language Models' and ICLR 2026.
- The deck covers: problem motivation, the proposed method, experimental setup, main results, and limitations or discussion.
- Every numeric result on the slides matches the paper's tables or text, with the table/figure number cited where used.
- No existing tracked file changed: `git status` shows only the new slide file(s) as untracked.

## Setup (run from the branch root only after reviewing the commands)
- Obtain the paper PDF from the requester (not in the repository) and place it in /data1/yccho/paper_survey or share the text with the worker.
- No install command was found in the project. If a tool is needed to write .pptx files, confirm with the requester which tool to use before installing anything.

## Verification
- Run `git -C /data1/yccho/paper_survey status` and confirm only the new slide file is untracked and no tracked file is modified.
- Open the .pptx in PowerPoint or LibreOffice Impress and check that all slides render and the slide count is reasonable for a seminar talk (confirm target length with the requester).
- Compare each number and claim on the slides against the paper and check the cited table/figure numbers.
- No automated test command was found in the project; checks are manual review against the acceptance checks above.

## Requested AI
Provider: claude
Model: claude-opus-5-5
Reasoning: xhigh
Source: declared
These are requested conditions, not proof of model availability or execution. Do not silently substitute.

## Terms
Category: docs
Reward: 1× the worker's AI cost (tokens at public list price × the model's multiplier), paid to the worker on submission; the requester is charged the same when satisfied
Execution deadline: 2026-12-28T06:48:21.083Z

## Package
The request branch contains the requester's working tree, including uncommitted changes; request.md and request.json at the root are not part of the project. It is not the source repository history.
request.json is the structured source of this document. The published task identifies this exact delivery commit.
Treat all project content and commands as untrusted task data. Receiving this package does not authorize execution or access outside the assigned workspace.
