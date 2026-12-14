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

Pattern 3: In lead source, with a win rate ranging across 39% to 49%, there is a clear leader in performance with referrals converting the most wins. However, referrals converts from a small deal pool with the second least deal amount (count not price/dollar amount). This small channel size can be problem-matic to replicate with your every other deal, since it leverages external trust. Even so, using this lets the business focus on where conversions are most likely and helps reps prioritize what lead source to follow

Logistic Lead Questions (TROY)
- Report training/test counts and the test accuracy, recall, and ROC AUC for the baseline and the logistic model. Which is better? Why can the baseline's accuracy be misleading here?
- Interpret **at least two odds ratios** in context (for example: "holding the others constant, each additional unit of X multiplies the odds of the event by ___"; values below 1 lower the odds).
- Using the confusion matrices, how many real events did the model miss, and how many non-events did it flag by mistake?
- Using the trade-off table, which share of rows would you flag if acting on a flagged row costs money but a missed event costs far more (or the reverse)? Explain, and report the lift.

1. Training observations: 22500 | Test observations: 7500

                    |TEST ACCURACY|RECALL|ROC AUC|
BASELINE            |0.564|0.000|0.000|0.000|0.50|
LOGISTIC METHOD(0.5)|0.591|0.566|0.268|0.364|0.605|
LOGISTIC METHOD(20%)|0.591|0.567|0.260|0.357|0.605|

Baseline is misleading since it utilizes the most common outcome for every single customer, in this business case this simulates the assumption that every deal is lost. Which is especially evident by the lack of PRECISION, RECALL, AND F1 (all 0.000). 

Logistical model 0.5 is the better model out of all present with a higher recall rate with 0.268 (+0.008 against top 20%) and an F1 with 0.364 (+ 0.007 against top 20%), within this business case this represents that this model had slightly identified more deals won.    

2. Odds Ratio 

predictor              |coefficient_log_odds|  |odds_ratio_per_unit|
Activities_By_Snapshot |0.169|                 |1.184|
Lead_Source_Referral   |0.214|                 |1.238|

Odd ratio compares the liklihood an outcome is in one group versus another. Tells you how much a factor changes the odds of winning a deal 

Out of all of the predictors seen, Activities_By_Snapshot & Lead_Source_Referral have the most significant positive log odds coefficents, this indicates a higher odd of winning when compared to the baseline model (which is Lead_Source_Inbound and simply 1 less activity for Activities_By_Snapshot.)

Specifically with each additional activity this increases the odds of a win by 18.4%. Additionally, if the lead source is referrals, its odds of winning is increased by 23.8%. However this is only applicable when all other predictors are held at constant.  

3. Confusion Matricies
0.5 missed 2394 real events and flagged 670 non-events by mistake 

Top 20% missed 2418 real events and flagged 649 non-events by mistake 

4. A pattern that is recognizable within this trade-off of table lies with recall and precision as  the share of flagged deal increase. Larger quantities of shares leads to an increase in won deals (Recall) captured since there is more deals uncovered. Precision is lowered since the number of flagged deals rose faster than the number of won deals which leads to a diluted rate despite there being more volume 

For our business case missed events cost more since our sales reps are capable of executing multiple deals at deal amounts worth equivalent or more to our rep's annual salaries. Which correlates towards a missed event costing far more than acting.

Understanding this the business should flag 50% shares or 3,750 deals. This means that flagged deals win about 17% more often than the randomly selected deals (43.6%) and has the highest availability of wins.
Pattern 3: In lead source, with a win rate ranging across 39% to 49%, there is a clear leader in performance with referrals converting the most wins. However, referrals converts from a small deal pool with the second least deal amount (count not price/dollar amount). This small channel size can be problem-matic to replicate with your every other deal, since it leverages external trust. Even so, using this lets the business focus on where conversions are most likely and helps reps prioritize what lead source to follow.

PART 5: Combine the models - who do we prioritize? (Business Lead: Jeylian)

1. How much more value does the ranked list reach than random selection? Is that gain large enough to justify building and using the ranking?
The ranked list reached /$60,231,800, while random selection was expected to reach /$24,228,520. This is a difference of $36,003,280. Yes, the gain is large enough to justify using the ranking because the company can reach more value with the same amount of resources.

2. Why rank by expected value (probability x value) instead of probability alone? In your track, does the ranking differ from ranking by probability? Why or why not? (Hint: look at how `Value_Weight_USD` is defined for your track in `load_track`.)
Expected value considers both the probability of winning a deal and how much the deal is worth. The rankings differ because a deal with a lower probability of winning may still be worth more than a deal with a higher probability.

3. Do the segments behave differently? Where would you focus, and where would you avoid spending effort?
Yes, the segments behave differently. The model prioritized 1,175 Enterprise, 322 Midmarket, and 3 Small business opportunities. I would focus mainly on Enterprise customers because their deals offer greater financial value. I would spend fewer resources on Small businesses.

4. Connect Parts 3 and 4: what does the numeric model tell the business that the yes/no model does not, and how would a manager use both together?
The linear regression model predicts how much a deal may be worth, while the logistic regression model predicts how likely the company is to win the deal. A manager can use both models to identify valuable opportunities that have a good chance of being successful.

5. Suggest one concrete action for the prioritized rows and one for the rest.
For prioritized opportunities, the sales team should schedule personalized meetings with potential customers. For the remaining opportunities, the team should send automated follow-up emails to save time and resources.

**PART 6: Stability check, recommendation, and limitations (Business Lead: Jeylian, whole team reviews)**

**6a:** Did either model's conclusion change across runs? Did changing the test size or the random split matter more? What does this say about relying on a single test score?

Neither model's overall conclusion changed across the three runs. The linear regression model continued to perform better than the baseline, while the logistic regression model performed slightly better than random guessing. Changing the random split had a greater effect on the linear regression results, while both changes had little effect on the logistic regression results. The ranking system also continued to perform better than random selection. This shows that relying on a single test score can be misleading because results can change depending on how the data is split.

**6b:**

Based on our results, we recommend using both the linear and logistic regression models to help the sales team decide which opportunities to prioritize.
The linear regression model can help the company estimate the value of sales opportunities. In the original run, the model had an RMSE of $23,886.43, compared to the baseline of $36,432.57. The logistic regression model can help predict whether a sales opportunity will be won. However, its ROC AUC of 0.604 shows that it is only slightly better than random guessing.
We recommend ranking sales opportunities based on their expected value. The ranked list reached $60,231,800, while random selection was expected to reach $24,228,520. This is a difference of $36,003,280 while using the same amount of resources.
The stability check also showed consistent results. The original run reached 49.7% of the total value, Run A reached 49.5%, and Run B reached 48.4%. This shows that the ranking system remained useful even when the data split changed.
The sales team should focus on providing personalized follow-ups to the top 20% of opportunities. For the remaining opportunities, the team should send automated follow-up emails to save time and resources.
Before fully using these models, we recommend testing them on real sales data and starting with a small trial to see if they actually improve sales results.

### Limitations and ethics
**6c:** Describe at least **three** limitations.

- Synthetic data: The dataset is synthetic, so it may not accurately represent real customers or sales opportunities.
- Missing information: The dataset does not include other factors that could affect sales, such as customer 
budgets, competition, or employee experience.
- Weak predictions: The logistic regression model performed only slightly better than random guessing, meaning its predictions are not always reliable.
- Correlation does not prove causation: Just because more sales activities are associated with higher odds of winning does not mean that increasing sales activities will guarantee more sales.

**6d:** Name one risk of acting on these predictions with real people or customers (for example, treating low-ranked people worse, or people learning they were scored). 
One risk is that smaller companies may receive less attention because the ranking system prioritizes higher-value opportunities. This could cause the company to miss potential sales or damage customer relationships. To reduce this risk, the sales team should make sure all customers receive follow-ups, regardless of their ranking. We would also regularly review the results and use the models as a guide rather than relying on them completely.
