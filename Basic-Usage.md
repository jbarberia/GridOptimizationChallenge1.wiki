There are a lot of useful functions in [PowerModelsSecurityConstrained](https://github.com/lanl-ansi/PowerModelsSecurityConstrained.jl). This wiki tries to be a short resume of common operations.

# File Handling

## Read a file
There are 4 inputs files:
* case.con: PSSE contingency file.
* case.inl: 
* case.raw: PSSE power flow raw data (network structure).
* case.rop:

```julia
goc_data = parse_c1_files(
    "scenario_1/case.con",
    "scenario_1/case.inl",
    "scenario_1/case.raw",
    "scenario_1/case.rop",
    scenario_id="scenario_1")
network = build_c1_pm_model(goc_data)
```

## Write a solution
There 2 types of output files:

* solution 1: Base case data report.
* solution 2: Contingencies data report.

### Solution of type 1 (base case)
```julia


```


### Solution of type 2 (cotingency)
```julia

```


### 






