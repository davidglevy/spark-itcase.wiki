### 2016/05/30 - Progress Updates
- Now have working release pipeline to get code out to central Maven repo
- Switched packages to solutions.deepfield to match release guidelines
- Added some documentation
- Will now begin looking for more things required to "operationalise" this work for real use

### 2016/05/23 - Tasks for Today
- Finish work getting script to run in post build Jenkins
- Find out a way to get the logging of the jetty server to a known location
- Find out why server port isn't starting.
- Get spark job to run remotely!!

### 2016/05/22 - Tasks for today
- Get spark itcase web running on toot-wk-1
- Work out method to fairly automatically deploy code to toot-wk-1
- Update maven project to use proxy like chrome based on config settings.
- Create 2 profiles for use on the example project
- Start working through the examples

**Morning Progress:**
- Got a build running on toot-wk-1 but it's failing on an integration test
- Added a private git repository for my spark-itcase work. Woo hoo.
- Having huge issues with Eclipse; every time it detects that git is being used on a project it falls into a miserable heap.
- Will try upgrading it - don't seem to recall this much pain last time.
- Need to make the RunUtil tests agnostic to system: one command for unix and one command for windows.

**For the Afternoon:**
- Continue trying to get eclipse working well with git
- Get Jenkins building the code and deploying the zip
- Write a kill script to stop the spark-itcase server after an integration build
- Update the maven project to use a proxy