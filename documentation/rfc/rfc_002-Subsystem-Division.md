# Request For Comment

- Title: RFC 2: Subsystems, Standards & Delegates
- Author: Ethan Eggert, Ethan Hoofard, Bennett Reichart, Jackson Gordon, Max Emrich, Eric Niegel, Max Emrich
- Status: Draft
- Created: 12/07/2026
- Updated: 12/07/2026
- Comment Window: 7 days

## Summary

This RFC proposes the division of the spacecraft into subsystems and teams with clear boundaries, and gives each subsystem 1+ listed "delegate:" a steward whose design review responsibility is scoped to that subsystem, and who serves as a highly visible point of contact for it.

It also introduces the design review standards for Structures (not filled in yet), and creates a new static-site-generation tool that automatically compiles our GitHub (standards, boards, documentation, CAD parts, etc.) into a browseable knowledge base website, so anyone can find what they need without interacting with GitHub.

Finally, it introduces some organizational changes by adding a new Discord bot to make working with delegates easy and transparent, and creates "open hours" which are recurring drop-in times for co-working.

Together these changes fix issues for members not being able to find work, standards being hard to find, and workload drifting back onto a few people.

## Motivation & Problem Statement

Our transition to federated decentralization removed sub-team leads and replaced them with stewards, but the federated aspect is currently not visible enough to work. It's currently challenging for contributors to see where the boundaries between subsystems are, who to talk to, and what standards apply, so most of that work flows back to a few people who have been visible in the project.

- What is wrong right now?
    1. Members cannot find work, even though work exists. The FlatSat project board shows all of the work, but it can be overwhelming to look at and browse to find stuff to jump in on.
    2. People want a home subsystem. Well-defined subteams give people a single place to watch and a clear person to talk to, which currently doesn't exist, despite having members already gravitating towards specific subsystems.
    3. Documentation and standards are hard to find. Design guidelines, checklists, templates, ICDs, and more exist but are challenging to locate for many contributors since they are spread across multiple sources like Git, the Wiki, and Discord.
    4. The burden has recentralized on visible project members. Without visible delegates, design reviews, onboarding, and questions are all placed on previous team leadership and active project members.
    5. Stewards don't understand the tools well enough to actually steward. Curating the FlatSat project board, labelling issues, and performing design reviews requires fluency with GitHub and an understanding of the standards, which stewards haven't been trained with yet.
    6. Structures has no standards, and thus doesn't follow the design review process. Electrical has design guidelines, checklists, and more that are used during design review to be empirical and objective about reviews. Since this doesn't exist for Structures yet, it's impossible to judge work outside of vibes.

- Why do our existing standards not address this?

Our governance model determines how authority is distributed but not where the boundaries are or who to contact at each one. Our current standards are written for electrical and firmware engineering work and live in the GitHub, but it's hard to navigate for MechE or new students who don't have that familiarity. Finally, nothing in our current process makes the work a steward is doing visible.

- What happens if we don't do anything / this RFC doesn't pass?
    - Member churn will continue as they can't find work, which is the same problem that caused us to move away from leadership.
    - Former team leads remain the "de facto" leadership, creating burnout and fostering a single-point-of-failure that our governance is supposed to prevent.
    - Structures hardware could reach manufacturing and integration without structured design reviews

## Proposed Solution

1. **Subsystem Map**: We divide the spacecraft and program into subsystems, along with a subsystem info document and any relevant interface control documents (ICD). Membership to a subsystem is not exclusive, meaning contributors can work on anything and float around the project freely. Additionally, the knowledge base (defined below) will generate a visual graph of how subsystems interact.
2. **Subsystem Delegates:** Each subsystem has one or more delegates. There are no limits on how many delegates a subsystem can have, and one person can be a delegate for more than one subsystem. A delegate is simply a steward whose responsibilities are scoped to a single subsystem. Delegates will be visible on GitHub and Discord.
3. **Generated Knowledge Base:** A new build tool will take the latest information in GitHub (hardware, software, documentation, standards, CAD parts, etc.) and compile and render it into a central knowledge base site that's easy to browse and link to.
4. **Subsystem Home Page:** Each subsystem gets a landing page on the new knowledge base site, generated from the available documentation, showing the delegates, scope, info, design reviews, issues, and more.
5. **Standards Registry:** Each standard will use a header with information about it, which gets compiled into the knowledge base, making it easy for contributors and reviewers to sort through standards, making it transparent what's required during design.
6. **Structures Standards:** Creating structures standards used during design & review.
7. **Steward Tooling Guide:** A short guide and workshop that shows how stewards can use the tools to curate work, guide members, and execute design reviews.
8. **Discord Bot for Delegates:** A new Discord bot will automatically read GitHub to identify current delegates, and will post a sticky message in each subsystem chat that has contact information for delegates, basic subsystem info, and good first issues.
9. **Steward Open Hours:** Optional drop-in co-working hours that members can attend. These are similar to TA office hours, but more informal. Anyone can come in and work or do design reviews. These will be posted as recurring events in Discord.

## Detailed Specification

### Subsystem Map

| Subsystem | Scope | Current GitHub Path |
| --------------- | --------------- | --------------- |
| Systems Engineering | Requirements, budgets, ICD, UNP / CDS compliance, integration, testing | `documentation/` |
| Structures & Mechanical | Chassis, rails, plates, battery sled, deployables, fasteners, FEA, environmental testing | `structures/` (new) |
| Electrical Power System (EPS) | Solar panels, MPPT, battery packs, charging, power distribution / protection | `eps/` |
| On-Board Computer (OBC) | OBC hardware, command & control, telemetry, messaging standards | `obc/` |
| Flight Software | Firmware libraries (e.g., `osusat/core`), scheduling, HAL integration, CI, Zephyr/FreeRTOS, user-space payload software | `*/*/firmware` |
| Payload | Payload hardware, imaging pipeline, camera hardware | `payload/` |
| ADCS | Magnetorquers, sensors, control algorithms | `adcs/` |
| Comms & Ground | UHF radio board, antennas, licensing, ground station | `comms/` |
| Backplane & Integration | Backplane PCB, connector standards, harnessing, FlatSat | `backplane/` |


**NOTE:** any work that goes between these subsystem boundaries (e.g., backplane <-> other subsystems) must be covered by an ICD

### Delegates

A delegate is simply a steward who serves as a point of contact for a subsystem.

#### Delegate Roles

| Does   | Doesn't    |
|--------------- | --------------- |
| Objectively review work against the standards   | Assign tasks, set deadlines, decide how a problem is solved definitively   |
| Act as a point of contact   | Have authority over other subsystems   |
| Use the tools to curate their subsystem's issues   | Take on administrative, reporting, or onboarding duties   |
| Step down at any time   | Hold the role exclusively or forever   |

#### How to Become a Delegate

Open a GitHub PR (reach out for help if you don't know how to do this!) adding your GitHub and Discord username to `governance/subsystems.yml`. If there are no objections, that person becomes a delegate.

#### Proposed Automation

`governance/subsystems.yml` could look like:

```yml
eps:
  name: Electrical Power System
  description: Power stuff
  delegates_github: [github-handle-1, github-handle-2]
  delegates_discord: [discord-name-1, discord-name-2]
  github_team: OSUSat/eps-delegates
  discord_role: <role id>
  label: "subsystem: eps"
```

Then, a CI pipeline would generate `.github/CODEOWNERS`, allowing PRs to automatically request delegates as reviewers on PRs. CI would also regenerate the knowledge base after merging with the new delegates.

### Subsystem Home Pages

Each subsystem home page would have:

- Information from the subsystem info document
- Delegates
- Hardware and CAD renders
- Relevant ICDs
- Open issues & design reviews

### Delegates Discord Bot

A new discord bot would automatically read `governance/subsystems.yml` and generate a card per subsystem that has:

- The name of the subsystem
- Basic description
- Delegates (@ on discord)
- Home page
- Good first issues

This card could either:

- Be pinned to the Discord channel and edited
- After inactivity in the channel (e.g., 6hrs), post it at the bottom so it's visible to anyone who clicks on it

### Open Hours

Any steward can create a recurring Discord calendar event that notes when and where their open hours are. Anyone can go to open hours, and hosts can do design reviews, work together, discuss things, etc.

### Standards Registry

Every standard / document in `documentation/` and every document in `*/documentation/` (subsystem documentation) will get a new standardized header at the top that's used by the knowledge base to catalog and sort information:

```yml
---
title: Schematic & Layout Design Guidelines
type: design-guideline   # standard | design-guideline | checklist | template | icd | atp | trade-study | process | rfc
subsystems: [eps, obc, payload, adcs, comms, backplane]
status: active           # draft | active | superseded
authors: [github-handle-1]
updated: 2026-12-07
---
```

Then, the registry page in the knowledge base will have 1. a catalog page, making it easy to sort and search for standards, 2. a page per document that's generated from the markdown in an easy-to-read format.

### Structures Standards

Empty for now!!

### Generated Knowledge Base

The GitHub is the source for the tool to generate content from.

#### How it Works

```mermaid
flowchart LR
    subgraph repo["GitHub repo"]
        docs["Markdown"]
        subs["governance/subsystems.yml"]
        kicad["KiCad schematics + boards"]
        step["STEP CAD files"]
        issues["GitHub issues + project"]
    end

    pre["Pre-build step<br/>- renders KiCad and STEP<br/>- reads document headers<br/>- builds subsystem pages<br/>- generates CODEOWNERS"]
    ssg["Static site generator"]
    kb["Knowledge base<br/>GitHub Pages"]

    docs --> pre
    subs --> pre
    kicad --> pre
    step --> pre
    issues --> pre
    pre --> ssg --> kb
```

#### Produced artifacts


|  Input  | Output    |
|--------------- | --------------- |
| Markdown documents / standards   |  Clean, easy to read, searchable pages  |
| Document headers   |  Standards registry & browseable lists  |
| `governance/subsystems.yml`   | Delegates on the subsystem pages   |
| KiCad Schematics   | PDF / SVG schematics   |
| KiCad Boards   | 3D renders, BOM   |
| Step files   | 3D renders   |
| Firmware source | Doxygen   |
| GitHub issues | Good first issues on the subsystem pages   |


#### Implementation

1. A bespoke pre-build step generates most of the artifacts above
2. An existing SSG tool or documentation tool (or even a bespoke tool if nothing fits our needs) will generate the actual knowledge base
3. The website is published to GitHub pages

### Steward Tooling Guide

- A simple written guide accompanied by a meeting, onboarding stewards and showing them how to use the tools to execute design reviews, curate work, etc.

### Rollout

0. Write structures standards (it will go in this RFC)
1. Comment window closes, modifications made
2. Refine the initial subsystem map, create Discord channels, create `governance/subsystems.yml`
3. Update existing standards with metadata header
4. Write the pre-build step for the knowledge base
5. Implement the knowledge base SSG step
6. Write the Delegates Discord bot
7. Migrate the Wiki

## Drawbacks & Tradeoffs

- Answer the following questions:
    - Does it increase friction for contributors?
        - It could. With defined subsystems and channels for those subsystems, it poses the risk of siloing and could add some cognitive load for contributors when looking for work.
    - Does it require increased overhead, responsibility, or power for stewards?
        - No, not during the every-day. There is no new power or overhead for stewards, but at the start, someone has to write the knowledge base and Discord bot.
    - Why are the benefits worth the drawbacks?
        - Currently, members are churning and having a hard time finding work. The burden has gone back to the former team leads, bottlenecking both contributors (since they wait for "leads" to help or review their work) and those individuals. These simple changes elevate the rest of the stewards, helping them understand their role and opening a clear path for contributors to talk to more people in the team.

## Alternatives Considered

- **Reintroducing Subteam Leads:** This would give each subsystem an owner quickly, but it brings back the burden, lossy communication style, and creativity-killing problems that we sought to get rid of with our new governance system.
- **Keep it the same but write more Structures standards:** This might fix some of the issues on the structures side, but the problems still persist throughout the project.

## Open Questions

1. What do you think of the subsystem map / division? Should we add, remove, or modify any of the teams?
2. Is the proposed method for adding delegates the right way?
3. Which SSG tool should we use?
4. What tool are we currently using to manage and store CAD files? Should we consider switching to Git LFS (large file storage) to integrate directly into our knowledge base and management tooling?
5. What should be in the structures standards?
6. Where should the Discord bot be deployed?
