The Scoreboard Management page is accessed via the link under the Scoreboard Mode button.

![09a_ScoreManageLink](https://github.com/user-attachments/assets/5c1683c8-4f2e-4cc6-971f-d84f16d3c595)

_Note: The display will automatically be switched to Scoreboard mode when clicking the 'Manage' link._

This page would normally be used to control the scoreboard when in actual use.  No values entered here are saved to the configuration file.  Therefore, any values entered will be lost when the controller is restarted.  To make permanent config changes, see the main web settings page.

![09b_ScoreManagePage](https://github.com/user-attachments/assets/a441541c-2552-4fe0-a2f2-d24b94005312)

_Team Names_

You can temporarily change the displayed team names for each score.  These team names will only be used until changed or the controller restarts.  To make permanent changes, change the team names on the main settings page and save as new boot defaults.

Each team name can be up to three alphanumeric values.  Entry is NOT case-sensitive.  Entering 'h' or 'H' will result in the same character being displayed.  Due to the small size and limited pixels, some characters will display better than others.  The ampersand (&) can be used to insert a space. 

Make any desired team name change and click the 'Update Teams' button to refresh the matrix display with the new names.

_Updating the Scores_

There are a couple of different ways to update the scores.  Each score has a "+" and "-" button for quickly incrementing or decrementing that team's score by 1.  The display will update as soon as one of the increment/decrement buttons are clicked.

You can also type a score directly in the numeric input box.  Valid values are 0 to 99.  When manually entering a score, you must click the 'Update Scores' button to apply the scores to the display.

As expected, the 'Reset Scores' button will reset both scores to zero.

_Alternate Scoreboard Control_

If built as shown, then you can also use the local pushbuttons on the display itself to increment each team's score or to reset the scores back to zero.  See the Wiki section on Local Hardware Control for details.