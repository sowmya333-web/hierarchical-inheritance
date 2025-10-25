# hierarchical-inheritance
from datetime import date
class person:
    # Initialize the person object with a name, country, and date of birth
    def __init__(self,name, country, date_of_birth):
        self.name = name
        self.country = country
        self.date_of_birth = date_of_birth
        # Calculate the age of the person based on their date of birth
    def calculate_age(self):
        today = date.today()
        age = today.year - self.date_of_birth.year
        if today < date(today.year, self.date_of_birth.month, self.date_of_birth.day):
            age-= 1
        return age

# Create three person object with different attributes
person1 = person("sowmya","ongole", date(2006, 1, 31))

# Access and print the attributes and calculated age for each person
print("calculate age for each person")
print("********************************")
print("person 1:")
print("Name:",person1.name)
print("Country:",person1.country)
print("Date of birth:",person1.date_of_birth)
print("Age:",person1.calculate_age())
