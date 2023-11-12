# Description
This project takes a sentence described by the user about him/her exercise as input and requests a natural language processing artificial intelligence algorithm to convert the sentence into useful data. It prints the output about calaries burned by the user in the terminal and uploads the data in a google sheet using gspread module and Google APIs

# Tools Used
* APIs & Modules: Requests, Gspread and Nutritionix.com 
* Programming Language: Python 3

# Code
1. main.py
```Python
import requests
from datetime import datetime
from sheets import ReadWrite
from passcode import ai_api_id, ai_app_key

# <----OPENAI---->
ai_end_point = "https://trackapi.nutritionix.com/v2/natural/exercise"

sheet_row = {}
sheet_list = []
GENDER = 'male'
WEIGHT_KG = 63
HEIGHT_CM = 180
AGE = 22

# <----API HEADERS---->
ai_header = {
    "x-app-id": ai_api_id,
    "x-app-key": ai_app_key,
}

exercise_input = input("Tell me about your exercise: ")

# <----PARAMS---->
ai_parameters = {
    "query": exercise_input,
    "gender": GENDER,
    "weight_kg": WEIGHT_KG,
    "height_cm": HEIGHT_CM,
    "age": AGE,
}
# <----API REQUEST---->
exercise_response = requests.post(ai_end_point, json=ai_parameters, headers=ai_header)
result = exercise_response.json()
print(result, end="\n\n")

# <----DATE AND TIME FOR GOOGLE SHEETS---->
today_date = datetime.now().strftime("%d/%m/%Y")
now_time = datetime.now().strftime("%X")

for exercise in result["exercises"]:
    sheet_row = [
        today_date,
        now_time,
        exercise["name"].title(),
        str(exercise["duration_min"]),
        str(exercise["nf_calories"]),
    ]
    sheet_list.append(sheet_row)
print(sheet_list)

# <----INSTANCE OF ReadWrite OBJECT---->
g_sheet_editor = ReadWrite()
g_sheet_editor.write(sheet_list)
```

2. sheets.py
```Python
import gspread

from oauth2client.service_account import ServiceAccountCredentials

SCOPE = [
    "https://www.googleapis.com/auth/spreadsheets",
    "https://www.googleapis.com/auth/drive",
]
CREDS = ServiceAccountCredentials.from_json_keyfile_name("./keys.json", scopes=SCOPE)


# <----THIS OBJECT CAN READ AND WRITE IN GOOGLE SHEETS---->
class ReadWrite:
    def __init__(self):
        self.file = gspread.authorize(CREDS)

        self.workbook = self.file.open("workoutAI")
        self.sheet = self.workbook.sheet1

    def write(self, lst: list):
        for sub_list in lst:
            self.sheet.append_row(sub_list)
``` 


