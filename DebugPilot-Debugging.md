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

`DebugPilot` take one failing tase case and the corresponding output, which assumed to be wrong, as input. While the execution trace of failing test case is generated in Step 1. User are required to provide the output of the program in this step.

First, user need to locate the **Output Node** of the Program. Output node mean the last executed step of the program and it usually contains the program output varaible or, in other case, throws exception. User need to determine which case it is.

User are expected to provide the above information in [DebugPilot Feedback View](https://github.com/llmhyy/microbat/wiki/DebugPilot-UI#program-output)