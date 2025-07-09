Welcome to Dev Youngstown! We are excited to have you!

# Onboarding Checklist

- [ ] Job Description signed
- [ ] Non-Disclosure Agreement (NDA) signed
- [ ] Intellectual Property (IP) Agreement signed
- [ ] Data Privacy and Security Agreement Template signed
- [ ] Invited to Discord (communications and meetings)
- [ ] Invited to Quickbooks (direct deposit)
- [ ] Invited to GitHub (version control)
- [ ] Invited to GitHub CoPilot (AI Assistant for coding)
- [ ] Invited to Sentry (error reporting)
- [ ] Invited to Harvest (time tracking)
- [ ] Invited to NorthFlank (hosting)
- [ ] Invited to Expo (React Native tooling)
- [ ] Invited to Figma (design)

# Required reading

To get you up to speed quickly, it's worth spending a bit of time reading about Dev Youngstown, our process, and our partners

## About Dev Youngstown

- This page (of course)
- The [Dev Youngstown web site](https://www.youngstown.dev/)
- [So You Want to Build an MVP | Joe Duncko's Blog](https://joeduncko.com/blog/so-you-want-to-build-an-mvp)

## Our clients

- [Truk-em](https://www.trukem.com/)
- [Pave Routes](https://www.paveroutes.com/)
- [UAVistas](https://uavistasllc.com/) 
- [ContractScope](https://contractscope.com/)
- [LittleTusk](https://littletusk.com/)

## Our Partners

- [YBI Evolve Program's home page](https://ybi.org/evolve) (the program that feeds clients to Dev Youngstown)
- [Code Youngstown's web site](https://codeyoungstown.com/) (we maintain this site)

# Paying you

All pay through Dev Youngstown happens via Quickbooks. Our system only supports paying US Citizens who are able to submit W-9s and receive payment via 1099s.

By signing the Job Description and continuing onboarding, you verify that you can currently be paid in this way, and will not need sponsorship during your time with Dev Youngstown to continue to be paid in this way.

Note that pay via 1099 means that Dev Youngstown does not take taxes out of your pay - you'll need to pay taxes on your pay when you file. Usually saving ~25% of your pay for this is a good rule of thumb - though it could be more or significantly less (especially for students) depending on your total income and individual situation.

# Time tracking

We use [Harvest](https://devyoungstown.harvestapp.com/) to track the time we spend working. Some good rules of thumb:
- Track ALL time you spend working - that includes meetings, research, planning, pairing, giving and receiving feedback, and actual implementation
- Bill the project you are actively working on
- If the meeting is more general (for example Standup, 1:1), bill the currently active YBI project (currently LittleTusk)
- Our goal is to pay you to get meaningful experience! When in doubt, round up to the nearest 15 minutes.

# Our Process

- Gather requirements
- Wireframe
- API design
- DB design
- Make tasking
- Execute
- Iterate

# Your set up

## Hardware

Dev Youngstown is Bring Your Own Device (BYOD). We suggest using a Mac, but if you must use Windows [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) will make your life easier.

## Software

### Editor

We suggest using [Visual Studio Code](https://code.visualstudio.com/) as it's free, open source, has great Python, JavaScript, and TypeScript support. There are also a ton of customization options if you are into that.

### Our stack

- [React](https://react.dev/) (usually via [Vite](https://vitejs.dev/), sometimes via [Astro](https://astro.build/), sometimes via [NextJS](https://nextjs.org/))
- [MUI](https://mui.com/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Postgresql](https://www.postgresql.org/)
- [Expo](https://expo.dev/)
- Hosted on [NorthFlank](https://northflank.com/)

### Our template

Our developers maintain a [template repository](https://github.com/dev-youngstown/project-template) for the types of projects we typically work on. As we evolve our best practices, we evolve this repository.

# Using GitHub

We use GitHub for a lot of things, including Version Control.

## Git Client

I'm a huge fan of [GitHub Desktop](https://desktop.github.com/), but you can use the command line or the VSCode GitHub integration.

Keep in mind that if you use the command line you will need to [set up your SSH keys with GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh) if you have not yet.

## Git Workflow

We use [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow_)

What this means for you is:
- Every time you make a change, make a new, unique branch off of `main` to do your work in.
- Make a Pull Request (PR) to request. Be sure to include which issues your PR addresses (if any) and steps for testing your changes.
- Once someone has reviewed your PR, use the Squash and Merge option to merge your PR into `main`.

### Best Practices

- NEVER EVER EVER commit changes directly to the `main` - most of our repositories are set up to disallow this
- Branches should be kept as small as possible to make them easier to review

## Git Repositories

We create a monorepo (a repository in which each folder represents and independent project) for each client. This repository houses all code, issues, and documentation. 

Note that each client typically has full access to their own repository.

## Task tracking

We link all Issues that we plan on working on to [a centralized GitHub Project called Dev Youngstown Planning](https://github.com/orgs/dev-youngstown/projects/2). We treat this Project as a Kanban board, where our students move tasks from left to right as they work towards completion.