Terms:

- Tick. Increment 't'
- (Something. Maybe part of 'tick'. Maybe a kind of transition. New suggestion: 'twist') Renaming/connecting state variables in order to connect pre-defined steps.
- Steps. An atom of computation
  - Optimization
  - Expectations over shocks
  - Transitions. In the sense of computing the next state values from states, shocks and actions. 
- Stages. Can contain multiple steps.
- Period. Contains stages and steps, and one tick at the 'end'.

-------------------

CDC:
 - Build everything from the end.
 - A last period description that includes a definition of _all_ of the variables.
    - Like Dolo's _definitions_.
 - We want in principle for:
    - Each (chunk, stage) has a model file like Dolo's.
    - But each file only contains information that is new compared to its successor (which is subsequent in time).
 - List of solutions built up backwards corresponds to periods.
 - Within each period there are stages and/or steps.

Example file names (in reverse? time order):
 - "step_reward_consume_all".
 - "step_optimize_consumption".
 - "step_expectations_portfolio_construct".
     - Creates portfolio first order condition
 - "stage_portfolio_optimize".
 - "step_expectations_value_construct". Creates expectations that the prior period will want to know.
     - If using VFI, creates value function
     - If using Policy Iteration/EGM, creates marginal value function
 - "transition_consumption_to_portfolio_problem"
 - "transition_consumption_to_consumption_problem"

An example model:

- T element:
    - "step_reward_consume_all"
    - "step_optimize_consumption"
    - "step_expectations_portfolio_construct"
    - "stage_portfolio_optimize"
        - Contains multiple elements
    - "step_expectations_value_construct"
- (T-1) to (T) transition:
    - "transition_consumption_to_portfolio_problem"
- (T-1) element:
    - "step_optimize_consumption"
    - "step_expectations_value_construct"
- (T-2) to (T-1) transition:
    - "transition_consumption_to_consumption_problem"
- (T-2) element:
    - "step_optimize_consumption"
    - "step_expectations_portfolio_construct"
    - "stage_portfolio_optimize"
    - "step_expectations_value_construct"

-------------------------------------

History:

- Earlier discussion about this: #991

--------------------------------------

### Time-varying parameters

CDC [comments](https://github.com/econ-ark/HARK/pull/1221#issuecomment-1413034453)

> But this problem illustrates why my strongly held view is that the default way of building models should be to define a terminal period, then define the problem for , then define the solution for , and so on. Part of the "defining" would be to specify the value for that is period-specific.

#### Scoping parameters

You can share parameters within a tick,
but not across ticks.

Parameters may be shared between stages.

#### But.... the ticks

Placement of the ticks can be flexible -- it depends on what's useful, convenient, or intuitive.