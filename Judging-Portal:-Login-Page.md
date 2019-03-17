# Judge Information Input

### Description

The judge login page and an instructions page. 

### Components

`JudgeLogin`: the login page for the judge to access the portal. 

`Instructions`: an instructions page describing the judge's task. 

### Inputs from User

`name input`: In this component, the user will select their name from a dropdown list containing all the names of the judges. 

`password`: In this component, the user (judge) enters the password to access the list of projects they need to score. 

### State Variables

`selected`: stores the name selected by the judge from the dropdown menu.

`curr_password`: stores the current inputted password typed by the user.

`logininfo`: a tuple that stores the name of the judge and the password they input. 