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

PART 2 
Describe at least three patterns you see (for example, which segments have a higher event rate, how a predictor relates to the numeric outcome, which variables correlate most with the yes/no outcome). Which variables look most promising for each model? Does a straight line look reasonable for the numeric outcome 

Visually (graphs) it is difficult to come to a concise conclusion on whether or not one segment is "better" than the other, on a numeric sense (tables) it sheds more light onto what can be interpreted 

Pattern 1: When comparing win rates across the Company Size (Company Size: 43.5% to 43.7%) with the overall rate: the gap compared by each were minor. With win rates being so similar in Company Size this provides us with an interesting weight. When compared to the median values of all the companies, Enterprise can potentially be weighted heavier since its median valuation is $79,200. This is information that can help us determine whether or not a deal is worth taking

Pattern 2: Activities_By_Snapshot has a low but positive correlation towards Winning with 0.15 making it promising (but not strongest) for determining win rate. This low strength makes sense since sales activities are the contact point for how our firms makes transactions. However this does not give us any data on how persuasive and meaningful the deals are to our clients. Making it weaker than other relationships present in this dataset. 

Pattern 3: In lead source, with a win rate ranging across 39% to 49%, there is a clear leader in performance with referrals converting the most wins. However, referrals converts from a small deal pool with the second least deal amount (count not price/dollar amount). This small channel size can be problem-matic to replicate with your every other deal, since it leverages external trust. Even so, using this lets the business focus on where conversions are most likely and helps reps prioritize what lead source to follow.s