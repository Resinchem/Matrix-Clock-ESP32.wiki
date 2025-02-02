The Text Management page is accessed via the link under the Text Display mode button.

![10a_TextManageLink](https://github.com/user-attachments/assets/55d04bd9-9aeb-49ca-8f97-b647dec1a101)

_Note: The display will automatically be switched to Text Display mode when clicking the 'Manage' link._

Any changes made on this page are temporary and will be lost when the controller is restarted.  To make permanent changes, update the main settings page and save the settings as the new boot defaults.

### Limitations and Special Notes on text displays

Before delving into the text settings, it is important to understand how text is rendered on the display. Due to the limited space and number of LED pixels, some liberties need to be taken to display some characters to make them both readable and to differentiate from other characters.

![10b_LetterLayout](https://github.com/user-attachments/assets/3fafa2ab-fe65-4f6a-bf48-cce31d83ea27)

Each letter "field" is made up of only 15 LEDs.  For this reason, some letters may be shown in lower case vs. upper case.  The letter "b" above is a good example.  Trying to represent a capital B results in the same pattern as the number "8". This is also why entry via the web settings is case-insensitive.  It does not matter if you use "B" or "b", the letter will always be shown as "b".  

In addition to alphanumeric characters, there are also a handful of punctuation and symbols that can be shown.  These include:

- Punctuation: 
    - Exclamation ( ! ) - ASCII 33
    - Question ( ? ) - ASCII 63 
    - Double Quote ( " ) - ASCII 34
    - Single Quote ( ' ) - ASCII 39
    - Comma ( , ) - ASCII 44
    - Period ( . ) - ASCII46
    - Semi-colon ( ; ) - ASCII 59
    - Colon ( : ) - ASCII 58 

- Other Symbols/Misc:
    - Hash ( # ) - ASCII 35
    - Percent ( % ) - ASCII 37
    - Asterisk ( * ) - ASCII 42
    - Plus ( + ) - ASCII 43
    - Minus/Dash ( - ) - ASCII 45
    - Less Than ( < ) - ASCII 60
    - Greater Than ( > ) - ASCII 62
    - Equal ( = ) - ASCII 61
    - Fore slash ( / ) - ASCII 47
    - Back slash ( \ ) - ASCII 92
    - Percent ( % ) - ASCII 37
    - At Sign ( @ ) - ASCII 64
    - Left Paren ( ( ) - ASCII 40
    - Right Paren ( ) ) - ASCII 41
    - Left Bracket ( [ ) - ASCII 93
    - Caret ( ^ ) - ASCII 94
    - Underscore ( _ ) - ASCII 95
    - Back Tick ( ` ) - ASCII 96

There is one additional symbol, but it has special meaning.  The ampersand (&) can be used to insert a space.  This is commonly used at the start of a string to center or align a row of text within the display space.

If you specify a character not listed above, it will also render as a blank on the display.  Any characters greater than the max length (6 per row for the Text Display) will simply be truncated.  Currently there is no scrolling text option that would allow longer text strings to be displayed.

### Updating the Text Display

![10c_TextManagePage](https://github.com/user-attachments/assets/8f53a171-ac7a-4f99-94ec-5ef9d037658a)

_Top and Bottom Text Rows_

To temporarily update the text on the display, simply specify up to six characters per row.  You can leave either row blank if desired.  The number shown in parentheses is the API value used to call this effect from a URL (see the API and Automation topic for details).

_Text Effects_

Be default, with no effect (API value 0), the text is simply displayed.  However, there are a few limited effects that can be appplied if desired.

- _Flash_ (1):  Both rows of text will flash off and on together.  The frequency is controlled by the speed setting. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10d_TextFlash](https://github.com/user-attachments/assets/f58f1d65-ad51-498a-8b32-85acbf4c45f6)

- _Flash Alternate_ (2): Each row will alternatively flash.  If there is only one row of text, then this effect is essentially the same as "Flash" above.  Frequency is controlled by the speed setting.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10e_TextFlashAlternate](https://github.com/user-attachments/assets/91788d8c-4df5-4f81-af4a-bf3b2e807527)

- _Fade-In_ (3): The text starts at the lowest brightness level and increases to the current LED brightness setting.  The display will then go blank and start over. The higher the current LED brightness setting, the larger the brightness changes will be.  In effect, the brightness is changing in five equal steps between minimum brightness and the current brightness level.  The speed/duration of each step is determined by the speed setting.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10f_TextFadeIn](https://github.com/user-attachments/assets/625c6643-6475-406c-aacb-fde4742435b3)

- _Fade-Out_ (4): This is just the opposite of fade-in.  The text will display at the current LED brightness level and fade in equal steps of five until the display is blank.  The cycle then begins again at current LED brightness level.  The speed/duration of each step is controlled by the speed setting.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10g_TextFadeOut](https://github.com/user-attachments/assets/2878a8f4-d7d6-43c8-bed1-ae49271a635a)

- _Appear_ (5): Each letter appears one at a time, top row then bottom row, until the both lines are fully displayed.  The effect then blanks and begins again.  The speed that each letter appears is controlled by the speed setting.  Note that spaces and blanks are rendered just like displayable characters.  This means that if you have fewer than six characters in a line, there will appear to be a delay as the "blanks" are shown.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10h_TextAppear](https://github.com/user-attachments/assets/420352cb-7126-497f-8ac3-3024acda6f53)

- _Appear Flash_ (6): This effect is a combination of 'Appear' and 'Flash'.  Each letter will appear one at a time, but after all the text is shown, both rows will simultaneous flash 3 times.  The pattern then repeats. The speed of each letter and the flashes are controlled by the speed setting.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10h_TextAppear](https://github.com/user-attachments/assets/420352cb-7126-497f-8ac3-3024acda6f53) then ![10d_TextFlash](https://github.com/user-attachments/assets/f58f1d65-ad51-498a-8b32-85acbf4c45f6)

- _Rainbow_ (7): For this effect, every displayed character is shown in a random color each cycle.  The cycle length is controlled by the speed setting.  _Note_: For this effect, random RGB values between 0-255 are generated.  This means it is possible that a letter could update to a color that isn't shown (e.g. black or RGB(0,0,0) ).  This is part of the effect and any 'blank' letters should reappear with the next cycle.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![10i_Rainbow](https://github.com/user-attachments/assets/bdcdfba4-4d1d-47eb-acea-805d192934c6)

_Speed Setting_
All of the effects (except None) are impacted by the speed setting.  The impact is somewhat dependent upon the effect chosen, but the higher the number, the faster the effect will run.  Valid values are 1 to 10.