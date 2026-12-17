# Student-Performance-Prediction



name = input("Enter student name: ")
marks = float(input("Enter student marks: "))
attendance = float(input("Enter attendance percentage: "))

print("\nStudent Name:", name)
print("Marks:", marks)
print("Attendance:", attendance, "%")

if marks >= 75 and attendance >= 75:
    print("Predicted Performance: Excellent")
elif marks >= 60 and attendance >= 60:
    print("Predicted Performance: Good")
elif marks >= 40 and attendance >= 50:
    print("Predicted Performance: Average")
else:
    print("Predicted Performance: Needs Improvement")


