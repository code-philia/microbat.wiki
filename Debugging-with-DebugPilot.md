## Step 1 : Set up `Microbat`

Clone the `Microbat` and go to branch `stepwiseProp`:
```
git clone https://github.com/llmhyy/microbat.git
cd microbat
git checkout stepwiseProp
```
Set up `Microbat` following the instruction in [Microbat](https://github.com/llmhyy/microbat)

## Step 2 : Set up User Directory

Before running `Tregression` as Eclipse Plugin, please set up the user directory for VM runner.

In `Run Configuration` -> `Eclipse Application` -> `Arguments` -> `VM Arguments`, please add the following argument: 

```
-Duser.dir=<path to microbat>
```

`<path to microbat>` should be the absolute path of `git\microbat\microbat`

<p align="left">
  <img src="https://github.com/llmhyy/tregression/assets/54923229/c07b57a1-6cc6-4155-89e8-87ed1cbd7c76"  width="600" >
</p>

Then you can run `Microbat` as Eclipse Application

## Step 3 : `DebugPilot` Configuration

Configuration of `DebugPilot` can be found in `Window` -> `Preference` -> `Debug Pilot Setting`

<p align="left">
  <img src="https://github.com/llmhyy/tregression/assets/54923229/1d1443f2-d998-4438-ba06-53530b6fd3cd"  width="600" >
</p>

### Probability Propagation Method

Determine how the probability of correctness is propagated
| Probability Propagation Method| Description |
|:------------: |:--------------|
| None | Do not perform probability propagation |
| SPP_RANDOM| Step-wise probability propagation with random factor |
| SPP_COST | Step-wise probability propagation with factor based on computational cost |
| **SPP_CF (Default)** \*| Step-wise probability propagation with factor based on computational cost and user feedback|

### Path Finding Method

Determine how the suggested path is constructed
| Path Finding Method | Description |
|:------------: |:--------------|
| RANDOM | Construct random path. If use `RANDOM`, probability propagation is not needed so that it can be set to `None` |
| Greedy | Construct path based on greedy strategy |
| Dijkstra| Construct path based on dijkstra algorithm |
| **DijkstraExp (Default)**| Combination of greedy and dijkstra which give the most reasonable path |

### Root Cause Locator

Determine how to locate the root cause

| Root Cause Locator | Description |
|:------------: |:--------------|
| PROBINFER| Used when `ProbInfer` is selected in probability propagation method |
| SPP | Used when `SPP` series are selected in probability propagation method |

## Step 5 : Run `DebugPilot`

### Step 5.1 : Output Selection

Generate the trace by following regular `Tregression` process

Select the output of the program, which is assumed to be wrong:

| Situation | Selection |
|:------------: |:--------------|
| <img src="https://github.com/llmhyy/microbat/assets/54923229/72f98175-98cc-4ee5-87c8-fde472a54f0b"  width="300" > | If a wrong variable is found, then check the output variable and then click the Outputs button to indicate the selected variables are wrong |
| <img src="https://github.com/llmhyy/microbat/assets/54923229/3fff0970-9be5-4fae-8b5c-cd59837b1fdc"  width="300" > | If the last step is already in a wrong branch, you may click the control button and then click the output button to indicate that the step is in wrong branch |

### Step 5.2 : Construct Path
After selecting the outputs, you may click the debug pilot button on tool bar to construct a path

<p align="left">
  <img src="https://github.com/llmhyy/microbat/assets/54923229/ea9eb506-26c5-492c-b341-9444c3b8f33e"  width="300" >
</p>

In the path view, you can observer the suggested path.

<p align="left">
  <img src="https://github.com/llmhyy/microbat/assets/54923229/428ba5dc-9b8e-45bb-aef9-322bcf01000b"  width="600" >
</p>

### Step 5.3 : Give Feedback

Please follow the path one by one to check is the feedback accurate. If an inaccurate feedback is given, you can give the ground truth feedback. 

`Debugpilot` will assume the step user giving feedback is the first wrong prediction, such that every step before the target step will be considered as accurate.

Please give the feedback in `Step Property View` and then click the `Feedback` button to submit the feedback:
<p align="left">
  <img src="https://github.com/llmhyy/microbat/assets/54923229/b3d7d58f-747c-4e24-a335-8e0259655373"  width="600" >
</p>

Continue the process until the root cause is found. Then click this end button to end the debugging process
<p align="left">
  <img src="https://github.com/llmhyy/microbat/assets/54923229/03a7c795-5e5b-40de-a5fc-23cfa3cbd036"  width="300" >
</p>
