# Build checklist: a grounded agent in Copilot Studio

A general checklist based on what I learned from the build.

## Before you build

- [ ] Pick one business domain
- [ ] Name an owner for the content
- [ ] Create one SharePoint library for that domain
- [ ] Add a small set of high-quality, approved documents
- [ ] Confirm the environment has Dataverse

## Build

- [ ] Create the agent in Copilot Studio
- [ ] Connect it only to the curated library
- [ ] Write instructions that set the scope and answer format

## Test

- [ ] Ask questions the documents can answer, and check the sources
- [ ] Ask questions outside the scope, and check that the agent says so
- [ ] Time the responses, tune the library and instructions, then time them again
- [ ] Test each channel separately: Copilot Studio, SharePoint and Teams
- [ ] Have real users try it before launch

## Run

- [ ] Review the library on a schedule
- [ ] Record what changed and why
- [ ] Reuse the pattern for the next domain, with its own library and agent
