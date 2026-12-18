#Analytical Package README: Draft Day Analysis

##Files in this folder
-	data/raw/historical_draft_outcomes.csv — previous drafted player outcomes (career) provided by the instructor, unmodified
-	analysis/Case 9 Workbook.ipynb — main google colab notebook used analyze each trade and help develop the recommendation
-	memo/draft_day_decision_memo.docx — the memo submitted to the GM containing the recommendation to each trade on draft day
  
##How to reproduce
-	Follow code written out in Case 9 Workbook.ipynb, using listed steps as a guide throughout
-	Must upload historical_draft_outcomes.csv in step one in order to run the code
  
##Other General Notes
-	Our model uses the first 15 seasons of draft classes in the uploaded data file (2000-2015)
-	Reason for excluding the last 5 years is (2016-2020) those players careers have just begun, and not enough data is present to create an accurate AV 
-	The smoothing method used was an exponential decay form, fit to the mean career value numbers at each respective pick (based on the historical data provided)
-	This value fits smoothy and monotonically with the mean average pick value over the years
-	The team chose a discount rate of 50%, the highest figure in the recommended range 
-	Reasoning: The team’s “win-now” goals heavily influenced this decision, in that any pick beyond this season would hypothetically have a minimal impact on team success in this two-year window, devaluing future picks received by a larger margin than a team looking to rebuild (in addition to cap flexibility being decreasing in over the next two seasons)
-	Full expected value comparison of possible trades:
-	Closest offer to holding: trade one (moving down in the draft) at 6.8 AV
-	Highest sensitivity: Position premium at 1.151x the smoothed curve’s value, in other words, holding pick #15 is the better choice if the position value of need is at least 15% of what the smooth curve has the pick valued at, which matches our edge rusher need (with two first round prospects expected to be available) as well as the teams short-term contending window
-	The discount rate on future picks chosen changes the model’s recommendation from offer one to holding if the discount is at least 76%, making it less sensitive compared to the position premium

##AI Usage

Using the walkthrough workbook as a guide, I asked Claude to help me write the code so that it would run successfully without issue. I also asked Claude to help come up with a way to determine the position premium, as I felt that was relevant to addressing the teams needs during this “win-now” window. I asked Claude to include the steps as written out in the workbook code, as well as including any needed disclaimers within the actual code itself to make it easier for an outside user to repeat the workbook without any prior knowledge. Lastly, I asked Calude to help me come up with a checklist for the ReadMe package to ensure I did not leave out any necessary pieces of information for the GM or anyone from the front office to go in and see the methods behind the recommendation. 
