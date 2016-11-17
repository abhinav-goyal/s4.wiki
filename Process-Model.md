# Process Model

* Organizations have goals.
* These goals are specified as objective functions to be maximized or minimized.
* In pursuit of these goals, tasks are carried out. These tasks essentially modify the environment to achieve the organization's goals. 
* Environment is simply the world external to the Organization. It may be made of allies and adversaries. Mechanism Design and Game Theory are used for dealing with these.
* This whole system can be thought of as a [Control System](https://en.wikipedia.org/wiki/Control_theory) or an [Agent](https://en.wikipedia.org/wiki/Reinforcement_learning)
* Tasks are carried out by Agents.
* Tasks belong to three main categories- Sensory (input from the environment), Decision/Process (to react to the situation as per the goals) and Actuation (making the changes required)
* Agents will also have these parts. The input, decision/process and actuation for the agents is not the same as that of the Organization. However, there is a way to map the Organization's goals to agents.
* The agent(s) handling input for the O can only talk the language that O is willing to receive messages in.
* The agent(s) handling actuation for O can only perform actions that O are permitted to O.
* If the agents are split so that these actions are performed by different agents, then an internal language comes into play. The actuation of the sensory module involves sending a message to the Decision subsystem in this language. The actuation of the Decision system involves sending a message to the Actuation system so that the resulting action can be carried out.
* Agents are processes (threads, to be more precise), in the conventional programming sense.
