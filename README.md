# mgs3101-group-project-2
Sales Activity &amp; Outcome 

Data Lead Questions (TROY) 
PART 1 
1. In our business case, a row represents a closed sale opportunity. The yes/no outcome is represented by who won the deal and is represented by the unit 1. The numeric outcome is represented by the Opportunity Amount and it represents the financial size of the activity. 
2. All rows (30,000) have the yes/no event, with a win rate of 43.6% and a loss rate of 57.4 for deal sucess. This is important as this sets the baselines all models will have to beat.
3. Yes the files joined without losing or duplicating rows this is due to this line of code using how=left which keeps every deal and validate='many_to_one' which crashes the code if duplicates are found, since the program didn't crash it did not find any duplicates

                                        data = (opps.merge(accts, on='Account_ID', how='left', validate='many_to_one')
                    .merge(counts, on='Opportunity_ID', how='left'))

however there are 1940 missing values. The code handles this by utilizing .fillna(0) as shown below 

                                        ['Activities_By_Snapshot'] = data['Activities_By_Snapshot'].fillna(0) 
This is used to fill in for sales activities that may have not been reported

4. Realized_value_USD is derived from won and the amount from the deal , outcome is simply a restatement of won. and closed_date and sales_cycle_days are useless since we are utilzing the snapshotted date.  

If our linear regression model were to utilize Opportunity_Amount_Thousands_USD & Opportunity_Amount_USD it would create a strong misleading fit since the information provided is quite literally the same. This does nothing for our business case since it has recieved no new information. 
