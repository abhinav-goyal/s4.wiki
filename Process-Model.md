# Process Model

Before understanding the process model, it's important to understand the overall system. 

The top level entity in the S4 world is an Organization (O). It is occasionally called a Domain as well, in a nod to internet terminology.

* Organizations have goals.
* These goals are specified as objective functions to be maximized or minimized.
* In pursuit of these goals, tasks are carried out. These tasks essentially modify the environment to achieve the organization's goals.
* Environment is simply the world external to the Organization. It may be made of allies and adversaries. Mechanism Design and Game Theory are used for dealing with these.
* This whole system can be thought of as a [Control System](https://en.wikipedia.org/wiki/Control_theory). The organization itself can be seen as an [Agent](https://en.wikipedia.org/wiki/Reinforcement_learning).
* An Organization is made of smaller Agents.
* Agents carry out Tasks.
* Tasks belong to three main categories- Sensory (input from the environment), Decision/Process (to react to the situation as per the goals) and Actuation (making the changes required).
* All useful, intelligent agents have these parts. A slave is an agent that has no decision part. An agent that can't be spoken to, or one that can't modify the environment is useless.
* The input, decision/process and actuation for the agents is not the same as that of the Organization. However, there is a way to map the Organization's goals to agents.
* The agent(s) handling input for the O can only talk the language that O is willing to receive messages in. Conversely, the expanse of the O comprises the languages its input agents are capable of.
* The agent(s) handling actuation for O can only perform actions that O are permitted to O.
* If the agents are split so that these actions are performed by different agents, then an internal language comes into play. The actuation of the sensory module involves sending a message to the Decision subsystem in this language. The actuation of the Decision system involves sending a message to the Actuation system so that the resulting action can be carried out.

With this in mind, s4 process model features are as follows

* Agents are processes (threads, to be more precise), in the conventional programming sense.
* Process groups can coalesce to form Sub-Domains.
* s4 Agents can be run on webservers, phones, desktops, things (IoT), et al. These are boundaries where an s4 O talks to the environment. s4 should generate Agents for these target OS-es
* The processing done in response to a message received is modeled as a Pipeline.
* The pipeline steps correspond to Sensory (input), Process ( decision) and Actuation (output)
* Pipeline rules apply - if one stage of the pipeline takes longer, then create new agent(s) to handle it and re-balance pipeline.
* Obviously, not all steps may be required for each message. The input might be too noisy and discarded and the processing step might decide to store information and not perform actuation.

* s4 should generate agents based on the agents' role in the pipeline.
* usability should be part of the objective function used to generate the agents.

