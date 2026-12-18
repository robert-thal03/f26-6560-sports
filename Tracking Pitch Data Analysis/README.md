##Analytical Package README: Tracking Pitch Data Analysis


#Files in this folder
-	event_sample.csv — provided by the instructor, unmodified (contains information from first twenty games of each teams season in the league)
-	tracking_sample.csv— provided by the instructor, unmodified (contains the tracking pitch data for one specific game used in the analysis)
-	Tracking Pitch Data Analysis.ipynb — main google colab notebook used develop the POC and determine the rough estimate of cost for the MeridianTrack 
-	tracking_data_decision_memo.docx— the memo submitted to the Sporting Director containing the recommendation, POC, and estimate of costs
  
##How to reproduce
-	Follow code written out in Tracking Pitch Data Analysis.ipynb, using listed steps as a guide throughout
-	Must upload event_sample.csv & tracking_sample.csv in step two in order to run the code

##Other General Notes
-	Question Used: After a turnover, how long does the defending team keep its goal-side cover as the counterattack develops? 
-	Informs us how aggressive we should be as a team after a turnover (press or drop off), and cannot be answered by our current data subscription
-	Used both tracking_sample.csv and event_sample.csv including the following fields: frame_id, possession_id, ball_possession_team, team_id, player_id, player_role, x, y, ball_x, ball_y & event_id, event_type, possession_id, frame_start, frame_end, team_id, outcome
-	Behind the ball or goal-side, defined as a defender closer to his own goal than the ball is along the pitches length 
-	Time to bypass, defined as seconds from the turnover to the first frame in which the defender stays ahead of the ball for at least 3 consecutive frames (or in other words 0.3 seconds), ending at frame 294 which is the goal (7.4 seconds total)

##AI Usage

Using the walkthrough workbook as a guide, I asked Claude to help me write the code so that it would run successfully without issue using my question of how quickly our team gets back on a turnover as a base. I also asked Claude to help ensure that my question was valid and able to be answered using the data provided to ensure it was a good choice for the POC. Furthermore, I asked Claude to help with coming up with some of my numbers for my cost estimates, ensuring that the numbers I chose were not too far-fetched. 
<img width="468" height="638" alt="image" src="https://github.com/user-attachments/assets/b1aceee3-262f-471f-96f0-a94b6b9efcd0" />

