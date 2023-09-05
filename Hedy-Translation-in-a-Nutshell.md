# Translation basic (read this first!)

Hedy is now (partly) available in different languages but we'd love to support more languages and complete the ones we have! Translating is hard work, but not hard. No programming experience is needed, but it takes a bit of effort to know how to translate. We use an external tool called Weblate (explain in depth below) for translation.

## What does translation mean?

There are different parts of Hedy that have been translated. Most notable, the website and UI elements (shown in Dutch)

<img width="500" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/2f7f98a8-ddac-4cd7-8fa8-53c764034c44">

Explanation for kids to read try in the different tabs (we call these: Adventures) (shown in Turkish):
<img width="1255" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/29012f13-da00-4dda-ab7b-38d0a607b7bc">

Finally, code snippets are translated, and can use tranlated keyword, here shown in Chinese:
<img width="1230" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/75f2f3d1-f3c3-4e17-ba1f-e84767d2dcb5">

These different parts of Hedy are stored in different Weblate components. The Weblate documentation explains these components in detail.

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

Aa you can see, the keywords are not translated, but always shown in English between curly brackets, these ones -> {}.
To help you remember to not translate the keywords, they appear grey in Weblate. 

When translating, it is important to leave the curlies in and leave the keywords in English. The curlies help our engine translate the keywords automatically, so you only have to changes them in one place, and that place is not in the snippets. Please do not translate them or the code will break. This is not a real problem (it will not break on the website, because we test all code you translate) but we will have to fix the snippets which takes time.

## General workflow

This is the general workflow:

![image](https://github.com/hedyorg/hedy/assets/1003685/170aa213-c940-45f5-b628-f4bc5dec298f)


If none of this means anything to you, don't worry and continue reading below. Just know that everything you translate will magically be send to us and will show up on the website after a while!

If you understand the above graph, you know that a pull request will be created automatically by Weblate, without effort. If you want your contributions to show up on your GitHub timeline (for example for #hacktoberfest) be sure to log into Weblate with your Github account and it will be connected and show on your profile.

## Errors in snippets

Sometimes, translators make errors in code snippets, this happens and it is not a serious problem. As you can see in the workflow above, we test all snippets automatically. If you make a mistake, the snippet will not be shown on the website. However, it is annoying because the Hedy team will have to fix your mistakes, so if you can avoid them, we would like that. A few reasons that errors occur:

**You have translated keywords in between curlies (as explaine above)**

** You have inconstantly translated variables**

Let's look at the example above in English again:

<img width="295" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/e20c5bb7-dda6-433a-9f75-9d0b48f000d6">

What we often see is that a translator translates the first variable into their language (let's say: Animaur


# How to help translate Hedy - no GitHub experience needed

The easiest way to translate Hedy is by using the translation website of Weblate. You can find it [here.](https://hosted.weblate.org/projects/hedy/)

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

# Important: Code snippets

One important thing to know is that the translation contains code snippets. They show up on the websites as examples for kids to try, like this snippet form level 3 in adventure Story:

<img width="717" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/1535f8e1-f128-4a20-9da7-2ecf67bf7b60">

Hedy users can always choose to present the keywords in English, or in their own language. We therefore decoratie the keywords with curly brackets, so that the interpreter that processes code knows where to switch. The snippet above looks like this in WebLate:

<img width="284" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/83c2625b-6c0f-4c45-a870-37f3c795050f">

To help you remember to not translate the keywords, they appear grey in Weblate. Leave the keywords in English and leave the curlies around them. For example, this is what the snippet looks like in German:

<img width="265" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/a47e60d0-dec7-4ead-b2d1-2851b9514acf">

In the website, when a users sets their keyword language to German, it will show up correctly!

<img width="595" alt="image" src="https://github.com/hedyorg/hedy/assets/1003685/d424f935-68c2-44a7-a7af-79a91039c9a3">

There are two versions: keywords between { }, this is in real code that we need to be able to run. Translating these will make our software fail. The other version is also between { }, but with extra ` around them. 

This is to highlight this code within text. It will not make our software fail, but will make the program harder to use. So, both of these should be handled with care, see example below. Last but not least, take care that quotation marks are properly closed.

<img width="311" alt="codecare" src="https://github.com/hedyorg/hedy/assets/127490004/3bdb9047-6b3e-48d6-9c55-4d754aac0416">

You should also try to be careful when translating (what we call) variable names, since a variable name needs to be the same across the program. 
If you want to have two words by a variable name **please do not put spaces in variable names** but use the **_** symbol between your two words. 
In the examples below you see pieces of code with lots of variables, for example: **choice**, **open_spot** and **spot_1** and their translation from English to another language. 
Notice the **_** and that the translated name is keept overall the same. 

![variables1](https://github.com/hedyorg/hedy/assets/127490004/68bf799c-6553-4056-9b1c-878df116af50)
![variables2](https://github.com/hedyorg/hedy/assets/127490004/d0611de3-7cfb-4107-9364-ed0db18d08f7)
![variables3](https://github.com/hedyorg/hedy/assets/127490004/5134eaae-ce9f-44bf-a364-8a7dab12166d)
![variables4](https://github.com/hedyorg/hedy/assets/127490004/ce7d17af-098b-4d1a-8f04-dc96073cbf79)


# How to help translate Hedy - with programming experience

The easiest way to translate Hedy is by using the translation website of Weblate. You can find it [here.](https://weblate.org/en/) 
The first time you'll are on the Weblate page you will see something like this: 

<img width="1416" alt="firstimag" src="https://github.com/hedyorg/hedy/assets/127490004/f6ee110d-9b80-4552-9023-8ef9ac72ccfb">

You see many projects you can support by translating, one of them is Hedy. 
If you see a lock behind its name that means that Hedy is locked for maintenance and translation is (partially) impossible. 
We will try to prevent this as much as possible. 
You can click on Hedy to start with this project. 
You can see different components within Hedy you can work on. 
For example you can choose **Adventures**:

<img width="1422" alt="posibilities" src="https://github.com/hedyorg/hedy/assets/127490004/7e5854eb-f868-4bc9-872c-cb284aefa247">

On this page you see the progress of every component calculated over all languages. 
At the time this screenshot was made for example **Tutorials** were translated for 76 %.
Click on **Languages** top left to get to this:

<img width="1424" alt="languageslist" src="https://github.com/hedyorg/hedy/assets/127490004/b03077f8-2822-47b9-8ec1-268f77e21dc0">

You can choose your language and start translating, choose **Browse**:

<img width="1418" alt="translate1" src="https://github.com/hedyorg/hedy/assets/127490004/4e45f460-acb3-4a92-b114-303e9c073cf6">

You might want to try some specific checks failing or choose the string you want to translate. 

<img width="1168" alt="translatefcheck" src="https://github.com/hedyorg/hedy/assets/127490004/fe99eeca-df9a-4a1d-a1ab-281121d4a7f7">
<img width="1161" alt="choosestring" src="https://github.com/hedyorg/hedy/assets/127490004/9e6469d7-7855-40ab-b484-b4c279d3e494">

# How to help translate Hedy - troubleshooting 

This is how your Hedy translation is processed. If you are ready with your work, just save it and Weblate will generate a **pull request (PR)** for you, and we will accept that when we can. 
If your PR is merged, you can immediately see it on the test environment: hedy-alpha.herokuapp.com.

![Slide1](https://github.com/hedyorg/hedy/assets/127490004/ece2dc85-74a9-4761-ab58-97882fa4c0c9)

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

### Fixing Weblate Merge snippet errors

Sometimes, translators make mistakes in the code snippets, often small syntax issues such as a missing quote or a misspelled variable name. Sadly at this point, Weblate does not run our tests so the translators do not get feedback. There are two options to fix this:

- With code: You can pull the branch locally and fix the issues or even use the GitHub website. However, there are a few things to be aware of. If new changes occur in Weblate, it will force push and your commits will be gone! This is not really a problem, because you will have the commits locally and you can repush them. But if you are making complex changes, you can also consider pausing Weblate, but of course that can be annoying to translators.

- Within Weblate: Search the snippet and fix it there. A bit more hassle but there will not be conflicts and also no force push issues.

<img width="1176" alt="filechanges" src="https://github.com/hedyorg/hedy/assets/127490004/dcbf6371-2b1f-4911-8f11-691ca799c946">
<img width="1157" alt="fix" src="https://github.com/hedyorg/hedy/assets/127490004/ab5e5c7f-64fa-4b35-8a38-624941baf9f2">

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


