# XML specification
## Rate shift times for Skyline model
Suppose the process starts at time 0, ends at time 4, and there are two rate shift times: 2.5 and 3. This can be seen backwards in time, that is, the origin time is 4 and the shifts are 1 and 1.5 (the end time is 0). In XML we can specify rate shifts backwards in time and set the corresponding entry (it is 5 for removal probability) of reverseTimesArrays input to "true":  

    <parameter name="RemovalProbabilityChangeTimes" id="rTimes" value="1. 1.5 0."/>
    <reverseTimeArrays spec="BooleanParameter" id="reverseTimeArrays" value="false false false false true"/>

<!-- The times can be specified in forward format like this:

    <parameter name="RemovalProbabilityChangeTimes" id="rTimes" value="0. 2.5 3."/>   

In this case, there is no need to specify reverseTimeArrays input which is false by default.  -->

In the above, only one parameter changes through time. If other parameters change through time then you need to specify shift times for each parameter even if for some parameters the times are equal. Make sure you set each entry of the reverseTimeArrays input to true or false. 
<!-- In the case when all the parameters shift at the same times you can use intervalTimes input. 

    <parameter name="intervalTimes" id="allTimes" value="1. 1.5 0."/>

However if there is rho-sampling then rhoSamplingTimes input has to be specified separately even if the times are still the same. Then the entries of the reverseTimeArrays input should either all be true or all be false depending on how you specify times in the intervalTimes input. -->