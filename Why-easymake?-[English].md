# easymake - "almost" another task-runner for bundling, testing and other tasks for node.js

> Nowadays, there are many task-runner’s, boilerplates for fast start of development, but often, even in this case we have to modify, write, understand a bunch of configuration files, and the root of the project often looks like a bunch of different configs. When you are working at different projects even within the same company you can often see it in every project where everything is differently arranged. Before starting to work with it - you first need to read the pile of weighty configs to understand how it is organized.


But I just want to start coding immediately. And just want to write tests, easy to run them, get the coverage. And also get the final bundle.

If you want the same then you may be interested to know about easymake.

I will describe the basic problems in this article whose solution you can find in easymake.

## 1. Speed up! Just start coding.

easymake can be compared with a capsule coffee machine because of its simplicity. By itself, easymake it is not represented any favor for the end user, but presets are vice versa and easymake only provides their execution.

easymake contains executable file with analyzer of command-line parameters, the orchestrator of tasks and API (which is used when performing tasks and working with configuration files).

When is starts executing, the passed parameters are analyzed and the appropriate actions are executed. There is usually either copying configuration files to the project folder or running a task.

A preset contains a set of tasks and a set of configuration files, and list of packages that are required for its execution.

Thus, to start developing with easymake you typically need to make 5 simple steps:

1. `npm init`
2. adding the desired preset in devDependencies (easymake is specified in the dependencies for each preset, there is no need to specify it clearly);
3. specify the name of the preset from step 2 in partition config.easymake.preset of the package.json;
4. if there is a task to create initial project’s structure in preset – execute (for example `easymake --run create-folders`)
5. Run task for make a development bundle (for example `easymake --run bundle`)

**START TO WORK!**

Do you want to test and get coverage? It is not a problem: `easymake --run test-units` (command for default preset)

Do you want to make a bundle for production? It is not a problem: `easymake --run bundle --production` (command for default preset)

> You are only within 5 simple steps from idea to realization with easymake.

## 2. Discipline in the work. We are complying with the accepted approaches and best practices.

I have opened two big projects where I took part   - 12 configuration and additional files: run scripts, bundle, deploy, configuration files of Gulp, Babel, EsLint, Webpack, Karma etc. Scripts uses environment variables, length of the command to make build (like `npm run bundle`) may be more than screen line length. In the other project - 11 files, the tasks are almost the same, but realization is quite different. Run commands are completely different.

Now imagine that you have such projects not 2, but 22. Someone make bundle using Gulp, someone using Grunt; someone is testing with Jasmine, someone with Mocha.

How to control this? Boilerplate? Well, you wrote it, gave it, everybody clone it, began to develop the project, the time goes and configs are grow. You decide to add some rule in linter or change build task or framework for testing - how to synchronize this with existing projects? You need to open each of 22 projects and update the configurations manually and then check them that they are not broken.

In the approach based on easymake’s presets, you make a preset (or use existing) with typical tasks and standard rules, configurations and utilities. Every new project takes this preset and just starts to work in that environment and with those practices that are adopted.

You have found what could be improved? What other steps can be automated? One of the projects has overridden preset’s configuration to make some things better? - Update the preset. Then all projects executes only one command - `npm update` - and they will receive your improvements Immediately.

> One preset is the solution for hundreds of problems in many projects. When you decided the hundred and first - one command - and all teams are using your solution.

## 3. Keep your workspace clean and tidy. I don't want copy-paste anymore.

How to start a project? Of course you need to organize an infrastructure you will be working at. Do you write all configs from scratch every time? Ctrl-C + Ctrl-V (or F5 for fans :)), are you not tired? And when you open the project and there are 5 some .rc in the root?

If you have a preset, all configs lies in it, no garbage in project. If you need something to override of course you can do it as a patch to the desired config file, and if this change is helpful for the preset it will be easy to merge it in them.

> No more copying configs from project to project. Keep the project clean and tidy.

## And now once again about what you get when using easymake:
1. We start working in 5 simple steps.
2. Use preset and comply with the accepted approaches and best practices, improve them quickly and without problems.
3. No copy-pasting configs and it would be better not to see them in the project at all.

## Easymake is only "almost" another task-runner

Maybe it will help you to change your development processes to the best and spend more time on what's really important, and of course get more pleasure from development process. 
<br/>
<br/>
<br/>
In conclusion, I want to say that the project is relatively new and is still under development, but it is stable and actively used personally for now.
<br/>
<br/>
There are 2 presets now: for developing libraries and for developing web applications with _React_. I will be glad if you have a desire to develop your own preset or to improve an existing.

Links to existing presets: https://github.com/madcode-tech/easymake/wiki