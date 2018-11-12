Solution objects represent the solution computed by a planning [algorithm](Algorithms), and they can be used by the agents to decide how to behave in an uncertain environment with limited resource availability. For example, a solution can be a policy describing the action to execute depending on the environment state. Other examples are collections of policies and finite-state controllers. The toolbox provide generic data structures which represent such solutions, and below we discuss them in more detail for both Markov Decision Processes and Partially Observable Markov Decision Processes.


# Solutions for Markov Decision Processes
The solution corresponding to an agent is defined by an MDPSolutionFinite object, which provides a `getPolicy()` method that returns a policy that the agent should execute. We can distinguish two types of solutions, for which we provide an overview below.

![MDP solution](https://github.com/erwinwalraven/ConstrainedPlanningToolbox/blob/master/images/solution_mdp.png)

### Individual policy
**Class:** directly implemented by policies (see next section)

If the agent has one single policy to execute, then the MDPSolutionFinite object can be seen as a wrapper around the policy, and the call to `getPolicy()` immediately returns the policy.

### Set of policies
**Class:** solutions.MDPPolicyFiniteSet

The MDPPolicyFiniteSet class represents a solution in which an agent has a set of policies with corresponding probabilities. Upon calling the `getPolicy()' method, the solution object samples a policy from the distribution, which it subsequently returns. Each policy in the set should be represented by an MDPPolicyFinite, which we discuss below.


## Policies
Policies are represented by an MDPPolicyFinite object. This is an interface that contains the method getAction(t,s), which should return the action to be executed in state s at time t. Currently there are two implementations of the policy interface available, which we discuss below. The structure of the interface and the implementing classes is also visualized in the second figure.

![MDP policy](https://github.com/erwinwalraven/ConstrainedPlanningToolbox/blob/master/images/policy_mdp.png)

![MDP policy implementations](https://github.com/erwinwalraven/ConstrainedPlanningToolbox/blob/master/images/policy_mdp_implementations.png)

### Deterministic policy
**Class:** solutions.MDPPolicyFiniteDet

**Relation to solution object:** The MDPPolicyFiniteDet class also implements the MDPSolutionFinite interface, and contains a function getPolicy() which returns itself.

The getAction(t,s) method returns the action to be executed in state s at time t.


### Stochastic policy
**Class:** solutions.MDPPolicyFiniteStochastic

**Relation to solution object:** The MDPPolicyFiniteStochastic class also implements the MDPSolutionFinite interface, and contains a function getPolicy() which returns itself.

The getAction(t,s) method samples an action from the distribution represented by the stochastic policy, and it returns this action. Calling getAction(t,s) multiple times for the same t and s may give different actions due to the stochastic nature of the policy.


# Solutions for Partially Observable Markov Decision Processes

* vector-based policy
* deterministic policy graph
* stochastic finite-state controller
* set of policies
