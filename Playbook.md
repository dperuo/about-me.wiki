Hello and welcome to my playbook. It details how I to build projects. It's a living document that updates often. Hat tips to [thoughtbot](http://playbook.thoughtbot.com/) and [Hanno](http://playbook.hanno.co/) for the idea.

<!-- TOC -->

- [Value Convention over Configuration](#value-convention-over-configuration)
- [Keep Things Simple and Easy to Understand](#keep-things-simple-and-easy-to-understand)
- [Done Is Better Than Perfect](#done-is-better-than-perfect)
- [Work Autonomously, Take Ownership](#work-autonomously-take-ownership)
- [Ask Questions, Give Answers](#ask-questions-give-answers)
- [Don't Repeat Yourself](#dont-repeat-yourself)
- [Automate Everything](#automate-everything)
- [Code Should Do One Thing Well](#code-should-do-one-thing-well)
- [Code Should Be Explicit](#code-should-be-explicit)
- [Use the Best Tool for the Job](#use-the-best-tool-for-the-job)
- [Keep the End User in Mind](#keep-the-end-user-in-mind)

<!-- /TOC -->


<a id="markdown-value-convention-over-configuration" name="value-convention-over-configuration"></a>
## Value Convention over Configuration

Use https://en.wikipedia.org/wiki/Convention_over_configuration[sensible defaults], common architectures, and common styleguides across all projects.



<a id="markdown-keep-things-simple-and-easy-to-understand" name="keep-things-simple-and-easy-to-understand"></a>
## Keep Things Simple and Easy to Understand

Look for simple, elegant solutions. Look for future-proof solutions. Subtract and delete before adding new code. The best solutions https://www.youtube.com/watch?v=r2CbbBLVaPk[look like magic] and should https://en.wikipedia.org/wiki/Principle_of_least_astonishment[Just Work(TM)].



<a id="markdown-done-is-better-than-perfect" name="done-is-better-than-perfect"></a>
## Done Is Better Than Perfect

Perfection takes too long. Iterate https://www.youtube.com/watch?v=jHyU54GhfGs[often]. Keep the https://en.wikipedia.org/wiki/OODA_loop[feedback loop] as short as possible. https://www.amazon.jobs/principles[Disagree and commit] when needed.



<a id="markdown-work-autonomously-take-ownership" name="work-autonomously-take-ownership"></a>
## Work Autonomously, Take Ownership

No blame. No excuses. Say what you mean, mean what you say, don't be mean when you say it. Deliver as promised. Trust your team to do the same.



<a id="markdown-ask-questions-give-answers" name="ask-questions-give-answers"></a>
## Ask Questions, Give Answers

Communicate with your team. Ask questions, share answers. Avoid silos. Spread knowledge as quickly as possible. Trust your team to do the same.



<a id="markdown-dont-repeat-yourself" name="dont-repeat-yourself"></a>
## Don't Repeat Yourself

Don't reinvent the wheel. Start with existing options and iterate from there.



<a id="markdown-automate-everything" name="automate-everything"></a>
## Automate Everything

Automate everything. This let's you focus on http://calnewport.com/blog/2012/11/21/knowledge-workers-are-bad-at-working-and-heres-what-to-do-about-it/[deep work].



<a id="markdown-code-should-do-one-thing-well" name="code-should-do-one-thing-well"></a>
## Code Should Do One Thing Well

Code should be self-contained and follow https://en.wikipedia.org/wiki/Unix_philosophy[Unix philosophy]:

. Each module and component does one thing well.
. Larger, more complex modules and components build on top of smaller, simplier modules and components.
. All modules and componenets must be "plug-and-play" ready: Adding new modules and componenets to a project must be as simple as importing the appropriate file or folder and wiring it into the project.



<a id="markdown-code-should-be-explicit" name="code-should-be-explicit"></a>
## Code Should Be Explicit

The purpose of your code should be clear, direct, and easy to grok without searching the rest of the codebase. Avoid implied code. Leave no room for confusion or doubt about what your code does.



<a id="markdown-use-the-best-tool-for-the-job" name="use-the-best-tool-for-the-job"></a>
## Use the Best Tool for the Job

Don't put https://en.wikipedia.org/wiki/Square_peg_in_a_round_hole[square pegs in round holes]. Use the right tool for the task at hand.



<a id="markdown-keep-the-end-user-in-mind" name="keep-the-end-user-in-mind"></a>
## Keep the End User in Mind

Users should be the heroes of their own stories. Actions should have a narrative with well-defined beginnings, middles, and ends. http://www.uxbooth.com/articles/10-usability-lessons-from-steve-krugs-dont-make-me-think/[Don't make them think]. Successes should be clearly rewarded. The best narratives http://www.uxbooth.com/articles/progressive-content/[adapt to the user].
