# JSON-file- 
import json
student = {
    "Name": "Sanskruti Jadhav",
    "Class": "FY BSc Data Science",
    "Address": "Pune",
    "Institute Name" : "Fergusson College"
}

with open("student.json","w") as f:
    json.dump(student,f)

print("Key Value pairs from json file:")
for key, value in student.items():
    print(key, ":", value)
    
