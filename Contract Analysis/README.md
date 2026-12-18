#Analytical Package README: Contract Analysis

##“The Contract Table,” addressed to the club’s lead negotiator

##Files in this folder
-	batting_lines.csv — provided by the instructor, unmodified
-	Contract_Analysis_ipynb — main notebook, produces every number and figure cited in the memo
-	contract_analysis_memo_thalheimer — the memo submitted to the lead negotiator
  
##How to reproduce
-	Python version: 3.14
-	Install: pip install -r requirements.txt
-	Run: jupyter nbconvert --to notebook --execute Contract_Analysis_ipynb (or open and run all cells)
  
##Data sources
-	data/raw/batting_lines.csv — provided by the course, no modifications.
-	Tango, T., Lichtman, M., & Dolphin, A. (2007). *The Book: Playing the Percentages in Baseball.* Potomac Books.
-	Fangraphs, "Guts!" leaderboard, `https://www.fangraphs.com/guts.aspx` — publishes season-specific wOBA weights.

##AI use

I used Claude to help draft the necessary code in Google Collab (almost entirely based on the example model given during lecture 3) to run my own Linear weights model for the three selected players in their 2023. I also used Claude to constantly sanity-check the numbers and data generated from the new workbook using the given csv file, as well as ensuring I had the correct interpretation for my reasoning and explanations on the numbers generated from the model. 
