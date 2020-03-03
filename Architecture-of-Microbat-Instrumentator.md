# Goal
Microbat is framework which can dynamically instrument Java bytecode to a target program so that we can keep track of its execution trace. Nevertheless, the instrumentation allows us to both observe and modifying the program runtime behavior. In this stage, we focus more on observing. In the long run, we will move on to modifying and optimizing the runtime execution performance. 
# Agent Architecture
The design for microbat_instrumentator is closed to Observer (Inceptor) Pattern. In this project, we inject agents into the program execution process & listen to favorable events such as when state/execution is reach. To implement this, there are a few types of components need to be identified/defined to do the job. Their relations can be inferred by Fig.1.
- **Observable**: the subject in which we can inject our agents.

- **Injector**: to inject agents into the program execution process.

- **Observer**: There are some observers to listen to different events, but amongst them there is one who does the main job of collecting data from the execution for our specific purpose, let call them Observer Headquarter.

- **Event**: sent from our agents to Observer whenever favorable state/execution is reach, it also implicitly indicates where to inject & why.
![fig1](https://user-images.githubusercontent.com/7779337/75737478-60ae3900-5d32-11ea-94b3-36c5b242b35d.png)
