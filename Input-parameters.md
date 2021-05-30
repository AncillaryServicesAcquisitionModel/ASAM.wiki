| parameter 	| value 	| description 	|  	|  	|
|-	|-	|-	|-	|-	|
| simulation_name 	| string 	| name of simulation 	|  	|  	|
| start_day 	| integer 	| start day of simulation 	|  	|  	|
| start_MTU 	| integer {>0,  <= 96} 	| start MTU of simulation 	|  	|  	|
| number_steps 	| integer {>0,  <= 96} 	| number of simulation steps 	|  	|  	|
| run_RDM[y/n] 	| string {y, n}  	| include redispatch in simulation   (yes/no) 	|  	|  	|
| run_IDM[y/n] 	| string {y, n}  	| include intra-day market in   simulation (yes/no) 	|  	|  	|
| run_DAM[y/n] 	| string {y, n}  	| include day-ahead in simulation   (yes/no) 	|  	|  	|
| run_IBM[y/n] 	| string {y, n}  	| include imbalance in simulation   (yes/no) 	|  	|  	|
| run_BEM[y/n] 	| string {y, n}  	| include balancing energy market   in simulation (yes/no) 	|  	|  	|
| seed 	| {None, integer} 	| if not none, the randomness is   hold steady to make simulations better comparable 	|  	|  	|
| forecast_errors 	| string {exogenious,   from_scenario} 	| exogenious: forecast errors are   provided in excel tab 'forecast errors<br>     from scenario: forecast errors are included in da_residual_load time series   dataframe 	|  	|  	|
| congestions 	| string {exogenious,   from_scenario} 	| exogenious: congestions are   provided in excel tab congestions<br>     from scenario: congestions are included in da_residual_load time series   dataframe 	|  	|  	|
| residual_load_scenario 	| string {scenario name of   da_residual_load tab,flat_resload_profile, 24h_residual_load_profile} 	| scenario name of   da_residual_load tab: residual load time series used<br>     flat_resload_profile: 80% system generation capacity used as constant   day-ahead residual load.<br>     24h_residual_load_profile: hard-coded profile between 60 and 90% of system generation   capacity 	|  	|  	|
| save_intermediate_results[y/n] 	| string {y, n}  	| if yes: save all market   statistics of intermediate simulation steps 	|  	|  	|
| plots_during_simulation 	| string {at_end, every_step,   every_change} 	| When (and how often) to plot   simulation results 	|  	|  	|
| solver_name 	| string {cbc, glpk, gurobi,   cplex}  	| solver name supported by PyPSA   and installed on your machine or server 	|  	|  	|