# Stepwise Probability Propagation (SPP)

## Introduction

SPP also make use of probability to predict the correctness of each variable and each step. Unlike Belief Propagation, SPP aim to solve the root cause finding problem in linear time complexity, which accelerate the speed of finding the root cause and improve the reliability of the debugger. Moreover, SPP also provide explaination for the decision it makes, so the programmer can easily understand how the root cause is found.

***

## Step-By-Step Guildline

The following are the step by step guileline on how to debug using **SPP**
1. Ensure that there is a trace in the `Trace View`, because Microbat will only analize the trace in the `Trace View`.
  <p align="center"><img src="https://github.com/llmhyy/microbat/blob/auto-feedback/microbat/image/traceView.png" width=300></p>

2. Provide the information of the input and output variables.

    - Input variables are the variable that you sure that is correct.
    - Output variable are the variable that you sure that is wrong.
    - For example, for the assertion such as `assertEquals(0, function(x))`, the input variable will be `x` and the output variable will be the return value of `function(x)`

    ### Select Input Variables

    - Enter the trace node that contain the input variables
    - Check all the variable that you think is correct in the `Debug Feedback View`
    - Click the `Inputs` button to submit the selection
    <p align="center":><img src="https://github.com/llmhyy/microbat/blob/auto-feedback/microbat/image/inputs.png" width=500></p>

    ### Select Output Variables

    - Enter the trace node that contain the output variables
    - Check all the variable that you think is wrong in the `Debug Feedback View`
    - Click the `Outputs` button to submit the selection
    <p align="center":><img src="https://github.com/llmhyy/microbat/blob/auto-feedback/microbat/image/outputs.png" width=500></p>

    ### Check Selected Variables

    - There is a `IO` button in `Debug Feedback View` and it will print out the selected input and output variables in console after you click it.
    <p align="center":><img src="https://github.com/llmhyy/microbat/blob/auto-feedback/microbat/image/IO.png" width=300></p>

    ### Clear Selected Variables

    - There is a `Clear IO` button in `Debug Feedback View`. If you select the variable mistakenly, you need to erase all the variable by clicking this button and select again.

    <p align="center":><img src="https://github.com/llmhyy/microbat/blob/auto-feedback/microbat/image/clearIO.png" width=300></p>

3. After selecting the input and output variable, you may click the gear button on toolbar to run the belief propagation:

    <p align="center":><img src="https://github.com/llmhyy/microbat/blob/stepwiseProp/microbat/image/SPP.png" width=300></p>

4. After a node is recommended, Microbat will jump to the node that SPP think is the most posible node to be the root cause. Please give the feedback accordingly:
    - `Correct`: If the node is correct, please check the `yes` button and click the `Baseline` button to submit the feedback.
    - `Wrong Path`: If the node is in the wrong flow, please check the `Wrong-Flow` button and click the `Baseline` button to submit the feedback.
    - `Wrong Variable`: If the node contain wrong variable, please check out those wrong variable in `Variable List` and also check the `Wrong-Var` button. Finally, please click the `Baseline` button to submit the feedback
    - `Root Cause Found`: If the node turned out to be the root cause that cause the error, please click the `Root Cause` button to end the debugging process.

    <p align="center":><img src="https://github.com/llmhyy/microbat/blob/auto-feedback/microbat/image/feedback.png" width=300></p>
    After giving the feedback, please wait for the next result and give the feedback again if needed.