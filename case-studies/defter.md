# Defter

## Personal knowledge management across devices

Defter is a personal note-taking application for writing, organizing, and revisiting information across desktop and mobile devices. It supports local editing when a connection is unavailable and synchronization when connectivity returns.

The project addresses a practical need: keeping notes, tasks, and supporting files together while making everyday writing comfortable on different screen sizes.

## My role

**Product requirements, user workflows, functional testing, and iterative feedback.**

I defined desired features and workflows, evaluated application behavior during everyday use, reported defects, and checked changes against expected behavior. My contribution focused on translating user needs into concrete requirements and guiding improvements through feedback and functional testing.

## Product capabilities

- Rich-text notes with headings, lists, tables, and task checkboxes.
- Folders, search, and quick navigation between notes.
- Images and document attachments with previews.
- Local editing and synchronization across devices.
- Task scheduling, recurring tasks, and reminder snoozing.
- Note history and local backup workflows.

## Examples of requirements and iteration

| User need | Product response | Functional check |
| --- | --- | --- |
| Reach formatting controls while writing on a phone | Formatting tools are directly available in a compact toolbar | Check visibility and access with the keyboard open |
| Change selected text without altering nearby content | Formatting behavior distinguishes a partial selection from a whole paragraph | Check the selected text, adjacent text, and paragraph structure |
| Bring structured material into notes | Support for pasted tables and lists | Check structure, spacing, and undo behavior after pasting |
| Read long titles on smaller screens | Titles wrap across lines | Check that titles remain readable and the editor remains usable |
| Keep writing during a connection interruption | Local edits are retained for later synchronization | Edit offline, reconnect, and compare the result on another device |

These examples show how specific observations became requirements and repeatable checks. They also illustrate the importance of preserving existing notes and familiar workflows when changing an interface.

## Quality approach

My functional testing and feedback complemented automated checks in the project. The project records include browser checks for editing, organization, offline behavior, and synchronization, alongside backend tests. Physical-device observations and automated browser results are treated as separate forms of evidence.

The outcome is a working application used for personal note-taking, with improvements driven by practical use. This case study does not claim measured productivity gains or universal device compatibility.

## Project technologies

React, TypeScript, FastAPI, PostgreSQL, IndexedDB, and Progressive Web App features. These describe the application's technology stack; my role is described above.

## What this demonstrates

Requirements analysis, attention to user workflows, functional testing, defect reporting, and iterative product improvement across desktop and mobile use.

## Availability

Defter's source repository is private. This case study is a public portfolio summary of the product and my contribution.

[GitHub profile](https://github.com/dogukanydrm) · [LinkedIn](https://www.linkedin.com/in/dogukanyldrm/)
