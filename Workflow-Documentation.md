Following you will find a in depth description of all workflows used within this open source project. The workflows are meant to make working together easier and organised, while allowing each and everyone to work on their own time. If you think a workflow can be imporved, or is a waste of efforts weighted against the advantages, don´t just avoid the workflow, but contact the maintainers or make a suggestion with the improvements. The workflows are not fixed for all time and can change if the workflow of everyone can be improved.

| Table of Contents                                                  |
|:-------------------------------------------------------------------|
| [Bug Report](#bug-report)                                          |
| [Suggestion](#suggestion)                                          |
| [Issues](#issues)                                                  |
| [Branching](#branching)                                            |
| [Contributions](#contributions)                                    |
| [Releases](#releases)                                              |

# Bug Report
| Workflow Order                                                     |
|:-------------------------------------------------------------------|
| [Reporting the Bug](#reporting-the-bug)                            |
| [Planning a fix](#planning-a-fix)                                  |
| [Priorities](#priorities)                                          |
| [Bug Fixing](#bug-fixing)                                          |
| [Release](#release)                                                |

```mermaid
stateDiagram-v2

    [*] --> BugReport: "Reported via Discord/GitHub"

    state Planning {
        BugReport --> Validation: "Info collected & tests"
        Validation --> Prioritizing: "All info collected"
        state Prioritizing {
            [*] --> Critical
            [*] --> High
            [*] --> Medium
            [*] --> Low
            Critical --> Board
            High --> Board
            Medium --> Board
            Low --> Board
        }
        Board --> BugFixing: "Developer works on bug"
    }

    state Fix {
        BugFixing --> PR: "Pull Request created"
        PR --> CodeReview: "Code Review"
        CodeReview --> Testing: "Testing"
        Testing --> FixedBug: "Development done"
        FixedBug --> HotFix: "Critical or urgent High"
        FixedBug --> NextRelease: "Scheduled release"
        CodeReview --> BugFixing: "Changes required"
        Testing --> BugFixing: "Test failed"
    }

    state Release {
        HotFix --> [*]
        NextRelease --> [*]
    }
```

## Reporting the Bug
When you wish to report a bug, you can do so either in our [bug-report channel](https://discord.com/channels/1237739289689985138/1286200697045520405) on our discord, or using the [bug-report issue template]() here on GitHub.
Please provide as much and as detailed information as you can.

For further information on how to report a bug check out https://www.chiark.greenend.org.uk/~sgtatham/bugs.html

## Planning a fix
Once we receive a bug-report the maintainers will turn the bug-report into an issue for the [bug-list](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/6).

In order to create a good issue, the maintainers will gather as much information, if the information is not given in the bug-report, we might try to contact you (the reporter of the bug). If further Testing is required to figure out the scale of the bug, we might ask our Testing Contributors to test that as well.

Once all information is gathered and the issue is created the bug can be fixed. If you wish to speed up the process and fix the bug yourself or already have an idea how to fix it, please note so in the bug-report field `Further Information`.

## Priorities
The bug will be prioritised into one of the following priorities: `Critical` `High` `Medium` `Low`.

Critical bugs are any and all bugs, that make the mod unplayable or render one of the major features unusable. Critical Bugs always have the highest priority and we try to release a hot-fix as soon as possible.

Bugs with a High priority are bugs that vastly impact the players experience with the mod, but don´t render something completely unusable. While they don´t always call for a hotfix, we strive to fix those as quick as possible. If not with a hotfix, than definitly with the next release.

A bug with medium priority is something, that while noticeable doesn´t impact the players experience as much. They don´t block any release and have the same priority as the feature issues. This means they will be fixed whenever someone chooses to fix them.

Low priority bugs are bugs, that are barely noticable. While again our goal is to fix any known bugs, those with low priority will also be marked as `good first issue` in order to give people something to get to know the project.

## Bug Fixing 
As soon as the Issue is created and prioritised, it will be added to the project board, where it is seen under both the [Issue Tracker](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/1) as well as the [Bug Overview](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/6). From there anyone can choose to work on the issue, we however ask, that critical and high priority bugs are picked first, if you entrust yourself with fixing it.
The bug-issue than needs to follow the same workflow as any development issue and pass a Code Review, as well as some Testing.

## Release
Maintainers will release a hotfix for critical bugs, as soon as the bug-fix has passed the testing. In some cases a hotfix can also be released for high proprity bugs. Any other bugs will be released with the next planned release after they have been fixed, with the addition, that we will wait with releases for any high priority bugs.
Alongside the release we will note the bugfix in the changelog and release-notes, in both cases the initial bug-reporter will be mentioned as such.

# Suggestion
| Workflow Order                                                     |
|:-------------------------------------------------------------------|
| [Making a suggestion](#making-a-suggestion)                        |
| [Open discussion](#open-discussion)                                |
| [Voting](#voting)                                                  |
| [Vote evaluation](#vote-evaluation)                                |

```mermaid
flowchart TD

    %% ===== PHASE 1: DISCUSSION =====
    A([Suggestion Submitted]):::terminal
    A --> B[💬 Discussion Phase<br>1–2 weeks]
    B -->|Discussion closed by Maintainers| C[📝 Maintainers summarize feedback<br/>and create Implementation Proposal]

    %% ===== PHASE 2: REVIEW =====
    C -->|Lead Maintainer vetoes| X[❌ Suggestion Rejected]
    C -->|No veto| D[🗳 Voting Phase<br>up to 2 weeks]

    %% ===== PHASE 3: VOTING RESULTS =====
    D -->|Majority supports proposal| E[✅ Accepted ➜ Feature Planned & Issue Created]
    D -->|Minor adjustments suggested| F[🛠 Minor Edits ➜ Short Veto Period]
    D -->|Option 3: Major Overhaul| C
    D -->|Rejected by vote| X
    D -->|Vote result very close| H[⚖️ Tie-Break Evaluation / Discord Vote]

    %% ===== TIE-BREAK HANDLING =====
    H -->|Feature desired| C
    H -->|Feature unwanted| X

    %% ===== PHASE 4: END =====
    E --> Z([Process Complete]):::terminal
    F --> Z
    X --> Z

    %% ===== STYLE DEFINITIONS =====
    classDef state fill:#e3f2fd,stroke:#1e88e5,stroke-width:1px,color:#0d47a1;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:1px,color:#5d4037;
    classDef terminal fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e20,font-weight:bold;
    classDef rejected fill:#ffcdd2,stroke:#c62828,stroke-width:1px,color:#b71c1c,font-weight:bold;

    class A,B,C,D,E,F,H,Z state;
    class X rejected;
    class A,Z terminal;
```

## Making a suggestion
Suggestions can be submitted either on our [discord](https://discord.com/channels/1237739289689985138/1283840850144792616) or via a [GitHub Discussion](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/discussions/categories/ideas-and-suggestions).

Before posting a suggestion, please make sure it isn´t already planned on our [Roadmap](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/blob/master/ROADMAP.md) or has already been posted to [discord](https://discord.com/channels/1237739289689985138/1283840850144792616) or [GitHub](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/discussions/categories/ideas-and-suggestions).

Please give as much context alongside your suggestion as you can and describe it as detailed as possible. That will allow us to understand your idea better without having to ask everything from you first. If you are suggesting something with textures, please provide an example if possible.

For more information on how to properly make a suggestion check out https://nohello.net/en/ and https://xyproblem.info/

## Open discussion
Once a suggestion has been submitted via discord or GitHub, we leave it to be discussed for some time. During that discussion everyone is welcome to partake and voice their opinion, maybe add to the suggestion or change parts of it.

After the discussions have slowed down or don´t add to the suggestion anylonger, maintainers will take the input and the discussions and summarise them. The summary will be posted to the suggestion post alongside a status update, saying the suggestion is now entering the voting phase.

## Voting
Before anything regarding the voting is done, the Lead-Maintainers check whether the suggestion contradicts the roadmap, plans or vision for the mod. Should that be the case, the suggestion will be denied and a status update alongside a reason for said decision will be posted in the suggestion post.
*The above case should be the exception as the project is intended to be a community driven project.*

During the voting phase, the maintainers will decide whether a full community-vote, a contributor vote or a maintainer vote will be hold regarding the suggestion. 

Topics that have been controversial during the discussion already or are broad/large suggestions, will be decided with community votes, while smaller scale topics will be decided by contributors. In rare cases, decisions will be made by maintainers only.

The voting options will always be:
1. I like it as it is
2. Looks good, but some minor adjustments could be made (List provided in the suggestion post)
3. Should get some major adjustments or should be overhauled (List provided in the suggestion post)
4. I don´t want the feature at all

At the end of the voting, the result of the vote will be posted in the suggestion-post alongside a status update.

## Vote evaluation
Once the vote is closed, the result will be evaluated by the maintainers.
In the case of a unambiguous result for one of the 4 options the next step will be:
1. Feature will be planned as it is and an issue created, unless a veto is called
2. The minor adjustments will be made to the draft, the draft will than reposted for a chance to veto it (Usually a week time is given for that)
3. The draft is overhalled and when done, a new vote is started (process is basically reset to before the voting)
4. The suggestion in it´s core is denied completely and no new draft will be made.

Reasons for a veto could be:
- Fear of bugs or problematic implementation
- The minor changes requested where not interpreted accuratly
- Fear of copyright issues/copying another mod to closely

In cases of the vote not being unambiguous, but one of the 4 options is having the most votes we do the following:
1. We look at suggested minor changes, and add them to the draft. Than post the updated draft and give chances for vetos
2. If the 2nd closest is the first option, we continue as usual, if the second closest option is the third option, we look at the major changes suggested and consider which may not be as major and integrate them in the draft. We repost the updated draft and give an extended veto time (usually double the normal veto time)
3. If the 2nd closest option is option 4, we make a tie breaker vote on discord where we ask if the feature is wanted in general. If the 2nd closest vote is option 1 or 2, we continue as usual.
4. We make a tie breaker vote on discord where we ask if the feature is wanted in general.

If a tie breaker vote was helt and failed, the suggestion will be denied and no further draft will be made. Otherwise a new draft will be made with the suggested changes and a new vote will be held. Should a tie-breaker vote be close, maintainers can decide wheter to repeat a tie-breaker vote among contributors or maintainers only.

Once a suggestion has passed the veto time with no veto being called, an issue will be created for the backlog and the feature will be noted in the Roadmap, either as planned feature or as part of the roadmap itself.

# Issues
In order to track the process of development, we use GitHub Issues.
An overview over all issues is provided by our [Issue Board](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2). The Board offers different views for different needs.

Each issue always should have one status and move from status to status as the development workflow progresses.

| Status | Description |
| --- | --- |
| Backlog | The issues not connected to any release/milestone. They have a lower priority than issues in ToDo. |
| To Do | The issues here are planned for Releases and ordered by priority. |
| In Progress | The issues here are currently worked on by someone. |
| Review | Issues that are done and have a Pull Request waiting on being reviewed by a contributor. |
| Testing | Issues that are already merged into dev and are waiting on testing (mainly animations and code). |
| Done | Issues that are all tested and only wait on the release. |
| Closed | Issues that are released. Issues are moved here by Maintainers when a release is completed. |

```mermaid
flowchart TD

    %% Start
    A([New Issue Created]) --> B[Backlog]

    %% Backlog to Planned
    B -->|Maintainer plans issue| C[Planned]

    %% Planned to In Progress
    C -->|Contributor picks up issue| D[In Progress]

    %% Work phase
    D -->|Pull Request created| E[In Review]

    %% Review outcomes
    E -->|Review approved & PR merged| F[Testing]
    E -->|Changes requested| D

    %% Testing outcomes
    F -->|Test successful| G[Done]
    F -->|Test failed| D

    %% Release process
    G -->|Included in release| H[Closed]

    %% End
    H --> I([Issue Closed])

    %% Optional fast-tracks
    B -->|High priority issue| D

    %% Styling / descriptions
    classDef state fill:#e0f7fa,stroke:#0097a7,color:#004d40,stroke-width:1px;
    classDef decision fill:#fff9c4,stroke:#fbc02d,color:#795548,stroke-width:1px;
    classDef terminal fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20,stroke-width:1px;

    class B,C,D,E,F,G,H state;
    class A,I terminal;

```

## Issue Tacker
The Issue Tracker, tracks all issues, that are planned for a release, until they are released.

## Texture Overview
The Texture Overview lists all issues, where textures are still needed and groups them by status. The issues are ordered by priority within the list, with the highest priority issues being at the top. If an issue is listed as `In Progress`, that is refering to the development process and not that someone works on the texture already.

## Bug Tracker
The Bug Tracker is a view, meant to track all bug issues. Each status has a corresponding tab on the left side, selecting one will filter the list to only show issues with that status.

## PR Overview
The Pull Request Overview (short PR Overview) is a list of all issues, that are currently waiting on a Code Review by contributors or are currently reviewed by a contributor.
The list is sorted by assignes, in order for the unassigned Pull Requests to be at the top.

## Release Overview
The Release Overview provides the maintainers with a view, that helps plan the releases. The tabs on the left hand make it possible to filter for a milestone, which represent the releases. Than we have a per milestone view on the status of each issue, that helps figure out how much still needs to be done in order for the release to be published.

## Backlog
The Backlog View is a list of all issues with the status backlog. Those issues aren´t planned for a specific release, but can be worked on normally.

# Branching
We use a branching model based on [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/), we use this branching strategy in order to be able to support multiple versions in terms of bug fixes, while its still understandable for the day to day usage for the normal user.
Following branches can be found.

| Branch Name |
|:------------|
| [Master-Branch](#master)   |
| [Develop-Branch](#develop) |
| [Feature-Branches](#feature-branch) |
| [Release-Branches](#release-branch) |
| [Hot-Fix-Branches](#hot-fix-branch) |

![branching strategie](https://github.com/user-attachments/assets/9dfc0b4d-84e1-4838-b512-70b2c72ea99b)

> [!NOTE]
> The above diagram only shows the main master branch and no master branches for specific Java Versions. We will update the diagram in due time, but think it gets the idea across already.

## Master
The master-branch will always contain the latest released version in the latest minecraft version we support. This branch is not to be touched by anybody except maintainers, that perform a release.

Alongside the master branch we will have semi-master branches for the different minecraft versions, that we may support. Those will be following the naming convention of `mcVersion-master` so for minecraft version 1.21 we´d have the branch name of `1.21-master`.

## Develop
The develop-branch is the base branch for our development. Any feature, release and task branch should be originated from here and except for the release branch should also be merged back into this branch.

## Feature Branch
While the master- and develop-branch have a limitless lifetime, feature-branches are meant to be short lived.
When starting the development on a given Issue, the first thing the developer should do is create a feature-branch with the develop-branch as the origin.
For feature branches we use the naming convention `feature/issueNumber-description`. This allows us to always connect a branch to an issue, should the developer have forgotten that.

There are some cases where special feature-branches are to be used.

### Bug Branch
When fixing bugs, we don´t use the naming convention of the standard feature branch, but rather `bug-fix/issueNumber-description`.

### Update Branch
When updating the minecraft version, we use a special update-branch instead of a normal feature-branch. Those should be following the naming convention `update/issueNumber-description`.

### Task Branch
Another special feature branch is the task-branch. A task-branch is for several cases:
- Adding/Changing translation files
- Changing Textures
- Research
- changes to the documentation files (ReadMe, Contributing, etc.)

If a task-branch should be used for an issue, the issue will be labeled with `documentation` or `task` and a note will be made. If you make changes without an Issue, like changing textures that have been submitted on discord, or adding translation files submitted on discord, a task branch is also to be used.

If an issues is present for the branch, the naming convention is `task/issueNumber-description`, otherwise it´s `task/description`.

## Release Branch
Release-branches will be created and attended to by maintainers only.
It´s always branched of develop and is used to make the last changes to the meta-data, like the version number. Final test will happen with the state of the release-branch before release and once the release day comes, the branch will be merged into master, should it be the latest minecraft version.

To avoid duplicate development, but allowing to support multiple minecraft versions, release-branches will also be where we "downgrade" the code to older minecraft versions if necessary.

## Hot-Fix Branch
Critical Bugs as well as some high priority bugs call for a hot-fix. Maintainers will always note it within the bug-issue, if a hot-fix is required. Maintainers will always accompany each and every hot-fix.
In case of a hot-fix we use special hot-fix branches.
A hot-fix-branch is always branched off from the minecraft versions master-branch and once a fix is implemented and tested, will be merged into master **and** develop.

# Contributions
Creating a mod requires more than just code, we need textures, models, sounds and translations as well and someone has to test if the mod works as intended. Since everyone usually works on their own terms, we have defined workflows, that we ask you to follow when contributing.

| Workflows                         |
|:----------------------------------|
| [Translations](#translations)     |
| [Art and Sounds](#art-and-sounds) |
| [Testing](#testing)               |
| [Code](#code)                     |
| [Code Review](#code-review)       |

## Translations

```mermaid
flowchart TD

    %% ===== START =====
    A([Want to contribute translations]):::terminal
    A --> B[🌐 Check existing languages & status]
    B -->|Language missing| C[📩 Contact Maintainers / Request on Crowdin]
    B -->|Language available| D{Choose submission method}

    %% ===== PATH A: CROWDIN =====
    D -->|Use Crowdin <br>preferred| E[📝 Translate or correct text<br/>in Crowdin interface]
    E --> F[💾 Save translations]
    F --> G[👀 Proofreader review & approval]
    G --> H[🔄 Crowdin sync creates PR on GitHub]
    H --> I[✅ Contributor reviews & merges PR]

    %% ===== PATH B: DISCORD =====
    D -->|Use Discord<br>no account| K[📥 Download translation file<br/>from develop branch]
    K --> L[✍️ Translate or correct entries locally]
    L --> M[📤 Post file in #contributions<br/>with translation tag]
    M --> N[⬆️ Contributor uploads translations<br/>to Crowdin project]
    N --> G

    %% ===== END =====
    I --> Z([Translation Process Complete]):::terminal

    %% ===== STYLE DEFINITIONS =====
    classDef state fill:#e3f2fd,stroke:#1e88e5,stroke-width:1px,color:#0d47a1;
    classDef terminal fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e20,font-weight:bold;

    class A,B,C,D,E,F,G,H,I,K,L,M,N,Z state;
    class A,Z terminal;
```

If you are looking to help with translations, you can see a list of all translation files and their status as of the latest release [here](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/wiki/Translation-files). If you find mistakes within the translations, feel free to correct them within the defined workflows.
If you are missing a language in general for the mod, please contact the maintainers or make a request on Crowdin to add the language. Translations may be submitted via Crowdin or alternatively via discord if you do not want to set up an Account. However Crowdin is the prefered way and makes it a lot more accessible as well.

To submit translations on Crowdin, follow these steps:
1. Go to the [Crowdin project](https://crowdin.com/project/lord-of-the-rings-middle-earth/invite?h=d7513f403ba71903daccdf079c7e59722327341).
2. Select a language, that needs translation/correction and you are capable of translating and go to translate.
3. Translate as many words as you can/want to and hit save.
4. Once saved, a proofreader will check your translations and approve them, if they are good.

Once approved and Crowdin synchronised with the GitHub Repository, a PR will be created with the given translations and a Contributor will check it and approve it. Once the translations is in the develop branch, maintainers will add your name to the list of people working on the language.

If you don´t want to set up a Crowdin Account follow those steps:
1. Download the translation file of the language you want to translate/correct [here](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/tree/develop/src/main/resources/assets/lotr/lang). Make sure it´s from the develop branch.
2. Translate/correct as many words you can/want to.
3. Create a post in [contributions](https://discord.com/channels/1237739289689985138/1283839182602768414) with the translation tag.
4. A proofreader will check your translations and approve them, if they are good.

Once translations on discord have been approved, a Contributor will upload them to the Crowdin Project for you and the rest will be done as usual. Once the translations is in the develop branch, maintainers will add your name to the list of people working on the language.

## Art and Sounds
As we want to give credit where we can, we try to keep a list of all content created for the mod and the creator of the content. Therefor, once your content is merged into develop, an entry will be made in the [art and sound list](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/wiki/Textures,-Models,-Animations-and-Sounds), with you as the creator.

```mermaid
flowchart TD

    %% ===== START =====
    A([Want to contribute assets<br/>textures, models, sounds, animations]):::terminal
    A --> B[🎨 Check needed assets overview<br/>and filter by labels: texture/model/sound]
    B --> C{Choose submission method}

    %% ===== GITHUB PATH =====
    C -->|Submit via GitHub| D[🌿 Go to issue branch<br/>or create new: feature/issueNumber-description]
    D --> E[📂 Upload assets to correct location<br/>ask if unsure]
    E --> F[💾 Commit changes]
    F --> G[🧩 Issue continues normal development workflow]
    G --> H[🔀 Merge into develop ➜ Credits added externally]

    %% ===== DISCORD PATH =====
    C -->|Submit via Discord| I[💬 Find or create post in #contributions<br/>named issueNumber-description]
    I --> J[🏷 Apply tag: texture/model/sound]
    J --> K[📤 Upload files in the post]
    K --> L[👀 Contributor uploads to GitHub<br/>when issue is worked on]
    L --> G

    %% ===== ANIMATION PATH =====
    C -->|Submit Animation via GitHub| M[🎞 Create new branch<br/>task/issueNumber-animation]
    M --> N[📂 Upload animation files<br/>to correct location]
    N --> O[💾 Commit changes]
    O --> P[👨‍💻 Developer merges animation branch<br/>into their working branch]
    P --> H

    %% ===== END =====
    H --> Z([Contribution Process Complete]):::terminal

    %% ===== STYLE DEFINITIONS =====
    classDef state fill:#e3f2fd,stroke:#1e88e5,stroke-width:1px,color:#0d47a1;
    classDef terminal fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e20,font-weight:bold;

    class A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Z state;
    class A,Z terminal;
```

### Textures, Models and Sounds
If you are interested in helping with Textures, Models or Sounds you can find an overview of what is needed [here](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/8). Within the view, you are able to filter for the labels *needs texture*, *needs models* and *needs sounds* to just see those interesting for you. Issues with the status *Waiting* have priority over those with the status *In Progress*, issues with the status *To Do* or *Backlog* have the lowest priority.
If you want to suggest a texture, model or sound to replace an existing one, feel free to submit it, however there is no guarantee the suggestion will be used.

You can submit textures on discord or as commit directly into the GitHub Repository.
When submitting directly into the GitHub Repository follow these steps:
1. Go into the branch connected to the issue, if there does not exist one create one with the format *feature/issueNumber-description* and link it to the issue.
2. Upload the texture/model/sound to GitHub at it´s correct location (if you don´t know where to put it, either ask or submit the content over discord instead).
3. Once your changes have been committed, the issue will continue it´s normal workflow.

If you submit a texture on discord, following steps are to be followed:
1. Search for a post in [contributions](https://discord.com/channels/1237739289689985138/1283839182602768414) with the name *IssueNumber-description*, if none exists create one. Apply the tag for texture, model or sound depending on what you want to submit, if not applied already.
2. Upload your content into the post.
3. When the issue is being worked on, your content will be uploaded to GitHub as well.

### Animations
If you are interested in helping with Animations the process is generally the same as above, if you submit on discord. However to submit via GitHub following steps should be taken:
1. If there is a branch for the Issue, create a new branch from that branch with the name *task/issueNumber-animation* and link it to the issue. If no branch exists for the issue yet, create a branch from develop with the same naming as you would otherwise.
2. Upload everything that you have for the animation at it´s proper location (If you don´t know the proper location, consider submitting it via discord, or contact a developer).
3. Commit your changes and the developer working on the issue will merge your branch into his as soon as he is ready to do so.

## Testing
```mermaid
flowchart TD

    %% ===== START =====
    A([Interested in testing the mod]):::terminal
    A --> B[🧩 Set up Fabric environment]
    B --> C[📋 Choose issue from 'Testing' column]
    C --> D[👤 Assign yourself as tester<br/>or ask Contributor]

    %% ===== TEST SETUP =====
    D --> E[📦 Place provided .jar file<br/>in mod folder]
    E --> F[▶️ Launch Minecraft & perform tests<br/>Follow developer notes / criteria]

    %% ===== DOCUMENTATION =====
    F --> G[📝 Document what and how you tested<br/>Post results in the issue]

    %% ===== DECISION: TEST RESULT =====
    G --> H{Test Result Evaluation}

    %% ===== OUTCOMES =====
    H -->|✅ Successful, no issues| I[Move issue ➜ 'Done']
    H -->|⚠️ Successful, but unexpected behavior| J[Move issue ➜ 'Waiting'<br/>Notify Maintainers]
    H -->|❌ Failed, no unexpected behavior| K[Move issue ➜ 'To-Do'<br/>Notify Developer & Maintainers]
    H -->|💣 Failed, unexpected behavior| L[Move issue ➜ 'To-Do'<br/>Notify Maintainers & Developer<br/>about findings]

    %% ===== END =====
    I --> Z([Testing Process Complete]):::terminal
    J --> Z
    K --> Z
    L --> Z

    %% ===== STYLE DEFINITIONS =====
    classDef state fill:#e3f2fd,stroke:#1e88e5,stroke-width:1px,color:#0d47a1;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:1px,color:#5d4037;
    classDef terminal fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e20,font-weight:bold;

    class A,B,C,D,E,F,G,H,I,J,K,L,Z state;
    class A,Z terminal;

```

If you are interested in helping with testing the mod, you need to have set up fabric already. You can find a tutorial on how to set up fabric in the [here](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/blob/master/README.md#how-to-install-the-mod-on-your-pc).

You can find all issue that need testing on the [project board](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/1) in the column *Testing*. When you start testing please assign yourself to the issue (if you don´t have GitHub, ask a Contributor to assign himself in your name). The issue should contain a *.jar*-file, which you need to place in your mod folder in order to test the issue.

While testing check for overall functionality and make sure to test everything that has been changed by the addition.
When testing a bug-issue be sure to follow the steps listed to recreate the bug, otherwise make sure the acceptance criteria listed in the issue are met.
If you are unsure how to test the issue, the developer should have left a description of his developer tests as comment to the issue, that you can follow.

When done testing, post a short text describing, what you tested and how, so the tests are well documented.
After the test has been documented in the issue, you´ll take following actions depending on the test results:
- Test of the issue was successfull and no unexpected behaviour was noticed:
  - Move the issue from the *Testing*-column into the *Done*-column
- Test of the issue was successfull but you noticed some unexpected behaviour:
  - Move the issue into the *Waiting*-column
  - Notify the maintainers about your findings, they will decide further steps
- Test of the issue failed and no unexpected behaviour was noticed:
  - Move the issue to the *To-Do*-column
  - Notify the developer of the issue as well as the maintainers about the failed test.
- Test of the issue failed and you noticed unexpected behaviour:
  - Move the issue into the *To-Do*-column
  - Notify the maintainers about the failed test and your other findings
  - Notify the developer of the issue about the failed test

## Code

```mermaid
flowchart TD

    %% ===== START =====
    A([Issue moved to 'In Progress']):::terminal
    A --> B[👨‍💻 Developer assigns themselves<br/>and creates Branch/Fork]

    %% ===== DEVELOPMENT PHASE =====
    B --> C[🧩 Implement changes<br/>Commit & push code]
    C --> D[🧪 Developer Testing in IDE]

    %% ===== TEST OUTCOME =====
    D -->|Test failed| C
    D -->|Test successful| E[📝 Document changes & test results<br/>in the issue]

    %% ===== PULL REQUEST PHASE =====
    E --> F[📤 Open Pull Request]
    F --> G[🔍 Code Review by Contributor]

    %% ===== REVIEW OUTCOMES =====
    G -->|Changes requested| C
    G -->|Approved & merged| H([✅ Development Process Complete]):::terminal

    %% ===== STYLE DEFINITIONS =====
    classDef state fill:#e3f2fd,stroke:#1e88e5,stroke-width:1px,color:#0d47a1;
    classDef terminal fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e20,font-weight:bold;

    class A,B,C,D,E,F,G,H state;
    class A,H terminal;
```

When you wish to contribute code, make sure you have an IDE set up properly. We provide a tutorial on how to set up [IntelliJ IDEA](), if you are using a different IDE and can provide a tutorial on how to set it up contact the maintainers.

Before you dive into coding, make sure you have read and understand our [Coding Guidelines](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/wiki/Coding-Guidelines) as they are required for a Pull Request to be approved. 

Once you have set up your IDE and read the Coding Guidelines, you are good to pick yourself an Issue from our [Issue Board](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2).
If you are new to the project feel free to pick a [good first issue](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22) instead, they are a good way to get to know the project, code and our workflows.
If you think there is some feature that could be added or some code that could be improved, make a [suggestion](#suggestion) or contact the maintainers and don´t just make the changes out of the blue.

Never hesitate to ask questions, if you have some. You can do so on our [discord]() or in a [GitHub Discussion](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/discussions/categories/q-a).

We ask you to follow the following workflow when making a code contribution:
1. Pick an Issue to work on, move it into the *In Progress*-Column on the Issue Board and assign yourself.
2. Create a branch following our [branch system](#branching).
3. Work on the code within that branch
4. If all acceptence criteria (ACs) are met, or the bug is fixed, depending on the issue type you have, test your changes from the IDE (A tutorial how to do that can be found [here]()).
5. Once you have tested your changes, note a rough description of what you have done as well has how you tested the changes in the issue and create a pull request (PR). Be sure to move the issue into the *Pull Request*-Column, but keep yourself as assigned.

Contributors will check the pull request as described in (Code Review)[#Code_Review] and post the result as comment to the issue. Should changes be required. the issue will be moved back into *In Progress* with you as assigned person and you will be contacted.
We would prefer, that you make the changes requested, but do understand that there might be cases where it may not be possible. In such cases please inform the maintainers, so they can ensure the issue is continued.
Once a PR has been approved, you can merge the changes into the develop branch, a .jar file should be (automatically) created for testing and the issue will be moved into the *Testing*-Column. It may be, that the Reviewer has noted some suggestions for your code when approving the PR, it is your decision whether or not to follow these suggestions or not, but we ask you to at least concider them.

Once in the *Testing*-Column, anyone can grab the issue and start testing it using the attached .jar file previously created. The issue will be tested as described in the section (Testing)[#Testing].
Again, should changes be required again, we would prefer that you do those changes yourself. Should you not be able to make the required changes yourself, please inform the maintainers, so they can ensure that the issue can be finished.

## Code Review
```mermaid
flowchart TD

    %% ===== START =====
    A([Start Code Review Process]):::terminal
    A --> B[📋 Open PR Overview<br/>Select unassigned Pull Request]
    B --> C[👤 Assign yourself as Reviewer]
    C --> D[🔍 Review Pull Request content]

    %% ===== CHECK CRITERIA =====
    D --> E[🧩 Check Coding Guidelines]
    E --> F[🖼 Check Texture Guidelines]
    F --> G[🧪 Verify Developer Tests<br/>and documentation in issue]
    G --> H[📘 Ensure code is clear and understandable]
    H --> I{Are changes or improvements required?}

    %% ===== DECISIONS =====
    I -->|❌ Changes required| J[💬 Request Changes<br/>Leave feedback for author]
    I -->|💡 Improvements possible| K[👍 Approve PR<br/>Leave suggestions for improvement]
    I -->|✅ No changes or suggestions| L[✅ Approve PR<br/>Leave positive feedback or praise]

    %% ===== MERGE =====
    J --> M[👨‍💻 Author revises code<br/>and updates PR]
    K --> N[🧑‍💻 Author decides to merge<br/>with or without suggested changes]
    L --> N
    M --> D

    N --> Z([PR Merged – Review Complete]):::terminal

    %% ===== STYLE DEFINITIONS =====
    classDef state fill:#e3f2fd,stroke:#1e88e5,stroke-width:1px,color:#0d47a1;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:1px,color:#5d4037;
    classDef terminal fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e20,font-weight:bold;

    class A,B,C,D,E,F,G,H,I,J,K,L,M,N,Z state;
    class A,Z terminal;

```

Code Reviews are done by Contributors and Maintainers only and lie in the section *Pull Request* on the issue tracker.

When planning to check a Pull Request, you can pick one from the (PR Overview)[https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/3], where all Pull Requests without an assigned reviewer are listed. 
Once you have selected one, put yourself as Reviewer and start checking the PR. Following Criteria should be met:
- The [Coding Guidelines](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/wiki/Coding-Guidelines) have been followed in all aspects (Comments, Naming, Style and Conventions).
- The [Texture Guidelines](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/wiki/Texture-Guidelines) have been followed.
- Developer Test and Changes have been (roughly) documented in the issue.
- The Code is comprehensable

If in your opintion changes would be required, give the author feedback to his code and mark the PR with *Request Changes*. The author should be able to see what you wish to see changed based on the feedback.
If, in your opinion, no changes are required, but some improvements to the code could be made, give the author feedback to the code and mark the PR with *Approved*. The author is to decide, whether or not he will make the changes suggested. The PR will be merged by the author.
If no changes are required and you got no suggestions for improvements, you can mark the PR with *Approved*. If you found something in the code that could deserve a praise, don´t hesitat to give the author some feedback and praise for that.

# Releases
Releases are planned and followed through by maintainers only. The different Releases and how they are handled will be listed below.

| Release Type |
| ------------ |
| [Versioning](#versioning) |
| [Planned Release](#planned-release) |
| [Hotfix](#Hotfix) |

## Versioning

With our versioning, we strive to follow [semantic versioning](https://semver.org/), but we have defined additional rules to cover scenarios that are left open by semantic versioning.

All of our versions should follow the structure `<major>.<minor>.<patch>-<prerelease>+<mc-version>`, with the following rules:

### Major Version (X.0.0)

**When to increase the Major version:**
- **Breaking changes** in gameplay or mod compatibility that make old worlds, datapacks, or other mod components **no longer function correctly**.
  - **Changes to world generation** that break compatibility with old worlds (e.g., biome placements or block structures are modified).
  - **Changes to the API or mod functions** that make **old datapacks incompatible**.
  - **Incompatible changes** to how the mod works, such as adding new APIs or removing functions used by datapacks.
  - Changes that **break compatibility with old worlds** or **significantly alter gameplay**.

**Example:**
- `0.9.0 → 1.0.0`: Changes to **world generation** that make old worlds incompatible.
- `1.1.0 → 2.0.0`: Changes to the API for datapacks, making old datapacks incompatible.
- `1.0.0 → 2.0.0`: Drastic changes to world generation (e.g., more realistic rivers) that make old worlds incompatible.

### Minor Version (X.Y.0)

**When to increase the Minor version:**
- **New features or significant additions** that improve the gameplay, but **do not introduce breaking changes**.
  - Adding new **biomes**, **items**, **mechanics**, or other features that enhance gameplay.
  - **Changes to existing features** that are **backward-compatible** (e.g., improvements to the factions system, new APIs for datapacks, but old datapacks still work).
  - **API expansions** for datapacks, where old datapacks still function, but they can now take advantage of new features.

**Example:**
- `0.2.0 → 0.3.0`: New **factions system** is added, but old datapacks and worlds remain compatible.
- `1.0.0 → 1.1.0`: **New biomes** are added to the world, but old datapacks do not need to be updated.
- `1.1.0 → 1.2.0`: **New features** for datapacks are added, but old datapacks remain compatible.

### Patch Version (X.Y.Z)

**When to increase the Patch version:**
- **Bug fixes**, **small improvements**, or **minor changes** that **do not affect gameplay** or **compatibility** with existing worlds or datapacks.
  - Fixes for **existing issues** or **minor improvements** without changing the mod's functionality or behavior.

**Example:**
- `0.2.0 → 0.2.1`: A **bug fix** is made for a block not loading correctly in the world.
- `1.0.0 → 1.0.1`: A fix for an **item not working correctly**.
- `1.1.0 → 1.1.1`: Small adjustments or **bug fixes** to the API that don't affect datapack compatibility.

### Prereleases (e.g., -alpha, -beta)

**When to use Prereleases:**
- **Prerelease versions** are intended for testing or early adopters. These are not stable and may contain bugs.
  - Prereleases are useful for **alpha** or **beta builds** that showcase changes before they are considered stable.
  - A prerelease is denoted with a `-<prerelease>` suffix, such as `1.0.0-alpha` or `1.0.0-beta`.
  - They are often used in the early stages of development to gather feedback and test the mod before final release.

**Example:**
- `0.9.0-alpha`: An early **alpha version** of the mod before `1.0.0` is released.
- `1.0.0-beta`: A **beta version** of the mod before final release.

### Build Metadata (+<minecraft-version>)

**When to use Build Metadata:**
- **Build metadata** indicates the supported **Minecraft version** and is especially useful when a new Minecraft version introduces **incompatible changes**, but the mod itself does not require functional changes.
  - Build metadata is added with a `+` and the specific Minecraft version to indicate which version of Minecraft is supported.

**Example:**
- `1.0.0+1.20.1`: The mod is compatible with Minecraft version 1.20.1.
- `1.0.1+1.20.2`: The mod is compatible with Minecraft version 1.20.2.
- `1.0.0+2.0.0`: The mod is compatible with Minecraft version 2.0.0 (e.g., after an incompatible change introduced by Minecraft).

## Planned Release
```mermaid
flowchart LR

    %% ===== PHASE 1: PLANNING =====
    A([🗓 Planning the Release]):::phase
    A --> B[🎯 **Main Steps:**<br/>• Define scope & milestone<br/>• Move & prioritize issues<br/>• Create release branch<br/>• Estimate release date<br/>• Assign responsible maintainer<br/>• Announce release<br/>• GitHub + Discord event]

    %% ===== PHASE 2: RELEASE DAY =====
    B --> C([🚀 Release Day]):::phase
    C --> D[🧩 **Main Steps:**<br/>• Stream release in #code-together<br/>• Increase version numbers<br/>• Verify changelog & contributors<br/>• Merge release branch ➜ master<br/>• Create GitHub Release + tag<br/>• Verify & smoke-test .jar]

    %% ===== PHASE 3: POST-RELEASE =====
    D --> E([📦 Post-Release Actions]):::phase
    E --> F[📝 **Main Steps:**<br/>• Document release in issue<br/>• Close issue & milestone<br/>• Upload .jar to CurseForge<br/>&nbsp;&nbsp;&nbsp;& other platforms]

    %% ===== STYLE DEFINITIONS =====
    classDef phase fill:#d0f0c0,stroke:#2e7d32,stroke-width:1px,color:#1b5e

```
### Planning the release
Once we have planned the sice and scope of a release, a milestone will be created to capture the scope of the release.
All Issue, that work towards said milestone/release will be linked to it. This will provide the maintainers with an overview, what still needs to be done until the release is ready to be released. An overview over all planned future releases is provided by our [Release Overview](https://github.com/orgs/Lord-of-the-Rings-Middle-Earth-Mod/projects/2/views/4).

When a planned release, becomes the next release, all of it´s issues, that are still in the backlog, will be moved into the *ToDo*-Column on the issue board. This way the *ToDo*-Column is filled with the most relevant issues at all times. The priority sorting within the column needs to be done manually by maintainers though.

### Preparing the release
A release is ready for preparation, once no issue planned for the release is left in the *ToDo*-Column.

Once a release is ready for preparation, a release-branch is created from the develop branch. All issues planned for that release that are not finished up to this point, need to be merged into develop and the release-branch. Within the release-branch the changelog is updated by maintainers, so that all changes noticeable to players and server owners are listed. 
As soon as a date where all issues will be done can be estimated, maintainers will plan a release date for the release and chose a responsible maintainer, who will be perfomring the release. Once a release date is decided, a discord event will be created, and an announcement will be posted on discord and in the [GitHub Discussions](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/discussions/categories/announcements). The release itself will be streamed in [#code-together](https://discord.com/channels/1237739289689985138/1241273499516145665), which should be mentioned in event and announcements.

### The release
On the release day, the responsible maintainer will be present at the announced time in the voice-channel. The actions he will take while performing the release will be streamed for any interested people who wish to watch and follow the release. The maintainer has following responsibilities performing the release:
1. Increase the version of the Mod in the *gradle.properties*, following our [versioning](#versioning)
2. Check the changelog for completeness, add missing entries.
3. Check the CONTRIBUTORS-file for completeness
4. Merge the Release-Branch into the master branch.
5. Create a [Release](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/releases) on GitHub with the according Tag
6. Check if the .jar file has been build properly and added to the Release
7. Smoketest the releases .jar-file
8. Dokument the release process in the Release issue
9. Close release-issue and milestone

Once the above steps have all been performed, the release should be annonced on [discord](https://discord.com/channels/1237739289689985138/1241277621766197268) with tagging `@Release` and publishing the post, as well as an announcement in the [GitHub Discussions](https://github.com/Lord-of-the-Rings-Middle-Earth-Mod/Lord-of-the-Rings-Middle-Earth-Mod/discussions). 

Lastely the Changelog on Discord should be updated using [discohook](https://discohook.org/) and the [changelog-template](To be created).

## Hotfix
A Hotfix, opposed to a planned release is meant to be out quick. Therefor they won´t be streamed and have a lot less work associated.

Once a hotfix worthy bug has been turned into an issue and that has been worked on and past the testiing, maintainers get to work.
Within the branch of the hotfix the maintainer will check the changelog for the update and add the reporting person to the Contributors-file. The version will be increased in the *gradle.properties*-file following [Semantic Versioning](https://semver.org/).

As soon as the necessary changes have been made within the hotfix branch it will be merged into the master-branch and a release created on GitHub with the proper tag. The generated .jar-file for the hotfix version will be tested for overall functionalities as well as the fixed bug before an announcement will be made and the public changelog will be updated as with a planned release.