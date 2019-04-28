# Login Page

### Description

The judge login page and an instructions page. 

### Components

`JudgeLogin`: the login page for the judge to access the portal. 

`Instructions`: an instructions page describing the judge's task. 

### Inputs from User

`name input`: In this component, the user will select their name from a dropdown list containing all the names of the judges.

`password`: In this component, the user (judge) enters the password to access the list of projects they need to score. 

### State Variables

`options`: In this component, we store a list of judge names to display in the dropdown menu.  Names are retrieved in `componentDidMount`. 

`selected`: In this component, we store the name selected by the judge from the dropdown menu.

`judgeId`: In this component, we store the judge ID of the name selected by the judge in the dropdown menu. 

`curr_password`: In this component, we store the current inputted password typed by the user.

`dict`: In this component, we store a dictionary mapping the judge's name to their ID. This information is retrieved in `componentDidMount`. 

`logininfo`: In this component, we store a list of tuples that include the name of the judge and the password they input. 

### Functions

`handlePassword()`: In this component, we set the current inputted password to the `curr_password` state variable. 

`submitLogin()`: In this component, we set the `logininfo` state variable to the current combination of the judge name and the inputted password. 

`routeToNext()`: In this component, which is called when the judge presses the next button, the judge is routed to the next page (Instructions). 


