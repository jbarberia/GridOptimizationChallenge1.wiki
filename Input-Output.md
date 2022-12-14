There are a lot of useful functions in [PowerModelsSecurityConstrained](https://github.com/lanl-ansi/PowerModelsSecurityConstrained.jl). This wiki tries to be a short resume of common operations.

# File Handling

## Read a file
There are 4 inputs files:
* case.con: PSSE contingency file.
* case.inl: PSSE generator reponse file.
* case.raw: PSSE power flow raw data (network structure).
* case.rop: PSSE generator cost file.

```julia
goc_data = PMSC.parse_c1_files(
    "scenario_1/case.con",
    "scenario_1/case.inl",
    "scenario_1/case.raw",
    "scenario_1/case.rop",
    scenario_id="scenario_1")
network = PMSC.build_c1_pm_model(goc_data)
```

## Write a solution
There 2 types of output files:

* solution 1: Base case data report.
* solution 2: Contingencies data report.

### Solution of type 1 (base case)
```julia
sol1 = PMSC.write_c1_solution1(network, solution_file=solution_path_1)
```


### Solution of type 2 (cotingency)
```julia
open(solution_path_2, "a") do sol_file
    sol2 = PMSC.write_c1_solution2_contingency(sol_file, network, result["solution"])
end
```


# Evaluation
The evaluation of the solution files is done trough [the GOC evaluation script](https://github.com/GOCompetition/Evaluation):

```bash
python ~/.python/Evaluation/test.py scenario_1/case.raw scenario_1/case.rop scenario_1/case.con scenario_1/case.inl solution_1.txt solution_2.txt summary.csv detail.csv
```

The `detail.csv` is a file with the objective, penalizations, infeasibilities and violations of each case (base case + contingencies)







