This page help to get you started if you want to translate Hedy.

# Translation basics 

Hedy is now (partly) available in different languages but we'd love to support more languages and complete the ones we have! Translating is hard work, but not hard. No programming experience is needed, but it takes a bit of effort to know how to translate. We use an external tool called Weblate (explain in depth below) for translation.

## Getting in touch with the Hedy team

Before we dive into details, know that translation can be a bit cumbersome, so if you have any questions or run into any problems, please reach out to us in the [Discord translators channel](https://discord.com/channels/978580085491785769/978653370288050236), that our preferred way of communication.
Alternatively, you can also reach us at <hello@hedy.org> but tends to be slower.

We regularly add content in English, and sometimes we make changes based on our own teaching experience. If you want to stay up to date with new content, register for the [newsletter for translators](https://hedy.org/subscribe) and we will let you know when new texts are there.

## What does translation mean?

There are different parts of Hedy that have been translated. 

**Most notably, the website and UI elements (shown in Dutch)**
<img width="500" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/2f7f98a8-ddac-4cd7-8fa8-53c764034c44">

**Explanation for kids to try in the different assignments (we call these: Adventures) (shown in Turkish):**
<img width="1255" alt="assignment text" src="https://github.com/user-attachments/assets/93af04e3-ec67-455f-8017-2d20ae2323af" />


**Finally, code snippets are translated, and can use tranlated keyword, here shown in Chinese:**
<img width="1255" alt="code snippets" src="https://github.com/user-attachments/assets/2599860e-6a3a-4e98-b994-87279f0a691d" />


These different parts of Hedy are stored in different Weblate components. The [Weblate documentation](https://hosted.weblate.org/projects/hedy/#information) explains these components in detail, but you do not have to read all of that now.

## Audience, tone and style

The audience of Hedy are kids aged 10 and up, so where possible use language that fits our audience. Some parts are for teachers, like the teachers guide, there a more adult tone can be fitting. English lacks a lot of nuance that is present in other language, so you will sometimes have to make decisions on style that are not present in the original texts. For example:

**Gender.** Some languages use gender in addressing readers, try to be inclusive of different genders when possible. Portuguese for example uses "Bem-vindo(a) a Hedy!" in the text.

**Formal form.** Some languages have a formal form of addressing people, like Dutch or German. These languages tend to use the informal form in Hedy (jij, Du).

If you run into concepts that do not exist raising questions, you can firstly try to look at a similar language what they choose (explained below how that works) or alternatively, you can ask us in the [Discord translators channel](https://discord.com/channels/978580085491785769/978653370288050236).

## Code snippets

One element of Hedy that can be translated are keywords, for example like this in Portuguese:

<img width="603" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/0ce99d97-9cad-45af-95ee-383b03b492ca">

The keywords here are translated, but as translator you do not have to translate them, which can be confusing! 

This is what that looks like in Portuguese:

<img width="375" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/e8e908e1-3b3a-4b9c-bb50-efc509dd5ae6">

And this is what you would translate from, in English:

<img width="283" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/e339d208-1f98-4e5d-ab66-43e98558e98b">

As you can see, the keywords are not translated, but always shown in English between curly brackets, these ones -> {}.
To help you remember to not translate the keywords, they appear grey in Weblate. 

When translating, it is important to leave the curlies in and leave the keywords in English. The curlies help our engine translate the keywords automatically, so you only have to changes them in one place, and that place is not in the snippets. Please do not translate them or the code will break. This is not a real problem (it will not break on the website, because we test all code you translate) but we will have to fix the snippets which takes time.


## General workflow

This is the general workflow:

<img width="295" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/170aa213-c940-45f5-b628-f4bc5dec298f">

If none of this means anything to you, don't worry and continue reading below. Just know that everything you translate will magically be send to us and will show up on the website after a while!

If you understand the above graph, you know that a pull request will be created automatically by Weblate, without effort. If you want your contributions to show up on your GitHub timeline (for example for #hacktoberfest) be sure to log into Weblate with your Github account and it will be connected and show on your profile.

## Hedy team languages

The Hedy team maintains the English and Dutch translations of string, and we do our best to also maintain Spanish. All other languages are community translated, so they can be outdated, as English and Dutch are regularly updated. Content can also be wrong, since translators misunderstood content. If you encounter issues, feel free to make small improvements, they matter too!

## Errors in snippets

Sometimes, translators make errors in code snippets, which is completely natural. Unfortunately, Weblate doesn't give us a good mechanism to catch Hedy errors as translators are translating. We can only detect this quite late in the workflow: only after they've entered their translation into Weblate and a PR has been created. At that point, this error in a snippet is holding up all other translations from being merged. In order to keep the pipeline rolling, we revert the failing snippets back to the English version automatically (assuming that is correct), and we post a message to the Weblate PR indicating what we rolled back. It looks like this:

![image](https://github.com/hedyorg/hedy/assets/524162/364105f4-bcf3-4a1a-9719-cef20c3fce46)

When this happens, we encourage translators to copy the previous code from the message and try again, keeping the error in mind. You can try the translated code in the actual Hedy editor for the right level to double check if it works or not.

A few common reasons that errors occur:

**You have translated keywords in between curlies**
This is explained above

**You have inconstantly translated variables**

Let's look at the example above in English again:

<img width="295" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/e20c5bb7-dda6-433a-9f75-9d0b48f000d6">

What we often see is that a translator translates the first variable into their language (animaux in the example below in pink) but they forget another occurrence of the variable (animals below in dark blue), like this:

<img width="282" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/af7f1f58-6eb6-474a-8f44-0d5d2206e64e">

This too will break, since the variable animals can't be found. Again, don't worry, a test will pick this up, bit it will take us effort to fix it, so it would be nicer if you try to avoid this.

## Weblate warnings

When the translated text contains keywords (between curly brackets) and variable names, you don't want to translate the keywords. But you do want to translate the variable names such that they match the variable names in the code snippets. Weblate will send out a warning that it misses the english variable names. You can ignore this warning and save the translation.  
<img width="733" height="146" alt="variable names are translated to dutch" src="https://github.com/user-attachments/assets/7c372d49-188f-4369-9d47-5ee22a4859c6" />
<img width="322" height="262" alt="Weblate Warning that the english variable names are not the same as the dutch variable names" src="https://github.com/user-attachments/assets/9f964361-00f9-464e-b499-af01e6ea2b5d" />

# How to help translate Hedy adventures from the Hedy website - no GitHub experience needed

The easiest way to translate adventures in Hedy is by logging in to Hedy with a teacher account. Set your profile to your language (not English) and go to the adventure you want to translate. There you can click the link that states 'Improve this translation on Weblate'. Clicking this link will send you to the corresponding Weblate page, where you can submit the translation. As stated above, the translation won't show up on the website yet, as the Hedy team checks the translation before posting them online, but we'll try to post them as soon as possible. 

<iframe width="560" height="315" src="https://www.youtube.com/embed/zTy2o_27YDo?si=QUssz4Xbfyf5I7Eo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


# How to help translate Hedy - no GitHub experience needed

Another way to translate Hedy content is by using the translation website of Weblate only. You can find it [here.](https://hosted.weblate.org/projects/hedy/)

<img width="1415" alt="gotohedy1" src="https://github.com/hedyorg/hedy/assets/127490004/775edd46-9448-4d0a-b085-035a7f673b7d">
<img width="1426" alt="gotohedy2" src="https://github.com/hedyorg/hedy/assets/127490004/bd36e965-5ae2-4fcb-b135-f34ba35a001a">

You will have to login first, you can choose which way you can login into Weblate. 

<img width="1413" alt="gotohedy3a" src="https://github.com/hedyorg/hedy/assets/127490004/77d3ff24-fe1f-429e-b004-f98cc20bf596">

After sign in if you look up right you see your profile. Now is time to make some changes in your profile so that you can translate using **Zen mode**. 
When you begin translating you might want to sit back and relax while working on your translations. 
This can be achieved with **Zen mode**. 
This possibility simplifies the layout and removes additional user interface (UI) elements. 
Open your profile like so and choose **Settings**:

<img width="1425" alt="7" src="https://github.com/hedyorg/hedy/assets/127490004/14e86a84-b35b-4e0e-9b76-9e9bf7e9e43f">

When you choose **Settings** you land on this page. Here you have different options, you can focus now on **Languages**: 

<img width="1420" alt="8a" src="https://github.com/hedyorg/hedy/assets/127490004/62e1e27b-494d-4693-953a-4ccc1db44c04">

You can set a default language:

<img width="1408" alt="8b" src="https://github.com/hedyorg/hedy/assets/127490004/92c72e90-a0da-47cf-9a36-4b9e781716ad">

You can click now on **Preferences**:

<img width="1423" alt="10" src="https://github.com/hedyorg/hedy/assets/127490004/1be2713a-1051-4a7c-b2c4-1ca119751704">

Here you have options between **Full editor** and **Zen mode**. Choose **Zen mode**. You can also choose between having your translations listed **Top to bottom** or **Side by side**: 

<img width="1422" alt="11" src="https://github.com/hedyorg/hedy/assets/127490004/0a2ec523-dfbc-41c5-a52c-1a81827caf03">

Scroll bellow and click **Save**:

<img width="1414" alt="11a" src="https://github.com/hedyorg/hedy/assets/127490004/abdfb119-4d2a-4c37-9c57-a9b83efb3b22">

You should now see this:

<img width="1412" alt="11b" src="https://github.com/hedyorg/hedy/assets/127490004/979374da-25aa-4442-a103-2d28e015a1f0">

For the new changes and updates to really take place you will have to **Sign out** and **Sign in** again.

<img width="1440" alt="11c" src="https://github.com/hedyorg/hedy/assets/127490004/23ced4c8-cc8c-4f1c-8ad6-a546e46a9e6b">

When you are logged in again you can choose for example from your profile **Hedy**:

<img width="1420" alt="12" src="https://github.com/hedyorg/hedy/assets/127490004/fa1c3fef-541b-4800-bd51-1ab2f5ece865">

Here you land on a page that shows you different **Components** (you have seen this before you changed your translator profile into **Zen mode**). You can choose for example **Adventures**:

<img width="1422" alt="13" src="https://github.com/hedyorg/hedy/assets/127490004/27e3d12c-0d4f-41c1-9d6b-7b18e7372387">

After you have chosen **Adventures** you can see for this specific component the translation progress of different languages. The language you set up by default in your profile will show up at the top. 

<img width="1416" alt="14" src="https://github.com/hedyorg/hedy/assets/127490004/8f50df4e-c6bb-411d-b29a-7f6e533275fa">

You can click on your language and see the progress **Overview** for component "Adventures". You can now click on **Browse**.  

<img width="1424" alt="15" src="https://github.com/hedyorg/hedy/assets/127490004/0e4dd616-3217-4b4f-acce-a6968cf3ec8d">

You can now click on **Browse**. This will land you on this page. The marked in red strings are not yet translated or need editing:

<img width="1414" alt="16" src="https://github.com/hedyorg/hedy/assets/127490004/48cb5a13-625a-4fb7-9fea-a3ae779d3fd0">

Click on a red string and it will land you on this page. You can now start translating.

<img width="1431" alt="17" src="https://github.com/hedyorg/hedy/assets/127490004/36e0e774-5356-4c63-a3c7-5ef71923ae1f">

Depending on the choices you made on your preferences **Side by side** or **Top to bottom**, you might see this:

<img width="1425" alt="17a" src="https://github.com/hedyorg/hedy/assets/127490004/96b86604-8900-435a-b014-8c9b0a0879ee">

While translating you might notice at the top right of your screen you see a smal text: **Exit Zen**. You can click on this if you want, this will change your UI, showing more information about **Glossary** and **Nearby strings**.

<img width="1420" alt="18a" src="https://github.com/hedyorg/hedy/assets/127490004/8ea4d7a1-8671-47c6-8300-50151b57961e">

You can always come back to the **Zen mode** by clicking on **Zen** button at the top right of your screen (lightning symbol). 

<img width="1424" alt="18b" src="https://github.com/hedyorg/hedy/assets/127490004/c31e84a9-fc12-47af-af75-21fdf8ee47a2">

If you have any questions or run into any problems, let us know, you can reach us at <hello@hedy.org>, or you can join our [Discord translators channel](https://discord.com/channels/978580085491785769/978653370288050236)

# How to help translate Hedy - with GitHub & programming experience

People with programming experience and experience on Github might prefer to translate the files locally. You can do this by simply creating a fork of Hedy and translating files locally. There are two location for the files:

* in /translations, in the po files
* in /content in yaml files

In both cases, the ISO language code for your language is the filename (for example: nl.yaml is the text in Dutch). 

Make changes locally, push your branch and create a pull request (PR).

If you have no strong preference, we prefer changes in Weblate, since we will then have all changes together in one PR.



# For Advanced reader/maintainers

The remainder of this document covers a few more advanced topics related to translations. Of course you are free to read all of it, but it is not needed to know these things for regular translators (so don't worry if you don't get it at all!)

### Fixing Weblate Merge conflicts 

If there are too many changes, Weblate might not be able to resolve them automatically. You will then have to fix stuff locally, to do so, follow these steps:

- Gather the commits from weblate by adding an extra remote to your local repo

`git remote add weblate https://hosted.weblate.org/git/hedy/adventures/`
This enables us to contact the weblate repo.

- Now grab the Weblate commits
With `git fetch weblate` you get all commits that exist in weblate.

- Make a new branch
Switch to a fresh branch with `git checkout -b newbranchname`

- Merge Weblate commits in
Now with `git merge weblate/main` you can merge the Weblate commits into the current branch. 
This can lead to merge conflicts (in fact, it will, cause why otherwise would you be going through all this trouble?) that you will have to manually fix.

- Push the fixed branch
Now push newbranchname and Weblate is happy again, because it will see that all its commits are in the repo.


- Accept but do not click merge!
If all is in order (all tests pass), you can accept the PR. But! Do not merge it with the button since Weblate PRs require a merge commit instead of a squash merge. Mergify will do this automatically.

### Fixing Weblate merge conflicts

Weblate creates a PR every morning, which will be merged automatically. When translators edit translations on Weblate in the period after Weblate has created a PR but before it has been merged (takes about ~1 hour), Weblate can get into a state where it has merge conflicts.

To resolve those, do the following:

- Run the [Resolve Weblate Conflicts](https://github.com/hedyorg/hedy/actions/workflows/resolve-weblate-conflict.yml) GitHub Workflow
- Afterwards, click "Reset" on the [Weblate Repository Maintenance](https://hosted.weblate.org/projects/hedy/#repository) page.

### Investigating double keys

Sometimes Weblate gets angry because we accidentally repeat a certain key. Since Babel does not care about that, we only see this when we have merged into main and Weblate is updated. Maybe there is a setting that can fix that but for now, this little bash magic will also tell you where the problem lies:

- For the po files: `for x in */LC\_MESSAGES/messages.po; do echo $x ; sort $x | uniq -c | grep "2 msgid"; done`

- For `messages.pot`:
`sort messages.pot | uniq -c | grep "2 msgid"`

### New strings versus fuzzy strings

There are a few Weblate peculiarities that are handy to know in working with the strings. If you add a new string in the code base in English, it will be automatically copied to all languages in English, and then shown in English in the UI. However if you $update$ a string, the original (even if it is still the original, untranslated English one) will remain as is in Weblate, and will just be shown as # fuzzy (which is not visible to users of the Hedy site)

### Working with Weblate locally

Installing wlc `pip install wlc` gives you some control over the Weblate environment. To use this, create a .weblate file in the root and put the following content in there:

`[weblate]`

`url = https://hosted.weblate.org/api/`

`translation = hedy/adventures`

`key = <personal key>`

The personal key can be found in your profile on Weblate.


