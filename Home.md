# Microbat: A Feedback-Based Debugger

Microbat is a feedback-based debugger, which incorporates developers' feedback as partial program specification to recommend a suspicious step in the buggy program execution. In this wiki page, I am going to maintain some important notes for building and using this tool.

## Basic Concepts
### Data and Control Dominance
### Runtime Variable

## Recommendation Stategy

## Evaluation
If you find some passed test case is reported as failed test case in eclipse, you can reset the build path of the project. For now, such phenomenon is highly likely cause by failure to find the corresponding test class.

## Small Tricks on Collecting Trace
Microbat uses JPDA for collecting the runtime trace. Thus, how JPDA collects trace is a blackbox for me. Therefore, I sometimes need to guess how JPDA works and ensure the correct program behavior. I will leave some information here so that the users and followers can know some problems if they met the same problems as what I did.

### Tricks for Framework (Test Case like)
When we are debugging the Java program using a third-party library, Microbat ignores some framework code so that it can reduce the trace size and make trace collection more scalable. In my implementation, I use two runs for collecting trace. The first run is for collecting the statements I interested (note that, not all the code in the project shall be tracked by Microbat). In this step, I can also customize (or reduce) some code statements in third-party library. The second run is for collecting the steps running into the collected statements in the first run. Then, I get the interested trace for now.

In the first run, I set a method entry request to check whether my interested class has been loaded into JVM. If yes, I will start recording the steps. In this setting, everything would be fine if there is no static method invocation appear. Otherwise, the JVM will no longer reply any runtime information to Microbat. Instead, Microbat will wait JVM until it timeout. Thus, it returns an incomplete trace. 

In order to solve the above problem, I need to set both a method entry and a method exit request. Even if we do not need the latter to do anything.

