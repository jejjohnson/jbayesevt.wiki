Some snippets for using the Earth2MIP



**Full Loop API**

> This example shows how we can provide an initial condition and then loop through.

* Example with Loop - [Source - Earth2MIP](https://github.com/NVIDIA/earth2mip/blob/main/examples/utils/workflows/dlwp.py)
* Example with Loop & PSD Decomposition - [Earth2MIP](https://github.com/NVIDIA/earth2mip/blob/main/examples/utils/workflows/fcn.py) | [Earth2MIP](https://github.com/NVIDIA/earth2mip/blob/main/examples/utils/workflows/fcnv2_sm.py)

***
**Manual Step API**

> Here we show how we can manually step through our TimeStepper.

* [Source - Simple Script](https://github.com/NVIDIA/earth2mip/blob/main/examples/utils/workflows/graphcast_simple.py)
* Run Inference Function - [Earth2MIP](https://github.com/NVIDIA/earth2mip/blob/main/earth2mip/inference_ensemble.py)


***
**Ensemble Inference**

> This is an example of how we can run ensemble inference.

* Simple Example with Earth2MIP - [Earth2MIP](https://github.com/NVIDIA/earth2mip/blob/main/examples/utils/workflows/run_ensemble_model_noise.py)

**Note**: we can manually override the data source within the config by providing a `data_source` argument within the `run_inference` function.

***
**Distributed Setup**

> Here, we show how one can use multiple devices.

* Simple Example - [Earth2MIP](https://github.com/NVIDIA/earth2mip/blob/main/examples/utils/workflows/inference_diagnostic_basic.py)