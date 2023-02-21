This controller defines a very simple adaptive control Lyapunov function (aCLF) controller for the Control-Affine, Parameter-Affine System that we've studied in the aCLBF work.

## Parameters of the Object
The `aCLFController` object expects to receive:
- `dynamics_model`: A `ControlAffineParameterAffine` dynamical system which will be used to compute things like Lie Derivatives and state dimensions.
- `scenarios`: Currently not used. Normally, this would be a list of `Scenario` objects which describe different parameters that could be governing the system.
- `experiment_suite`: The experiments that are used to evaluate the system. (TODO: Is this incorporated into the loss somehow?)
- `clf_lambda`: This parameter determines the rate of exponential approach to the origin.
- `clf_relaxation_penalty`: The penalty for violating the clf condition in the CvxPyLayers representation of the clf control optimization.
- `controller_period`: Used in simulating forward Vdot.
- `Gamma_factor`: Scalar which is multiplied by the identity matrix to make the `Gamma` variable in the aCLF condition.