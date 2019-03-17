# Judge Information Input

### Description 
This page allows the organizer to match a judge to the API they will be judging.

### Inputs from User

`name input`: In this component, the user will input the judge's name through an input field. We will add this input to a list of tuples in order to pair each judge name to his/her corresponding API.

`api input`: In this component, the user will select an API from a dropdown list that corresponds with the judge name.

### State Variables

`curr_name`: stores the judge name inputted by the user. 

`names`: a list of judge names inputted by the user.

`selected` stores the api name selected by the user.

`info`: a list of tuples that stores the name of the judge and their corresponding api category. 

`count`: tracks the index of the tuple to determine the color.