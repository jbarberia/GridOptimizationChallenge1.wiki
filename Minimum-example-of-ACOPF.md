```julia
# Read file
goc_data = parse_c1_files(
    "scenario_1/case.con",
    "scenario_1/case.inl",
    "scenario_1/case.raw",
    "scenario_1/case.rop",
    scenario_id="scenario_1")
network = build_c1_pm_model(goc_data)

# Solve model
result = solve_model(
    network,
    PM.ACPPowerModel,
    nlp_solver,
    build_opf_branch_thermal_limit_soft,
    ref_extensions=[ref_c1!],
    setting = Dict("output" => Dict("branch_flows" => true, "duals" => true)) # Compute branch flows & duals
)

# Update and correct solution
update_data!(network, result["solution"])
correct_c1_solution!(network)
```


