This page will help you get started programming on Hedy. Make sure that before you do so, you must get to know the product and project a bit better. You can find this info on the [Wiki homepage](https://github.com/hedyorg/hedy/wiki) We are not served by contributors without a deep grounding in what we are trying to build.

# Contributing to Hedy

The easiest way to get a working development environment to work on Hedy is through [Github Codespaces](https://github.com/features/codespaces).

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?machine=basicLinux32gb&repo=226863521&ref=main&location=WestEurope)

This will open up a VS Code instance in the browser and allow you to work on the Hedy code. This is really useful to quickly make some small and trivial changes without needing to install anything.

Github Codespaces is only free for a certain amount of CPU-hours each month, so if you want to work on Hedy regularly, it might be better to run Hedy on your machine.

# Run Hedy on your machine

If you want to run the website locally and would prefer to use Docker you can build a container with:

```bash
docker build -t hedy .
```

and then you can run the docker container with:

```bash
docker run -it --rm -p 8080:8080 --mount type=bind,source="$(pwd)",target=/app --name hedy hedy
```

After that, you can access bash inside the container with:
```bash
docker exec -it hedy bash
```


Run Hedy on your machine
------------

**With Docker, VSCode and its Remote Container Extension**

VS Code has a great Dev Containers extension that allows you to connect the IDE to a development (docker) container. More info can be found on https://code.visualstudio.com/docs/devcontainers/containers

After opening this repo in VS Code, they will ask whether you want to open this folder in a container. Do this and you will have a working environment in which you can develop Hedy.


**Local installation**

If you are going to contribute to the code of Hedy, you will probably want to run the code on your own computer. For this you need to:
- install Python 3.7 or higher;
- install Microsoft Visual C++ 14.0 or higher, which you can [download here](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
Then, here's how to get started once you have downloaded or cloned the code:

```bash
$ python3 -m venv .env
$ source .env/bin/activate
(.env) $ pip install -r requirements.txt
```

Or if you're on Windows in a powershell window with py launcher installed:
```bash
> py -m venv .env
> ./.env/Scripts/activate.ps1
(.env)> pip install -r requirements.txt
```

If you want to run the website version locally, run:
```bash
(.env) $ python app.py
```
Your local Hedy version should be available on address `http://0.0.0.0:8080/`. It appears that on some Windows machines this address does not work, make sure the server is still running and try visiting the website on `http://localhost:8080/`.

Additionally, some pages are known to give a type error about string concatenation. This can be fixed by creating an environment variable for the "BASE_URL" and setting it to `http://localhost:8080/`.

To run the unit tests:

```bash
(.env) $ python -m pytest
```

To run the front-end tests, you need to install the NPM dependencies (which includes Cypress, the front-end test
framework) first.

```bash
$ npm install
```
**Running the front end tests**

We use [Cypress](https://docs.cypress.io/guides/overview/why-cypress) as our front end testing tool. To run the front-end tests you need to go to `/tests/` first:

```bash
$ cd tests
```
To run all of the tests you can run this command:

```bash
$ npx cypress run
```
For the tests to be truly reproducible, you need to clean the database first and put our tests data there, for that you can need to run the `feed_dev_database.sh` script.

You can also run a particular set of tests on the command line with the following command:

```bash
npx cypress run --spec "[path to test(s)]"
```

An example of running the tests for the login page would be:

```bash
npx cypress run --spec "cypress/e2e/login_page/*"
```
If you want to see the Cypress panel and see the tests visually, you can run this command in the `/tests` folder:

```bash
npx cypress open
```

You will see the Cypress Launchpad in which you should choose to open the End2End testing panel. Afterwards you are able to run all the tests configured in the test suite, as well as adding your own according to [the documentation of Cypress](https://docs.cypress.io/guides/end-to-end-testing/writing-your-first-end-to-end-test).

Do note a few things:
* Run `pybabel` before running the tests as they can also rely on exact labels
* For the same reason, set your app to English
* ensure the `ADMIN_USER` environment variable is set to `admin` before starting the app. e.g.
    ``` bash
    $ . ./.env/bin/activate
    (.env)$ export ADMIN_USER=admin
    (.env)$ python app.py
    ```
If you want to connect Cypress to the online dashboard, use:

```bash
npx cypress run --record --key <key here>
```

To check the front end test coverage, you can run the script:

```bash
./tests/get-code-coverage
```

And then go open the `index.html` file located in `tests/coverage/lcov-report`, for more information about how this all works you can go (here)[https://docs.cypress.io/guides/tooling/code-coverage]

The script will only do its job if all the tests pass successfully! So take that into account.


## Working with translations

For our multilingual web structure we use a combination of YAML files and Babel to deliver language-dependent content.
The content you see in the tabs, mail-templates, achievements, puzzles and quizzes are all stored using YAML files.
All our front-end UI strings, error messages and other "small" translations are stored using Babel.
To help translating any of these, please follow the explanation in [TRANSLATING.md](./TRANSLATING.md).

If you see placeholders with underscores one the website instead of proper texts, like this:

![image](https://user-images.githubusercontent.com/1003685/187742388-27fe3f28-5692-4f42-be0e-93bb9c1131be.png)

That means you will have to run `pybabel` once:

`pybabel compile -f -d translations`

## Adding new translation keys

When adding new content or implementing a feature that requires new translations you need to manually add these translation keys.

When adding YAML translations please add these to the corresponding YAML file in the `/content` folder.
Make sure that you conform to the already existing YAML structure.  As English is the fallback language, the translation should always be available in the English YAML file. Feel free to manually add the translation to as many languages as you know, but don't worry: otherwise these will be translated by other contributors through Weblate.

When adding new Babel translations the implementation is a bit more complex, but don't worry! It should all work fine with the following steps:
1. First we add the translation "placeholder" to either the front-end or back-end
    * When on the front-end (in a `.html` template) we do this like this: `{{ _('test') }}`
    * Notice that the `{{ }}` characters are Jinja2 template placeholders for variables
    * When on the back-end we do this like this: `gettext('test')`
2. Next we run the following command to let Babel search for keys, it is important to locations and sort the output to minimize merge conflicts:
    * `pybabel extract -F babel.cfg -o messages.pot . --no-location --sort-output`
3. We now have to add the found keys to all translation files, with the following command:
    * `pybabel update -i messages.pot -d translations -N`
4. All keys will be automatically stored in the /translations folder
5. Search for the .po files for the languages you know and find the empty `msgstr` for your added key(s)
6. Add your translations there, the other translation will hopefully be quickly picked up by other translators
7. If you want to test it locally, run:
    * `pybabel compile -f -d translations`
8. This action will also always be run on deployment to make sure the translations are up-to-date

## Solving common merge conflicts
When working on an issue in a branch it might happen that the main branch is updated before your contribution is finished.
If you create a Pull Request it is possible that GitHub returns _merge conflicts_:
you've worked on the same code as the updated part of main and GitHub in uncertain on which code to keep when merging.
Always make sure that there are no merge conflicts when setting your PR to _Ready for Review_.
In this section we describe the most common merge conflicts and how to solve them:

- Conflict with `generated.css`
- Conflict with some (or all of the) `.po files`
- Conflicts with 'appbundle.js' and `appbundle.js.map`

#### Conflict with `generated.css`
When having a merge conflict with the `generated.css` file this is probably the result of you working on CSS code and updating files with the Tailwind script.
While working on this the file is updated on the `main` branch as well. In this case you can simply accept your own branch when a conflict occurs.
If your PR still needs a review, make sure to run the Tailwind script again after the conflicts are solved.
Don't worry if you make a mistake here, the files are always generated again on deploy so they are always up-to-date on the live server.

#### Conflict with some (or all of the) `.po files`
When having a merge conflict with (some of) the `.po` files this is probably the result of you working with the Babel translations.
When adding a new translatable string all `.po` files are updated and the `_Last revision_` header of each file is updated as well.
As Weblate automatically updates these files as well it might happen that another branch already merge into main triggered Weblate, resulting in merge conflicts in your branch.
These headers don't have influence on the functionality, but it is good practice to keep the main branch header when solving these conflicts.
The `.po` files are **not** generated on deploy, so we must be careful to correctly merge these.

#### Conflict with `appbundle.js` and `appbundle.js.map`
When having a merge conflict with the `appbundle` files this is probably the result of you working on TypeScript code and updating the files.
While working on this the file is updated on the `main` branch as well. In this case you can simply accept your own branch when a conflict occurs.
If your PR still needs a review, make sure to run the TypeScript script again after the conflicts are solved.
Don't worry if you make a mistake here, the files are always generated again on deploy so they are always up-to-date on the live server.

## Python code styling
As this project is growing and multiple people are working on it, we want to move to a more uniformly styled code base. We choose to stick to PEP8 guidelines, with the exception of a max line length of 120 characters instead of 79. To ensure your code adheres to these guidelines, you can install the pre-commit configuration to automatically check modified code when you make a commit. Installing this pre-commit hook has to be done manually (for security reasons) and can be done using the following commands. The pre-commit hook is available for installation once you run `requirements.txt`:

```bash
(.env) $ pre-commit install
```

After this, every modification you commit will be linted by flake8 according to the configuration in setup.cfg. If there are any issues with your code, you can fix these manually using the output, or alternatively use autopep8 to solve these issues automatically (although autopep8 can't fix some issues). If you want to do this, install autopep8 using `pip install autopep8` and run `autopep8 --in-place --max-line-length=120 [your-file]`.

If you want, you can bypass the pre-commit check by adding a no-verify flag:
`git commit -m "your message" --no-verify`

When you push code to the repository or make a pull request, a Github Actions workflow will also automatically check your code. At the moment failing this check does not prevent from merging, as there is still some work to do to make the entire codebase compliant. However, it is appreciated if your modifications of new code follow PEP8 styling guidelines. Keep the Boy Scout Rule in mind: always leave the code better than you found it!

## Working on the web front-end in TypeScript/JavaScript
Part of the code base of Hedy is written in Python, which runs on the server.
The parts that run in the browser are written in TypeScript, and are compiled to
JavaScript.

So that most people won't have to install special tools, the generated
JavaScript code is checked in. However, if you are working on the browser code,
you need to edit the TypeScript source files and regenerate the JavaScript
bundle by running:

```
# You only need to run 'npm ci' once to install the tools
$ npm ci

# Afterwards run this (requires Python virtual environment):
(.env) $ build-tools/heroku/generate-typescript --watch
```

The `--watch` parameter makes the command keep looking for changes and automatically updating the files.
It's a good idea to keep it running while you are working on the front-end code.
If you just want to run the code once, simply remove this parameter.
Make sure to reload your browser (and work in incognito mode) to see the changes.
These files are also automatically generated on deploy, so don't worry if you forget to generate them.

## Working on the web front-end in Tailwind

All the styling in our front-end HTML templates is done using the [Tailwind
library](https://tailwindcss.com/docs/installation).  This library has generated
classes for styling which we can apply to HTML elements.

You normally do not need to think about this. During development, a multi-megabyte
CSS file will be served that contains most classes. During deployment, a minimized CSS
file is automatically produced.

You may need to regenerate the development CSS file if you want to do one of the following things:

* Use a *conditional* Tailwind class (for example, a class that starts with `hover:`).
  Write the class in the HTML, then regenerate the CSS.
* Add custom classes to `styles.css`.

Run the following command to regenerate the development CSS file:

```bash
$ ./build-tools/heroku/tailwind/generate-development-css
```

For all possible styling classes and more, take a look at their [website](https://tailwindcss.com).

If you want to combine different Tailwind classes into one class or one element,
we can do this in the `/build-tool/heroku/tailwind/styles.css` file.  By using
the `@apply` attribute we can assign classes to other styling. For example, we
styled the `<h1>` element with multiple Tailwind classes like this:

```css
h1 {
  @apply font-extralight text-4xl;
}
```

If you want to use styling without running a Tailwind build and without using
Tailwind classes, add it to `static/css/additional.css` file. But please, try to
use the Tailwind classes as much as possible as these are optimized and keep our
code base consistent and readable.

Also, please refrain from using inline CSS styling, as this makes the templates
hard to read, maintain and alter.

## Testing Admin facing features locally

For some things like making classes you need a teacher's account which you might want to test locally.
For that you can use the account `teacher1` which is stored in the local database.

If you want to try Admin features locally (for example, marking accounts as teacher or updating tags) you have to run Hedy with the environment variable `ADMIN_USER` set to your username, e.g. `ADMIN_USER=teacher1`. It works a bit differently in each IDE, this is what it looks like for PyCharm:

![image](https://user-images.githubusercontent.com/1003685/152981667-0ab1f273-c668-429d-8ac4-9dd554f9bab3.png)


# How to access query logs?


### Prerequisites

Ask someone in the team for the credentials of the `hedy-logs-viewer` IAM user. Add the following to the
`~/.aws/credentials` file:

```
[hedy-logs-viewer]
aws_access_key_id = AKIA**********
aws_secret_access_key = ***********
```

Install RecordStream (`recs`) using one of the methods described [here](https://metacpan.org/pod/App::RecordStream).
`lnav` is not the *best* tool, but it's usable for now.

Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv1.html).

### Usage

Run:

```
$ tools/view-logs <APP> <YYYY-MM-DD>

# Example:
$ tools/view-logs hedy-beta 2021-05-10
```

NOTE: Time stamps will be in UTC.

The `view-logs` tool will give you a RecordStream command line to paste into shell.


### Directly pulling S3

We store programs for logging purposes on s3. If you want to access the logs, you can use this command (if you have AWS access, mainly this is a note to self for Felienne!):

`aws s3 sync s3://hedy-parse-logs/hedy-beta/ .`

Likely you will have to first set your AWS credentials using:

`aws configure`

You can fetch these credentials here: https://console.aws.amazon.com/iam/home?#security_credential

# Server configuration

A place to start recording all the special config that needs to be set to make this
server work.

## Config via environment variables

AWS credentials and setup:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_DYNAMODB_TABLE_PREFIX
```

JSONbin credentials and setup:

```
JSONBIN_COLLECTION_ID
JSONBIN_SECRET_KEY
```

HTTP redirect:

```
REDIRECT_HTTP_TO_HTTPS
```

Email:

```
MAILCHIMP_AUDIENCE_ID
MAILCHIMP_API_KEY
BASE_URL
```

A/B testing:

```
PROXY_TO_TEST_HOST
PROXY_TO_TEST_PROPORTION
IS_TEST_ENV
```

App secret (needs to be the same to share cookies between instances):

```
SECRET_KEY
```

To determine if this is the production environment (to avoid requests from e2e tests being considered as such, to avoid any sort of security loopholes):

```
IS_PRODUCTION
```

To set up the port of the app through an env variable (helpful to start multiple instances of the app locally

```
PORT
```

To turn off development mode

```
NO_DEBUG_MODE
```

## Heroku Metadata

This app depends on some environment variables that require Heroku dyno metadata.

Enable using the Heroku CLI:

```
$ heroku labs:enable runtime-dyno-metadata -a <app name>
```


