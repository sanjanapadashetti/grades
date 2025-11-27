import sys

# Check if 5 subject marks are provided
if len(sys.argv) == 6:
    script_name = sys.argv[0]
    kannada = float(sys.argv[1])
    english = float(sys.argv[2])
    physics = float(sys.argv[3])
    biology = float(sys.argv[4])
    chemistry = float(sys.argv[5])

    print("User provided input values:")
else:
    script_name = sys.argv[0]
    # Default marks
    m1 = 75
    m2 = 80
    m3 = 70
    m4 = 85
    m5 = 90

    print("No input given - using default values:")

# Calculate average
average = (kannada + english + physics + biology + chemistry) / 5

# Grade calculation
if average >= 90:
    grade = "A"
elif average >= 75:
    grade = "B"
elif average >= 60:
    grade = "C"
elif average >= 50:
    grade = "D"
else:
    grade = "Fail"

# Display results
print("Script Name:", script_name)
print("subject:", kannada, english, physics, biology, chemistry)
print("Average Marks:", round(average, 2))
print("Grade:", grade)
 
