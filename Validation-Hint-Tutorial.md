_Validation Hint component accepts **form-control** for validation and displays **ALL the errors**_

## Only **one component** can now be used for **all** **validations**.

1) If the field indicates more than one error, they will all be displayed.
2) FormControl is transmitted only once.
3) The texts for outputting incorrect characters were moved to constants and are passed as an input.
4) Now all validations should be added to validators, in this way we can be sure of **the same input and form control flow/values**

## **HOW TO USE**
1. **REQUIRED ** - pass only formControl if the input is required
2. **LENGTH ** - pass formControl, min and max length that the input must have. Use ValidationConstants.
![image](https://user-images.githubusercontent.com/27493959/168074048-8e519b90-14bb-4cfb-b3dd-2aaf431d7d82.png)
3. **FORBIDDEN CHARACTERS** - pass formControl, and characters that are should be displayed as a validation-hint text. use them from constant ValidationTextField. use naming that is easy to understand but not too specific.
4. **DATE FORMAT** - pass formControl and minMaxDate flag (boolean) that will check date format and date range.
![image](https://user-images.githubusercontent.com/27493959/168073698-a655e6fc-a874-4dc3-8ac9-a08513f2065b.png)
5. Check that the FormGroup/FormControls from the ts file have **EXACT same validations** (use the same values, constants, regex). The validation hint will be displayed only if the formcontrol is _**Invalid**_.

***

_Example od USE:_
![image](https://user-images.githubusercontent.com/27493959/168000263-e446d89d-febd-4bcd-99a2-9def8b4c80cb.png)
![image](https://user-images.githubusercontent.com/27493959/168075290-b237b33b-9a76-4557-9258-23c32c6e6f48.png)

_The OLD ONE:_
![image](https://user-images.githubusercontent.com/27493959/168000449-39090eb2-7df1-41e5-a244-385c858555d3.png)
