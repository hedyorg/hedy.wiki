Welcome to the Hedy Developer Guide! This wiki will help you to contribute to Hedy. This page explains how we collaborate in the Hedy repository. Please read this before doing anything else!

## Community Guidelines

This is a project in which we communicate with each other in a nice and constructive way. Negative comments on people, code, or anything else are not allowed. Everyone in this repo, whether that are volunteer contributors, students, teachers or people that sometime work on Hedy in a paid capacity, is doing their best. If you find bugs, assume someone tried to do better. If you see code written in a way that you'd never do or recommend, assume it is written by a beginner or someone on a tight deadline. I am sure you too have done such things! We call the assumption that stuff is as it is, and asking questions rather than making judgements "the Hedy way" and behaving like that matters to us all personally. 

## Some historical context of Hedy

Hedy was started as a small prototype by [Felienne](https://github.com/felienne). It was not necessarily made as a large open source project with many users and contributors and some decisions were made for pragmatic reasons, or sometimes without reasons at all (more on that later on (FH: TODO). So you might frown about some decisions here and there, and so do we sometimes! From there, a lot of people started to contribute without a lot of strategy or process, so code looks very differently in different places of the codebase, and we are still working to get that to a more professional level. 

Some people say that there are two types of software: software without users whose source code in a pristine state, and software with users and a lot of issues in code quality. We surely are the latter!

## How do I get started

If you are a programmer, you will probably want to start programming, or maybe even cleaning stuff up. We understand! But the best thing to do it so get to know the Hedy product first. Our most successful contributors fall in love with the idea, goals and philosophy of Hedy first, and look around to see where help is needed. Our lesser successful contributors find small issues that bugs them and submit pull requests without issues that we created. If you are looking for a project to contribute to without getting to know the product, the project, the team, and design philosophy, this is probably not the project for you. 

A great first step is to watch an overview of Hedy and its history as (presented on Strangeloop in 2022)[https://www.youtube.com/watch?v=fmF7HpU_-9k]. A next step is to explore open issues labeled either good-first-issue or approved (FH: TODO, add links). For any of these, we'd be happy to get pull requests for, and we are happy to help out to get you started on working!




## How do I communicate with the team?



Our main channel of communication is our [Discord](https://discord.gg/8yY7dEme9r), so please join us there and let us know that you want to help out.
We also have bi-weekly contributors meetings on Tuesdays at 7:30 CET (dates and link are in Discord) where we discuss larger issues and plans.

We hope to see you there and look forward to your contributions!

If you want to get started right away, a good first step is to get Hedy running locally on your machine (see instructions below). 

## How do decisions get made?

## Issue or Discussion?

## What happens when I make a PR?

When you create a pull request, someone will take a look and see whether all is in order. It really helps if you let us know how to test the PR (this is also documented in the PR template) and if you yourself make sure all is in order by running the tests locally.

If the PR is approved, it will be merged with a [mergify script](https://github.com/hedyorg/hedy/blob/main/.mergify.yml). Please don't do anything (esp. don't enable auto merge), all will be handled automatically. Mergify will also tell you that when the PR is approved.

When your PR is accepted into `main`, that version will be deployed on [hedy-alpha.herokuapp.com](https://hedy-alpha.herokuapp.com).
We do periodic deploys of `main` to the [production version](https://hedy.org) of Hedy. You can use [the version log](https://hedy.org/version) to see which version of Hedy lives on the website.