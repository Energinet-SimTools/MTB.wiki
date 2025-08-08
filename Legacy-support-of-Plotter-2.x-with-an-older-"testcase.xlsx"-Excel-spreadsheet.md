To use the new **plotter.py** script with a legacy [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/testcases.xlsx) Excel spreadsheet the follow small changes have to be made to the spreadsheet to work.

# On the **Settings** sheet, 
1. Check if column A has a title. It needs to be **Name**
2. Anywhere in columns A, add **FSM deadband**, and give it the **Value** as used for the plant in **Hz**
<br>
<img alt="Settings Sheet" src="https://github.com/user-attachments/assets/36b033ce-9932-4b91-8c66-9b1b4baa899d" />
<br>

# On the **RfG cases**, **DCC cases** and **Unit cases** sheets,
1. Select columns A to D in row 1, and click **Merge & Center** and add the title **Case**
2. Select columns E to L, and click **Merge & Center** and add the title **Initial Settings**
<br>
<img alt="image" src="https://github.com/user-attachments/assets/8e0dd014-55a9-4207-bfeb-9c511d96e3b4" />

# Logic behind the changes
The **plotter.py** script uses [pandas.read_excel](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html) to read the [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/testcases.xlsx) Excel spreadsheet. 

For the **Settings** sheet, it uses the first row to determine the contents, and for the **xxx cases** sheet, it uses the first two rows.

e.g.
  * **casesDf['Case']['Name']** for all the descriptive name of each test case
  * **casesDf['Initial Settings']['Pmode']** for the Pmode initial setting [LFSM | FSM | LFSM+FSM]