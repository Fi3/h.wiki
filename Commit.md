# COMMIT
## Index
* [Glossary](#glossary)                                                                                                                                                                                                                                                                                                      
* [Commit messages](#messages)                                                                                                                                                                                                                                                                                               
  * [7 rules](#always-follow-the-7-rules:)                                                                                                                                                                                                                                                                                    
  * [Save your work](#save-your-works:)                                                                                                                                                                                                                                                                                       
  * [Why not how](#why-not-how:)                                                                                                                                                                                                                                                                                              
  * [Self explenatory messages](#self-explenatory-messages:)                                                                                                                                                                                                                                                                  
  * [Future changes](#future-changes:)                                                                                                                                                                                                                                                                                        
  * [Context key words](#common-commit-key)                                                                                                                                                                                                                                                                                   
  * [Notes](#notes)                                                                                                                                                                                                                                                                                                           
  * [Example](#if-you-are-looking-for)                                                                                                                                                                                                                                                                                        
* [Git flow](#flow)                                                                                                                                                                                                                                                                                                          
  * [Atomic changes]()                                                                                                                                                                                                                                                                                                        
  * [Hot fix]()                                                                                                                                                                                                                                                                                                               
  * [New realeses]()  

## Glossary

**Fix**: solve an unexpected behaviour of the software can be composed of one or more tasks\
**Feature**: add a new functionality, or improve an already existing functionality can be composed of one or more tasks\
**Task**: represent the smallest unit of work or a commit\
**Release**: TODO (versioning)

Fix and Feature can impact more than one project, tasks no.

**Example of feature:**\
Implement a sidebar: the must have 3 buttons that redirect to A B and C, the sidebar must show the total user’s Xs\
Taks:
1. Create style and layout buttons
2. Create style and layout for field that show total Xs of the user
3. Create style and layout for sidebar
4. API to fetch total Xs of users
5. Sidebar logic
6. Implement the sidebar

In this example we have 6 tasks, the first 3 can be done in parallel then we can do sequentially 4 5 and 6. The first 3 tasks can belong to a design project or to a front-end project, the 4 belong to a back-end project and 5 and 6 belongs to a front-end project

**Example of feature:**\
Improve the loading time for D: when D is opened we need to compute A and B this is pretty slow because of N and can be a problem for Y because … We compute A and B when the page is first loaded and save the values.\
Tasks:\
Improve the loading time for D

In this example we have just a task for feature. This is a feature because we are just improving something not changing an unexpected behaviour.

## Messages
### Always follow the 7 rules:
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters (never before 72)
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how (sometimes also how)

A good commit message should make sense if appended to `If applied, this commit will…`

For example:\
GOOD: If applied, this commit will... refactor subsystem X for readability\
BAD: If applied, this commit will... fixed bug with Y

### Save your works: 
If at the and of the day your task is not ready just commit and use has commit message `.` but when you finish the task remember to rebase with `git reabse -i …` and push with `git push -f ..`!

### Why not how:
In most cases, you can leave out details about how a change has been made. Code is generally self-explanatory in this regard (and if the code is so complex that it needs to be explained in prose, that’s what source comments are for). Just focus on making clear the reasons why you made the change in the first place the way things worked before the change (and what was wrong with that), the way they work now, and why you decided to solve it the way you did.
A common mistake is to just document how the code has been written, without describing why the developer chose to do it that way. Sometimes could be useful to describe the overall code structure, particularly for large changes, but more importantly describe the intent/motivation behind the changes.

### The commit message should be self explanatory:
Never refer to the ticket number in the commit message, do the contrary. The commit message should be informative also without the ticket. If the commit is for a task that belong to a feature/fix with several task, you should also report what is the feature in the body. And put an “unique reference” to the feature in the subject. So will be easy to see that a bunch of commit belongs to the same feature  just from the subject line. For example a subject line could be: `New sidebar logic ImplementSidebarXYZ` all the subject’s line of the task that belong to the feature Implement sidebare XYZ will end with `ImplementSidebarXYZ`. The references to the feature should be put at the end of the subject and should start with an Uppercase letter. Tasks that belong to feature with just one task shouldn’t add a reference at the end of the subject. The same is valid for fixes.

### A commit can be “incomplete”:
If the code being changed still has future scope for improvements, or any known limitations then mention these in the commit message. This demonstrates to the reviewer that the broader picture has been considered and what tradeoffs have been done in terms of short term goals vs. long term wishes.

### Common commit key words to provide context: (this list can grow: just propose new key words)
**Fix** - for a bug fix. (the task that belong to a fix should start with Fix)\
**Update** - for a backwards-compatible enhancement.\
**Breaking** - for a backwards-incompatible enhancement.\
**Docs** - changes to documentation only.\
**Build** - changes to build process only.\
**New** - implemented a new feature.\
**Upgrade** - for a dependency upgrade\
**Glossary** - changes words to better describe something
**Migrate** - migrate from a lib/build system/ecc ecc to another one

### Initial commit messages:
Just pick one https://blog.no-panic.at/2014/10/20/funny-initial-git-commit-messages/

### Notes:
Try to be MD compliant

### If you are looking for inspiration:
https://github.com/git/git/commits/master?after=ccdcbd54c4475c2238b310f7113ab3075b5abc9c+139
https://github.com/spring-projects/spring-boot/commits/master?after=72b45584eb3e1f43cd817f2684a1de7fde101ce3+34
https://github.com/torvalds/linux/commits/master?after=67b8d5c7081221efa252e111cd52532ec6d4266f+69

### Sources:
https://chris.beams.io/posts/git-commit/  (7 rules)\
https://www.freshconsulting.com/atomic-commits/ (atomic commit)\
https://wiki.openstack.org/wiki/GitCommitMessages#Information_in_commit_messages (git is the only tool you should assume available)

## Flow:

For the project where works less than 3 people just commit directly to master following the above commit rules. For all the project with 3+ people use the below procedure.

### When a dev start to work on a new atomic change (something that is worth a commit or a task) must:
1. Create a new branch with a meaningful name (probably the task in camel case)
2. Work on the branch and do all the commit that he need in order to not risk to lose work
3. Rewrite history with `git rebase -i …` in order to have just 1 meaningful commit (in very very special occasion they can be more than one)
4. Rebase the branch on master with `git rebase master` in order to have a clean merge
5. Pull on github and wait for code review.
6. If code review OK. And Travis OK. Merge in master!

### When an hot fix is necessary in production:
1. Create a branch from production with a meaningful name
2. Work on the branch and do all the commit that he need in order to not risk to lose work
3. Rewrite history with `git rebase -i …` in order to have just 1 meaningful commit (if it is an hotfix should really be just one commit)
4. Do `git rebase production` in order to have a clean merge
5. Pull on github and wait for code review.
6. If code review OK. And Travis OK. Merge in develop!
7. Do `git rebase production`  from `master` in order to update master

### When a new release is ready:
1. Do `git rebase master` from production
2. Tag ??? (TODO versioning)
 
You must never rebase a (feature/fix/hotfix) branch in another (feature/fix/hotfix) branch\
You must never checkout a (feature/fix/hotfix) branch in another (feature/fix/hotfix) branch.\

As a rule of thumb I ask, “Would this be easy to code review?
