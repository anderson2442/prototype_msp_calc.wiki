
# Resource Tracker App Documentation

The Resource Tracker App is a simple Tkinter-based application that allows users to manage roles, their hourly rates, and the number of people assigned to each role. The app calculates the blended billable rate and the total cost based on the input data.

## Table of Contents

1. [Overview](#overview)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [Usage](#usage)
5. [Application Structure](#application-structure)
6. [Classes](#classes)
   - [Role](#role-class)
   - [ResourceTracker](#resourcetracker-class)
   - [ResourceTrackerApp](#resourcetrackerapp-class)
7. [Functions](#functions)
   - [contract_length_discount](#contract_length_discount-function)
8. [Running the Application](#running-the-application)
9. [Screenshots](#screenshots)

## 1. Overview.

The Resource Tracker App helps businesses or project managers keep track of different roles, their hourly rates, and the number of people assigned to each role. It allows users to add new roles, update their rates, assign people to each role, and calculate the blended billable rate and total cost based on the provided data.

## 2. Requirements <a name="requirements"></a>

To run the Resource Tracker App, you need to have the following:

- Python 3.x
- Tkinter (usually included with Python)
- An integrated development environment (IDE) or a text editor to run the Python script

## 3. Installation <a name="installation"></a>

Since the app is based on Python and Tkinter, you do not need to install anything extra. Just make sure you have Python and Tkinter installed on your system.

## 4. Usage <a name="usage"></a>

To use the Resource Tracker App, follow these steps:

1. Run the Python script "resource_tracker_app.py" using a Python interpreter.
2. The Resource Tracker App window will appear.
3. You will see a list of "Available Roles" with their names and hourly rates. Initially, the app comes with some predefined roles.
4. To add a new role, enter the name and the rate per hour in the "Add a New Role" section and click the "Add New Role" button.
5. To add existing roles to the tracker, select a role from the "Available Roles" list, enter the quantity, and click the "Add Role" button.
6. You can delete a role from the tracker by selecting a role from the "Available Roles" list and clicking the "Delete Role" button.
7. The "Blended billable rate" section will display the average hourly rate for all roles combined.
8. In the "Enter the number of hours" section, input the number of hours you want to calculate the total cost for.
9. Click the "Calculate Total Cost" button to see the total cost based on the entered hours, the number of people for each role, and their hourly rates.
10. The "People per Role" section will display the number of people assigned to each role.

## 5. Application Structure <a name="application-structure"></a>

The Resource Tracker App consists of three classes:

- **Role:** Represents a role with a name and an hourly rate.
- **ResourceTracker:** Manages roles, their quantities, and calculates the blended rate.
- **ResourceTrackerApp:** Provides the GUI for the application and handles user interactions.

The application is organized using the Model-View-Controller (MVC) design pattern, where the Role and ResourceTracker classes act as the model, and the ResourceTrackerApp class acts as the controller and view.

## 6. Classes <a name="classes"></a>

### Role Class <a name="role-class"></a>

**Attributes:**

- `name`: A string representing the name of the role.
- `rate_per_hour`: A float representing the hourly rate for the role.

**Methods:**

- `__init__(self, name, rate_per_hour)`: Constructor to initialize the Role object with the given name and rate_per_hour.

### ResourceTracker Class <a name="resourcetracker-class"></a>

**Attributes:**

- `roles`: A dictionary that stores Role objects and their quantities.
- `next_role_number`: An integer representing the identifier for the next role.

**Methods:**

- `__init__(self)`: Constructor to initialize the ResourceTracker object.
- `add_role(self, role, quantity)`: Adds a role to the resource tracker with the given quantity.
- `calculate_blended_rate(self)`: Calculates the blended billable rate for all roles.
- `calculate_total_cost(self, num_hours)`: Calculates the total cost based on the given number of hours.
- `add_new_role(self, name, rate_per_hour)`: Adds a new role to the resource tracker with the given name and rate_per_hour.

### ResourceTrackerApp Class <a name="resourcetrackerapp-class"></a>

**Attributes:**

- `resource_tracker`: An instance of the ResourceTracker class.
- `available_roles`: A list of dictionaries representing the available roles with names and hourly rates.

**Methods:**

- `__init__(self)`: Constructor to initialize the ResourceTrackerApp object and create the GUI.
- `create_widgets(self)`: Creates all the widgets (buttons, labels, entry fields) for the GUI.
- `add_new_role(self)`: Handles the event when the "Add New Role" button is clicked.
- `add_existing_role(self)`: Handles the event when the "Add Role" button is clicked.
- `delete_role(self)`: Handles the event when the "Delete Role" button is clicked.
- `update_available_roles(self)`: Updates the "Available Roles" listbox with the current roles.
- `calculate_blended_rate(self)`: Calculates the blended billable rate and updates the corresponding label.
- `calculate_total_cost(self)`: Calculates the total cost based on the number of hours and updates the corresponding label.
- `restart(self)`: Resets the resource tracker and GUI to their initial states.

## 7. Functions <a name="functions"></a>

### contract_length_discount Function <a name="contract_length_discount-function"></a>

**Parameters:**

- `length`: A string representing the contract length ("1 year", "2 years", or "3 years").

**Returns:**

- A float representing the discount rate based on the contract length. Returns 0.0 for unknown contract lengths.

## 8. Running the Application <a name="running-the-application"></a>

To run the Resource Tracker App, follow these steps:

1. Save the Python script "resource_tracker_app.py" to your local directory.
2. Open a command prompt or terminal and navigate to the directory where "resource_tracker_app.py" is located.
3. Run the following command to start the application:

   ```
   python resource_tracker_app.py
   ```

4. The Resource Tracker App window will appear, and you can start using the application as described in the [Usage](#usage) section.

## 9. Screenshots <a name="screenshots"></a>

_(Add screenshots of the Resource Tracker App in action here.)_

![Screenshot 1](screenshot1.png)

_(Add any additional screenshots that demonstrate various features of the

 app.)_

![Screenshot 2](screenshot2.png)

_(Add any additional screenshots if needed.)_

---

Congratulations! You now have an overview of the Resource Tracker App and its functionalities. You can use this app to manage roles, hourly rates, and the number of people in each role while calculating the blended billable rate and the total cost. Enjoy using the Resource Tracker App to streamline your project management tasks!