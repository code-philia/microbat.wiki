# DebugPilot Debugging

This page give a step-by-step tutorial how to run DebugPilot

## Step 1 : Set up `Microbat`

Clone the `Microbat` and go to branch `stepwiseProp`:
```
git clone https://github.com/llmhyy/microbat.git
cd microbat
git checkout stepwiseProp
```
Set up `Microbat` following the instruction in [Microbat](https://github.com/llmhyy/microbat)

By following the instructoin. You should know how to generate trace for target project

## Step 2: Specify Program Output

`DebugPilot` take one failing tase case and the corresponding output, which assumed to be wrong, as input. After the execution trace of failing test case is generated in Step 1, user are required to provide the output of the program in this step.

First, user need to locate the **Output Node** of the Program. Output node mean the last executed step of the program and it usually contains the program output varaible or, in other case, throws exception. User need to determine which case it is.

User are expected to provide the above information in `Program Output` section of [DebugPilot Feedback View](https://github.com/llmhyy/microbat/wiki/DebugPilot-UI#program-output)

### Step 2.1: Locate Output Node

First, locate the output node by clicking it in [Trace View](https://github.com/llmhyy/microbat/wiki/DebugPilot-UI#2-trace-view). The corresponding trace node order will be display in `Program Output` section of [DebugPilot Feedback View](https://github.com/llmhyy/microbat/wiki/DebugPilot-UI#program-output):

<div>
<img src="https://github.com/llmhyy/microbat/assets/54923229/22e12f5a-371b-479d-ba8f-7e77150bf795"  width="900" >
<p>For example, if we select trace node 28 in Trace View, then it should be detected in `Program Output` section</p>
</div>

### Step 2.2: Locate Output Variable

If the case is that the program generate a wrong variable as output, you should find it from the variable table above. Please drag it into the box in `Program Output` section:

<div>
<img src="https://github.com/llmhyy/microbat/assets/54923229/997a0ec7-e0c1-45af-8d8a-b9a1d831a37b"  width="600" >
<p>For example, if the read variable `numeric` is wrong, then drag it into the table</p>
</div>

**Important Node**: Please make sure that you only make one variable as output

You can also remove the variable by double clicking it

### Step 2.3: Specify Output Node Should Not Be Executed

If the case is that the output node should not be executed, such as throwing exception, user can just check the `Wrong Branch` button to indicate that:

<img src="https://github.com/llmhyy/microbat/assets/54923229/660ef6cf-e628-4f15-bc54-47c63eecf50b"  width="600" >

**Important Node**: Please make sure that you don't include any variable in the `Program Section` in this case

### Step 3: Run DebugPilot

After you have filling the form in `Program Output`, you may click the `Start DebugPilot` button 
![play_debug_pilot](https://github.com/llmhyy/microbat/assets/54923229/e0cca2c5-5fe6-4617-bcc1-b04ede8daee7) on toolbar to start

`DebugPilot` will propose a root cause and generate a path in [Path View](https://github.com/llmhyy/microbat/wiki/DebugPilot-UI#3-path-view) start from the selected output node to the proposed root cause. The path contain a chain of data/control dependency:

1. Data Dependency: If variable `a` is wrong, then next step to look at will the step where `a` is defined.
2. Control Dependency: If the step `s` should not be executed, then next step to look at will be the branch step that determine step `s` should be executed or not.

User can follow that path to trace back step by step to investigate how the root cause affect program behvior

### Step 4: Exploration

When using the path, you can find out what to explore by clicking the corresponding row in the avaliable feedbacks table
<img src="https://github.com/llmhyy/microbat/assets/54923229/e5a78bd4-14b3-4df9-8119-5f5bdb2601b4"  width="600" >

For example, if we click on the row telling that variable `numerator` is wrong, then you can go to the step where `numerator` is defined.

### Step 5: Correcting DebugPilot

User can debug the program by following the path step by step:

1. If the given prediction is correct, you can go to the next step.

2. If the given prediction is wrong, you can give your own feedback.

DebugPilot is not perfect and it may give wrong predictions. Users may give their own feedback to `DebugPilot`. It can adapt the information to give a more accurate path. When you are following the path and find out that a wrong prediction is given, you may correct it by making your own feedback in `Avaliable Feedbacks` section in [DebugPilot Feedback View](https://github.com/llmhyy/microbat/wiki/DebugPilot-UI#program-output):

<img src="https://github.com/llmhyy/microbat/assets/54923229/4a6d09c4-6088-4261-8bc9-f0f5b3e4f7de"  width="900" >

For example, `DebugPilot` make a wrong feedback on Path 4, where it think that trace node 25 should not be executed. You find out that this step should be executed but there is one varaible `lastChar` is wrong, then you can navigate to `Avaliable Feedbacks` section, check the corresponding feedback and send this message to `DebugPilot` by clicking the `Give Feedback` button at the top-right coner.

As a result, `DebugPilot` take your advice and generate another path that align with your expectation:

<img src="https://github.com/llmhyy/microbat/assets/54923229/0e1356e2-6116-4671-be7b-d0501e104525"  width="600" >

Note: `DebugPilot` assume user give their feedback whenever they encounter wrong prediction as they follow the path. That mean if user give a correcting feedback on Path 4, `DebugPilot` will assume the prediction on Path 1,2,3 are accurate.

Here are all kind of feedback user can give:

| Feedback Type | Meaning |
|:------------: |:--------------|
| CORRECT | This step is correct, meaning that the read variables and the control dominator are correct |
| WRONG PATH | This step should not be exected such that user cannot evaluate whether the variable is correct or not  |
| WRONG VARIABLE | This step contain wrong read variable |
| ROOT CAUSE | This step is the root cause of the bug |

Feel free to explore different possibility of path by trying out different feedback! Because you can always change the feedback back:

<img src="https://github.com/llmhyy/microbat/assets/54923229/ff1ef970-72e9-4017-949a-4bc9a81b4f28"  width="600" >

For example, user later find out that `DebugPilot` is already wrong at Path 2, users are able to correct it anytime. So that don't be afraid that you give a wrong feedback.

## Step 6: Find Out Root Cause

If you find out the root cause, please give a `Root Cause` feedback on that step, that will call an end to the debugging process

## Step 7: Handling Omission Bug (Optional)

It is possible to have omission bug, which means the underlying root cause is code missing. In this case you may not find the root cause because it does not exist. When omission bug is encountered, `DebugPilot` will change to `Omission` mode.

Omission bug is detected whenever user give a `CORRECT` feedback. It is because when user is tracing the wrong variable via dependency and suddenly it becomes correct, it means something is missing. `DebugPilot` will display the range of possible location that the missing code should be located:

<img src="https://github.com/llmhyy/microbat/assets/54923229/ec978204-ef87-4a44-a941-1b9003ebdd37"  width="600" >

For example, trace node 12 is the control dominator of trace node 15, when user give a `WRONG BRANCH` feedback on trace node 15 and `CORRECT` feedback on trace node 12. `DebugPilot` determine that there is a missing code within the range (12, 15) and it is trying help you narrow down the range by proposing  possible root cause within the range. In this example, `DebugPilot` proposed node 14. Please give the feedback accordingly until you find out the place where the code is missing. Range will be narrowed down based on your feedback. When you locate the missing code, please give `ROOT CAUSE` feedback to end the process.

## How To Stop DebugPilot

You can always stop the debugging process by clicking stop button 
![stop_debug_pilot_button](https://github.com/llmhyy/microbat/assets/54923229/55911fd2-d9d5-4a9b-85eb-b23a42bfde43)
on toolbar






